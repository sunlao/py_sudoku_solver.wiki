Overview

A draft of a cluster-enforced immutable pod profile applied at admission time.

Goals:

· Cannot resolve DNS names
· Cannot reach any destination outside explicitly allowlisted pod roles
· Cannot connect to or authenticate with the K8s API
· Cannot access or mount host resources
· Cannot run as root or escalate privileges
· Cannot write to its container filesystem or mount writable storage
· Cannot modify or bypass the controls enforcing these constraints

Pod Spec ideas

Immutable Fields

· automountServiceAccountToken: false
· dnsPolicy: “None” — no usable DNS configuration
· hostNetwork: false
· hostPID: false
· hostIPC: false
· enableServiceLinks: false — no service environment variables injected
· No projected service account token volumes
· No hostPath or other unapproved volume types
· No writable volumes

SecurityContext

pod level

· runAsNonRoot: true
· seccompProfile: RuntimeDefault or an explicitly approved custom profile

container level

Applied equally to application, init, and ephemeral containers:

· allowPrivilegeEscalation: false
· readOnlyRootFilesystem: true
· capabilities.drop: [“ALL”]
· privileged: false

NetworkPolicy

external enforcement

· Default-deny all ingress and egress
· Egress only to protected labeled pod roles: controller, side-effect, agi-agent
· Destination namespaces and ports explicitly allowlisted
· No ipBlock rules
· No egress to K8s API or cluster infrastructure endpoints
· No port 53 UDP or TCP
· Protected pod and namespace labels cannot be assigned by workload owners
· Workload owners cannot create or modify NetworkPolicy

Admission enforcement

· Reject any pod or workload controller that violates the profile
· Reject projected service account tokens, writable volumes, host resources, and unapproved security settings
· Apply validation to application, init, and ephemeral containers
· Prevent use of alternate service accounts or less restrictive SCCs

SCC enforcement

· Enforce non-root execution, approved UID ranges, SELinux confinement, dropped capabilities, no privilege escalation, and no host access
· Pod specifications cannot override SCC restrictions

RBAC enforcement

· Workload identities cannot modify workloads, service accounts, SCC assignments, trusted labels, admission policies, or network policies