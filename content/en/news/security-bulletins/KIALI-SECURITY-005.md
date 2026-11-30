---
title: "KIALI-SECURITY-005 - Kiali CRs processed from unapproved namespaces"
date: 2026-11-30T11:00:00-06:00
type: docs
weight: -5
---

## Description

* **Disclosure date**: [TBD]
* **Affected Releases**: Kiali Operator v2.x releases prior to [TBD] (see details below)
* **Impact Score**: [TBD - CVSS vector and link]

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
up to cluster-wide patch access to workloads. Operators installed via helm or
OLM v1 have the same exposure only if an administrator has granted equivalent
CR-write access to untrusted users.

This is the same vulnerability class as [KIALI-SECURITY-003]({{< relref "KIALI-SECURITY-003" >}}) / CVE-2021-3495.

This vulnerability is filed as [CVE-XXXX-XXXXX](https://nvd.nist.gov/vuln-metrics/cvss/v3-calculator?vector=TBD&version=3.1)

## Mitigation

If you can update:

* Update to Kiali Operator [TBD] or later. The operator now only processes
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
  intended trust model per KIALI-SECURITY-003).
