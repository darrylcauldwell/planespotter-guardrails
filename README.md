# planespotter-guardrails

The **security admin's** GitOps estate for Planespotter — separate from the
developer's app estate (`planespotter`, branch `vcf`), so the two flow to the
cluster in their own lanes:

- the **developer** commits the app (Deployments, Services, ConfigMaps) to the
  app estate; their Argo CD `AppProject` cannot admit a `NetworkPolicy`.
- the **security admin** commits guardrails (the WAF `HostRule`, the baseline
  deny) here; this estate's `AppProject` cannot admit a `Deployment`.

Both reconcile into the same namespace (`planespotter-ai`); the cluster API is
the referee. Nothing is merged — each estate owns disjoint resource kinds.

## What it holds

| Path | Resource | Owns |
|---|---|---|
| `clusters/planespotter-01/waf/hostrule-planespotter.yaml` | `HostRule` (`ako.vmware.com`) | attaches Avi's `System-WAF-Policy` to the app's virtual service |
| `clusters/planespotter-01/netpol/default-deny.yaml` | `ClusterNetworkPolicy` (`crd.antrea.io`) | the baseline deny for `planespotter-ai` |

## What it does NOT hold (stays API-driven, not GitOps)

- **The Avi WAF policy itself and its mode** (detection ↔ enforcement) — an Avi
  *controller* setting with no Kubernetes API behind it. The `HostRule` only
  *references* the policy by name; the mode is a day-2 action on the controller.
- **The vDefend distributed-firewall guardrails** — pushed to the cluster by NSX
  (vDefend) from the security admin's NSX policy, not from Git. They land as
  Antrea policies the NSX controller owns; this estate must not also manage them.

## How it reconciles

`argocd/appproject-security-admin.yaml` + `argocd/application-planespotter-guardrails.yaml`
are applied once (by the platform bootstrap). After that, a commit here is the
only way the guardrails change — Argo CD syncs it; no `kubectl`.

## Status

**Scaffold — not yet wired.** The phase-7 `waf` play in `dda-vcf` still applies
the `HostRule` imperatively, and the baseline deny still lives in the app estate
(`planespotter` `ai/default-deny/`). Cutover (one owner, not two) is a deliberate
step: remove the play's `kubectl apply`, drop the component from the app estate,
then bootstrap the Argo `Application` here. Do not sync this estate while the
play still applies the same `HostRule` — two owners would fight over it.
