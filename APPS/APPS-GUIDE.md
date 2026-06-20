# APPS Subdomain TLS Certificate Replacement Guide
# OCP 4.20 — platform:none / UPI Bare-Metal / F5 Load Balancer

## Overview

This guide replaces the default self-signed wildcard certificate served by the
OpenShift IngressController (router) for `*.apps.<cluster-name>.<base-domain>`,
and injects an enterprise CA into the cluster-wide trust store.

**What changes:**
| Change | Resource | Blast Radius |
|--------|----------|--------------|
| Replace `*.apps` serving cert | `IngressController/default` | Graceful router pod rollout (~1–3 min, zero-downtime with 2 replicas) |
| Add enterprise CA to cluster trust | `Proxy/cluster` + `openshift-config/ConfigMap` | CNO regenerates trust bundle (~3–8 min); no pod restarts |

**What does NOT change:**
- API server cert (separate guide: `../API/API-GUIDE.md`)
- Internal cluster CA (never modified)
- Node certificates or MachineConfig (no reboots)

---

## Prerequisites

### 1. Confirm F5 *.apps VIP is L4 TCP Passthrough
The F5 `*.apps` virtual server **must** be configured as TCP passthrough (Layer 4),
ports 80 and 443, with **no SSL profile** attached. The OpenShift router terminates TLS.

If F5 terminates TLS instead, replacing the OpenShift cert has no effect on what
clients see. Verify before proceeding.

```
# On F5: confirm the *.apps VS has type = Performance (Layer 4) or Standard
# with no clientssl profile. Consult your F5 admin if unsure.
```

### 2. Prepare Certificate Files
You need three files in PEM format:

| File | Contents |
|------|----------|
| `fullchain.pem` | Leaf cert + intermediate(s). **Do NOT include root CA.** |
| `apps.key` | Unencrypted private key (no passphrase). |
| `enterprise-ca-bundle.pem` | Enterprise root CA + intermediates (for trust store). |

**Convert from PKCS#12 (.pfx) if needed:**
```bash
openssl pkcs12 -in cert.pfx -nocerts -nodes  -out apps.key
openssl pkcs12 -in cert.pfx -clcerts -nokeys -out leaf.crt
openssl pkcs12 -in cert.pfx -cacerts -nokeys -chain -out chain.crt
cat leaf.crt chain.crt > fullchain.pem
```

### 3. Validate Certificate Material (MANDATORY — do not skip)
```bash
# a) Wildcard SAN must be present
openssl x509 -in fullchain.pem -noout -text | grep -A2 "Subject Alternative Name"
# Expected: DNS:*.apps.<cluster-name>.<base-domain>

# b) Key must match the cert (both md5 hashes must be IDENTICAL)
openssl x509 -in fullchain.pem -noout -modulus | openssl md5
openssl rsa  -in apps.key      -noout -modulus | openssl md5

# c) Chain order (leaf first, root last / omitted)
openssl crl2pkcs7 -nocrl -certfile fullchain.pem | openssl pkcs7 -print_certs -noout

# d) Get your actual apps domain for reference
oc get ingresses.config/cluster -o jsonpath='{.spec.domain}'; echo
```

### 4. Snapshot Current State
```bash
oc get ingresscontroller default -n openshift-ingress-operator -o yaml > backup-ic-default.yaml
oc get proxy cluster -o yaml > backup-proxy-cluster.yaml
```

---

## Step-by-Step Procedure

### Step 1 — Create the APPS TLS Secret
```bash
oc create secret tls <apps-secret-name> \
  --cert=fullchain.pem \
  --key=apps.key \
  -n openshift-ingress \
  --dry-run=client -o yaml | oc apply -f -

# Verify:
oc get secret <apps-secret-name> -n openshift-ingress -o jsonpath='{.type}'; echo
# Expected: kubernetes.io/tls
```

### Step 2 — Patch the IngressController
```bash
oc patch ingresscontroller default \
  -n openshift-ingress-operator \
  --type=merge \
  --patch-file 02-apps-ingresscontroller-patch.yaml
```

**Wait for router rollout (1–3 minutes):**
```bash
oc rollout status deployment/router-default -n openshift-ingress --timeout=300s
oc get co/ingress
# Expected: AVAILABLE=True, PROGRESSING=False, DEGRADED=False
```

