# Zero-Trust GitOps & FinOps Platform

## Implementation, Configuration & Testing Handbook

**Purpose:** Record the actual implementation, configuration, verification, troubleshooting, and recovery of this project.

**Evidence rule:** Distinguish implemented and tested capabilities from partially tested or planned capabilities. Never record an unverified result as successful.

---

## 1. Environment and Project Scope

### 1.1 Lab environment

| Component | Actual environment |
|---|---|
| Operating system | Linux Mint 22.3 (Zena) |
| Base distribution | Ubuntu 24.04 LTS |
| Kubernetes distribution | K3s |
| Kubernetes version | v1.37.4+k3s1 |
| Container runtime | containerd 2.3.8-k3s1 |
| GitOps controller | Argo CD v3.6.7 |
| Argo CD Helm chart | 10.20.14 |
| Helm | v4.3.0 |
| Git | 2.43.0 |
| Cluster topology | Single-node lab |
| Kubernetes node | adhiman |
| Node LAN address | 192.168.1.36 |

### 1.2 Project objective

Build a lightweight Kubernetes platform demonstrating practical security and operations patterns:

- GitOps-based application delivery.
- Admission control and workload security using Kyverno.
- Container image scanning and SBOM generation.
- Image signing and signature verification.
- Kubernetes network isolation using NetworkPolicies.
- Future integration of network observability, secrets management, SLO monitoring, and cost attribution.

### 1.3 Evidence status definitions

- **Implemented:** Configuration or component exists in the project or cluster.
- **Tested:** A recorded test demonstrates the expected behavior.
- **Partially tested:** Some behavior is verified, but the full acceptance criteria are not.
- **Planned:** Intended future work; not yet demonstrated as implemented.

A directory, README entry, or planned manifest does not by itself prove that a component is deployed.

### 1.4 Architecture decisions

- Argo CD manages application configuration from Git.
- Kyverno remains responsible for admission and workload policy enforcement.
- K3s currently uses its embedded Flannel networking.
- Cilium and Hubble are planned for a carefully controlled networking migration and network observability.
- Supply-chain verification uses Cosign and the public Sigstore Rekor transparency service.
- Do not commit private signing keys, passwords, access tokens, or kubeconfig credentials.

---

## 2. GitOps Foundation — Argo CD

### 2.1 Repository

| Setting | Value |
|---|---|
| GitHub repository | adhiman95/zero-trust-platform |
| Branch | main |
| Local working directory | ~/zero-trust-platform |
| Authentication | SSH for Git operations |
| GitOps controller namespace | argocd |

The repository is the desired-state source for the platform. Argo CD monitors the configured Git revision and reconciles Kubernetes resources against the manifests in the repository.

### 2.2 App of Apps

The root Argo CD Application is:

- Name: zero-trust-root
- Namespace: argocd
- Project: zero-trust-platform
- Repository path: infrastructure/applications
- Target revision: main
- Automated sync: enabled
- Self-heal: enabled
- Prune: disabled

The root Application discovers child Application manifests under infrastructure/applications. Each child Application manages a separate platform component or configuration area.

### 2.3 Argo CD installation

| Setting | Value |
|---|---|
| Helm repository | argo/argo-cd |
| Chart version | 10.20.14 |
| Application version | v3.6.7 |
| Values file | bootstrap/argocd/values.yaml |
| Namespace | argocd |

The installation uses a lightweight single-replica configuration for the lab. Redis is enabled; Dex and notification services are disabled.

### 2.4 Application inventory

The following nine Applications were observed Synced and Healthy in the cluster verification on 2026-12-31:

1. zero-trust-root
2. platform-config
3. kyverno
4. resource-limits
5. non-root
6. container-hardening
7. network-policies
8. nginx-demo
9. image-signatures

### 2.5 GitOps verification

Recorded verification:

- Root Application exists in namespace argocd.
- Child Applications are managed from infrastructure/applications.
- All nine Applications reported Synced and Healthy.
- The image-signatures Application reconciled the Rekor-enabled image verification policy.
- The Git working tree was clean after commit `c0926a3`, the latest recorded platform configuration commit before handbook creation.

