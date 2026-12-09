> **Moved.** This project now lives in [`hardening-labs/phalanx`](https://github.com/Unskilled0ne/hardening-labs/tree/main/phalanx) with its full history. This repository is archived.

# phalanx

**Kubernetes pod-security, shifted left: policy gates that reject an insecure workload and pass a hardened one.**

`phalanx` takes the same Deployment two ways — a careless one and a hardened one
— and proves two policy engines can tell them apart *before* anything reaches a
cluster. The weak workload runs privileged as root on the host filesystem; the
hardened one is non-root, read-only, drops every capability and is pinned by
digest.

```
                               insecure manifest     secure manifest
conftest (custom Rego)         8 denials  → FAIL      0 denials → PASS
kube-score (security checks)   CRITICAL   → FAIL      clean     → PASS
```

Every gate must **reject the insecure manifest and pass the secure one.** CI
runs both engines on every push — static, no cluster required.

## The policies

| Control | conftest (Rego) | kube-score | Insecure plants | Secure fixes |
|---|---|---|---|---|
| No privileged containers | ✓ | ✓ | `privileged: true` | `privileged: false` |
| No privilege escalation | ✓ | | (unset) | `allowPrivilegeEscalation: false` |
| Run as non-root | ✓ | ✓ | `runAsUser: 0` | `runAsNonRoot`, uid/gid 10001 |
| Read-only root FS | ✓ | ✓ | `readOnlyRootFilesystem: false` | `true` |
| Drop ALL capabilities | ✓ | | (none) | `capabilities.drop: [ALL]` |
| Pinned image | ✓ | ✓ | `nginx:latest` | pinned tag **+ digest** |
| Resource limits | ✓ | ✓ | none | cpu/memory requests + limits |
| No hostPath volumes | ✓ | | `hostPath: /` | `emptyDir` only |

Custom policies: [`policy/kubernetes.rego`](policy/kubernetes.rego). The hardened
manifest also adds a seccomp profile and disables service-account token
automounting.

## Run it

Requires Docker.

```bash
bash tests/run_lint.sh
```

Expected tail:

```
 phalanx manifest gates: 4 passed, 0 failed
```

## Layout

```
manifests/insecure/   privileged, root, hostPath, :latest, no limits
manifests/secure/     non-root, read-only, caps dropped, pinned-by-digest, limited
policy/kubernetes.rego custom OPA/Rego pod-security policies for conftest
tests/run_lint.sh     the two-way proof (insecure must fail, secure must pass)
.github/workflows/    CI: the gates + shellcheck
```

## Limits (what this does and does not prove)

- **It lints manifests statically; it does not admit them to a cluster.** This is
  the shift-left layer (author-time / CI). Runtime enforcement — admission
  control (Kyverno/Gatekeeper/Pod Security Admission) and in-kernel policy — is a
  separate layer; the point here is to fail a bad manifest before it is ever
  applied.
- **kube-score is scoped to the container/pod security checks on purpose.** Its
  checks that require *other* objects — a NetworkPolicy, a PodDisruptionBudget,
  anti-affinity across hosts — are ignored here because a single-manifest lint
  cannot satisfy them cleanly; they are real recommendations, not pod-security
  controls, and listing them would muddy the pass/fail oracle.
- **The policy set is representative, not the whole Pod Security Standard.** It
  covers the controls that most often separate a safe workload from a dangerous
  one; it is a base to extend, not a complete PSS/PSA implementation.
- **The manifests are illustrative** — they are linted, not deployed, and run no
  real application.

## License

MIT — see [LICENSE](LICENSE).
