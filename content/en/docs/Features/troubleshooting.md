---
title: "Troubleshooting"
description: "Proactively detect, filter, and investigate issues across your service mesh, workloads, Istio configuration, and observability stack."
---

Kiali's **Troubleshooting** feature continuously inspects your service mesh and surfaces actionable findings in a centralized view. Instead of jumping between Overview, Istio Config, Workload logs, and Traffic Graph pages to piece together what is wrong, Kiali aggregates problems across your control plane, data plane, security posture, traffic, Istio configuration, and observability stack into a single prioritized list, and optionally hands individual issues off to AI-assisted root-cause investigation.

## Overview card and navigation

When Troubleshooting is enabled, Kiali displays a **Troubleshooting** summary card on the **Overview** page showing the total number of active findings along with a breakdown of **Critical** and **Warning** issues.

![Troubleshooting card on the Overview page](/images/documentation/features/troubleshooting/troubleshooting_overview.png "Troubleshooting card on the Overview page")

Clicking **View Troubleshooting** on the card or selecting **Troubleshooting** from the left navigation menu opens the **Troubleshooting** page.

![Troubleshooting view](/images/documentation/features/troubleshooting/troubleshooting_view.png "Troubleshooting view")

## What Kiali checks

Each troubleshooting scan aggregates signals across multiple Kiali subsystems and classifies findings into categories with **Critical** or **Warning** severity:

- **Control plane**: Istiod and ztunnel DaemonSet/pod health, Envoy xDS synchronization issues (`STALE` / `NOT_SENT`), missing Istio sidecar injection in injection-enabled namespaces, and workload proxy version drift against the control plane.
- **Data plane**: Unhealthy workloads, services, and applications; pod lifecycle failures (`CrashLoopBackOff`, `OOMKilled`, `Pending`, or unready `istio-proxy` containers); services with zero active endpoints; and `OutOfSync` Argo CD applications.
- **Istio Objects**: Semantic and schema validation errors and warnings across Istio, Gateway API, and Inference API resources.
- **Security**: Unenforced Ambient L7 authorization policies (for example, missing waypoints or `targetRefs`), partial or disabled namespace mTLS, and plaintext traffic edges.
- **Traffic**: Failing or degraded traffic edges, calls to `BlackHoleCluster` or `PassthroughCluster`, and optional high p95 latency spikes.
- **Observability**: Connectivity and health issues for configured observability backends (Prometheus, Grafana, and distributed tracing such as Jaeger or Tempo) and Prometheus scrape gaps.
- **Connectivity**: Cluster reachability and cross-cluster connectivity issues in multi-cluster deployments.

## Filtering, hiding, and inspecting findings

The **Troubleshooting** table provides tools to focus on the issues that matter in your environment:

- **Severity and details**: Every row displays its severity (`Critical` or `Warning`), category, namespace, clickable resource link, and a concise problem description with an info (`i`) popover showing additional impact details.
- **Search and filtering**: Filter findings by text substring, severity, category, cluster (in multi-cluster setups), namespace, or resource type, and sort by any column.
- **Hiding noisy findings**: Use the **Hide** selector (by cluster, namespace, or resource type) or the row action menu (`⋮`) to hide known or accepted issues. Toggle **Show only Hidden** to inspect hidden rules and restore them at any time.
- **Column management**: Customize visible columns and column order using the column management button in the toolbar.

## AI-assisted investigation ("Fix it with AI")

When Kiali AI Chat is enabled (`ai.enabled: true` and `ai.chat.enabled: true`), each finding row includes a **Fix it with AI** button.

![Fix it with AI button on a troubleshooting row](/images/documentation/features/troubleshooting/troubleshooting_fix_button.png "Fix it with AI button")

Clicking **Fix it with AI** opens **Kiali Chat** with a **Start investigation** confirmation prompt identifying the selected problem and explaining that Kiali will analyze the issue and prepare a fix proposal without modifying anything in your cluster without your approval.

![Start investigation confirmation in Kiali Chat](/images/documentation/features/troubleshooting/troubleshooting_interaction.png "Start investigation confirmation in Kiali Chat")

When you click **Start**, the assistant investigates the finding in **Troubleshoot mode**, following a structured diagnostic workflow:

1. **Observe**: Calls Kiali's internal MCP tools (such as `get_mesh_status`, `list_or_get_resources`, `manage_istio_config_read`, logs, metrics, and traces) and can navigate the Kiali UI directly to the affected resource.
2. **Identify**: States the exact symptom confirmed by live cluster data.
3. **Hypothesize & Verify**: Evaluates probable root causes against tool outputs and eliminates unconfirmed hypotheses.
4. **Remediate**: Proposes the minimal configuration or operational change to resolve the issue. When Istio YAML changes are needed, they are attached for preview and require your explicit confirmation before being applied.

![AI troubleshooting investigation output in Kiali Chat](/images/documentation/features/troubleshooting/troubleshooting_reaction.png "AI troubleshooting investigation output")

For more details on chatbot settings, previewing generated YAML files, and Troubleshoot mode, see [Kiali Chatbot]({{< relref "../AI/chatbot/kiali-chatbot" >}}).

## Configuring or disabling Troubleshooting in the Kiali CR

Troubleshooting is enabled by default. This feature is considered beta-level, and its configuration is not yet part of the CRD schema. You can disable it or tune its traffic-graph queries and caching in the Kiali CR under `spec.kiali_internal.troubleshooting`:

```yaml
spec:
  kiali_internal:
    troubleshooting:
      enabled: true
      graph_traffic:
        cache_timeout: 10m
        enabled: true
        latency_threshold_ms: 0
```

### Configuration options

| Field | Default | Description |
|---|---|---|
| `enabled` | `true` | Enables or disables the Troubleshooting feature. Set to `false` to hide the Overview card and navigation entry and disable troubleshooting scans. |
| `graph_traffic.enabled` | `true` | Enables or disables Prometheus traffic-graph analysis during troubleshooting scans (failing/degraded edges, plaintext traffic, `BlackHoleCluster` / `PassthroughCluster`). Set to `false` to skip traffic-graph queries. |
| `graph_traffic.cache_timeout` | `10m` | Controls how long computed traffic-graph findings are cached per user and scope. Reusing cached findings avoids running expensive Prometheus graph queries on every Overview or Troubleshooting refresh. A nonpositive value (such as `0s`) disables caching. |
| `graph_traffic.latency_threshold_ms` | `0` | Optional p95 latency warning threshold in milliseconds. By default (`0`), response-time histogram queries are disabled to avoid extra Prometheus load; set a positive value to detect high-latency edges. |

{{< alert color="info" >}}
In large meshes, computing traffic graphs across all accessible namespaces can add significant load to Prometheus. Keep `graph_traffic.cache_timeout` enabled (or increase it beyond `10m`, or disable `graph_traffic.enabled`) if you observe elevated Prometheus query overhead during periodic refreshes.
{{< /alert >}}
