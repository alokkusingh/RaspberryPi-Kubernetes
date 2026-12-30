# Raspberry Pi Kubernetes

Setup notes for a two-node MicroK8s cluster on Raspberry Pi 4B hardware. The instructions include historical OS and Kubernetes examples; verify current Ubuntu and MicroK8s support before using them on a new installation.

> **Before you begin:** Commands below use example hostnames, IP addresses, usernames, and versions. Adjust them for your network. Never commit Wi-Fi passwords, SSH private keys, Kubernetes join tokens, certificates, or access tokens. If a credential was committed previously, rotate it; removing it from the current file does not erase Git history.

## Cluster overview

| Node | Hostname | Example address | Hardware |
| --- | --- | --- | --- |
| Control plane | `jgte` | `192.168.0.200` | Raspberry Pi 4B, ARM64, quad-core 1.5 GHz, 8 GB RAM |
| Worker | `khbr` | `192.168.0.201` | Raspberry Pi 4B, ARM64, quad-core 1.5 GHz, 8 GB RAM |

The original installation used 32 GB SanDisk microSD cards. The recorded kernel and MicroK8s versions in later examples are historical; check compatibility and security support before installing those versions today.

## Contents

- [Prepare Raspberry Pi hardware](#prepare-raspberry-pi-hardware)
- [Configure Ubuntu and networking](#configure-ubuntu-and-networking)
- [Install MicroK8s](#install-microk8s)
- [Configure remote `kubectl` access](#configure-remote-kubectl-access)
- [Join a worker node](#join-a-worker-node)
- [Configure Git and repository access](#configure-git-and-repository-access-on-the-node)
- [Operate the cluster](#operate-the-cluster)
- [Optional legacy Kafka and Dashboard examples](#optional-legacy-kafka-and-dashboard-examples)
- [Additional troubleshooting commands](#additional-troubleshooting-commands)

<!--
* [RaspberryPi-Kubernetes](#raspberrypi-kubernetes)
  * [Raspberry Pi Information](#raspberry-pi-information)
  * [Table of contents](#table-of-contents)
  * [Raspberry Pi Setup](#raspberry-pi-setup)
    * [Prepare Boot Card](#prepare-boot-card)
  * [Dev OS update](#dev-os-update)
    * [Add host entry](#add-host-entry)
  * [OS Setup](#os-setup)
    * [First Time Login](#first-time-login)
    * [Enable Ethernet interface with Static IP](#enable-ethernet-interface-with-static-ip)
    * [Enable Wifi interface with Static IP](#enable-wifi-interface-with-static-ip)
    * [Set Hostname](#set-hostname)
    * [Add User/Group](#add-usergroup)
    * [Add user to sudor group](#add-user-to-sudor-group)
    * [Create Password-less SSH Login](#create-password-less-ssh-login)
    * [Install Net Tools](#install-net-tools)
    * [Install Snap Package Manager](#install-snap-package-manager)
    * [OS Configs](#os-configs)
  * [Docker](#docker)
    * [Install Docker Daemon](#install-docker-daemon)
    * [Add user in group](#add-user-in-group)
    * [Update Config](#update-config)
  * [Microk8s](#microk8s)
    * [Preparation](#preparation)
    * [Installation](#installation)
    * [Add user in group](#add-user-in-group-1)
    * [Setup](#setup)
      * [Create `kubectl` alias](#create-kubectl-alias)
      * [Start Microk8s](#start-microk8s)
      * [Enable DNS](#enable-dns)
      * [Enable Ingress](#enable-ingress)
      * [Enable RBAC](#enable-rbac)
    * [Create Remote User - `alok`](#create-remote-user---alok)
      * [Create CSR for user `alok` and copy to Kubernetes master node](#create-csr-for-user-alok-and-copy-to-kubernetes-master-node)
      * [Sign User CSR on master node](#sign-user-csr-on-master-node)
      * [Copy Signed User Certificate to local server](#copy-signed-user-certificate-to-local-server)
      * [Copy CA Certificate to local server](#copy-ca-certificate-to-local-server)
      * [Create User Credentials - `alok`](#create-user-credentials---alok)
      * [Create Cluster - `home-cluster`](#create-cluster---home-cluster)
      * [Bind User `alok` Context to Cluster `home-cluster` - `alok-home`](#bind-user-alok-context-to-cluster-home-cluster---alok-home)
      * [Use the context - `alok-home`](#use-the-context---alok-home)
    * [Setup Worker Node (not control plane HA)](#setup-worker-node-not-control-plane-ha)
      * [Prerequisites](#prerequisites)
      * [Join as worker node](#join-as-worker-node)
      * [Leave cluster](#leave-cluster)
      * [Extra](#extra)
      * [Test command](#test-command)
  * [Git](#git)
    * [Configure Git](#configure-git)
    * [Micro8s operation commands](#micro8s-operation-commands)
  * [Kubernetes Setup](#kubernetes-setup)
    * [Node Cluster Setup](#node-cluster-setup)
    * [Setup Deployments - Kafka Cluster Setup](#setup-deployments---kafka-cluster-setup)
      * [Create Namespaces](#create-namespaces)
      * [Create Netwrok policy](#create-netwrok-policy)
      * [Create Zookeeper - Pod/Deployment/Service](#create-zookeeper---poddeploymentservice)

        * [In case want to delete](#in-case-want-to-delete)
      * [Create Kafka Broker - Pod/Deployment/Service](#create-kafka-broker---poddeploymentservice)

        * [In case want to delete](#in-case-want-to-delete-1)
      * [Setup Kubernetes Dashboard](#setup-kubernetes-dashboard)

        * [Change service type to LoadBalancer to access the dashboard externally](#change-service-type-to-loadbalancer-to-access-the-dashboard-externally)
        * [Work arround for configuring Netwrok Load Balancing](#work-arround-for-configuring-netwrok-load-balancing)
          * [Hard code the Node IPs - as below](#hard-code-the-node-ips---as-below)
          * [Use one of the LoadBalancer implemented to olve this burpose. One of them is MetaLib.](#use-one-of-the-loadbalancer-implemented-to-olve-this-burpose-one-of-them-is-metalib)
        * [Crete Service Account for Dashboard Login](#crete-service-account-for-dashboard-login)
        * [Assign Role to Service Account](#assign-role-to-service-account)
        * [Get Dashboard Login Admin Credential](#get-dashboard-login-admin-credential)

  * [Misc Commands](#misc-commands)





    * [](#)


















    * [](#-1)






    * [](#-2)



<!-- TOC -->

## Prepare Raspberry Pi hardware

### Prepare the boot card

Use the [Ubuntu Raspberry Pi installation guide](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#2-prepare-the-sd-card) to select the Pi model, Ubuntu Server image, and storage device. In the imager settings, configure the wireless LAN and locale, and enable SSH with a user account.

1. Choose Pi Version/OS/Storage
2. EDIT SETTINGS
   1. GENERAL 
      1. Set wireless LAN setting
      2. Set locals setting
      3. Enable SSH and User: aloksingh

## Configure Ubuntu and networking

### Configure local host names

Add the control-plane and worker entries to `/etc/hosts` on the machine from which you run `kubectl`. The addresses below match the cluster overview; adjust them to your LAN.

```shell
sudoedit /etc/hosts
```
```text
192.168.0.200   jgte kubernetes
192.168.0.201   khbr
```

### First login

Connect using the address assigned by DHCP during initial setup, then configure the node's static address.

```shell
ssh aloksingh@<node-dhcp-address>
```

### Configure the Ethernet interface

Example Netplan configuration for the control-plane node at `192.168.0.200`. Choose addresses and gateway for your own network, and do not apply a config until you have verified it will not cut off your remote connection.

```yaml
network:
    version: 2
    renderer: networkd
    ethernets:
      eth0:
        dhcp4: no
        addresses:
          - 192.168.0.200/24
        nameservers:
          addresses: [8.8.8.8, 8.8.4.4]
        routes:
          - to: default
            via: 192.168.0.1
```

### Configure Wi-Fi (optional)

Example only. Replace the SSID and password locally; do not commit real Wi-Fi credentials.

```yaml
network:
    version: 2
    wifis:
        renderer: networkd
        wlan0:
            access-points:
                YOUR_SSID:
                    password: "<set-your-network-password>"
            dhcp4: false
            addresses:
              - 192.168.0.201/24
            nameservers:
              addresses: [8.8.8.8, 8.8.4.4]
            routes:
              - to: default
                via: 192.168.0.1
```

Review the Netplan configuration before applying it:

```shell
sudo netplan apply
```

### Set the hostname
```shell
ssh aloksingh@jgte sudo -S hostnamectl set-hostname jgte 
```
### Create a user and group
```shell
ssh aloksingh@jgte sudo -S groupadd -g 600 singh
```
```shell
ssh aloksingh@jgte sudo -S useradd -u 601 -g 600 -s /usr/bin/bash alok
```
```shell
ssh aloksingh@jgte sudo -S mkdir /home/alok
```
```shell
ssh aloksingh@jgte sudo -S chown -R alok:singh /home/alok/
```
```shell
ssh aloksingh@jgte sudo -S passwd alok
```
---
### Grant sudo access
```shell
ssh aloksingh@jgte sudo -S usermod -aG sudo alok 
```
---
### Set up SSH key access
```shell
ssh-keygen
```
Note: Skip keygen if you want to reuse the key pair
```shell
cat ~/.ssh/id_rsa.pub | ssh alok@jgte "mkdir -p ~/.ssh && cat >>  ~/.ssh/authorized_keys"
```
---
### Install network utilities
```shell
ssh alok@jgte sudo -S apt install net-tools
```
---
### Install Snap
```shell
ssh alok@jgte sudo -S apt install snapd
```
---
### Configure OS settings
Enable IP forward
````
net.ipv4.ip_forward=1
````
```shell
ssh alok@jgte sudo -S vim /etc/sysctl.conf
```
Set Timezone
```shell
ssh alok@jgte sudo timedatectl set-timezone Asia/Kolkata
```
---
## Optional Docker configuration (legacy)

MicroK8s uses its own container runtime; install Docker only if another workload or tool on the node requires it.
### Install the Docker daemon (only if needed)
```shell
ssh alok@jgte curl -fsSL https://get.docker.com -o get-docker.sh
```
```shell
ssh alok@jgte sh get-docker.sh
```
### Add the user to the Docker group
```shell
ssh alok@jgte sudo -S groupadd docker
```
```shell
ssh alok@jgte sudo -S usermod -a -G docker alok
```
### Configure Docker
Add below in `/etc/docker/daemon.json`
````
{
    "exec-opts": ["native, cgroupdriver=systemd"],
    "log-driver": "json-file",
     "log-opts": {
        "max-size": "100m"
     },
     "storage-driver": "overlay2"
}
````
```shell
ssh alok@jgte sudo nano /etc/docker/daemon.json
```
---
## Install MicroK8s
### Prepare kernel cgroups
Add below line in file `/boot/firmware/cmdline.txt` (add in the same line from start)
````
cgroup_enable=memory cgroup_memory=1
````
```shell
ssh alok@jgte sudo -S nano /boot/firmware/cmdline.txt
```
---
### Install MicroK8s
```shell
ssh alok@jgte sudo snap install microk8s --channel=1.25/stable --classic
```
### Add the user to the MicroK8s group

Members of the `microk8s` group have administrative access to the cluster; grant membership only to trusted operators.
```shell
ssh alok@jgte sudo -S usermod -a -G microk8s alok
```
```shell
ssh alok@jgte sudo -S chown -f -R alok ~/.kube
```
---
### Setup
#### Create a `kubectl` alias
```shell
ssh alok@jgte sudo -S snap alias microk8s.kubectl kubectl
```
---
#### Start MicroK8s
```shell
ssh alok@jgte sudo microk8s.start
```
---
#### Enable DNS
```shell
ssh alok@jgte sudo microk8s enable dns
```
-----
#### Enable Ingress

Enable the Nginx Ingress Controller. This deploys the MicroK8s ingress controller.

```shell
ssh alok@jgte sudo microk8s enable ingress
```
-----
#### Enable RBAC
```shell
ssh alok@jgte sudo microk8s enable rbac
```
---
### Configure remote `kubectl` access
#### Create a CSR for `alok` and copy it to the control-plane node
```shell
cd ~/cert/k8s
openssl genrsa -out alok.key 2048
openssl req -new -key alok.key -out alok-csr.pem -subj "/CN=alok/O=home-stack/O=ingress"
ssh alok@jgte mkdir cert
scp alok-csr.pem alok@jgte:cert/
```
#### Sign the user CSR on the control-plane node
```shell
ssh alok@jgte "openssl x509 -req -in ~/cert/alok-csr.pem -CA /var/snap/microk8s/current/certs/ca.crt -CAkey /var/snap/microk8s/current/certs/ca.key -CAcreateserial -out ~/cert/alok-crt.pem -days 365"
```
#### Copy the signed user certificate to the client
```shell
scp alok@jgte:cert/alok-crt.pem ~/cert/k8s
```
#### Copy the CA certificate to the client
```shell
scp alok@jgte:/var/snap/microk8s/current/certs/ca.crt ~/cert/k8s
```
#### Configure `alok` credentials
```shell
kubectl config set-credentials alok --client-certificate="$HOME/cert/k8s/alok-crt.pem" --client-key="$HOME/cert/k8s/alok.key" --embed-certs=true
```
---
#### Configure the `home-cluster` cluster entry
```shell
kubectl config set-cluster home-cluster --server=https://kubernetes:16443 --certificate-authority="$HOME/cert/k8s/ca.crt" --embed-certs=true
```
#### Create the `alok-home` context
```shell
kubectl config set-context alok-home --cluster=home-cluster --namespace=home-stack --user alok
```
#### Select the context
```shell
kubectl config use-context alok-home
```
---
## Join a worker node
#### Prerequisites
1. OS Setup
2. User Setup
3. Microk8s installation
4. Start Microk8s
   4.1 Do not enable DNS
#### Join as worker node
From master node
```shell
sudo microk8s.add-node
```
From worker node
```shell
sudo microk8s join <control-plane-ip>:25000/<join-token> --worker
```
Generate a fresh join command on the control-plane node with `sudo microk8s.add-node`; treat its token as a secret and do not reuse a token copied from old documentation.
#### Leave cluster
```shell
sudo microk8s.leave
```
#### Extra
If calico (CNI) not able to create IP routes you may have to upgrade kernal modules
```shell
sudo apt install linux-modules-extra-raspi
```
#### Test command
Note: you will get permission denied as the role binding not done yet for the user `alok`
```shell
kubectl get nodes -o jsonpath='{}'
```
Check if all pod ports (across nodes) are reachable
```shell
kubectl get pod --namespace home-stack -o json | jq .items[].status.podIP -r | fping
```
---
## Configure Git and repository access on the node
### Configure Git
```shell
ssh alok@jgte "git config --global user.email alok.ku.singh@gmail.com"
```
```shell
ssh alok@jgte "git config --global user.name alokkusingh"
```
```shell
ssh alok@jgte "ssh-keygen -t rsa -b 4096 -C alok.ku.singh@gmail.com" 
```
Add the pub key to Github - SSH and GPG Key
```shell
ssh alok@jgte "mkdir data/git"
```
```shell
ssh alok@jgte "cd data/git; git clone git@github.com:alokkusingh/BankStatements.git"
```

### MicroK8s operation commands
| Command | Example |
| --- | --- |
| Start MicroK8s | `sudo microk8s start` |
| Check cluster status | `sudo microk8s status --wait-ready` |
| Stop MicroK8s | `sudo microk8s stop` |
| Inspect the cluster | `sudo microk8s inspect` |
| Check Kubernetes API | `kubectl cluster-info` |


## Operate the cluster

### Node and cluster commands
| Command Description | Command |
| :---: | :--- |
| Add Master Node| ``sudo microk8s.add-node`` |
| Join a worker | Generate a fresh command on the control plane with `sudo microk8s.add-node`; keep its token private. |
| Node List| ``kubectl get nodes`` |
| Remove Node by Master| ``sudo microk8s remove-node <node name>`` |
| Leave Node by Slave| ``sudo microk8s.leave`` |


## Optional legacy Kafka and Dashboard examples

These examples use older Kubernetes Dashboard and Kafka manifests from another repository. Review the upstream manifests, image versions, namespace, and security settings before applying them; avoid granting `cluster-admin` to a dashboard account on an exposed cluster.

### Create namespaces
	kubectl apply -f https://raw.githubusercontent.com/alokkusingh/kafka-experimental/master/yaml/namespace-kafka.yaml

### Create network policy
	kubectl apply -f https://raw.githubusercontent.com/alokkusingh/kafka-experimental/master/yaml/kafka-networkpolicy.yaml

### Create ZooKeeper
	kubectl apply --validate=true --dry-run=client --filename=https://raw.githubusercontent.com/alokkusingh/kafka-experimental/master/yaml/zookeeper-cluster.yaml
	kubectl apply -f https://raw.githubusercontent.com/alokkusingh/kafka-experimental/master/yaml/zookeeper-cluster.yaml --namespace=kafka-cluster
	
#### Delete ZooKeeper resources
	kubectl delete -f https://raw.githubusercontent.com/alokkusingh/kafka-experimental/master/yaml/zookeeper-cluster.yaml --namespace=kafka-cluster

### Create the Kafka broker
	kubectl apply --validate=true --dry-run=client --filename=https://raw.githubusercontent.com/alokkusingh/kafka-experimental/master/yaml/kafka-cluster.yaml
	kubectl apply -f https://raw.githubusercontent.com/alokkusingh/kafka-experimental/master/yaml/kafka-cluster.yaml --namespace=kafka-cluster

#### Delete Kafka resources
	kubectl delete -f https://raw.githubusercontent.com/alokkusingh/kafka-experimental/master/yaml/kafka-cluster.yaml --namespace=kafka-cluster

### Set up Kubernetes Dashboard

Use the [current Kubernetes Dashboard deployment instructions](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/). After installation, inspect the Service:

```shell
kubectl get svc -n kubernetes-dashboard
```
#### Change service type to LoadBalancer
	kubectl edit svc -n kubernetes-dashboard kubernetes-dashboard

		spec:
		  type: LoadBalancer	# this has to be changed to LoadBalancer to access the dashboard externally 

#### Configure external load balancing
Kubernetes does not offer an implementation of network load balancers (Services of type LoadBalancer) for bare-metal clusters. If you’re not running Kubernetes on a supported IaaS platform (GCP, AWS, Azure…), LoadBalancers will remain in the “pending” state indefinitely when created.

Bare-metal cluster operators are left with two lesser tools to bring user traffic into their clusters, “NodePort” and “externalIPs” services.

For LoadBalancer service type we left with 2 choices:
##### Set a node external IP (manual option)
	kubectl edit svc -n kubernetes-dashboard kubernetes-dashboard

		spec:
		  type: LoadBalancer	# this has to be changed to LoadBalancer to access the dashboard externally 
		  externalIPs:
		  - 192.168.0.200		# this is needed because public IP cant be assigned automaic
##### Use MetalLB (preferred for bare-metal clusters)
[MetalLB](https://metallb.io/) provides a network load-balancer implementation for bare-metal clusters.

#### Dashboard access and permissions

Do not use the historical `cluster-admin` binding or long-lived token workflow for an exposed dashboard. Follow the current Kubernetes Dashboard documentation and configure least-privilege access; treat any login token as a secret.

![alt text](https://github.com/alokkusingh/RaspberryPi-Kubernetes/blob/master/media/k-dbd-rs.png?raw=true "Kubernetes Dashboard")


## Additional troubleshooting commands

See the [`kubectl` command reference](https://kubernetes.io/docs/reference/kubectl/).

Run these commands after confirming the current context and namespace:

```shell
kubectl config current-context
kubectl get nodes -o wide
kubectl get namespaces
kubectl get all --namespace home-stack
kubectl get events --namespace home-stack --sort-by=.metadata.creationTimestamp
kubectl get pods --namespace home-stack --show-labels
kubectl describe pod <pod-name> --namespace home-stack
kubectl logs <pod-name> --namespace home-stack
kubectl logs <pod-name> --previous --namespace home-stack
kubectl top nodes
kubectl top pods --namespace home-stack
sudo microk8s inspect
```

Use the actual pod name returned by `kubectl get pods`; do not rely on names copied from an old cluster snapshot. Before applying a manifest, validate it with `kubectl apply --dry-run=client -f <manifest.yaml>` and inspect the diff or rendered resources.
