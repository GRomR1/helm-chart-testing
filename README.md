# Testing helm-charts with ct

## Linting

```
❯ ct lint  --debug --chart-dirs=./mychart --validate-maintainers=false  --target-branch=main --remote=origin --print-config --charts=mychart
Linting charts...
Version increment checking disabled.
------------------------------------------------------------------------------------------------------------------------
 Configuration
------------------------------------------------------------------------------------------------------------------------
Remote: origin
TargetBranch: main
Since: HEAD
BuildId:
LintConf: /opt/homebrew/etc/ct/lintconf.yaml
ChartYamlSchema: /opt/homebrew/etc/ct/chart_schema.yaml
ValidateMaintainers: false
ValidateChartSchema: true
ValidateYaml: true
AdditionalCommands: []
CheckVersionIncrement: false
ProcessAllCharts: false
Charts: [.]
ChartRepos: []
ChartDirs: [.]
ExcludedCharts: []
HelmExtraArgs:
HelmRepoExtraArgs: []
HelmDependencyExtraArgs: []
Debug: true
Upgrade: false
SkipMissingValues: false
Namespace:
ReleaseLabel:
ExcludeDeprecated: false
KubectlTimeout: 30s
------------------------------------------------------------------------------------------------------------------------
>>> helm version --short

------------------------------------------------------------------------------------------------------------------------
 Charts to be processed:
------------------------------------------------------------------------------------------------------------------------
 mychart => (version: "0.1.1", path: ".")
------------------------------------------------------------------------------------------------------------------------

>>> helm dependency build .
Linting chart 'mychart => (version: "0.1.1", path: ".")'
>>> yamale --schema /opt/homebrew/etc/ct/chart_schema.yaml Chart.yaml
Validating ./helm-chart-testing/Chart.yaml...
Validation success! 👍
>>> yamllint --config-file /opt/homebrew/etc/ct/lintconf.yaml Chart.yaml
>>> yamllint --config-file /opt/homebrew/etc/ct/lintconf.yaml values.yaml
>>> helm lint .
==> Linting .
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
------------------------------------------------------------------------------------------------------------------------
 ✔︎ mychart => (version: "0.1.1", path: ".")
------------------------------------------------------------------------------------------------------------------------
All charts linted successfully
```

## Lint and Install