GitOps does not mean that every planned platform capability is deployed. Only resources represented by deployed Applications and verified in the cluster are treated as implemented.

---

## 3. Admission Control and Workload Security — Kyverno

### 3.1 Deployment

- Installation method: Helm chart managed through Argo CD.
- Helm repository: https://kyverno.github.io/kyverno/
- Chart version: 3.10.0.
- Kyverno application/image version: v1.20.0.
- Namespace: kyverno.
- Configuration: infrastructure/controllers/kyverno/values.yaml.
- Argo CD definition: infrastructure/applications/kyverno.yaml.
- Server-side apply is enabled for the Kyverno Application.

Enabled controllers:
- Admission controller.
- Background controller.
- Cleanup controller.
- Reports controller.

Each controller is configured with one replica for this single-node lab.

### 3.2 Implemented workload policies

| Policy | Manifest | Enforcement objective |
|---|---|---|
| require-non-root | policies/non-root/require-non-root.yaml | Require containers to run as non-root |
| require-resource-limits | policies/resource-limits/require-resource-limits.yaml | Require CPU and memory requests and limits |
| require-restricted-security-context | policies/container-hardening/require-restricted-security-context.yaml | Enforce restricted container security settings |

These policies target workloads in the demo-app namespace.

### 3.3 Security controls

The implemented controls include:

- Non-root container execution.
- Explicit CPU and memory requests.
- Explicit CPU and memory limits.
- Privilege escalation disabled.
- All Linux capabilities dropped.
- RuntimeDefault seccomp profile.
- Coverage of regular containers, init containers, and ephemeral containers where configured by the policy.

### 3.4 Live verification

Recorded cluster verification on 2026-12-31:

- Kyverno Argo CD Application: Synced and Healthy.
- All three workload ValidatingPolicy resources: Ready=true.
- Admission controller: Running, 1/1 Ready.
- Background controller: Running, 1/1 Ready.
- Cleanup controller: Running, 1/1 Ready.
- Reports controller: Running, 1/1 Ready.
- Kyverno migration Job: Completed.

### 3.5 Test evidence

The project implementation and earlier admission tests established the workload policy enforcement workflow.

The NGINX demo workload uses:
- runAsNonRoot: true.
- runAsUser: 101.
- runAsGroup: 101.
- allowPrivilegeEscalation: false.
- capabilities.drop: ALL.
- seccompProfile.type: RuntimeDefault.
- CPU and memory requests and limits.

The live NGINX deployment was verified Ready during the platform health checks.

Detailed negative-test commands and outputs should be added from the recorded test sessions where available; do not infer missing test evidence.

### 3.6 Operational observation

The latest controller listing showed non-zero historical restart counts, but all four controllers were Running and Ready. The restart history is an observation for future reliability investigation, not evidence of a current controller failure.

---

### 3.7 Deprecated API warnings and informer recovery

During Kyverno log inspection, client-go emitted deprecation warnings for
legacy `kyverno.io/v1` ClusterPolicy and Policy APIs and the
`kyverno.io/v2` PolicyException API.

CRD inspection confirmed that deprecated API versions remain served by
the installed CRDs. No resources were found in the corresponding legacy
policy resource listings.

The active CEL-based policies were healthy:
- `require-non-root` — Ready: true
- `require-resource-limits` — Ready: true
- `require-restricted-security-context` — Ready: true
- `demo-app/verify-nginx-image-signature` — Ready: true

**Assessment:** the warnings are consistent with deprecated API versions
remaining served by installed CRDs. They do not establish that legacy
policy objects are in use. No policy migration or CRD modification was
performed.

Kyverno logs also showed admission informer streams being interrupted
and then recovering. These messages were transient in the observed logs;
no persistent informer failure was established.

A container-log retrieval error was also observed. Its cause was not
established and it is not treated as proof of a Kyverno health failure.

