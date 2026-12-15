---
title: "Chatbot"
description: >
  Query Kiali and your service mesh using an AI assistant.
weight: 10
aliases:
  - /docs/ai/kiali-chatbot/
---

Kiali Chatbot is Kiali’s built-in AI assistant in the Kiali UI. It lets you ask questions about your service mesh and get answers backed by live data from Kiali and its configured backends (Prometheus, tracing, Kubernetes, etc.).

It does **not** require an external MCP server. Kiali includes its own set of MCP-style tools internally, so the AI can call them without depending on a separate MCP deployment.

![Kiali Chatbot](/images/documentation/ai/kiali-chatbot-general.png "Kiali Chatbot")

### Status

The Kiali chatbot was first released in Kiali version 2.22 and it is in **Dev preview**.

### How does it work

At a high level:

- The Kiali UI sends your chat request (prompt + context + selected model) to the Kiali backend.
- Kiali selects the configured provider/model from `ai.chat`.
- The provider calls the LLM with a set of **internal MCP tools** (defined in Kiali under `kiali/ai/mcp`).
- The LLM may request tool calls (e.g. mesh graph, traces, resource details, workload logs, Istio config operations).
- Kiali executes those tool calls against Kiali/Kubernetes/Prometheus/tracing backends and returns the final answer, including optional UI navigation actions and documentation citations.
- The response is delivered as **streaming events** (for example: `start`, `token`, `tool_call`, `tool_result`, `end`, `error`) so the UI can progressively render tokens and tool activity in real time.

For configuration keys (enable/disable, tool filters, providers/models, store), see the `ai.chat` section in the [Kiali CR spec]({{< relref "../../Configuration/kialis.kiali.io#.spec.ai.chat" >}}).

To estimate ChatAI cost from token usage, **`ai.metrics` must be enabled**. You can then set a custom price catalog and optional per-user budgets. If you do not set `ai.consumption.prices_config_map`, Kiali uses the built-in catalog. See [Token prices]({{< relref "./kiali-chatbot-prices" >}}) and [Budgets]({{< relref "./kiali-chatbot-budgets" >}}).

![Kiali Chatbot architecture](/images/documentation/ai/kiali-chatbot-architecture.png "Kiali Chatbot architecture")

### Tool schemas (inputs/outputs)

Kiali Chatbot uses internal tools with defined input schemas and structured outputs. See [Tools (schemas)]({{< relref "./kiali-chatbot-tools" >}}).

### Configuring the Kiali Chatbot

{{< alert color="info" >}}
The `chat_ai` configuration is deprecated since v2.31 and has been moved under `ai.chat`.
{{< /alert >}}

The Kiali Chatbot is disabled by default. To enable it, set `ai.enabled: true` and `ai.chat.enabled: true`.
When enabled, you will see the chatbot icon in the bottom-right corner of the Kiali UI:

![Kiali Chatbot icon](/images/documentation/ai/kiali-chatbot-icon.png "Kiali Chatbot icon")

You must also configure at least one provider and model (including an API key), and pick a default provider/model.

### Restricting access

By default, when the Chatbot is enabled, it is available to all users. You can restrict access to specific users by configuring the `allowed_users` list:

```yaml
ai:
  enabled: true
  chat:
    enabled: true
    allowed_users:
      - "user1"
      - "user2"
```

If `allowed_users` is empty (the default), all users have access. If it is not empty, only the users listed will see and be able to use the Chatbot.

### Switching model providers

Kiali Chatbot providers and models are configured in `ai.chat`:

- Providers: OpenAI (`type: openai`), Google (`type: google`), Anthropic (`type: anthropic`), and LightSpeed (`type: lightspeed`).
- Models are selected by name (per-provider) and can be enabled/disabled.
- API keys can be set inline (not recommended) or via `secret:<secret-name>:<key-in-secret>`.
- Tool exposure can be filtered globally with `ai.chat.tools` and further restricted per provider with `ai.chat.providers[].tools`.

Example configuration (showing three providers: OpenAI, Google, and Anthropic):

