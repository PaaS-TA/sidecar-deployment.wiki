## kind
### kube-proxy issue
Sidecar에 세팅되있는 kind를 배포 시 일부 환경에서 kube-proxy가 정상적으로 배포가 되지 않는 경우가 발생합니다.
- kube-proxy 에러 확인방법
```
## kube-system의 POD 목록 확인
$ kubectl get pods -n kube-system
NAME                                         READY   STATUS             RESTARTS   AGE
coredns-74ff55c5b-fxc4w                      0/1     Pending            0          48m
coredns-74ff55c5b-rc4b8                      0/1     Pending            0          48m
etcd-kind-control-plane                      1/1     Running            0          48m
kindnet-528vj                                0/1     CrashLoopBackOff   9          48m
kube-apiserver-kind-control-plane            1/1     Running            0          48m
kube-controller-manager-kind-control-plane   1/1     Running            0          48m
kube-proxy-c67gv                             0/1     CrashLoopBackOff   14         48m
kube-scheduler-kind-control-plane            1/1     Running            0          48m


## kube-proxy의 에러 확인
$ kubectl logs -n kube-system kube-proxy-c67gv
I0105 05:25:14.990972       1 node.go:172] Successfully retrieved node IP: 172.18.0.2
I0105 05:25:14.991045       1 server_others.go:142] kube-proxy node IP is an IPv4 address (172.18.0.2), assume IPv4 operation
I0105 05:25:15.011817       1 server_others.go:185] Using iptables Proxier.
I0105 05:25:15.013778       1 server.go:650] Version: v1.20.2
I0105 05:25:15.014363       1 conntrack.go:100] Set sysctl 'net/netfilter/nf_conntrack_max' to 131072
F0105 05:25:15.014397       1 server.go:495] open /proc/sys/net/netfilter/nf_conntrack_max: permission denied
```

- nf_conntrack_max 수동 설정
```
## kind 클러스터 삭제 
$ kind delete cluster
Deleting cluster "kind" ...

## nf_conntrack_max 설정 
$ sudo sysctl net/netfilter/nf_conntrack_max=131072
net.netfilter.nf_conntrack_max = 131072
```

- kind 클러스터 생성
```
## kind 클러스터 생성
$ kind create cluster --config=./deploy/kind/cluster.yml --image kindest/node:v1.20.2
Creating cluster "kind" ...
 ✓ Ensuring node image (kindest/node:v1.20.2) 🖼
 ✓ Preparing nodes 📦  
 ✓ Writing configuration 📜 
 ✓ Starting control-plane 🕹️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️️ 
 ✓ Installing CNI 🔌 
 ✓ Installing StorageClass 💾 
Set kubectl context to "kind-kind"
You can now use your cluster with:

kubectl cluster-info --context kind-kind

Not sure what to do next? 😅  Check out https://kind.sigs.k8s.io/docs/user/quick-start/


$ kubectl cluster-info --context kind-kind
Kubernetes control plane is running at https://127.0.0.1:35715
KubeDNS is running at https://127.0.0.1:35715/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.

## kube-proxy 확인
$ kubectl get pods -n kube-system
NAME                                         READY   STATUS    RESTARTS   AGE
coredns-74ff55c5b-mbvt7                      1/1     Running   0          116s
coredns-74ff55c5b-rpm4k                      1/1     Running   0          116s
etcd-kind-control-plane                      1/1     Running   0          115s
kindnet-cmpq6                                1/1     Running   0          116s
kube-apiserver-kind-control-plane            1/1     Running   0          115s
kube-controller-manager-kind-control-plane   1/1     Running   0          115s
kube-proxy-nfvrn                             1/1     Running   0          116s
kube-scheduler-kind-control-plane            1/1     Running   0          115s
```