**Operational decision:** retain the current CEL-based policies and
monitor Kyverno health. Revisit CRD/API cleanup only as a deliberate,
version-compatible maintenance task.

## 4. Kubernetes Network Isolation — NetworkPolicies

### 4.1 Implementation

- Networking currently uses K3s embedded Flannel.
- Network isolation is implemented using Kubernetes NetworkPolicy resources.
- Namespace: demo-app.
- GitOps Application: network-policies.
- Manifest directory: policies/network/.

### 4.2 Implemented policies

| Policy | Behavior |
|---|---|
| default-deny | Denies ingress and egress by default for selected Pods |
| allow-dns | Allows TCP/UDP 53 to CoreDNS in kube-system |
| allow-traefik-to-nginx | Allows Traefik to reach NGINX on TCP 8080 |

### 4.3 Traffic flow

Expected permitted application flow:

Traefik (kube-system) -> NGINX Pod (demo-app:8080)

Expected DNS flow:

demo-app Pod -> CoreDNS (kube-system:53)

Other ingress and egress traffic remains denied unless another applicable NetworkPolicy allows it.

### 4.4 Live verification

Recorded cluster verification on 2026-12-31:

- All three NetworkPolicy resources exist in demo-app.
- default-deny selects all Pods and isolates ingress and egress.
- allow-dns permits UDP and TCP port 53 to the selected CoreDNS Pods.
- allow-traefik-to-nginx selects the NGINX application and permits TCP 8080 from Traefik.
- Argo CD Application network-policies: Synced and Healthy.
- NGINX Pod: 1/1 Running, zero restarts.

### 4.5 Connectivity test evidence

Earlier lab tests recorded:

- DNS lookup of kubernetes.default.svc.cluster.local succeeded from the isolated namespace.
- example.com resolved successfully; this demonstrates DNS resolution, not unrestricted internet access.
- TCP connectivity to 1.1.1.1:443 was blocked from demo-app.
- The same egress connectivity test from the default namespace succeeded.
- Incoming connectivity to an isolated test server was blocked.
- A temporary allow policy permitted traffic from the default namespace to TCP 8080; the temporary policy was subsequently removed.

These tests demonstrate default-deny isolation and selective exceptions. They do not establish that every possible ingress and egress path has been tested.

### 4.6 Networking roadmap

Cilium and Hubble are planned additions, not currently deployed components. The intended migration will replace the current networking implementation carefully, preserve Kyverno, and verify connectivity before removing any existing CNI configuration.

---

## 5. Hardened NGINX Demo Application

### 5.1 Deployment architecture

- Git manifest directory: apps/nginx-demo/.
- Namespace: demo-app.
- Argo CD Application: nginx-demo.
- Deployment: nginx-demo.
- Service: nginx-demo (ClusterIP).
- Ingress controller: Traefik.
- Ingress hostname: nginx.demo.local.
- Container port: TCP 8080.
- Replicas: 1.

### 5.2 Immutable image reference

The Deployment uses:

ghcr.io/adhiman95/nginx-unprivileged@sha256:f5116ed4606f3eb015dd4a8e28cb9b351476dc0ad4bc6e9f93b19cec130cdf03

The digest pins the workload to a specific image content rather than relying on a mutable tag.

### 5.3 Container security configuration

The deployed configuration includes:

- runAsNonRoot: true.
- runAsUser: 101.
- runAsGroup: 101.
- allowPrivilegeEscalation: false.
- capabilities.drop: ALL.
- seccompProfile.type: RuntimeDefault.
- automountServiceAccountToken: false.

### 5.4 Resource management and health checks

| Setting | Configured value |
|---|---|
| CPU request | 50m |
| CPU limit | 250m |
| Memory request | 64Mi |
| Memory limit | 128Mi |
| Readiness probe | HTTP GET / |
| Liveness probe | HTTP GET / |
| Termination grace period | 30 seconds |

### 5.5 Service and ingress

- Service type: ClusterIP.
- Service port: 8080/TCP.
- Ingress class: traefik.
- Hostname: nginx.demo.local.
- Ingress address observed: 192.168.1.36.

