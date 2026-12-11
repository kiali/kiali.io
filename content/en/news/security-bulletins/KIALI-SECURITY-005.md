---
title: "KIALI-SECURITY-005 - Kiali CRs processed from unapproved namespaces"
date: 2026-12-10T11:00:00-06:00
type: docs
weight: -5
---

## Description

* **Disclosure date**: December 10, 2026 (the CVE-2026-133354 disclosure date)
* **Affected Releases**: Kiali Operator v2.x releases prior to 2.37.0 (see details below)
* **Affected Installations**: classic OLM (OLM v0) installs - e.g. OperatorHub; the operator helm chart and OLM v1 are not exposed by default (see below)
* **Impact Score**: [9.9 Critical - CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H](https://nvd.nist.gov/vuln-metrics/cvss/v3-calculator?vector=AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H&version=3.1) (as scored by Red Hat for CVE-2026-133354)

A vulnerability was found in the Kiali Operator allowing a user who holds the
built-in `edit` role in a single namespace to escalate to cluster-wide (or
arbitrary cross-namespace) write access, including `kube-system`.

With the Kiali Operator installed through classic OLM (e.g. from OperatorHub),
every user holding the built-in `edit` or `admin` role in a namespace can write a
Kiali or OSSMConsole CR in that namespace, because OLM generates aggregated
ClusterRoles for the `kialis.kiali.io` custom resource - and any such user can
also use (and mint tokens for) ServiceAccounts in their own namespace. When such
a user creates a Kiali CR in a namespace that is not administered by a trusted
administrator, the operator processes it and grants the Kiali server's
ServiceAccount (created in that same namespace) the permissions the CR requests -
up to cluster-wide patch access to workloads. This does not require
cluster-wide access to be enabled: with `deployment.cluster_wide_access:
false`, the CR's `deployment.discovery_selectors.default` names the target
namespaces, and the operator creates the roles and role bindings in exactly
those namespaces - including `kube-system`. The selectors are CR fields, so
the CR author chooses the targets. An OSSMConsole CR created this way grants
no permissions - the console plugin pod uses the namespace `default`
ServiceAccount and never talks to the Kubernetes API - but the shared console
plugin is controlled by the oldest OSSMConsole CR, so an unapproved CR could
control or block the plugin for the whole cluster; the fix therefore gates
both CR kinds. This exposure is specific to classic-OLM installs: the
operator helm chart neither generates nor aggregates ClusterRoles for the
Kiali CRDs, so namespace `edit`/`admin` holders cannot create Kiali or
OSSMConsole CRs on helm installs, and OLM v1 does not aggregate operator
CRDs into the built-in roles either. Helm and OLM v1 installs are exposed
only if an administrator has explicitly granted Kiali or OSSMConsole CR
write access to untrusted users.

This is the same vulnerability class as [KIALI-SECURITY-003]({{< relref "KIALI-SECURITY-003" >}}) / CVE-2021-3495.

The OLM v0 aggregated-ClusterRole mechanism this attack relies on is itself a
recognized vulnerability, tracked by Red Hat as
[CVE-2026-133354](https://access.redhat.com/security/cve/cve-2026-133354) /
[RHSB-2026-022](https://access.redhat.com/security/vulnerabilities/RHSB-2026-022)
(OpenShift 4 and 5, OLM v0 installs; OLM v1 uses a different RBAC model and is
not affected). Fixed OpenShift releases let a cluster administrator disable
that aggregation cluster-wide - see RHSB-2026-022 for the OLMConfig details
(linked above). Step-by-step mitigation instructions for OpenShift
clusters are in the Red Hat Knowledgebase article
[Mitigating the Kiali Operator privilege escalation via OLM role aggregation (CVE-2026-133354)](https://access.redhat.com/kb/7151090).

This vulnerability is tracked as [CVE-2026-133354](https://access.redhat.com/security/cve/cve-2026-133354) - no separate CVE will be issued for the Kiali Operator.

## Mitigation

If you can update:

* Update to Kiali Operator 2.37.0 or later. The operator now only processes
  Kiali and OSSMConsole CRs created in approved namespaces. The default approved
  namespace is the operator's own namespace; additional namespaces can be approved
  with the `KIALI_CR_ALLOWED_NAMESPACES` environment variable (a comma-separated
  list, or `**` to approve all namespaces - only for clusters where solely trusted
  users can create CRs). Note that an explicit list replaces the default: include
  the operator's own namespace in the list to keep it approved. See
  [the FAQ]({{< relref "../../docs/FAQ/installation/#operator-configuration" >}})
  for how to set operator environment variables.
* Before upgrading, approve the namespaces of every existing Kiali (and, on
  OpenShift, OSSMConsole) instance you intend to keep, and uninstall the
  instances you do not want **before** removing their namespaces from the
  allow-list. Reversing that order is safe but leaves the unwanted server and
  its permissions in place: with the fix, removal of a CR in an unapproved
  namespace is a no-op.
* When migrating to a restricted operator or to a direct
  [Kiali server helm chart]({{< relref "../../docs/Installation/installation-guide/install-with-helm#install-with-server" >}})
  install, retire the broadly-watching operator as part of the migration; as long
  as it runs, it keeps processing CRs from the namespaces it watches.

If you can not update:

* Install the Kiali server directly with the `kiali-server` helm chart instead
  of using the operator - with no operator installed, a Kiali CR is an inert
  object that nothing processes.
* Or install the operator with the `kiali-operator` helm chart with the
  `watchNamespace` value restricted to a namespace where only trusted
  administrators can create Kiali CRs - the operator then never sees Kiali CRs
  created in other namespaces.
* Or ensure only trusted administrators can create or edit Kiali CRs (the
  intended trust model per KIALI-SECURITY-003). On OpenShift clusters already
  running a fixed OpenShift release (per
  [CVE-2026-133354](https://access.redhat.com/security/cve/cve-2026-133354) /
  [RHSB-2026-022](https://access.redhat.com/security/vulnerabilities/RHSB-2026-022)),
  a cluster administrator can enforce exactly that trust model cluster-wide
  (see RHSB-2026-022 for the OLMConfig mechanism).
* Or restrict where Kiali and OSSMConsole CRs can be created with a
  ValidatingAdmissionPolicy (OCP 4.17+, or any Kubernetes release supporting
  them) that denies `create` on `kialis` and `ossmconsoles` outside an
  admin-approved namespace list. Admission is enforced independently of RBAC,
  so this remains effective even though the OLM-generated, aggregated
  ClusterRoles cannot themselves be durably removed. Match only the `create`
  operation: the operator removes its finalizer from a CR through an update
  when the CR is deleted, and also denying updates would leave every CR in an
  unapproved namespace impossible to delete. A ready-to-apply policy and
  binding are in the Red Hat Knowledgebase article linked above.
