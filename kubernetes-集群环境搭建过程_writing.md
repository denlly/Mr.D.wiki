
# 目标
本地搭建一个简单集群环境。
[TODO:需要一个架构图]


# 用料
Centos 7.5
python 2.7+

kubeadm
kubeadm runtime
- containerd
  - ansible 基于 SSH 远程管理计算机的工具
    - libselinux-python
- cri-o
- frakti

kubelet
kubectl

# 作料

# 安装步骤
## 安装 ansible
```
sudo yum install ansible
```

## 免密登录设置

## 安装 kubelet kubeadm kubectl 
``` shell
cat <<EOF > /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
exclude=kube*
EOF

# Set SELinux in permissive mode (effectively disabling it)
setenforce 0
sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config

yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes

systemctl enable --now kubelet
```
Tips: 目前国内网络环境，需要科学上网才能访问google，但是为了减低难度我们采用国内镜像的方式安装。

``` sh
cat <<EOF > /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://mirrors.aliyun.com/kubernetes/yum/repos/kubernetes-el7-x86_64/
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://mirrors.aliyun.com/kubernetes/yum/doc/yum-key.gpg https://mirrors.aliyun.com/kubernetes/yum/doc/rpm-package-key.gpg
exclude=kube*
EOF

# Set SELinux in permissive mode (effectively disabling it)
setenforce 0
sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config

yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes

systemctl enable kubelet
```


# 参考

- [Installing kubeadm](https://kubernetes.io/docs/setup/independent/install-kubeadm/#before-you-begin)
- [Kubernetes Cluster with Containerd](https://github.com/containerd/cri/blob/master/contrib/ansible/README.md)
- [ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html)