### 5.6 Live verification

Recorded cluster verification on 2026-12-31:

- Argo CD Application: Synced and Healthy.
- Deployment: 1 desired, 1 updated, 1 available replica.
- Pod: 1/1 Ready and Running.
- Container restart count: 0.
- Live image reference matches the expected immutable digest.
- Service and Ingress resources exist.

---

## 6. Container Supply-Chain Security

### 6.1 Implemented tools and artifacts

| Tool / artifact | Purpose | Recorded status |
|---|---|---|
| Syft | Generate container SBOM | Generated |
| Trivy | Scan image vulnerabilities and secrets | Report generated |
| Skopeo | Copy and inspect OCI images | Used |
| Cosign | Sign and verify container images | Implemented and tested |
| Sigstore Rekor | Transparency log verification | Implemented and tested |
| Kyverno | Enforce image signature verification at admission | Implemented and tested |

Tool versions:
- Cosign: v3.1.7.
- Trivy: v0.77.0.

### 6.2 Image identity

The scanned and signed image is:

ghcr.io/adhiman95/nginx-unprivileged@sha256:f5116ed4606f3eb015dd4a8e28cb9b351476dc0ad4bc6e9f93b19cec130cdf03

The image was copied to GHCR and its source and destination digests were checked using Skopeo. Both digests matched.

### 6.3 Software Bill of Materials

Artifact: security-artifacts/sbom/nginx-sbom.cdx.json

Recorded results:
- Format: CycloneDX.
- Specification version: 1.7.
- Components: 1,282.
- File size: 479,723 bytes.

The SBOM records the software components identified in the container image. It supports component inventory and vulnerability investigation.

### 6.4 Vulnerability and secret scanning

Artifact: security-artifacts/trivy/nginx-trivy-report.json

Recorded vulnerability findings:

| Severity | Findings |
|---|---:|
| CRITICAL | 5 |
| HIGH | 34 |
| MEDIUM | 36 |
| LOW | 60 |
| Total | 135 |

Secrets detected: 0.

Security interpretation:
- The scan found 135 vulnerabilities.
- Critical and High findings require investigation and remediation.
- Zero detected secrets does not prove that an image contains no secrets.
- A successful image signature verifies authenticity and integrity against a trusted signer; it does not establish that the image is vulnerability-free.

The image must not be described as production-ready until the findings have been reviewed and the applicable remediation and acceptance criteria have been met.

### 6.5 Cosign signing keys

Public artifacts:
- security-artifacts/cosign/cosign.pub
- security-artifacts/cosign/rekor.pub
- security-artifacts/cosign/signing-config.json

Private signing key:
- secrets/cosign/cosign.key

The private key is excluded from Git through .gitignore.

The project public key was compared against the public key derived from the private key. The comparison returned exit code 0.

The image was signed using the project key. The original signature created without a transparency-log upload was not sufficient for normal Rekor-backed verification. The same immutable image digest was subsequently signed with Rekor enabled; rebuilding the image was not required.

### 6.6 Rekor transparency verification

The public transparency service used was:

https://rekor.sigstore.dev

The Rekor public key was saved as security-artifacts/cosign/rekor.pub.

Cosign verification of the production image using the project public key, without disabling transparency-log verification, succeeded.

Recorded verification established:
- Image claims validated.
- Transparency-log inclusion verified offline.
- Signature verified against the specified project public key.
- Verified image digest matched the intended image.

### 6.7 Admission-time signature enforcement

Kyverno policy:
policies/supply-chain/verify-nginx-image-signature.yaml

Argo CD Application:
infrastructure/applications/image-signatures.yaml

Policy resource:
NamespacedImageValidatingPolicy verify-nginx-image-signature

Configuration:
- Namespace: demo-app.
- Validation action: Deny.
- Failure policy: Fail.
- Required signature verification: enabled.
- Digest verification: enabled.
- Rekor public key and service URL configured.
- Regular, init, and ephemeral container images included in the verification expression.
- Pod CREATE/UPDATE and pods/ephemeralcontainers admission operations covered.