```
❯ ct lint-and-install  --debug --chart-dirs=./mychart --validate-maintainers=false  --target-branch=main --remote=origin --print-config --charts=mychart
Linting and installing charts...
Version increment checking disabled.
------------------------------------------------------------------------------------------------------------------------
 Configuration
------------------------------------------------------------------------------------------------------------------------
Remote: origin
TargetBranch: main
Since: HEAD
BuildId:
LintConf: /opt/homebrew/etc/ct/lintconf.yaml
ChartYamlSchema: /opt/homebrew/etc/ct/chart_schema.yaml
ValidateMaintainers: false
ValidateChartSchema: true
ValidateYaml: true
AdditionalCommands: []
CheckVersionIncrement: false
ProcessAllCharts: false
Charts: [mychart]
ChartRepos: []
ChartDirs: [./mychart]
ExcludedCharts: []
HelmExtraArgs:
HelmRepoExtraArgs: []
HelmDependencyExtraArgs: []
Debug: true
Upgrade: false
SkipMissingValues: false
Namespace:
ReleaseLabel: app.kubernetes.io/instance
ExcludeDeprecated: false
KubectlTimeout: 30s
------------------------------------------------------------------------------------------------------------------------
>>> helm version --short

------------------------------------------------------------------------------------------------------------------------
 Charts to be processed:
------------------------------------------------------------------------------------------------------------------------
 mychart => (version: "0.1.1", path: "mychart")
------------------------------------------------------------------------------------------------------------------------

>>> helm dependency build mychart
Linting chart 'mychart => (version: "0.1.1", path: "mychart")'
>>> yamale --schema /opt/homebrew/etc/ct/chart_schema.yaml mychart/Chart.yaml
Validating ./helm-chart-testing/mychart/Chart.yaml...
Validation success! 👍
>>> yamllint --config-file /opt/homebrew/etc/ct/lintconf.yaml mychart/Chart.yaml
>>> yamllint --config-file /opt/homebrew/etc/ct/lintconf.yaml mychart/values.yaml
>>> helm lint mychart
==> Linting mychart
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
Installing chart 'mychart => (version: "0.1.1", path: "mychart")'...
Creating namespace 'mychart-nmtdhi36ex'...
>>> kubectl --request-timeout=30s create namespace mychart-nmtdhi36ex
namespace/mychart-nmtdhi36ex created
>>> helm install mychart-nmtdhi36ex mychart --namespace mychart-nmtdhi36ex --wait
NAME: mychart-nmtdhi36ex
LAST DEPLOYED: Mon Aug  8 17:33:54 2022
NAMESPACE: mychart-nmtdhi36ex
STATUS: deployed
REVISION: 1
NOTES:
Release "mychart-nmtdhi36ex" in "mychart-nmtdhi36ex" has installed.
>>> kubectl --request-timeout=30s get deployments --namespace mychart-nmtdhi36ex --selector  --output jsonpath={.items[*].metadata.name}
>>> kubectl --request-timeout=30s rollout status deployment mychart-nmtdhi36ex --namespace mychart-nmtdhi36ex
deployment "mychart-nmtdhi36ex" successfully rolled out
>>> kubectl --request-timeout=30s get deployment mychart-nmtdhi36ex --namespace mychart-nmtdhi36ex --output jsonpath={.status.unavailableReplicas}
>>> helm test mychart-nmtdhi36ex --namespace mychart-nmtdhi36ex
NAME: mychart-nmtdhi36ex
LAST DEPLOYED: Mon Aug  8 17:33:54 2022
NAMESPACE: mychart-nmtdhi36ex
STATUS: deployed
REVISION: 1
TEST SUITE:     mychart-nmtdhi36ex-test-connection
Last Started:   Mon Aug  8 17:33:58 2022
Last Completed: Mon Aug  8 17:34:02 2022
Phase:          Succeeded
NOTES:
Release "mychart-nmtdhi36ex" in "mychart-nmtdhi36ex" has installed.
========================================================================================================================
........................................................................................................................
==> Events of namespace mychart-nmtdhi36ex
........................................................................................................................
>>> kubectl --request-timeout=30s get events --output wide --namespace mychart-nmtdhi36ex
LAST SEEN   TYPE     REASON              OBJECT                                     SUBOBJECT                SOURCE                        MESSAGE                                                                                              FIRST SEEN   COUNT   NAME
8s          Normal   Scheduled           pod/mychart-nmtdhi36ex-7fbf94bf68-5l7wq                             default-scheduler             Successfully assigned mychart-nmtdhi36ex/mychart-nmtdhi36ex-7fbf94bf68-5l7wq to kind-control-plane   8s           1       mychart-nmtdhi36ex-7fbf94bf68-5l7wq.170965394ea41e3b
8s          Normal   Pulling             pod/mychart-nmtdhi36ex-7fbf94bf68-5l7wq    spec.containers{nginx}   kubelet, kind-control-plane   Pulling image "nginx:latest"                                                                         8s           1       mychart-nmtdhi36ex-7fbf94bf68-5l7wq.170965396796966e
6s          Normal   Pulled              pod/mychart-nmtdhi36ex-7fbf94bf68-5l7wq    spec.containers{nginx}   kubelet, kind-control-plane   Successfully pulled image "nginx:latest" in 1.400907042s                                             6s           1       mychart-nmtdhi36ex-7fbf94bf68-5l7wq.17096539bb170bce
6s          Normal   Created             pod/mychart-nmtdhi36ex-7fbf94bf68-5l7wq    spec.containers{nginx}   kubelet, kind-control-plane   Created container nginx                                                                              6s           1       mychart-nmtdhi36ex-7fbf94bf68-5l7wq.17096539bbd5ee57
6s          Normal   Started             pod/mychart-nmtdhi36ex-7fbf94bf68-5l7wq    spec.containers{nginx}   kubelet, kind-control-plane   Started container nginx                                                                              6s           1       mychart-nmtdhi36ex-7fbf94bf68-5l7wq.17096539bffa39b9
8s          Normal   SuccessfulCreate    replicaset/mychart-nmtdhi36ex-7fbf94bf68                            replicaset-controller         Created pod: mychart-nmtdhi36ex-7fbf94bf68-5l7wq                                                     8s           1       mychart-nmtdhi36ex-7fbf94bf68.170965394e1d3fdd
4s          Normal   Scheduled           pod/mychart-nmtdhi36ex-test-connection                              default-scheduler             Successfully assigned mychart-nmtdhi36ex/mychart-nmtdhi36ex-test-connection to kind-control-plane    4s           1       mychart-nmtdhi36ex-test-connection.1709653a4da00901
3s          Normal   Pulling             pod/mychart-nmtdhi36ex-test-connection     spec.containers{wget}    kubelet, kind-control-plane   Pulling image "busybox"                                                                              3s           1       mychart-nmtdhi36ex-test-connection.1709653a6567eef5
2s          Normal   Pulled              pod/mychart-nmtdhi36ex-test-connection     spec.containers{wget}    kubelet, kind-control-plane   Successfully pulled image "busybox" in 1.196012834s                                                  2s           1       mychart-nmtdhi36ex-test-connection.1709653aacb2293a
2s          Normal   Created             pod/mychart-nmtdhi36ex-test-connection     spec.containers{wget}    kubelet, kind-control-plane   Created container wget                                                                               2s           1       mychart-nmtdhi36ex-test-connection.1709653aad601169
2s          Normal   Started             pod/mychart-nmtdhi36ex-test-connection     spec.containers{wget}    kubelet, kind-control-plane   Started container wget                                                                               2s           1       mychart-nmtdhi36ex-test-connection.1709653ab2984d18
8s          Normal   ScalingReplicaSet   deployment/mychart-nmtdhi36ex                                       deployment-controller         Scaled up replica set mychart-nmtdhi36ex-7fbf94bf68 to 1                                             8s           1       mychart-nmtdhi36ex.170965394d440365
........................................................................................................................
<== Events of namespace mychart-nmtdhi36ex
........................................................................................................................
>>> kubectl --request-timeout=30s get pods --no-headers --namespace mychart-nmtdhi36ex --selector  --output jsonpath={.items[*].metadata.name}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
==> Description of pod mychart-nmtdhi36ex-7fbf94bf68-5l7wq
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
>>> kubectl --request-timeout=30s describe pod mychart-nmtdhi36ex-7fbf94bf68-5l7wq --namespace mychart-nmtdhi36ex
Name:         mychart-nmtdhi36ex-7fbf94bf68-5l7wq
Namespace:    mychart-nmtdhi36ex
Priority:     0
Node:         kind-control-plane/172.18.0.2
Start Time:   Mon, 08 Aug 2022 17:33:54 +0300
Labels:       app.kubernetes.io/instance=mychart-nmtdhi36ex
              app.kubernetes.io/managed-by=Helm
              app.kubernetes.io/name=mychart
              app.kubernetes.io/version=1.0.0
              helm.sh/chart=mychart-0.1.1
              pod-template-hash=7fbf94bf68
Annotations:  <none>
Status:       Running
IP:           10.244.0.23
IPs:
  IP:           10.244.0.23
Controlled By:  ReplicaSet/mychart-nmtdhi36ex-7fbf94bf68
Containers:
  nginx:
    Container ID:   containerd://0973aac997e3bf29c710c8790cc1b41b8fe775c33f92af27c12e827bf64aeb9f
    Image:          nginx:latest
    Image ID:       docker.io/library/nginx@sha256:ecc068890de55a75f1a32cc8063e79f90f0b043d70c5fcf28f1713395a4b3d49
    Port:           80/TCP
    Host Port:      0/TCP
    State:          Running
      Started:      Mon, 08 Aug 2022 17:33:56 +0300
    Ready:          True
    Restart Count:  0
    Requests:
      cpu:        10m
      memory:     100Mi
    Environment:  <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-r82kg (ro)
Conditions:
  Type              Status
  Initialized       True
  Ready             True
  ContainersReady   True
  PodScheduled      True
Volumes:
  kube-api-access-r82kg:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    ConfigMapOptional:       <nil>
    DownwardAPI:             true
QoS Class:                   Burstable
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  8s    default-scheduler  Successfully assigned mychart-nmtdhi36ex/mychart-nmtdhi36ex-7fbf94bf68-5l7wq to kind-control-plane
  Normal  Pulling    8s    kubelet            Pulling image "nginx:latest"
  Normal  Pulled     6s    kubelet            Successfully pulled image "nginx:latest" in 1.400907042s
  Normal  Created    6s    kubelet            Created container nginx
  Normal  Started    6s    kubelet            Started container nginx
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
<== Description of pod mychart-nmtdhi36ex-7fbf94bf68-5l7wq
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
>>> kubectl --request-timeout=30s get pods mychart-nmtdhi36ex-7fbf94bf68-5l7wq --no-headers --namespace mychart-nmtdhi36ex --output jsonpath={.spec.initContainers[*].name}
>>> kubectl --request-timeout=30s get pods mychart-nmtdhi36ex-7fbf94bf68-5l7wq --no-headers --namespace mychart-nmtdhi36ex --output jsonpath={.spec.containers[*].name}
------------------------------------------------------------------------------------------------------------------------
==> Logs of container mychart-nmtdhi36ex-7fbf94bf68-5l7wq
------------------------------------------------------------------------------------------------------------------------
>>> kubectl --request-timeout=30s logs mychart-nmtdhi36ex-7fbf94bf68-5l7wq --namespace mychart-nmtdhi36ex --container nginx
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
/docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/default.conf
10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
/docker-entrypoint.sh: Configuration complete; ready for start up
2022/08/08 14:33:56 [notice] 1#1: using the "epoll" event method
2022/08/08 14:33:56 [notice] 1#1: nginx/1.23.1
2022/08/08 14:33:56 [notice] 1#1: built by gcc 10.2.1 20210110 (Debian 10.2.1-6)
2022/08/08 14:33:56 [notice] 1#1: OS: Linux 5.10.104-linuxkit
2022/08/08 14:33:56 [notice] 1#1: getrlimit(RLIMIT_NOFILE): 1048576:1048576
2022/08/08 14:33:56 [notice] 1#1: start worker processes
2022/08/08 14:33:56 [notice] 1#1: start worker process 34
2022/08/08 14:33:56 [notice] 1#1: start worker process 35
2022/08/08 14:33:56 [notice] 1#1: start worker process 36
2022/08/08 14:33:56 [notice] 1#1: start worker process 37
10.244.0.24 - - [08/Aug/2022:14:34:00 +0000] "GET / HTTP/1.1" 200 615 "-" "Wget" "-"
------------------------------------------------------------------------------------------------------------------------
<== Logs of container mychart-nmtdhi36ex-7fbf94bf68-5l7wq
------------------------------------------------------------------------------------------------------------------------
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
==> Description of pod mychart-nmtdhi36ex-test-connection
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
>>> kubectl --request-timeout=30s describe pod mychart-nmtdhi36ex-test-connection --namespace mychart-nmtdhi36ex
Name:         mychart-nmtdhi36ex-test-connection
Namespace:    mychart-nmtdhi36ex
Priority:     0
Node:         kind-control-plane/172.18.0.2
Start Time:   Mon, 08 Aug 2022 17:33:58 +0300
Labels:       app.kubernetes.io/instance=mychart-nmtdhi36ex
              app.kubernetes.io/managed-by=Helm
              app.kubernetes.io/name=mychart
              app.kubernetes.io/version=1.0.0
              helm.sh/chart=mychart-0.1.1
Annotations:  helm.sh/hook: test-success
Status:       Succeeded
IP:           10.244.0.24
IPs:
  IP:  10.244.0.24
Containers:
  wget:
    Container ID:  containerd://da133b8378d2124187c67f40e9dadf3ac6b57df7e491f74d8912e9c561fcf7b9
    Image:         busybox
    Image ID:      docker.io/library/busybox@sha256:ef320ff10026a50cf5f0213d35537ce0041ac1d96e9b7800bafd8bc9eff6c693
    Port:          <none>
    Host Port:     <none>
    Command:
      wget
    Args:
      mychart-nmtdhi36ex:80
    State:          Terminated
      Reason:       Completed
      Exit Code:    0
      Started:      Mon, 08 Aug 2022 17:34:00 +0300
      Finished:     Mon, 08 Aug 2022 17:34:00 +0300
    Ready:          False
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-gjgw4 (ro)
Conditions:
  Type              Status
  Initialized       True
  Ready             False
  ContainersReady   False
  PodScheduled      True
Volumes:
  kube-api-access-gjgw4:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    ConfigMapOptional:       <nil>
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  4s    default-scheduler  Successfully assigned mychart-nmtdhi36ex/mychart-nmtdhi36ex-test-connection to kind-control-plane
  Normal  Pulling    3s    kubelet            Pulling image "busybox"
  Normal  Pulled     2s    kubelet            Successfully pulled image "busybox" in 1.196012834s
  Normal  Created    2s    kubelet            Created container wget
  Normal  Started    2s    kubelet            Started container wget
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
<== Description of pod mychart-nmtdhi36ex-test-connection
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
>>> kubectl --request-timeout=30s get pods mychart-nmtdhi36ex-test-connection --no-headers --namespace mychart-nmtdhi36ex --output jsonpath={.spec.initContainers[*].name}
>>> kubectl --request-timeout=30s get pods mychart-nmtdhi36ex-test-connection --no-headers --namespace mychart-nmtdhi36ex --output jsonpath={.spec.containers[*].name}
------------------------------------------------------------------------------------------------------------------------
==> Logs of container mychart-nmtdhi36ex-test-connection
------------------------------------------------------------------------------------------------------------------------
>>> kubectl --request-timeout=30s logs mychart-nmtdhi36ex-test-connection --namespace mychart-nmtdhi36ex --container wget
Connecting to mychart-nmtdhi36ex:80 (10.96.88.14:80)
saving to 'index.html'
index.html           100% |********************************|   615  0:00:00 ETA
'index.html' saved
------------------------------------------------------------------------------------------------------------------------
<== Logs of container mychart-nmtdhi36ex-test-connection
------------------------------------------------------------------------------------------------------------------------
========================================================================================================================
Deleting release 'mychart-nmtdhi36ex'...
>>> helm uninstall mychart-nmtdhi36ex --namespace mychart-nmtdhi36ex
release "mychart-nmtdhi36ex" uninstalled
Deleting namespace 'mychart-nmtdhi36ex'...
>>> kubectl --request-timeout=30s delete namespace mychart-nmtdhi36ex --timeout 180s
namespace "mychart-nmtdhi36ex" deleted
>>> kubectl --request-timeout=30s get namespace mychart-nmtdhi36ex
Namespace 'mychart-nmtdhi36ex' terminated.
------------------------------------------------------------------------------------------------------------------------
 ✔︎ mychart => (version: "0.1.1", path: "mychart")
------------------------------------------------------------------------------------------------------------------------
All charts linted and installed successfully
```


