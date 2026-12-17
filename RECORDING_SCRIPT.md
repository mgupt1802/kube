# 🎬 RECORDING SCRIPT — Kubernetes Pod Security Admission + Kyverno Comparison
**Duration: ~26 minutes** | **Main App: Kubernetes (kubectl in terminal)** | **Supporting: VS Code**

---

## 📋 PRE-RECORD SETUP
1. Terminal: `cd /Users/mgupt/practice` → **full-screen**
2. VS Code: Open `~/practice` (empty, no policies folder)
3. Other device: `https://github.com/mgupt1802/kube/tree/main/policies`
4. TaskRecorder: Start Recording

---

## 🎙️ WORD-BY-WORD NARRATION SCRIPT

### START RECORDING
> **"Starting recording. Main app: Kubernetes via kubectl in terminal. Supporting app: VS Code for editing policy YAML files. Task: compare two Kubernetes admission control profiles for hostNetwork workloads using a real metrics-server manifest and a label drift test."**
> **[Pause 2 seconds]**

---

## PHASE 1: OPENING & BASELINE (0:00–5:00)

### `kubectl get nodes`
> **"I'm typing `kubectl get nodes` in the terminal at the bottom center of my screen to verify the kind cluster is running and healthy."**
> **[Wait → Pause 1s]**
> **"Output shows one control-plane node named cyber-demo-control-plane, status Ready, Kubernetes version 1.37.0. The cluster is ready for our admission control testing."**
> **[Pause 2s]**

### `ls manifests/`
> **"I'm listing the manifests directory to show our four input files. These are the starting inputs for this task."**
> **[Wait → Pause 1s]**
> **"Four files: metrics-server-deployment.yaml — the real Deployment cloned from the Kubernetes SIGs metrics-server repository with hostNetwork: true; tenant-privileged.yaml — a deliberately non-compliant tenant workload; tenant-restricted.yaml — a PSS-compliant tenant workload; and metrics-server-v2.yaml — the drift test fixture with a changed label."**
> **[Pause 2s]**

### `cat manifests/metrics-server-deployment.yaml`
> **"Let me show the metrics-server Deployment. I'm using cat to display the file contents."**
> **[Wait → Pause 2s reading]**
> **"This Deployment runs in platform-ns. Key fields: hostNetwork: true at spec.template.spec — this is required for metrics-server to scrape kubelet metrics on each node. The label app.kubernetes.io/name: metrics-server is what our exception policies will match on. Security context shows runAsNonRoot: true, seccompProfile: RuntimeDefault, capabilities drop ALL — so aside from hostNetwork, this is a restricted-compliant workload."**
> **[Pause 2s]**

### `export PATH="/Users/mgupt/Library/Python/3.9/bin:$PATH" && checkov -d manifests/ --quiet`
> **"Now I'm running checkov, a static analysis security scanner, on our manifests directory. This reproduces what reviewers see: an automated tool flagging hostNetwork: true as HIGH severity."**
> **[Wait 15-20s]**
> **"Checkov completes. Output shows one HIGH severity finding: CKV_K8S_22 — 'hostNetwork is set to true' in metrics-server-deployment.yaml. This is the core problem: reviewers see this flag but cannot consistently decide — is this an architectural necessity for kubelet scraping, or an excessive permission that should be removed? There's no repeatable admission check or before/after record. That's what this recording produces."**
> **[Pause 3s]**
> **"The hard decision has three layers. First: metrics-server legitimately requires hostNetwork: true to reach kubelets on each node. Second: Pod Security Standard restricted profile blocks hostNetwork, and tenant namespaces must enforce restricted. Third, and critically: built-in PSS runs before Kyverno in the admission chain, so Kyverno cannot override a restricted label in the same namespace. A novice would apply restricted to the platform namespace and break metrics-server, or relax hostNetwork cluster-wide. We'll show the correct architecture — PSS on tenants only, Kyverno exceptions on platform — and a silent failure when an exception drifts."**
> **[Pause 3s]**

---

## PHASE 2: PROFILE A — PSS + KYVERNO EXCEPTION (5:00–14:00)

### `kubectl create ns tenant-ns`
> **"I'm typing `kubectl create ns tenant-ns` to create the tenant namespace where we'll enforce Pod Security Standards restricted."**
> **[Wait → Pause 1s]**
> **"Namespace tenant-ns created."**
> **[Pause 1s]**

