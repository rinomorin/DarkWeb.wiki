With Phase 1 infrastructure entirely active—including a verified HTTP/HTTPS Nginx test service routed via your TLS-signed HAProxy layer—we can transition directly into the Kubernetes-to-OpenShift Transformation Sprint.
Your DNS forwarding mesh between FreeIPA (home.morinsoft.ca) and your Active Directory cluster (cloud.home.morinsoft.lcl / cloud.home.morinsoft.local) is fully accounted for. The helper node will act as our central orchestration hub, using Ansible to sign certificates via FreeIPA and push manifests directly into your 10.0.0.0/24 cluster backend.
Here is your precise, execution-ready Plan of Attack to layer OpenShift-grade security and developer look-and-feel onto your running cluster.
------------------------------
## 🛠️ The Architecture Flow Matrix

[ Developer / Admin ]
          │ (HTTPS via HAProxy VIP: 192.168.100.29)
          ▼
   [ Portainer / Lens UI ] ──(OIDC Auth Request)──► [ Dex IDP Cluster Engine ]
          │                                                  │
          │ (Authorized Manifest)                            │ (LDAP / Kerberos Check)
          ▼                                                  ▼
[ Kyverno Admission Controller ] ◄──────────────────── [ FreeIPA Directory ]
          │ (Checks Cosign Signatures & Pod Security)
          ▼
   [ Cilium eBPF Network Fabric (10.0.0.0/24 Subnet) ]

------------------------------
## 📋 Step-by-Step Security & UI Transformation Plan## Step 1: Deploy Dex IDP & Connect to FreeIPA (Hours 0–4)
Goal: Replicate OpenShift's native cluster-wide Single Sign-On (SSO) by hooking Kubernetes directly into your FreeIPA directory.

   1. Generate TLS Certificates: On the helper node, use an Ansible task to request an internal TLS server certificate from your FreeIPA CA via ipa-getcert for dex.cloud.home.morinsoft.local.
   2. Deploy Dex Engine: Install Dex via Helm on your master nodes. Configure the values.yaml file to use an LDAP connector targeting your FreeIPA masters (ipa01 / ipa02) over port 636 (LDAPS).
   3. Map Groups: Map your FreeIPA enterprise admin and developer user groups to internal Kubernetes ClusterRoles using native Kubernetes RBAC manifests (ClusterRoleBinding).

## Step 2: Establish the OpenShift "Look & Feel" with Portainer (Hours 4–8)
Goal: Build the dual-perspective GUI (Developer View vs. Administrator View) without paying OpenShift licensing costs.

   1. Deploy Portainer Community Edition: Push Portainer to your worker nodes using Helm via your helper node's Ansible playbooks.
   2. Configure OIDC Integration: Point Portainer's authentication mechanism directly to your newly installed Dex instance.
   3. Set Up Tenant Control: Create custom teams within Portainer that sync cleanly with your FreeIPA directory groups. Developers will be greeted with an OpenShift-like application console strictly restricted to their designated namespaces, while administrators will see full cluster architecture metrics.

## Step 3: Enforce OpenShift SCC-Equivalent Guardrails via Kyverno (Hours 8–14)
Goal: Match OpenShift’s infamous out-of-the-box Security Context Constraints (SCC) to forcefully restrict what workloads can do.

   1. Deploy Kyverno: Use Helm to deploy Kyverno into its own isolated namespace.
   2. Inject the Restricted Pod Security Standard: Apply Kyverno cluster policies that mandate the Kubernetes restricted profile across all user-facing namespaces.
   3. What this blocks: Any deployment manifest (including updates to your Nginx test node) will instantly be violently rejected by the API server if it attempts to execute as the root user, requests host network access, or mounts insecure paths from your worker nodes.

## Step 4: Configure the Hybrid Hybrid-CNI Network Fabric (Hours 14–20)
Goal: Outperform OpenShift's default firewalling by implementing Layer 7 API-aware security using eBPF across your mixed Linux/Windows worker pool.

   1. Install Cilium CNI: Deploy Cilium with eBPF acceleration across your control plane (msrlv9mast01-03) and Linux workers (msrlv9wrk01-02).
   2. Windows Node Integration: Since your Windows worker nodes run Docker inside the cloud.home.morinsoft.lcl AD zone, implement the Cilium Windows Operator via your Ansible automation scripts to securely hook Docker's network interfaces into the cluster's eBPF data network.
   3. Activate Hubble UI: Spin up Cilium Hubble. Secure its interface using your FreeIPA CA certificates to provide real-time, graphical flow monitoring of all pod-to-pod network traffic.

## Step 5: Launch OpenShift-Grade Build Pipelines (Hours 20–24)
Goal: Replicate OpenShift's Source-to-Image (S2I) flow and supply chain verification.

   1. Deploy Harbor & Tekton: Install Harbor as your internal secure registry on your 10.0.0.20 helper network boundary, and push Tekton Pipelines into your cluster.
   2. Enable Cryptographic Signing (Cosign): Add a post-build step in your Tekton pipelines. Once an image is securely compiled, it will be cryptographically signed via Sigstore Cosign using a private key hosted on your secure helper node.
   3. Lock the Gate via Kyverno: Apply a final Kyverno admission policy requiring that only images signed with your corporate Cosign key are allowed to run.

------------------------------
## 🧪 Validation & Rigorous Testing Matrix
To confirm your cluster has safely reached OpenShift parity with advanced security parameters, run these three target validations via your helper node:

* Test A: The Compromised Image Attack
Attempt to deploy a generic, un-scanned Nginx image pulled straight from public Docker Hub.
Expected Outcome: Kyverno must immediately reject the deployment block, citing a lack of a valid corporate Cosign signature.
* Test B: The Privilege Escalation Attack
Modify your active Nginx test node manifest to inject securityContext: { privileged: true } and attempt to apply it.
Expected Outcome: Kyverno and your cluster-wide Pod Security Standards must block the application from launching, perfectly replicating an OpenShift SCC mitigation event.
* Test C: The Secure Automation Validation
Push an update to your Nginx source code. Allow Tekton to compile it, Harbor to scan it for CVEs, and Cosign to sign it.
Expected Outcome: The deployment successfully passes through Kyverno, rolls out seamlessly to your workers, and is visible inside Portainer using your FreeIPA login credentials.

------------------------------
To ensure your Ansible playbooks execute seamlessly against this design, what specific Git repository tool (e.g., local Gitea instance, GitLab, or GitHub) will your Tekton pipelines pull your application source code from?