# Using unit-test

URL: 
- https://github.com/quintush/helm-unittest
- https://blog.ediri.io/how-to-unit-test-your-helm-charts#heading-the-template-file-to-test

## Install
```
❯ helm plugin install https://github.com/quintush/helm-unittest
```


```
❯ helm unittest -u  ./mychart --helm3

### Chart [ mychart ] mychart

 PASS  test nginx deployment	mychart/tests/deployment_test.yaml

Charts:      1 passed, 1 total
Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshot:    0 passed, 0 total
Time:        7.553875ms
```

# Using OPA

URL:
- https://levaminov.ru/v2FJJF1UrSx
- https://github.com/open-policy-agent/conftest/tree/master/examples/kubernetes
- https://github.com/open-policy-agent/conftest

```
❯ conftest test mychart.yaml
FAIL - mychart.yaml - main - Found deployment release-name-mychart but deployments are not allowed
FAIL - mychart.yaml - main - Containers must not run as root
FAIL - mychart.yaml - main - Containers must not run as root in Deployment release-name-mychart
FAIL - mychart.yaml - main - Containers must provide app label for pod selectors
FAIL - mychart.yaml - main - Deployment release-name-mychart must provide app/release labels for pod selectors
FAIL - mychart.yaml - main - release-name-mychart must include Kubernetes recommended labels: https://kubernetes.io/docs/concepts/overview/working-with-objects/common-labels/#labels
```