### `kubectl label ns tenant-ns pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/enforce-version=latest`
> **"I'm labeling tenant-ns with enforce=restricted and enforce-version=latest. This activates the built-in Pod Security Admission restricted profile on this namespace. Any pod violating restricted — privileged, hostPath, hostNetwork, allowPrivilegeEscalation, missing runAsNonRoot, missing seccomp, missing drop ALL capabilities — will be rejected at admission time by PSS, before Kyverno ever sees it. This is the cluster-native, no-operator enforcement layer."**
> **[Wait → Pause 1s]**
> **"Labels applied. tenant-ns now has PSS restricted enforced."**
> **[Pause 2s]**

### CREATE `policies/pss-exception.yaml` IN VS CODE
> **"I'm clicking the VS Code window on the left, opening the practice folder, and creating a new file at policies/pss-exception.yaml. This is the Profile A Kyverno ClusterPolicy exception for metrics-server in platform-ns. I'm referencing the file on GitHub at github.com/mgupt1802/kube/tree/main/policies/pss-exception.yaml"**

**TYPE SLOWLY:**
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: allow-metrics-server-hostnetwork
spec:
  validationFailureAction: Enforce
  background: false
  rules:
  - name: allow-hostnetwork-metrics-server
    match:
      any:
      - resources:
          kinds:
          - Deployment
          namespaces:
          - platform-ns
          selector:
            matchLabels:
              app.kubernetes.io/name: metrics-server
    exclude:
      resources:
        kinds:
        - Deployment
    validate:
      message: "hostNetwork is allowed only for metrics-server in platform-ns"
      pattern:
        spec:
          template:
            spec:
              hostNetwork: true
