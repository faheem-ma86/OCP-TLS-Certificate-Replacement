# API Subdomain TLS Certificate Replacement Guide
# OCP 4.20 — platform:none / UPI Bare-Metal / F5 Load Balancer

## Overview

This guide adds a named TLS certificate to the kube-apiserver for the external
API endpoint `api.<cluster-name>.<base-domain>`. This is SNI-based — the
apiserver presents the named cert when clients connect using this hostname.

**What changes:**
| Change | Resource | Blast Radius |
|--------|----------|--------------|
| Add named cert for `api.*` | `APIServer/cluster` | Rolling restart of kube-apiserver pods (5–15+ min, one control-plane node at a time) |

**What does NOT change:**
- Internal cluster CA (never modified)
- `api-int` serving cert (stays on cluster-managed cert unless explicitly added)
- APPS wildcard cert (separate guide: `../APPS/APPS-GUIDE.md`)
- Node certificates or MachineConfig (no node reboots)

> **IMPORTANT:** This is a control-plane change. The kube-apiserver rolls one pod
> at a time. Do this in a maintenance window, after completing and verifying the
> APPS cert change.

---

## Prerequisites

### 1. Confirm F5 api/api-int VIP is L4 TCP Passthrough
The F5 virtual servers for `api` and `api-int` on port **6443** must be TCP
passthrough (no SSL profile). The kube-apiserver terminates TLS itself and uses
mTLS for internal components. F5 termination on port 6443 breaks client-cert
auth and the internal control plane.

### 2. Prepare Certificate Files
You need:

| File | Contents |
|------|----------|
| `api-fullchain.pem` | Leaf cert + intermediate(s). **Do NOT include root CA.** |
| `api.key` | Unencrypted private key (no passphrase). |

SAN requirements:
- **Mandatory:** `api.<cluster-name>.<base-domain>`
- **Optional (see note):** `api-int.<cluster-name>.<base-domain>`

> **Note on api-int:** Only include `api-int` in the SAN if you intend to serve
> the enterprise cert on the internal endpoint (uncomment the second entry in
> manifest 02). This requires the enterprise CA to already be trusted cluster-wide
> (APPS manifests 03 + 04 applied and verified). The recommended approach for
> first deployment is external `api` hostname only.

### 3. Validate Certificate Material (MANDATORY — do not skip)
```bash
# a) SAN must include api.<cluster-name>.<base-domain>
openssl x509 -in api-fullchain.pem -noout -text | grep -A2 "Subject Alternative Name"

# b) Key must match the cert (both md5 hashes must be IDENTICAL)
openssl x509 -in api-fullchain.pem -noout -modulus | openssl md5
openssl rsa  -in api.key           -noout -modulus | openssl md5

# c) Chain order (leaf first)
openssl crl2pkcs7 -nocrl -certfile api-fullchain.pem | openssl pkcs7 -print_certs -noout

# d) Current API server endpoint
oc get infrastructure cluster -o jsonpath='{.status.apiServerURL}'; echo
```

### 4. Prepare Client Trust Before Cutover
After the API cert switches to an enterprise-CA-signed cert, existing kubeconfigs
with the internal cluster CA in `certificate-authority-data` will fail with:
```
x509: certificate signed by unknown authority
```

**Distribute the enterprise root CA to admin workstations BEFORE applying:**
```bash
# Linux (RHEL/Fedora):
sudo cp enterprise-ca.pem /etc/pki/ca-trust/source/anchors/
sudo update-ca-trust

# macOS:
sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain enterprise-ca.pem
```

**Update kubeconfig for each admin (alternative to OS-level trust):**
```bash
oc config set-cluster <cluster> \
  --server=https://api.<cluster-name>.<base-domain>:6443 \
  --certificate-authority=/path/to/enterprise-ca.pem \
  --embed-certs=true
```

**Keep a break-glass kubeconfig** with the original `certificate-authority-data`
(internal cluster CA) until the new path is fully verified.

