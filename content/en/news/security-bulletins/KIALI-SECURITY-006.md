---
title: "KIALI-SECURITY-006 - Client-supplied Kiali-User header trusted for audit and AI identities under header authentication"
date: 2026-12-14T11:00:00-06:00
type: docs
weight: -6
---

## Description

* **Disclosure date**: December 14, 2026 (the Kiali 2.36.1 disclosure date)
* **Affected Releases**: Kiali Server and Kiali Operator 2.x releases prior to 2.36.1 (see per-finding details below)
* **Impact Score**: [5.1 Medium - CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:L/A:N](https://nvd.nist.gov/vuln-metrics/cvss/v3-calculator?vector=AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:L/A:N&version=3.1)

Kiali uses an internal `Kiali-User` HTTP header to propagate the verified
identity of a request: the authentication layer sets it from the subject
confirmed by the Kubernetes `TokenReview` API, and the audit log and the AI
feature (allowlists, per-user token/cost budgets, usage attribution) read it
to determine who is making the request. The authentication middleware never
removed a client-supplied `Kiali-User` header, so whenever the identity could
not be verified, a header value sent by the caller was trusted instead.

This only matters for installations using `auth.strategy: header`, where
Kiali sits behind an authenticating reverse proxy and receives the user's
token in the `Authorization` header on every request. Default installations
(`token`, `openshift`, `openid` strategies) are not affected: their session
validation always overwrites the header with a verified identity or rejects
the request. No Kubernetes privilege escalation is possible through this
issue - all cluster API access still uses the caller's real token and is
enforced by the cluster's RBAC.

The unverified header survived in three situations:

* **Kiali reachable directly, bypassing the authenticating proxy** - a
  deployment misconfiguration. Any client that can talk to Kiali directly can
  send any bearer token (a session is granted on the mere presence of the
  header) plus a spoofed `Kiali-User` header. Note that direct reachability
  already violates the stated prerequisites of the header strategy - see the
  [header authentication documentation](/docs/configuration/authentication/header/)
  for the network isolation requirement - but with this issue the attacker
  does not even need a valid token to exercise the AI endpoints.
* **Non-cluster-wide-access installs** (`deployment.cluster_wide_access:
  false`) - a supported configuration. The installers grant the Kiali
  ServiceAccount `create` on `tokenreviews` in the per-namespace Role, where
  it grants nothing because TokenReview is a cluster-scoped resource. The
  verification therefore fails on every request, the verified-subject
  overwrite never happens, and every authenticated user - including ones
  sending perfectly normal traffic through the proxy - can spoof the
  identity. The administrator did nothing wrong; the installer shipped an
  ineffective rule (present since 2021).
* **Transient TokenReview failure** - if the Kubernetes API server cannot
  answer the TokenReview during a user's request (for example a brief
  outage), the unverified header survives for that request. Unreliable.

Impact, for installations with `auth.strategy: header` where one of the
situations above holds:

* **AI allowlist bypass** - a caller spoofing a user in `ai.chat.allowed_users`
  can use the ChatAI feature in that user's name. Kiali calls the AI provider
  with its own API keys, so this spends Kiali's AI budget.
* **AI budget theft / limit dodging** - usage is attributed to the spoofed
  user, draining their token/cost budget and bypassing per-user provider and
  model restrictions.
* **AI usage snooping** - `GET /api/ai/usage/user` returns another user's AI
  usage, and a spoofed user in `ai.consumption.allowed_users_dashboard` can
  view the cluster-wide consumption dashboard (including top users).
* **Audit identity forgery** - Istio config change audit log entries record
  the spoofed user instead of the caller.

Per-finding affected releases:

* **AI identity resolution trusting the header**: v2.34.0 and later (the AI
  feature was introduced in v2.34.0).
* **Audit identity forgery**: v2.27.0 and later under header authentication
  (v2.27.0 introduced the TokenReview-verified audit header; earlier
  releases wrote the client-supplied value directly, so they are affected in
  the same way whenever audit logging is enabled).

No CVE has been issued for this vulnerability.

(Credit to: Qedix by Qohere (https://qedix.qohere.ai), GitHub username @qedix)

## Mitigation

If you can update:

* Update to Kiali Server and Kiali Operator v2.36.1 or later. The
  authentication middleware now unconditionally removes any client-supplied
  `Kiali-User` header (the header is server-internal; the auth controllers
  re-set it from verified sources), and the header authentication controller
  deletes the header when TokenReview fails rather than trusting it. The
  installers (operator and helm chart) now grant the Kiali ServiceAccount
  `create` on `tokenreviews` through a narrow ClusterRole in
  non-cluster-wide-access installs, closing the second situation above.

If you cannot update:

* Ensure Kiali is only reachable through the authenticating reverse proxy -
  never directly. This is already a stated prerequisite of the header
  authentication strategy and closes the direct-access situation entirely.
* If `deployment.cluster_wide_access` is `false`, grant the Kiali
  ServiceAccount permission to perform TokenReview (for example by binding
  the `system:auth-delegator` ClusterRole to it) until you can update:
  `kubectl create clusterrolebinding kiali-tokenreview --clusterrole=system:auth-delegator --serviceaccount=<kiali-namespace>:<kiali-service-account>`.
* If AI features are not needed, disable them (`ai.enabled: false`). If they
  are needed, keep `ai.chat_ai.allowed_users` configured but treat it as
  advisory rather than a security control until you can update.