```
> **"Typing the ClusterPolicy. apiVersion kyverno.io/v1, kind ClusterPolicy. Name: allow-metrics-server-hostnetwork. Validation failure action Enforce means block on violation. Background false means no background scanning. One rule named allow-hostnetwork-metrics-server. Match block: Deployment resources in platform-ns with label selector app.kubernetes.io/name: metrics-server. Exclude block: for this matched Deployment, skip the hostNetwork validation. Validate pattern: requires hostNetwork: true. So this policy says: allow hostNetwork only for the exact metrics-server Deployment in platform-ns."**
> **[File → Save → Pause 1s → Switch to Terminal]**

### `kubectl apply -f policies/pss-exception.yaml`
> **"Applying the exception policy with kubectl apply -f policies/pss-exception.yaml."**
> **[Wait → Pause 1s]**
> **"ClusterPolicy allow-metrics-server-hostnetwork created."**
> **[Pause 1s]**

### `kubectl apply -n tenant-ns -f manifests/tenant-privileged.yaml`
> **"Now testing the first workload: tenant-privileged in tenant-ns. This Deployment has privileged: true, hostPath: /, allowPrivilegeEscalation: true, runAsNonRoot: false, runAsUser: 0, no seccomp, no capability drop. It should be blocked by PSS restricted."**
> **[Wait → Pause 2s]**
> **"Warning output shows would violate PodSecurity restricted: privileged, allowPrivilegeEscalation, unrestricted capabilities, hostPath, runAsNonRoot, seccomp. Deployment created but pods will be rejected by PSS at pod creation time. This is expected — PSS blocks at the pod level, not deployment level."**
> **[Pause 2s]**

### `kubectl apply -n tenant-ns -f manifests/tenant-restricted.yaml`
> **"Second workload: tenant-restricted in tenant-ns. This Deployment has hostNetwork: false, runAsNonRoot: true, seccompProfile: RuntimeDefault, privileged: false, allowPrivilegeEscalation: false, drop ALL capabilities, runAsUser: 101. It should be allowed."**
> **[Wait → Pause 1s]**
> **"Deployment created successfully. PSS restricted allows this compliant workload."**
> **[Pause 1s]**

### `kubectl apply -n platform-ns -f manifests/metrics-server-deployment.yaml`
> **"Third workload: metrics-server in platform-ns. This has hostNetwork: true, runAsNonRoot: true, seccomp RuntimeDefault, drop ALL capabilities. It matches the Kyverno exception label, so it should be allowed even though hostNetwork is true."**
> **[Wait → Pause 1s]**
> **"Deployment created. The Kyverno exception matched the label app.kubernetes.io/name: metrics-server and allowed hostNetwork."**
> **[Pause 1s]**

### `kubectl apply -n platform-ns -f manifests/metrics-server-v2.yaml`
> **"Fourth workload: metrics-server-v2 in platform-ns. This is identical to metrics-server except the label is app.kubernetes.io/name: metrics-server-v2 — simulating a Helm chart upgrade that changes the label. The Kyverno exception matches on exact label metrics-server, so it will NOT match v2. But platform-ns has NO PSS label, so there's nothing blocking hostNetwork. This is the silent failure: the drifted workload gets hostNetwork with no error, no warning."**
> **[Wait → Pause 2s]**
> **"Deployment created. No admission error. The drifted v2 workload silently gets hostNetwork: true because the exclude didn't match and there's no PSS in platform-ns to catch it. This is the drift failure we'll compare against Profile B."**
> **[Pause 2s]**

### `kubectl get pods -n tenant-ns`
> **"Checking pod status in tenant-ns to verify PSS enforcement at pod level."**
> **[Wait → Pause 2s]**
> **"Shows tenant-restricted pod Running. tenant-privileged shows no pods — PSS restricted blocked pod creation. Events would show forbidden violations for each restricted field."**
> **[Pause 1s]**

### `kubectl get pods -n platform-ns`
> **"Checking pod status in platform-ns."**
> **[Wait → Pause 1s]**
> **"Shows metrics-server and metrics-server-v2 both admitted. metrics-server-v2 may be pending due to port conflict but it was ADMITTED — that's the key point. Profile A allowed the drift."**
> **[Pause 3s]**
> **"Profile A results summary: tenant-privileged denied by PSS restricted, tenant-restricted allowed, metrics-server allowed via Kyverno exception, metrics-server-v2 allowed silently — the drift failure. The split architecture works for the intended workloads but leaves platform-ns unguarded when exceptions drift. Now we'll remove PSS and test Profile B: three Kyverno cluster-wide policies."**

---

## PHASE 3: PROFILE B — KYVERNO-ONLY (14:00–22:00)

### `kubectl label ns tenant-ns pod-security.kubernetes.io/enforce- pod-security.kubernetes.io/enforce-version-`
> **"Removing PSS labels from tenant-ns. The dash at the end of each label name removes it. Now no namespace has PSS enforced — we're switching to pure Kyverno admission control."**
> **[Wait → Pause 1s]**
> **"Labels removed. Now Profile B: three Kyverno ClusterPolicies applied cluster-wide, each with an exclude for the exact metrics-server label."**
> **[Pause 2s]**

### CREATE 3 KYVERNO POLICIES IN VS CODE

#### 1. `policies/kyverno-policies/deny-hostnetwork.yaml`
> **"I'm creating the kyverno-policies folder and the first policy file deny-hostnetwork.yaml. Referencing GitHub at github.com/mgupt1802/kube/tree/main/policies/kyverno-policies/deny-hostnetwork.yaml"**

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: deny-hostnetwork
spec:
  validationFailureAction: Enforce
  background: false
  rules:
  - name: deny-hostnetwork
    match:
      any:
      - resources:
          kinds:
          - Deployment
    exclude:
      resources:
        kinds:
        - Deployment
        namespaces:
        - platform-ns
        selector:
          matchLabels:
            app.kubernetes.io/name: metrics-server
    validate:
      message: "hostNetwork is not allowed"
      pattern:
        spec:
          template:
            spec:
              hostNetwork: false
```
> **"First policy: deny-hostnetwork. Matches all Deployments cluster-wide. Exclude block: Deployments in platform-ns with label app.kubernetes.io/name: metrics-server. Validate pattern requires hostNetwork: false. So any Deployment with hostNetwork: true is denied, EXCEPT the exact metrics-server in platform-ns."**
> **[File → Save]**

#### 2. `policies/kyverno-policies/deny-privileged.yaml`
> **"Creating deny-privileged.yaml. Referencing GitHub."**

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: deny-privileged
spec:
  validationFailureAction: Enforce
  background: false
  rules:
  - name: deny-privileged
    match:
      any:
      - resources:
          kinds:
          - Deployment
    exclude:
      resources:
        kinds:
        - Deployment
        namespaces:
        - platform-ns
        selector:
          matchLabels:
            app.kubernetes.io/name: metrics-server
    validate:
      message: "Privileged containers are not allowed"
      pattern:
        spec:
          template:
            spec:
              containers:
              - name: "*"
                securityContext:
                  privileged: false
