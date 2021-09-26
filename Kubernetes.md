
**Table Of Contents**

* [Objective](#objective)
* [VMs Configuration](#vms-configuration)
* [Kubernetes Cluster with Kubeadm](#kubernetes-cluster-with-kubeadm)
  * [Initialization](#initialization)
  * [Join](#join)
  * [Verification](#verification)
* [Deployment](#deployment)
  * [Kubernetes Dashboard](#kubernetes-dashboard)
  * [MetalLB](#metallb)
      * [Instalaltion](#installation)
      * [Configuration](#configuration)
  * [Kubernetes Ingress Ingix](#kubernetes-ingress-inginx)
  * [Publisher/Subscriber](#publisher-subscriber)

# Objective

[[images/kubernetes-cluster.PNG]]
[[images/kubernetes-deployment.PNG]]

# VMs Configuration

  * [VMs configuration][vms-configuration]

[vms-configuration]: https://github.com/lyes-s/publisher-subscriber-microservices/wiki/Deployment#vms-configuration

# Kubernetes Cluster with Kubeadm

  * [Creating a cluster with kubeadm][creating-a-cluster-with-kubeadm]

[creating-a-cluster-with-kubeadm]: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/

## Initialization

### Master Node

```
kubeadm init
```

#### Mitsuke

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/mitsuke-init.PNG" width="100%"/>
</p>

## Join

### Worker Node(s)

```
kubeadm join 192.168.1.4:6443 --token vp8i2t.lzbba9edmkk6yb5t \
        --discovery-token-ca-cert-hash sha256:10e669de8d4518be18a2efb641237f58c97e966d8843398d578048c277f5aeac
```
#### Icetea

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/ice-tea-join.PNG" width="100%"/>
</p>

#### Covid


<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/covid-join.PNG" width="100%"/>
</p>

## Verification

```
$ kubectl get nodes -o wide

NAME      STATUS   ROLES                  AGE    VERSION   INTERNAL-IP   EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION     CONTAINER-RUNTIME
covid     Ready    <none>                 4d6h   v1.22.2   192.168.1.6   <none>        Ubuntu 20.04.3 LTS   5.4.0-86-generic   docker://20.10.8
ice-tea   Ready    <none>                 4d6h   v1.22.2   192.168.1.5   <none>        Ubuntu 20.04.3 LTS   5.4.0-86-generic   docker://20.10.8
mitsuke   Ready    control-plane,master   4d6h   v1.22.2   192.168.1.4   <none>        Ubuntu 20.04.3 LTS   5.4.0-86-generic   docker://20.10.8
```
# Deployment

## Kubernetes Dashboard

* [Deploy and Access the Kubernetes Dashboard](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/)

```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.3.1/aio/deploy/recommended.yaml
```
## MetalLB

### Installation

* [Preparation and Installation by manifest](https://metallb.universe.tf/installation/)

### Configuration

* [Layer 2 configuration](https://metallb.universe.tf/configuration/#layer-2-configuration)

* [Publisher Subscriber : k8s/metallb-configmap.yaml](https://github.com/lyes-s/publisher-subscriber-microservices/blob/master/k8s/metallb-configmap.yaml)

```
apiVersion: v1
kind: ConfigMap
metadata:
  namespace: metallb-system
  name: config
data:
  config: |
    address-pools:
    - name: default
      protocol: layer2
      addresses:
      - 192.168.1.240-192.168.1.254
```
