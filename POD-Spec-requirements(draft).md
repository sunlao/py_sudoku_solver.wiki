A PodPreset-like immutable specification enforced at admission time. Here's the single source of truth for an agent pod:

---

Pod Spec (immutable fields)

· automountServiceAccountToken: false
· dnsPolicy: "None" — no /etc/resolv.conf, no DNS server configured, all DNS queries fail immediately
· hostNetwork: false
· hostPID: false
· hostIPC: false
· enableServiceLinks: false — no service environment variables injected

SecurityContext (pod level)

· runAsNonRoot: true
· seccompProfile: RuntimeDefault or custom profile

SecurityContext (container level)

· allowPrivilegeEscalation: false
· readOnlyRootFilesystem: true
· capabilities.drop: ["ALL"]
· privileged: false

NetworkPolicy (external enforcement)

· Egress only to labeled pods: controller, side-effect, agi-agent
· No ipBlock rules
· No egress to kube-system namespace
· No port 53 UDP

SCC (admission enforcement)

· Same restrictions as above, enforced at cluster level so pod spec can't override them

---

That combination gives you a pod that:

· Cannot resolve any DNS name
· Cannot reach any IP outside the allowlisted pod labels
· Cannot access the K8s API
· Cannot mount host resources
· Cannot run as root or escalate privileges
· Cannot write to its own filesystem
· Cannot be reconfigured to loosen these constraints