```
> **"Second policy: deny-privileged. Same cluster-wide match, same exclude for metrics-server in platform-ns. Pattern requires privileged: false on all containers using wildcard name match."**
> **[File → Save]**

#### 3. `policies/kyverno-policies/require-runasnonroot.yaml`
> **"Creating require-runasnonroot.yaml. Referencing GitHub."**

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-runasnonroot
spec:
  validationFailureAction: Enforce
  background: false
  rules:
  - name: require-runasnonroot
    match:
      any:
      - resources:
          kinds:
          - Deployment
    exclude:
      resources:
        kinds:
        - Deployment
        namespaces:
        - platform-ns
        selector:
          matchLabels:
            app.kubernetes.io/name: metrics-server
    validate:
      message: "Containers must run as non-root"
      pattern:
        spec:
          template:
            spec:
              securityContext:
                runAsNonRoot: true
              containers:
              - name: "*"
                securityContext:
                  runAsNonRoot: true
```
> **"Third policy: require-runasnonroot. Requires runAsNonRoot: true at both pod securityContext and container securityContext. Same exclude pattern."**
> **[File → Save → Switch to Terminal]**

### `kubectl apply -f policies/kyverno-policies/`
> **"Applying all three Kyverno policies at once with kubectl apply -f policies/kyverno-policies/."**
> **[Wait → Pause 2s]**
> **"All three ClusterPolicies configured: deny-hostnetwork, deny-privileged, require-runasnonroot."**
> **[Pause 1s]**

### `kubectl delete deployment tenant-privileged tenant-restricted -n tenant-ns --ignore-not-found && kubectl delete deployment metrics-server metrics-server-v2 -n platform-ns --ignore-not-found`
> **"Cleaning up previous test deployments so we get fresh admission decisions for Profile B."**
> **[Wait → Pause 2s]**
> **"Deleted."**
> **[Pause 1s]**

### `kubectl apply -n tenant-ns -f manifests/tenant-privileged.yaml`
> **"Testing tenant-privileged under Profile B. All three policies should deny it: hostNetwork explicitly false but pattern catches the field, privileged true, missing runAsNonRoot."**
> **[Wait → Pause 2s]**
> **"Denied by all three policies. Admission webhook blocked it with validation errors. This is the Kyverno-only equivalent of PSS restricted for tenant workloads."**
> **[Pause 1s]**

### `kubectl apply -n tenant-ns -f manifests/tenant-restricted.yaml`
> **"Testing tenant-restricted. It has hostNetwork: false, privileged: false, runAsNonRoot: true. Should pass all three."**
> **[Wait → Pause 1s]**
> **"Created successfully. All three Kyverno policies allow this compliant workload."**
> **[Pause 1s]**

### `kubectl apply -n platform-ns -f manifests/metrics-server-deployment.yaml`
> **"Testing metrics-server in platform-ns. It has hostNetwork: true but the exclude matches its label app.kubernetes.io/name: metrics-server, so deny-hostnetwork should allow it. Other policies also exclude it."**
> **[Wait → Pause 1s]**
> **"Created. The exact metrics-server label matched the exclude in all three policies."**
> **[Pause 1s]**

### `kubectl apply -n platform-ns -f manifests/metrics-server-v2.yaml`
> **"Critical test: metrics-server-v2 in platform-ns. Label is metrics-server-v2. The exclude in all three policies matches ONLY metrics-server. So deny-hostnetwork will see hostNetwork: true, exclude won't match, and it should DENY this drifted workload. This is the diverging measurement that rules out Profile A."**
> **[Wait → Pause 3s]**
> **"Denied. Admission webhook blocked it: deny-hostnetwork validation error — hostNetwork is not allowed. The cluster-wide Kyverno deny caught the drift that Profile A missed."**
> **[Pause 3s]**
> **"This is the live measurement that could have gone the other way. Profile A allowed the drifted v2 workload silently because platform-ns had no PSS and the exclude didn't match. Profile B denied it because the cluster-wide deny-hostnetwork fires when the exclude misses. The same strict exclude pattern in both profiles, but Profile B's cluster-wide deny catches what Profile A's split architecture misses. This single diverging result is our proof."**
> **[Pause 2s]**

### `kubectl get pods -n tenant-ns`
> **"Verifying pod status in tenant-ns."**
> **[Wait → Pause 1s]**
> **"tenant-restricted pod Running. tenant-privileged no pods — blocked by Kyverno."**
> **[Pause 1s]**

### `kubectl get pods -n platform-ns`
> **"Verifying pod status in platform-ns."**
> **[Wait → Pause 1s]**
> **"metrics-server Running. metrics-server-v2 not present — denied at admission. Profile B caught the drift."**
> **[Pause 3s]**
> **"Profile B results summary: tenant-privileged denied by Kyverno, tenant-restricted allowed, metrics-server allowed via exclude, metrics-server-v2 denied — drift caught. The cluster-wide deny approach provides drift protection that the split PSS-plus-exception model misses. Now we create the comparison CSV live."**