```yaml
ai:
  enabled: true
  chat:
    default_provider: "openai"
    tools:
      disabled_tools:
        - "manage_istio_config"
    providers:
      - name: "openai"
        enabled: true
        description: "OpenAI provider"
        type: "openai"
        config: "default"
        default_model: "gpt"
        tools:
          enabled_tools:
            - "get_logs"
            - "get_mesh_status"
            - "list_traces"
        models:
          - name: "gpt"
            enabled: true
            model: "<openai-model-name>"
            key: "secret:my-key-secret:openai-api-key"
      - name: "google"
        enabled: true
        description: "Google provider"
        type: "google"
        config: "gemini"
        default_model: "gemini"
        models:
          - name: "gemini"
            enabled: true
            model: "gemini-2.5-pro"
            description: "Model provided by Google with OpenAI API Support"
            endpoint: "https://generativelanguage.googleapis.com/v1beta/openai"
            key: "secret:my-key-secret:google-api-key"
      - name: "anthropic"
        enabled: true
        description: "Anthropic provider"
        type: "anthropic"
        config: "default"
        default_model: "claude-haiku"
        key: "secret:my-key-secret:claude-api-key"
        models:
          - name: claude-sonnet
            model: "claude-sonnet-4-5"
            enabled: true
            endpoint: "https://api.anthropic.com/"
          - name: claude-haiku
            model: "claude-haiku-4-5"
            enabled: true
```

`enabled_tools` acts as an allowlist: when set, only the listed tool names are exposed. `disabled_tools` acts as a denylist and is applied afterwards. You can define these filters globally under `ai.chat.tools` and/or per provider under `ai.chat.providers[].tools`. Provider-level filters can only further restrict the already-allowed global toolset.

To see the available built-in tool names you can use in these lists, see [Kiali Chatbot tools]({{< relref "./kiali-chatbot-tools" >}}).

LightSpeed provider example:

```yaml
ai:
  enabled: true
  chat:
    providers:
      - name: "LightSpeed"
        description: "Openshift LightSpeed"
        type: "lightspeed"
        endpoint: "<LightSpeed endpoint>"
        enabled: true
```

### TLS verification

By default, Kiali verifies the TLS certificate of AI provider endpoints. Kiali uses its CA bundle (`kiali-cabundle` ConfigMap) and the platform TLS policy when connecting to providers.

If the provider uses a self-signed certificate that is not in Kiali's CA bundle, you can disable TLS verification per provider:

```yaml
ai:
  enabled: true
  chat:
    providers:
      - name: "LightSpeed"
        type: "lightspeed"
        endpoint: "https://lightspeed-app-server.openshift-lightspeed.svc:8443"
        enabled: true
        insecure_skip_verify: true
```

{{< alert color="warning" >}}
Setting `insecure_skip_verify: true` disables certificate validation for that provider. Use this only for development or testing. In production, add the provider's CA certificate to the `kiali-cabundle` ConfigMap instead.
{{< /alert >}}

### Chat settings and provider selection

Open the **Settings** menu (the gear icon in the chatbot header) to switch the active provider/model and configure client preferences:

![Kiali Chatbot settings](/images/documentation/ai/kiali-chatbot-settings.png "Kiali Chatbot settings")

- **Provider / model**: Switch between any enabled providers and models configured in `ai.chat`.
- **Allow Chatbot to navigate**: When enabled, Kiali automatically navigates the UI when an assistant response includes a navigation action (for example, opening a workload or traffic graph).
- **Review prompts before sending**: When enabled, selecting a suggested prompt or triggering an AI action from a page populates the input field so you can review or edit it before sending.

![Kiali Chatbot providers selector](/images/documentation/ai/kiali-chatbot-providers-selector.png "Kiali Chatbot providers selector")

### Inspecting tool calls and generated YAML files

When the assistant executes an internal tool, Kiali renders an expandable **Tool response** card directly inside the conversation:

![Kiali Chatbot tool response card](/images/documentation/ai/kiali-chatbot-tool.png "Kiali Chatbot tool response card")

Clicking the **Tool response** toggle expands the full execution status and structured response inline (for example, returned mesh status JSON, metrics, or logs) without leaving the chat:

![Kiali Chatbot expanded tool response](/images/documentation/ai/kiali-chatbot-tool-response.png "Kiali Chatbot expanded tool response")