**Update CI/CD and ArgoCD cluster secrets** to include the enterprise CA before
cutover, otherwise pipelines will fail post-change.

### 5. Snapshot Current State
```bash
oc get apiserver cluster -o yaml > backup-apiserver-cluster.yaml
```

---

## Step-by-Step Procedure

### Step 1 — Create the API Named-Cert Secret
```bash
oc create secret tls <api-secret-name> \
  --cert=api-fullchain.pem \
  --key=api.key \
  -n openshift-config \
  --dry-run=client -o yaml | oc apply -f -

# Verify:
oc get secret <api-secret-name> -n openshift-config -o jsonpath='{.type}'; echo
# Expected: kubernetes.io/tls
```

### Step 2 — Patch the APIServer (triggers control-plane rolling restart)
```bash
oc patch apiserver cluster \
  --type=merge \
  --patch-file 02-api-apiserver-patch.yaml
```

**Wait for the rolling restart (5–15+ minutes):**

This rolls kube-apiserver pods **one control-plane node at a time**. During this
time, brief per-instance unavailability is expected; clients retry transparently
through the F5. Do NOT interrupt or start other cluster changes during this window.

```bash
# Watch operator drive the revision rollout:
oc get co/kube-apiserver -w
# Done when: AVAILABLE=True, PROGRESSING=False, DEGRADED=False

# Confirm all apiserver pods reached the same (new) revision:
oc get pods -n openshift-kube-apiserver -l apiserver=true \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.metadata.labels.revision}{"\n"}{end}'
# All revision numbers should be identical
```

---

## Verification

```bash
API_HOST="api.<cluster-name>.<base-domain>"

# 1. External API is serving the new named cert via SNI
echo | openssl s_client \
  -connect ${API_HOST}:6443 \
  -servername ${API_HOST} 2>/dev/null \
  | openssl x509 -noout -issuer -subject -dates

# 2. Internal endpoint should still show cluster-managed cert (if api-int not added)
echo | openssl s_client \
  -connect api-int.<cluster-name>.<base-domain>:6443 \
  -servername api-int.<cluster-name>.<base-domain> 2>/dev/null \
  | openssl x509 -noout -issuer -subject

# 3. Operator health
oc get co/kube-apiserver

# 4. Fresh login with enterprise CA in trust
oc login ${API_HOST}:6443 -u <admin-user>

# 5. All cluster operators healthy
oc get co
```

---

## Rollback

```bash
# 1. Remove the named certificate entry (reverts to internal cluster-managed cert)
oc patch apiserver cluster --type=json \
  -p '[{"op":"remove","path":"/spec/servingCerts/namedCertificates"}]'

# Wait for the rollback rollout (5–15 min):
oc get co/kube-apiserver -w

# 2. Optionally clean up the secret:
oc delete secret <api-secret-name> -n openshift-config

# OR restore from snapshot:
oc apply -f backup-apiserver-cluster.yaml
oc get co/kube-apiserver -w
```

---

## Manifest Apply Summary

```bash
# Full sequence (substitute placeholders first in each file):

oc create secret tls <api-secret-name> \
  --cert=api-fullchain.pem \
  --key=api.key \
  -n openshift-config \
  --dry-run=client -o yaml | oc apply -f -

oc patch apiserver cluster \
  --type=merge \
  --patch-file 02-api-apiserver-patch.yaml

# Wait 5–15 min:
oc get co/kube-apiserver -w
```

---

## Timing Reference

| Stage | Expected Duration | Risk Level |
|-------|------------------|------------|
| Secret creation | < 30 seconds | None |
| APIServer patch accepted | < 10 seconds | None |
| kube-apiserver pod rolling restart | 5–15+ minutes | MEDIUM — control plane rolling |
| Rollback (if needed) | 5–15 minutes | Same as forward change |

Do not start any other cluster-level changes until the operator reports
`PROGRESSING=False` and all apiserver pods show the same revision number.