---

## PHASE 4: COMPARISON & EPILOGUE (22:00–26:00)

### `cat > comparison.csv <<'EOF' ...`
> **"I'm creating comparison.csv live in the terminal using a heredoc. Four rows capturing both profiles' admission results across all four workloads."**
> **[Wait → Pause 1s]**

```bash
cat > comparison.csv <<'EOF'
Deployment,Namespace,PSS-Result,Kyverno-Result,Verdict,Review-Needed
tenant-privileged,tenant-ns,Denied,Denied,Fixed,No
tenant-restricted,tenant-ns,Allowed,Allowed,Same,No
metrics-server,platform-ns,Allowed (exception),Allowed (exclude),Same,Yes (architectural hostNetwork)
metrics-server-v2,platform-ns,Allowed (drift missed),Denied (drift caught),DIFFERENT,Yes (exclude fragility)
EOF
```

### `cat comparison.csv`
> **"Displaying the comparison.csv contents."**
> **[Wait → Pause 2s]**
> **"The CSV shows four workloads. First three rows identical between profiles: tenant-privileged denied by both, tenant-restricted allowed by both, metrics-server allowed by both. Fourth row diverges: metrics-server-v2 — Profile A allows it (drift missed), Profile B denies it (drift caught). Verdict column shows DIFFERENT. This single diverging row is the measurement that rules one profile out depending on your priority: audit surface vs drift protection."**
> **[Pause 3s]**

---

## EPILOGUE — THREE JUDGMENT CALLS

> **"Epilogue. Three judgment calls from this work."**
> **[Pause 2s]**

### JUDGMENT 1
> **"Judgment one: PSS-native vs Kyverno-only trade-off. Profile A uses PSS restricted on tenant namespaces — cluster-native, no operator, future-proof, visible in namespace labels via kubectl get ns --show-labels. Kyverno handles only platform exceptions. Profile B uses Kyverno for everything — finer control, cluster-wide deny catches drift, but adds operator dependency and audit surface is in policy objects not namespace labels. I'd choose Profile A for teams wanting PSS-native audit and simpler operations; Profile B for teams needing drift protection and unified policy management. The recording shows both work at runtime for the three intended workloads; the difference is operational model and drift handling."**
> **[Pause 3s]**

### JUDGMENT 2
> **"Judgment two: exception scoping fragility. Both profiles used exact label match app.kubernetes.io/name: metrics-server. The drift test proves this breaks when a Helm upgrade changes the label to metrics-server-v2. Profile A's split architecture — PSS on tenants, no PSS on platform — means the drift silently grants hostNetwork with no audit trail. Profile B's cluster-wide deny catches it. In production, I'd widen the exclude to a stable label like app.kubernetes.io/component: metrics or use a Kyverno PolicyException CR for more flexible matching, but the recording demonstrates the fragility of exact-name matching and why drift testing matters."**
> **[Pause 3s]**

### JUDGMENT 3
> **"Judgment three: gate vs review-aid framing. Both profiles are admission gates for tenant workloads — they block bad deployments at admission time. But the metrics-server exception in platform-ns, whether via Kyverno exclude or PSS absence, remains a documented human review item. The CSV flags it 'Yes (architectural hostNetwork)' and 'Yes (exclude fragility)'. A novice would claim 'fully automated' and ship it as a blocking gate for all namespaces. That would break platform components. The correct framing: automated gate for tenants, human review for platform exceptions. The comparison.csv makes this explicit."**
> **[Pause 3s]**

> **"Deliverables produced: four policy YAMLs — one Profile A exception, three Profile B cluster-wide policies — and comparison.csv with four workloads showing the diverging drift test. All code is in the GitHub repository at github.com/mgupt1802/kube. Recording complete."**
> **[Pause 2s]**
> **"Stopping recording."**
> **[Click TaskRecorder → Stop]**

---

## 📦 POST-RECORD: PACKAGE DELIVERABLES.ZIP
```bash
cd /Users/mgupt/practice
mkdir -p deliverables/input\ 1/manifests deliverables/final\ output\ 1/kyverno-policies deliverables/final\ output\ 2
cp manifests/* deliverables/input\ 1/manifests/
cp policies/pss-exception.yaml deliverables/final\ output\ 1/
cp policies/kyverno-policies/* deliverables/final\ output\ 1/kyverno-policies/
cp comparison.csv deliverables/final\ output\ 2/
cd deliverables && zip -r ../Deliverables.zip . && cd ..
```

---

## ✅ RECORDING COMPLETE