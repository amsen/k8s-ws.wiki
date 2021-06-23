* Pre-req's
  * Configure the Docker daemon, in particular to use systemd for the management of the container’s cgroups
    ```
    sudo mkdir /etc/docker
    cat <<EOF | sudo tee /etc/docker/daemon.json
    {
      "exec-opts": ["native.cgroupdriver=systemd"],
      "log-driver": "json-file",
      "log-opts": {
        "max-size": "100m"
      },
      "storage-driver": "overlay2"
    }
    EOF
    ```
  * Check and switch off swap
    ```
    swapon -s
    Filename        Type    Size  Used  Priority
    /dev/dm-1                               partition 1003516 1036  -2
    sudo swapoff /dev/dm-1
    swapon -s
    ```
  * Switch off swap in fstab. Comment the line in fstab which is meant for swap. `#/swap.img  none  swap  sw  0 0`
  * [Letting iptables see bridged traffic](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#letting-iptables-see-bridged-traffic)
    ```
    cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
    br_netfilter
    EOF

    cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
    net.bridge.bridge-nf-call-ip6tables = 1
    net.bridge.bridge-nf-call-iptables = 1
    EOF
    sudo sysctl --system
    ```
  * [Install kubeadm, kubelet and kubectl](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#installing-kubeadm-kubelet-and-kubectl)

    ```
    sudo apt-get update
    sudo apt-get install -y apt-transport-https ca-certificates curl
    sudo curl -fsSLo /usr/share/keyrings/kubernetes-archive-keyring.gpg https://packages.cloud.google.com/apt/doc/apt-key.gpg
    echo "deb [signed-by=/usr/share/keyrings/kubernetes-archive-keyring.gpg] https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list
    sudo apt-get update
    sudo apt-get install -y kubelet kubeadm kubectl
    sudo apt-mark hold kubelet kubeadm kubectl
    ```
  * Setting up control plane node (master node/k8hnode)
	```
	sudo sysctl net.bridge.bridge-nf-call-iptables=1
	sudo kubeadm init --pod-network-cidr=192.168.1.16/24
	```
  * Setup the admin.conf file as shown in the above output
	```
	mkdir -p $HOME/.kube
	sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
	sudo chown $(id -u):$(id -g) $HOME/.kube/config
	```
  *  [Flannel](https://github.com/flannel-io/flannel) - pod network overlay
	```
	kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
	```
        _At this point I’ve got a single node Kubernetes cluster up and running. Time to start clustering!!!_

  *  Connecting worker nodes
     From the previous flannel run, copy the join command and run the same on each of the worker nodes
	```
	kubeadm join 192.168.1.16:6443 --token ccqkf3.oiv8td9fmox0f1g7 \
		--discovery-token-ca-cert-hash sha256:bd2aa05f8991bf42af505dd1a7c2dd43882235833a33fabda8fce00521ce8251
	```
  * If you need the join command for future worker nodes addition.
	```
	kubeadm token create --print-join-command	
	```
  * After running the join command form all the node, the view from master node:
	```
	node@k8hnode:~$ kubectl get nodes
	NAME      STATUS   ROLES                  AGE    VERSION
	k8hnode   Ready    control-plane,master   108m   v1.21.2
	k8lnode   Ready    <none>                 98m    v1.21.2
	k8mnode   Ready    <none>                 98m    v1.21.2
	```