When a tool proposes Istio configuration changes (via `manage_istio_config`), Kiali attaches the generated YAML manifests as clickable file cards below the response:

![Kiali Chatbot generated YAML file attachments](/images/documentation/ai/kiali-chatbot-files.png "Kiali Chatbot generated YAML file attachments")

Clicking a YAML attachment opens the **Preview of files to create** dialog so you can inspect the full manifest and explicitly choose **Create** or **Close**—no Istio resources are created or modified without your approval:

![Kiali Chatbot file preview modal](/images/documentation/ai/kiali-chatbot-preview-file.png "Kiali Chatbot file preview modal")

### Streaming events in the chat

Kiali Chatbot UI updates are powered by server-sent streaming events from the backend. This is why responses appear incrementally (token by token), and why tool usage is shown as it happens.

In practice:

- `token` events render incremental assistant text.
- `tool_call` and `tool_result` events render the tool card and its status/output.
- `end` finalizes the answer, including optional UI actions and documentation references.
- `error` reports failures without waiting for a full response timeout.

### What you can ask

Examples of tasks that work well:

- Mesh/namespace topology and summaries (graph, status)
- Basic observability questions (metrics, traces)
- Troubleshooting workflows (get logs for a workload, identify failing namespaces)

### Suggested prompts

Kiali Chatbot provides a **Suggested prompts** menu tailored to the page you are currently viewing. The suggestions update automatically as you navigate between pages (Overview, Graph, Mesh, Namespaces, Applications, Services, Workloads, Istio Config), keeping relevant questions one click away.

![Kiali Chatbot suggested prompts](/images/documentation/ai/kiali-chatbot-prompts.png "Kiali Chatbot suggested prompts")

The prompts are served by a built-in server-side catalog through the `GET /api/chat/prompts` endpoint. Use the optional `?category=<page>` query parameter to fetch prompts for a specific page. If the endpoint is unavailable, the chatbot falls back to a set of static prompts.

Clicking a suggested prompt populates the message input when **Review prompts before sending** is enabled, so you can review or edit the text before sending it.

### Example prompts

- “Show me the mesh graph for namespace `bookinfo`.”
- “Which workloads in `istio-system` look unhealthy and why?”
- “Get traces for service `productpage` in `bookinfo` for the last 30m.”

### Ask vs. Troubleshoot mode

Below the chat input bar, the **Troubleshoot mode** toggle switches the assistant between two interaction modes: **Ask** mode (toggle off, `Ask a question...`) and **Troubleshoot** mode (toggle on, `Describe the issue...`).

![Kiali Chatbot Troubleshoot mode toggle](/images/documentation/ai/kiali-chatbot-troubleshoot-mode.png "Kiali Chatbot Troubleshoot mode toggle")

**Ask mode** is a conversational Q&A mode. Use it to ask general questions about your mesh, namespaces, services, or Istio configuration. The assistant answers using its knowledge and the available internal tools, while keeping the interaction free-form and exploratory.

**Troubleshoot mode** is a structured diagnostic mode. Use it when investigating a specific issue—or launch it directly from a finding in the [Troubleshooting]({{< relref "../../Features/troubleshooting" >}}) page via **Fix it with AI**. In this mode, the chatbot:

- Accepts a description of the problem as the starting point.
- **Observe**: Automatically selects relevant tools (mesh status, resource details, logs, traces, metrics, and Istio config validations) to gather evidence.
- **Identify**: States the specific symptom confirmed by cluster data.
- **Hypothesize & Verify**: Ranks probable root causes and probes each against live tool output.
- **Remediate**: Summarizes its findings and proposes minimal configuration changes for your review and approval.

The difference between the two modes depends on the model used. In the case of LightSpeed, the modes are handled natively by the provider. For other models, the system prompt is adapted for each mode.

![Kiali Chatbot Troubleshoot mode response](/images/documentation/ai/kiali-chatbot-troubleshooting.png "Kiali Chatbot Troubleshoot mode response")

### Next step

If you want to use an AI assistant outside the Kiali UI (for example, in an IDE), see [Kiali MCP]({{< relref "../kiali-mcp" >}}).
