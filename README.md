# planespotter-guardrails

The **security admin's** GitOps estate for Planespotter, separate from the
developer's app estate (`planespotter`, branch `vcf`), so the two reach the
cluster in their own lanes and reconcile into the same namespace,
`planespotter-ai`. Each estate owns resource kinds the other does not, so
nothing is merged: the cluster API is the referee.

## What it holds

| Path | Resource | Synced |
|---|---|---|
| `clusters/planespotter-01/waf/hostrule-planespotter.yaml` | `HostRule` (`ako.vmware.com`) attaching Avi's `System-WAF-Policy` to the app's virtual service | Yes |
| `clusters/planespotter-01/netpol/default-deny.yaml` | `ClusterNetworkPolicy` (`crd.antrea.io`), a baseline deny for `planespotter-ai` | No: staged only (below) |

`clusters/planespotter-01/kustomization.yaml` names what is synced.

## How it reconciles

The lab's build, [dda-vcf](https://github.com/darrylcauldwell/dda-vcf), makes
the Argo CD objects in the tenant's Argo CD instance when
`vks_planespotter_waf_gitops` is on, as it is by default
(`ansible/roles/vcfa_argocd/tasks/guardrails.yml`):

- the AppProject `security-admin`, whose only source is this repository,
  whose only destination is `planespotter-ai` on Planespotter's cluster, and
  which admits only `HostRule` and Antrea `ClusterNetworkPolicy`, so a commit
  here can never deploy an application;
- the Application `planespotter-01-guardrails`, which syncs
  `clusters/planespotter-01` from `main`, automated with prune and self-heal,
  so a change made in the cluster is reverted to what Git says.

A commit here is how the guardrails change. The build's `waf` play no longer
applies the `HostRule` while this estate owns it.

## What it does not hold

- **The Avi WAF policy and its mode** (detection or enforcement): Avi
  controller settings with no Kubernetes API, which the build's `waf` play
  sets. The `HostRule` names the policy only.
- **The vDefend distributed-firewall guardrails**, which NSX pushes into the
  cluster from the security admin's NSX policy as Antrea policies NSX owns.
  This estate must not also manage them.
- **The developer's rules**, in the app estate. Its Application is in Argo
  CD's `default` project, which admits any kind: only this lane is fenced.

## The baseline deny

The baseline deny is the platform engineer's, the component `ai/default-deny/`
in the app estate, which the build names in the app's Application. The copy
here is staged and not synced: syncing it from both estates would have two
owners fight over one `ClusterNetworkPolicy`. It moves here only by moving it
in both: added to `kustomization.yaml` here in the same change that takes the
component out of the app's Application.
