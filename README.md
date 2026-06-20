# TLS Certificate Change — OCP 4.20
# platform:none / UPI Bare-Metal / F5 Load Balancer

## Repository Structure

```
TLS_Cert_Change/
├── README.md                    ← this file
├── APPS/
│   ├── APPS-GUIDE.md            ← step-by-step documentation for APPS cert
│   ├── 01-apps-tls-secret.yaml
│   ├── 02-apps-ingresscontroller-patch.yaml
│   ├── 03-apps-enterprise-ca-configmap.yaml
│   ├── 04-apps-proxy-trustedca-patch.yaml
│   └── 05-apps-namespace-ca-injection-configmap.yaml
└── API/
    ├── API-GUIDE.md             ← step-by-step documentation for API cert
    ├── 01-api-tls-secret.yaml
    └── 02-api-apiserver-patch.yaml
```

---

## What This Covers

| Sub-domain | Purpose | Guide |
|------------|---------|-------|
| `*.apps.<cluster>.<base-domain>` | Replaces the default self-signed wildcard cert served by the OpenShift IngressController (router). Also injects enterprise CA into the cluster-wide trust store. | `APPS/APPS-GUIDE.md` |
| `api.<cluster>.<base-domain>` | Adds a named TLS cert to the kube-apiserver for the external API endpoint. | `API/API-GUIDE.md` |

---

## Execution Order

> **Always complete and verify APPS before starting API.**

```
Phase 1: APPS (low risk, ~10 min total)
  └── Apply 01 → 02 (wait router rollout) → 03 → 04 (wait CNO) → 05 per namespace
  └── Verify with openssl s_client on *.apps route

Phase 2: API (medium risk, 15–25 min total, maintenance window recommended)
  └── Pre-work: distribute enterprise CA to admin workstations, CI/CD, ArgoCD
  └── Keep break-glass kubeconfig with original cluster CA
  └── Apply 01 → 02 (wait 5–15 min for kube-apiserver rolling restart)
  └── Verify with openssl s_client on api endpoint + oc login
```

---

## Substitution Reference

Replace these placeholders in all manifests before applying:

| Placeholder | Example Value | Used In |
|-------------|---------------|---------|
| `<cluster-name>` | `prod01` | API manifests, guide commands |
| `<base-domain>` | `example.com` | API manifests, guide commands |
| `<apps-secret-name>` | `apps-custom-ingress-tls` | APPS 01, 02 |
| `<enterprise-ca-cm-name>` | `enterprise-ca-bundle` | APPS 03, 04 |
| `<workload-namespace>` | `my-app` | APPS 05 |
| `<api-secret-name>` | `api-custom-tls` | API 01, 02 |
| `<BASE64_OF_FULLCHAIN_PEM>` | `base64 -w0 fullchain.pem` | APPS 01, API 01 |
| `<BASE64_OF_PRIVATE_KEY>` | `base64 -w0 apps.key` | APPS 01, API 01 |
| `<ENTERPRISE_ROOT_CA_PEM>` | PEM content | APPS 03 |
| `<ENTERPRISE_INTERMEDIATE_CA_PEM>` | PEM content (remove if not needed) | APPS 03 |

---

## Critical Pre-Checks (both sub-domains)

1. **F5 VIPs must be L4 TCP passthrough** — no SSL profile on either `*.apps` (443) or `api` (6443) virtual servers.
2. **Validate cert SANs match the endpoints** — wildcard `*.apps.<cluster>.<base-domain>` for APPS; `api.<cluster>.<base-domain>` for API.
3. **Key-cert modulus must match** — `openssl x509/rsa -noout -modulus | openssl md5` output must be identical for both files.
4. **Full chain order** — leaf + intermediates, no root, leaf first.
5. **Take snapshots** before any apply — `oc get <resource> -o yaml > backup-<resource>.yaml`.

---

## Rollback Summary

```bash
# APPS rollback
oc patch ingresscontroller default -n openshift-ingress-operator --type=json \
  -p '[{"op":"remove","path":"/spec/defaultCertificate"}]'
oc patch proxy cluster --type=json \
  -p '[{"op":"remove","path":"/spec/trustedCA"}]'

# API rollback
oc patch apiserver cluster --type=json \
  -p '[{"op":"remove","path":"/spec/servingCerts/namedCertificates"}]'
oc get co/kube-apiserver -w   # wait 5–15 min
```