### Step 3 — Create the Enterprise CA ConfigMap
```bash
# Edit 03-apps-enterprise-ca-configmap.yaml and paste your CA PEM content first
oc apply -f 03-apps-enterprise-ca-configmap.yaml

# Verify:
oc get configmap <enterprise-ca-cm-name> -n openshift-config
```

### Step 4 — Patch Proxy/cluster to Reference the CA
```bash
oc patch proxy cluster \
  --type=merge \
  --patch-file 04-apps-proxy-trustedca-patch.yaml
```

**Wait for CNO to regenerate merged trust bundle (3–8 minutes):**
```bash
# All operators should settle to: AVAILABLE=True, PROGRESSING=False, DEGRADED=False
oc get co | grep -Ev "True\s+False\s+False"
# Should print only the header line when complete

# Verify merged bundle contains your CA:
oc get configmap trusted-ca-bundle -n openshift-config-managed \
  -o jsonpath='{.data.ca-bundle\.crt}' \
  | openssl crl2pkcs7 -nocrl -certfile /dev/stdin \
  | openssl pkcs7 -print_certs -noout | grep -i "<your-org-name>"
```

### Step 5 — Inject CA into Workload Namespaces (per namespace)
```bash
# Edit namespace placeholder in manifest 05 first
oc apply -f 05-apps-namespace-ca-injection-configmap.yaml

# Verify the operator populated it (may take ~30 seconds):
oc get configmap trusted-ca-bundle -n <workload-namespace> \
  -o jsonpath='{.data.ca-bundle\.crt}' | head -3
```

---

## Verification

```bash
APPS_DOMAIN=$(oc get ingresses.config/cluster -o jsonpath='{.spec.domain}')

# 1. Confirm the router is serving the new cert (through F5)
echo | openssl s_client \
  -connect console-openshift-console.${APPS_DOMAIN}:443 \
  -servername console-openshift-console.${APPS_DOMAIN} 2>/dev/null \
  | openssl x509 -noout -issuer -subject -dates

# 2. Confirm cert is trusted (with enterprise CA installed on your workstation)
curl -vI https://console-openshift-console.${APPS_DOMAIN} 2>&1 | grep -Ei "subject|issuer|HTTP/"

# 3. OAuth route trust check
echo | openssl s_client \
  -connect oauth-openshift.${APPS_DOMAIN}:443 \
  -servername oauth-openshift.${APPS_DOMAIN} 2>/dev/null \
  | openssl x509 -noout -issuer -subject

# 4. Operator health
oc get co ingress authentication console
```

---

## Rollback

```bash
# 1. Revert IngressController to operator-generated cert
oc patch ingresscontroller default -n openshift-ingress-operator --type=json \
  -p '[{"op":"remove","path":"/spec/defaultCertificate"}]'
oc rollout status deployment/router-default -n openshift-ingress

# 2. Revert Proxy trustedCA
oc patch proxy cluster --type=json \
  -p '[{"op":"remove","path":"/spec/trustedCA"}]'

# 3. Optionally clean up resources
oc delete secret <apps-secret-name> -n openshift-ingress
oc delete configmap <enterprise-ca-cm-name> -n openshift-config

# OR restore from snapshots:
oc apply -f backup-ic-default.yaml
oc apply -f backup-proxy-cluster.yaml
```

---

## Manifest Apply Summary

```bash
# Full sequence (substitute placeholders first in each file):

oc create secret tls <apps-secret-name> --cert=fullchain.pem --key=apps.key \
  -n openshift-ingress --dry-run=client -o yaml | oc apply -f -

oc patch ingresscontroller default -n openshift-ingress-operator \
  --type=merge --patch-file 02-apps-ingresscontroller-patch.yaml

oc rollout status deployment/router-default -n openshift-ingress --timeout=300s

oc apply -f 03-apps-enterprise-ca-configmap.yaml

oc patch proxy cluster --type=merge --patch-file 04-apps-proxy-trustedca-patch.yaml

# Wait 3-8 min, then per workload namespace:
oc apply -f 05-apps-namespace-ca-injection-configmap.yaml
```