The policy uses the trusted project Cosign public key and Rekor transparency verification.

### 6.8 Admission test evidence

Recorded tests:

| Test | Observed result | Evidence status |
|---|---|---|
| Trusted, Rekor-signed image | Pod server-side dry-run admitted | Passed |
| Unsigned image | Admission denied | Passed |
| Unsigned init-container image | Admission denied | Passed |
| Unsigned ephemeral-container image | Admission denied | Passed |
| Image signed with a different key | Admission denied, but Rekor verification error occurred | Inconclusive for signer isolation |

The wrong-signer test is not considered a conclusive trusted-key rejection test because the admission error also reported Rekor inclusion verification failures. A clean test with a valid, independently verifiable Rekor entry and an untrusted signer is still required.

### 6.9 Current supply-chain security limitations

- The Trivy vulnerability findings remain to be investigated and remediated.
- The wrong-signer admission test was repeated and denied by Kyverno, but the response included Rekor verification errors. A clean test isolating trusted-key mismatch at admission remains outstanding.
- The committed `security-artifacts/cosign/signing-config.json` was compared with the temporary configuration and found identical. It was successfully used for Rekor-enabled signing, and verification with the project's public key passed.
- The trusted image currently has two signatures for the same digest following the repeated signing operation. This does not represent two different image digests.
- Private-key protection, backup, rotation, and recovery need a separate operational review.

Do not commit private signing keys, passwords, or registry credentials.

### 6.10 Trusted-image admission timeout investigation and recovery

A server-side dry-run admission test for the trusted NGINX image initially failed with an admission webhook timeout (`context deadline exceeded`).

Kyverno admission-controller logs showed that signature verification had started for the trusted image digest. A GHCR blob retrieval was cancelled (`context canceled`), followed by a broken-pipe error while Kyverno attempted to return the admission response.

The generated validating webhook configuration showed:
- `timeoutSeconds: 10`
- `failurePolicy: Fail`
- Kyverno service endpoint present.

The Kyverno Helm chart version 3.10.0 and repository-managed values were inspected. The project values configure controller replicas and enablement. No admission webhook timeout override was found in the inspected repository configuration or chart templates.

No Helm values, webhook configurations, policies, or controller deployments were modified during this investigation.

**Recovery and verification**

An Argo CD hard refresh was requested for the Kyverno Application. It remained `Synced` and `Healthy`.

The same trusted-image server-side dry-run was repeated and succeeded:

`pod/trusted-signer-admission-test created (server dry run)`

The untrusted-image server-side dry-run was also repeated. Kyverno denied admission with the configured image-signature policy, and kubectl returned exit code `1`.

The rejection included Rekor verification errors:
- `transparency log certificate does not match`
- `not enough verified log entries from transparency log: 0 < 1`

Separate direct Cosign diagnostics had previously demonstrated that the untrusted signature did not match the project's trusted public key. The live policy continued to enforce Rekor verification.

**Final health checks**

- All four Kyverno controllers were `1/1 Running`.
- The migration Job was `Completed`.
- No matching error, timeout, cancellation, or broken-pipe entries appeared in the subsequent 15-minute admission-controller log search.
- `verify-nginx-image-signature` reported `Ready: true`.
- All nine Argo CD Applications were `Synced` and `Healthy`.

**Assessment**

The original admission timeout was not reproduced after the Argo CD hard refresh and retry. The precise cause remains unconfirmed. The refresh may have coincided with recovery from transient registry or admission latency; it has not been established as the cause of recovery.

**Operational decision:** no timeout increase, policy relaxation, controller restart, or additional signing operation was performed. Retain `failurePolicy: Fail` and the existing Rekor verification requirements. Monitor future admission latency and investigate GHCR signature/referrer retrieval if the timeout recurs.

**Verification status:** trusted-image admission passed; untrusted-image admission was denied; exact root cause of the earlier timeout remains unconfirmed.

---