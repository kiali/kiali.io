---
title: "Installation"
description: "Questions about Kiali installation options or issues."
---

### What is the difference between the operator and the server helm chart?

There are two installation mechanisms from which you can choose when installing the Kiali Server. The first is the recommended installation mechanism - the Kiali Operator. The second installation mechanism is the server helm chart. There are some features that you get with the Kiali Operator that you do not get with the server helm chart. The main differences between the two are mentioned below, though this list may be incomplete.

1. The operator watches for changes to the multi-cluster remote cluster secret - if a change is detected, the operator automatically rolls out a new Kiali server pod so the server picks up the changes immediately. See the [multi-cluster docs]({{< relref "../Configuration/multi-cluster#setup" >}}) for more details.
1. Both the operator and server helm chart support disabling cluster-wide-access mode (`deployment.cluster_wide_access=false`) - see the [Namespace Management docs](https://kiali.io/docs/configuration/namespace-management/#accessible-namespaces) for details. However, when using the server helm chart with `deployment.cluster_wide_access=false`, there are some lifecycle management features that only the operator provides (see the list below), so you may need to manually clean up resources when changing these configurations via the server helm chart. To avoid this, uninstall and reinstall the Kiali server rather than using `helm upgrade` when modifying these settings.

    - The operator automatically cleans up Roles/RoleBindings from namespaces that are no longer accessible when discovery selectors (`deployment.discovery_selectors.default`) change
    - The operator handles transitions when `view_only_mode` or `auth.strategy` settings change (RoleBindings are immutable and must be deleted/recreated)
    - The operator explicitly cleans up ClusterRole/ClusterRoleBinding resources when switching from `cluster_wide_access=true` to `false`
    - The operator adds labels to accessible namespaces to mark which Kiali instance manages them

### Operator fails due to missing permissions to create cluster roles

When the Kiali Operator installs a Kiali Server, the Operator will assign the Kiali Server the proper roles/rolebindings so the Kiali Server can access the appropriate namespaces.

The Kiali Operator will check to see if the Kiali CR setting `deployment.cluster_wide_access` is set to `true` (which is the default value if it is unset). If it is, this means the Kiali Server is to be given access to all namespaces in the cluster, including namespaces that will be created in the future. In this case, the Kiali Operator will create and assign ClusterRole/ClusterRoleBinding resources to the Kiali Server. But in order to be able to do this, the Kiali Operator must itself be given permission to create those ClusterRole and ClusterRoleBinding resources. When you install the Kiali Operator via OLM, these permissions are automatically granted. However, if you installed the Kiali Operator with the [Operator Helm Chart](https://kiali.org/helm-charts/index.yaml), and if you did so with the `clusterRoleCreator` setting set to `false` then the Kiali Operator will not be given permission to create cluster roles. In that case, a Kiali CR that requests cluster-wide access (the default) cannot be reconciled. You will get an error similar to this:

```
The operator cannot support deployment.cluster_wide_access set to 'true'
because it does not have permissions to create ClusterRoles
```

For a restricted operator, set `spec.deployment.cluster_wide_access: false` and select the accessible namespaces with `spec.deployment.discovery_selectors.default`. The operator creates a Role and RoleBinding in each accessible namespace. If it cannot create the additional cluster-wide grant for Istio revision tag discovery, it logs a warning and continues. If you use revision tags, have a cluster administrator grant the Kiali Server service account `list` on `mutatingwebhookconfigurations.admissionregistration.k8s.io` at cluster scope. Without that permission, Kiali cannot associate namespaces with a control plane through its revision tag.

### Operator reconciliation fails with a 404 when the API server is behind a gateway

On some managed clusters, such as Gardener-based clusters (including SAP BTP Kyma), the Kiali Operator starts and watches Kiali CRs, but every reconciliation fails at the first Kubernetes API call made by its Ansible tasks. The Kiali CR status shows a failure with an error similar to this:

```
An unhandled exception occurred while running the lookup plugin 'kubernetes.core.k8s'.
Error was a <class 'kubernetes.dynamic.exceptions.NotFoundError'>, original message: 404
Reason: Not Found
HTTP response headers: HTTPHeaderDict({... 'Server': 'istio-envoy', ... 'Content-Length': '0'})
```

The existing Kiali Server keeps running, but the operator never updates it, so the server stays on the version that last reconciled successfully.

The 404 does not come from the Kubernetes API server. The operator's Ansible tasks reach the API through a local proxy on `localhost:8888` provided by the Ansible operator base image, and that proxy forwards requests without rewriting the `Host` header. On these clusters, `KUBERNETES_SERVICE_HOST` is set in every pod to the API server's external host name, which is served by a gateway that routes on the `Host` header and has no route for `localhost:8888`. The upstream fix is tracked in [operator-framework/ansible-operator-plugins#177](https://github.com/operator-framework/ansible-operator-plugins/pull/177).

Until that fix is available, set `KUBERNETES_SERVICE_HOST` on the operator to the in-cluster API server address. These clusters do not override the variable in a container that already defines it.

- If you installed the operator with the [Operator Helm Chart](https://kiali.org/helm-charts/index.yaml), set it with the chart's `env` value, so that it is kept across `helm upgrade`:

```yaml
env:
- name: KUBERNETES_SERVICE_HOST
  value: kubernetes.default.svc.cluster.local
```

- If you installed the operator via OLM, add the same variable under `spec.config.env` in the operator's Subscription.

The next reconciliation should succeed and update the Kiali Server.


### What values can be set in the Kiali CR?

A Kiali CR is used to tell the Kiali Operator how and where to install a Kiali Server in your cluster. You can install one or more Kiali Servers by creating
one Kiali CR for each Kiali Server you want the Operator to install and manage. Deleting a Kiali CR will uninstall its associted Kiali Server.

Most options are described in the pages of the [Installation]({{< relref "../Installation" >}}) and [Configuration]({{< relref "../Configuration" >}}) sections of the documentation.

If you cannot find some configuration, check the [Kiali CR Reference]({{< relref "../Configuration/kialis.kiali.io" >}}), which briefly describes all available options along with an example CR and all default values.
If you are using a specific version of the Operator prior to 1.46, the Kiali CR that is valid for that version can be found in the version tag within the github repository (e.g. Operator v1.25.0 supported [these Kiali CR settings](https://github.com/kiali/kiali-operator/blob/v1.25.0/deploy/kiali/kiali_cr.yaml)).

### How to configure some operator features at runtime {#operator-configuration}

{{% alert color="danger" %}}
First, read 
[Managing configuration of Helm installations in the Installation guide]({{< relref "../Installation/installation-guide/install-with-helm#managing-installation-config" >}}) to
check if that method works for your case.
{{% /alert %}}

Once the Kiali Operator is installed, you can change some of its configuration at runtime in order to utilize certain features that the Kiali Operator provides.
These features are configured via environment variables defined in the operator's deployment.

{{% alert color="warning" %}}
Only a user with admin permissions can configure these environment variables. You must make sure you know what you are doing before attempting to modify these environment variables.
Doing things incorrectly may break the Kiali Operator.
{{% /alert %}}

Perform the following steps to configure these features in the Kiali Operator:

1. Determine the namespace where your operator is located and store that namespace name in `$OPERATOR_NAMESPACE`. If you installed the operator via helm,
it may be `kiali-operator`. If you installed the operator via OLM, it may be `openshift-operators`. If you are not sure, you can perform a query to find it:

```
OPERATOR_NAMESPACE="$(kubectl get deployments --all-namespaces  | grep kiali-operator | cut -d ' ' -f 1)"
```

2. Determine the name of the environment variable you need to change in order to configure the feature you are interested in. Here is a list of currently supported environment variables you can set:

- `ALLOW_AD_HOC_KIALI_NAMESPACE`: must be `true` or `false`. If `true`, the operator will be allowed to install the Kiali Server in any namespace, regardless of which namespace the Kiali CR is created. If `false`, the operator will only install the Kiali Server in the same namespace where the Kiali CR is created - any attempt to do otherwise will cause the operator to abort the Kiali Server installation.
- `ALLOW_AD_HOC_KIALI_IMAGE`: must be `true` or `false`. If `true`, the operator will be allowed to install the Kiali Server with a custom container image as defined in the Kiali CR's `spec.deployment.image_name` and/or `spec.deployment.image_version`. If `false`, the operator will only install the Kiali Server with the default image. If a Kiali CR is created with `spec.deployment.image_name` or `spec.deployment.image_version` defined, the operator will abort the Kiali Server installation.
- `ALLOW_AD_HOC_CONTAINERS`: must be `true` or `false`. If `true`, the operator will be allowed to install additional containers and init containers into the Kiali pod as defined in the Kiali CR's `spec.deployment.additional_pod_containers_yaml` and `spec.deployment.additional_pod_init_containers_yaml`. If `false`, the operator will not allow any additional containers or init containers to be configured so if a Kiali CR is created with `spec.deployment.additional_pod_containers_yaml` or `spec.deployment.additional_pod_init_containers_yaml` defined, the operator will abort the Kiali Server installation.
- `ALLOW_SECURITY_CONTEXT_OVERRIDE`: must be `true` or `false`. If `true`, the operator will be allowed to install the Kiali Server container with a fully customizable securityContext as defined by the user in the Kial CR. If `false`, the operator will only allow the user to add settings to the securityContext; any attempt to override the default settings in the securityContext will be ignored.
- `ALLOW_ALL_ACCESSIBLE_NAMESPACES`: must be `true` or `false`. If `true`, the operator will allow the user to configure Kiali to access all namespaces in the cluster (i.e. will allow a Kiali CR to have `spec.deployment.cluster_wide_access` set to `true`). If `false`, all Kiali CRs must set `spec.deployment.cluster_wide_access` to `false`.
- `KIALI_CR_ALLOWED_NAMESPACES`: a comma-separated list of namespaces. The operator will only process Kiali and OSSMConsole CRs created in one of these namespaces; a CR created anywhere else fails reconciliation with an error in its status and nothing is installed. If this is not set (or is empty), only the operator's own namespace is approved (the secure default). The special value `**` approves all namespaces - only use this on clusters where solely trusted users can create CRs. Note that an explicit list replaces the default: include the operator's own namespace in the list to keep it approved. When installing the operator with the helm chart, this is configured with the `crAllowedNamespaces` chart value (the chart automatically approves the namespace of a Kiali CR it creates itself via `cr.create`/`cr.namespace`).
- `ANSIBLE_DEBUG_LOGS`: must be `true` or `false`. When `true`, turns on debug logging within the Operator SDK. For details, see the [docs here](https://sdk.operatorframework.io/docs/building-operators/ansible/development-tips/#viewing-the-ansible-logs).
- `ANSIBLE_VERBOSITY_KIALI_KIALI_IO`: Controls how verbose the operator logs are - the higher the value the more output is logged. For details, see the [docs here](https://sdk.operatorframework.io/docs/building-operators/ansible/reference/advanced_options/#ansible-verbosity).
- `ANSIBLE_CONFIG`: must be `/etc/ansible/ansible.cfg` or `/opt/ansible/ansible-profiler.cfg`. If set to `/opt/ansible/ansible-profiler.cfg` a profiler report will be dumped in the operator logs after each reconciliation run.
- `WATCHES_YAML`: must be either (a) `watches-os.yaml`, (b) `watches-os-ns.yaml`, (c) `watches-k8s.yaml` or (d) `watches-k8s-ns.yaml`. If the operator is running on OpenShift, this value must be either (a) or (b); likewise, if the operator is running on a non-OpenShift Kubernetes cluster, this value must be either (c) or (d). If you require the operator to automatically update the Kiali Server with access to new namespaces created in the cluster, set this value to one of the `-ns` files (e.g. `watches-os-ns.yaml` or `watches-k8s-ns.yaml`). This changes the default behavior of the operator such that it will watch for new namespaces getting created and will automatically set up the Kiali Server with the proper access to the new namespace (if such access is to be granted). This namespace watching is not necessary if `spec.deployment.cluster_wide_access` is set to `true` in the Kiali CR.

3. Store the name of the environment variable you want to change in `$ENV_NAME`:

```
ENV_NAME="ANSIBLE_CONFIG"
```
4. Store the new value of the environment variable in `$ENV_VALUE`:

```
ENV_VALUE="/opt/ansible/ansible-profiler.cfg"
```

5. The final step depends on how you installed the Kiali Operator:

{{% alert color="warning" %}}
The commands below assume you are using OpenShift, and as such use `oc`. If you are using a non-OpenShift Kubernetes environment, simply substitute all the `oc` references to `kubectl`.
{{% /alert %}}

- If you installed the operator via helm, simply set the environment variable on the operator deployment directly:

```
oc -n ${OPERATOR_NAMESPACE} set env deploy/kiali-operator "${ENV_NAME}=${ENV_VALUE}"
```

- If you installed the operator via OLM, you must set this environment variable within the operator's CSV and let OLM propagate the new environment variable value down to the operator deployment:

```
oc -n ${OPERATOR_NAMESPACE} patch $(oc -n ${OPERATOR_NAMESPACE} get csv -o name | grep kiali) --type=json -p "[{'op':'replace','path':"/spec/install/spec/deployments/0/spec/template/spec/containers/0/env/$(oc -n ${OPERATOR_NAMESPACE} get $(oc -n ${OPERATOR_NAMESPACE} get csv -o name | grep kiali) -o jsonpath='{.spec.install.spec.deployments[0].spec.template.spec.containers[0].env[*].name}' | tr ' ' '\n' | cat --number | grep ${ENV_NAME} | cut -f 1 | xargs echo -n | cat - <(echo "-1") | bc)/value",'value':"\"${ENV_VALUE}\""}]"
```


### How can I inject an Istio sidecar in the Kiali pod?

By default, Kiali will not have an [Istio sidecar](https://istio.io/latest/docs/setup/additional-setup/sidecar-injection/). If you wish to deploy the Kiali pod with a sidecar, you have to define the `sidecar.istio.io/inject=true` label in the `spec.deployment.pod_labels` setting in the Kiali CR. In addition, to ensure the sidecar and Kiali server containers start in the correct order, the Istio annotation `proxy.istio.io/config` should be defined in the `spec.deployment.pod_annotations` setting in the Kiali CR. For example:

```yaml
spec:
  deployment:
    pod_labels:
      sidecar.istio.io/inject: "true"
    pod_annotations:
      proxy.istio.io/config: '{ "holdApplicationUntilProxyStarts": true }'
```

If you are utilizing CNI in your Istio environment (for example, on OpenShift), Istio will not allow sidecars to work when injected in pods deployed in the control plane namespace, e.g. `istio-system`. [(1)](https://istio.io/v1.10/docs/setup/additional-setup/cni/#identifying-pods-requiring-traffic-redirection) [(2)](https://github.com/istio/istio/issues/34560) [(3)](https://preliminary.istio.io/latest/docs/ops/diagnostic-tools/cni/#diagnose-pod-start-up-failure). In this case, you must deploy Kiali in its own separate namespace. On OpenShift, you can do this using the following instructions.

Determine what namespace you want to install Kiali and create it. Give the proper permissions to Kiali. Create the necessary NetworkAttachmentDefinition. Finally, create the Kiali CR that will tell the operator to install Kiali in this new namespace, making sure to add the proper sidecar injection label as explained earlier.

```
NAMESPACE="kialins"

oc create namespace ${NAMESPACE}

oc adm policy add-scc-to-group privileged system:serviceaccounts:${NAMESPACE}

cat <<EOM | oc apply -f -
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: istio-cni
  namespace: ${NAMESPACE}
EOM

cat <<EOM | oc apply -f -
apiVersion: kiali.io/v1alpha1
kind: Kiali
metadata:
  name: kiali
  namespace: ${NAMESPACE}
spec:
  auth:
    strategy: anonymous
  deployment:
    pod_labels:
      sidecar.istio.io/inject: "true"
EOM
```

After the operator installs Kiali, confirm you have two containers in your pod. This indicates your Kiali pod has its proxy sidecar successfully injected.

```
$ oc get pods -n ${NAMESPACE}
NAME                    READY   STATUS    RESTARTS   AGE
kiali-56bbfd644-nkhlw   2/2     Running   0          43s
```

### How can I specify a container image digest hash when installing Kiali Server and Kiali Operator?

To tell the operator to install a specific container image using a digest hash, you must use the `deployment.image_digest` setting in conjunction with the `deployment.image_version` setting. `deployment.image_version` is simply the digest hash code and `deployment.image_digest` is the type of digest (most likely you want to set this value to `sha256`). So for example, in your Kiali CR you will want something like this:

```yaml
spec:
  deployment:
    image_version: 63fdb9a9a1aa8fea00015c32cd6dbb63166046ddd087762d0fb53a04611e896d
    image_digest: sha256
```

Leaving `deployment.image_digest` unset or setting it to an empty string will tell the operator to assume the `deployment.image_version` is a tag.

For those that opt not to use the operator to install the server but instead use the server helm chart, the same `deployment.image_version` and `deployment.image_digest` values are supported by the Kiali server helm chart.

As for the operator itself, when installing the operator using its helm chart, the values `image.tag` and `image.digest` are used in the same manner as the `deployment.image_version` and `deployment.image_digest` as explained above. So if you wish to install the operator using a container image digest hash, you will want to use the `image.tag` and `image.digest` in a similar way:

```
helm install --set image.tag=7336eb77199a4d737435a8bf395e1666b7085cc7f0ad8b4cf9456b7649b7d6ad --set image.digest=sha256 ...and the rest of the helm install options...
```

### How can I use a CSI Driver to expose a custom secret to the Kiali Server?
You first must already have a [CSI driver and provider installed](https://secrets-store-csi-driver.sigs.k8s.io/introduction) 
in your cluster and a valid [SecretProviderClass](https://secrets-store-csi-driver.sigs.k8s.io/concepts.html?#secretproviderclass) deployed in the namespace where Kiali is installed. 

To mount a secret exposed by the CSI Driver, you can use the [custom_secret](https://kiali.io/docs/configuration/kialis.kiali.io/#.spec.deployment.custom_secrets) configuration 
to supply the [CSI volume source](https://kubernetes.io/docs/reference/kubernetes-api/config-and-storage-resources/volume/#Volume) on the pod. The [Kiali CR reference docs](https://kiali.io/docs/configuration/kialis.kiali.io/#example-cr) have an example. 
The Kiali Operator or server helm chart will automatically expose the secret as a volume mount into the container at the specified mount location.

Although Kiali retrieves the secret over the Kubernetes API, [mounting the secret](https://secrets-store-csi-driver.sigs.k8s.io/topics/sync-as-kubernetes-secret) is required for the CSI Driver to create the backing Kubernetes secret. 
Note that the [`custom_secrets` `optional` flag](https://kiali.io/docs/configuration/kialis.kiali.io/#.spec.deployment.custom_secrets[*].optional) is ignored when mounting secrets from the CSI provider. The secrets are required to exist - then cannot be optional.

### How can I use a secret to pass external service credentials to the Kiali Server?

You can use secrets to store the credentials that Kiali must use to authenticate to external services such as Prometheus. How you configure Kiali is dependent upon whether you install the Kiali Server using the Kiali Operator or the Kiali Server Helm Chart.

**When Using Kiali Operator**

If you are installing using the Kiali Operator, simply set the credential setting to `secret:<secretName>:<secretKey>`. For details, see the [Kiali CR reference docs](https://kiali.io/docs/configuration/kialis.kiali.io/#.spec.external_services).

For example, here is how you can set the bearer token that Kiali will use to authenticate with the Prometheus server.

1. Create a secret with the token.
```
kubectl -n istio-system create secret generic my-secret --from-literal=my-cred=abc123
```
2. Edit the Kiali CR and specify the `token` field with the value `secret:my-secret:my-cred` and specify the type as `bearer` to indicate that authentication will be done with a bearer token.
```yaml
spec:
  external_services:
    prometheus:
      auth:
        type: bearer
        token: secret:my-secret:my-cred
```
At this point, the Kiali Server will soon restart and be reconfigured to authenticate to Prometheus with the given token.

If the secret contains a password, as opposed to a token, set `type` to `basic` to indicate that Kiali should authenticate using `basic` authentication using the given username and password you specify in the configuration:
```yaml
spec:
  external_services:
    prometheus:
      auth:
        type: basic
        username: my-user-name
        password: secret:my-secret:my-cred
```

For certificate-based authentication (e.g., mTLS to ACM Observability Service), reference certificate files from a secret containing TLS certificates:
```yaml
spec:
  external_services:
    prometheus:
      auth:
        type: none  # No bearer token, just mTLS
        cert_file: secret:acm-certs:tls.crt
        key_file: secret:acm-certs:tls.key
```

Note that you can share a secret across multiple external services if they use the same credentials, or you can create multiple secrets if you need to use different credentials for the different external services.

The `secret:` pattern works for both simple credential values (tokens, passwords, usernames) and file-based credentials (certificates and keys). For certificate files, the secret key name (e.g., `tls.crt`, `tls.key`) will be preserved when mounted.

For OAuth2 `client_credentials` authentication, store the `client_secret` in a Kubernetes secret and reference it:

```bash
kubectl create secret generic my-oauth2-secret \
  --from-literal=client_secret=my-actual-secret \
  -n istio-system
```

```yaml
spec:
  external_services:
    prometheus:
      auth:
        type: "oauth2"
        oauth2:
          client_id: "my-client-id"
          client_secret: "secret:my-oauth2-secret:client_secret"
          token_url: "https://idp.example.com/token"
```

The same `secret:` pattern applies to `oauth2.client_secret` for all external services (prometheus, grafana, tracing, perses, custom_dashboards.prometheus).

{{% alert color="info" %}}
**Note about CA certificates**: To configure custom CA certificates that Kiali should trust when connecting to external services over HTTPS, see the [TLS Configuration]({{< relref "../Configuration/external-services/tls-configuration" >}}) page. CA certificates are configured globally via a ConfigMap, not per-service.
{{% /alert %}}

You can use secrets as explained above for the following fields in the Kiali CR:
* `spec.external_services.grafana.auth.cert_file`
* `spec.external_services.grafana.auth.key_file`
* `spec.external_services.grafana.auth.oauth2.client_secret`
* `spec.external_services.grafana.auth.password`
* `spec.external_services.grafana.auth.token`
* `spec.external_services.grafana.auth.username`
* `spec.external_services.perses.auth.cert_file`
* `spec.external_services.perses.auth.key_file`
* `spec.external_services.perses.auth.oauth2.client_secret`
* `spec.external_services.perses.auth.password`
* `spec.external_services.perses.auth.username`
* `spec.external_services.prometheus.auth.cert_file`
* `spec.external_services.prometheus.auth.key_file`
* `spec.external_services.prometheus.auth.oauth2.client_secret`
* `spec.external_services.prometheus.auth.password`
* `spec.external_services.prometheus.auth.token`
* `spec.external_services.prometheus.auth.username`
* `spec.external_services.tracing.auth.cert_file`
* `spec.external_services.tracing.auth.key_file`
* `spec.external_services.tracing.auth.oauth2.client_secret`
* `spec.external_services.tracing.auth.password`
* `spec.external_services.tracing.auth.token`
* `spec.external_services.tracing.auth.username`
* `spec.external_services.custom_dashboards.prometheus.auth.cert_file`
* `spec.external_services.custom_dashboards.prometheus.auth.key_file`
* `spec.external_services.custom_dashboards.prometheus.auth.oauth2.client_secret`
* `spec.external_services.custom_dashboards.prometheus.auth.password`
* `spec.external_services.custom_dashboards.prometheus.auth.token`
* `spec.external_services.custom_dashboards.prometheus.auth.username`
* `spec.login_token.signing_key`

**When Using Kiali Server Helm Chart**

The Kiali Server Helm Chart supports the same `secret:<secretName>:<secretKey>` syntax as the Kiali Operator. The Helm chart automatically detects when you use this pattern and mounts the referenced secret into the Kiali pod.

For example, to configure Prometheus authentication using a secret:

1. Create a secret with your credentials:
```
kubectl -n istio-system create secret generic my-prometheus-creds --from-literal=password=abc123xyz789
```

2. Create a Helm values file that references the secret using the `secret:` pattern:

```yaml
external_services:
  prometheus:
    auth:
      type: basic
      username: my-user
      password: "secret:my-prometheus-creds:password"
```

3. Install with the Kiali Server Helm Chart using that values file. For example, to install in the istio-system namespace:
```
helm install -f my-values.yaml -n istio-system kiali-server kiali/kiali-server
```

The Helm chart will automatically mount the secret and configure Kiali to read the credentials from the mounted file. When you start the Kiali Server, you should see a debug message in its logs that says:
```
Credential file path configured: [/kiali-override-secrets/prometheus-password/value.txt]
```

NOTE: You must have [enabled logging at the debug level](https://kiali.io/docs/configuration/kialis.kiali.io/#.spec.deployment.logger.log_level) to see the above message in the logs.

For certificate-based authentication, use the same `secret:` pattern:
```yaml
external_services:
  prometheus:
    auth:
      type: none
      cert_file: "secret:my-tls-certs:tls.crt"
      key_file: "secret:my-tls-certs:tls.key"
```

For certificate files, the secret key name (e.g., `tls.crt`, `tls.key`) is preserved in the mounted file path.

{{% alert color="info" %}}
**Service Enabled Conditions**: For Prometheus, Grafana, Tracing, Perses, and Custom Dashboards services, credentials are only auto-mounted when the respective service is enabled (e.g., `external_services.prometheus.enabled=true`, `external_services.grafana.enabled=true`, `external_services.custom_dashboards.enabled=true`).
{{% /alert %}}

{{% alert color="info" %}}
**Note about CA certificates**: To configure custom CA certificates for server verification, see the [TLS Configuration]({{< relref "../Configuration/external-services/tls-configuration" >}}) page. CA certificates are configured globally via a ConfigMap named `<instance-name>-cabundle`, not per-service via secrets.
{{% /alert %}}

### How does Kiali handle automatic credential rotation?

Kiali supports automatic credential rotation without requiring a pod restart. This applies to all secret-backed credentials including tokens, passwords, usernames, and certificate files.

**How it works:**

1. **Kubernetes Secret Update**: When an external system (cert-manager, ACM, OpenShift service CA, etc.) updates a Kubernetes secret, Kubernetes automatically updates the mounted files in the Kiali pod within approximately 60 seconds.

2. **Read-on-Use Pattern**: Kiali reads credentials from the mounted files each time they are needed, not just at startup. This means updated credentials are automatically picked up.

3. **No Pod Restart**: Because credentials are read dynamically, there's no need to restart the Kiali pod when secrets are rotated.

**Timing expectations:**

When a secret or ConfigMap is updated in Kubernetes, there are two phases before Kiali uses the new values:

1. **Kubernetes volume sync** (0-60 seconds): The kubelet periodically syncs mounted secrets and ConfigMaps to the pod's filesystem. By default, this happens every 60 seconds (controlled by the kubelet's `syncFrequency` setting). In the worst case, you may wait up to 60 seconds for the files to be updated on disk.

2. **Kiali file detection** (near-instant): Once Kubernetes updates the files, Kiali's filesystem watcher (fsnotify) detects the change immediately and reloads the credentials.

In practice, expect credential updates to take effect within **0-90 seconds** after updating the secret, depending on where you are in the kubelet's sync cycle. If your cluster administrator has configured a different `syncFrequency`, adjust expectations accordingly.

**Which credentials support auto-rotation:**

All credentials mounted from secrets support automatic rotation:
- Tokens (`auth.token`)
- Passwords (`auth.password`)
- Usernames (`auth.username`)
- Client certificates (`auth.cert_file`)
- Client private keys (`auth.key_file`)
- OAuth2 client secrets (`auth.oauth2.client_secret`)
- Login token signing key (`login_token.signing_key`)

{{% alert color="info" %}}
Custom CA bundles are configured via the `kiali-cabundle` ConfigMap (either the global `additional-ca-bundle.pem` key or a component-specific key such as `openid-server-ca.crt`). See the [TLS Configuration]({{< relref "../Configuration/external-services/tls-configuration" >}}) page for details. The deprecated per-service `auth.ca_file` setting is ignored. To rotate CA certificates, update the ConfigMap content and Kubernetes will refresh the projected volume automatically.
{{% /alert %}}

**Note**: Credentials specified as literal values in the Kiali CR (not using the `secret:` pattern) are loaded at startup and do not support automatic rotation.
