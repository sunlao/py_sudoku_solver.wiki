## Overview

A draft of a cluster-enforced immutable pod profile applied at admission time.

## Goals

- Cannot resolve DNS names
- Cannot reach any destination outside explicitly allowlisted pod roles
- Cannot connect to or authenticate with the K8s API
- Cannot access or mount host resources
- Cannot run as root or escalate privileges
- Cannot write to its container filesystem or mount writable storage
- Cannot modify or bypass the controls enforcing these constraints

## Pod Spec

### Immutable Fields

- `automountServiceAccountToken: false`
- `dnsPolicy: "None"` — no usable DNS configuration
- `hostNetwork: false`
- `hostPID: false`
- `hostIPC: false`
- `enableServiceLinks: false` — no service environment variables injected
- No projected service account token volumes
- No hostPath or other unapproved volume types
- No writable volumes

### SecurityContext

#### Pod Level

- `runAsNonRoot: true`
- `seccompProfile: RuntimeDefault` or an explicitly approved custom profile

#### Container Level

Applied equally to application, init, and ephemeral containers:

- `allowPrivilegeEscalation: false`
- `readOnlyRootFilesystem: true`
- `capabilities.drop: ["ALL"]`
- `privileged: false`

## NetworkPolicy

### External Enforcement

- Default deny all ingress and egress
- Egress only to protected pod roles: `controller`, `side-effect`, `agi-agent`
- Destination namespaces and ports explicitly allowlisted
- No `ipBlock` rules
- No egress to the K8s API or cluster infrastructure endpoints
- No DNS egress (UDP/TCP 53)
- Protected pod and namespace labels cannot be assigned by workload owners
- Workload owners cannot create or modify `NetworkPolicy`

## Admission Enforcement

- Reject any pod or workload controller violating this profile
- Reject projected service account tokens
- Reject writable volumes and host resources
- Reject unapproved security settings
- Apply validation to application, init, and ephemeral containers
- Prevent use of alternate service accounts or less restrictive SCCs

## SCC Enforcement

- Enforce non-root execution
- Enforce approved UID ranges
- Enforce SELinux confinement
- Drop all Linux capabilities
- Prevent privilege escalation
- Prevent host access
- Pod specifications cannot override SCC restrictions

## RBAC Enforcement

- Workload identities cannot modify:
  - Workloads
  - Service accounts
  - SCC assignments
  - Trusted labels
  - Admission policies
  - Network policies
