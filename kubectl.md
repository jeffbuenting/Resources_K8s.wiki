# Overview

Kubectl (kube cutle) is how you interface with the Kubernetes cluster.  Best practice says run this from your workstaion

# Installing
## Windows
https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/

- install kubectl (```choco install kubernetes-cli```)
- under your profile create the file .kube/config
- copy the config from the cluster
  - make sure the server IP address is an external IP.  not the local ip of 127.0.0.1
- Set the env variable, KUBECONFIG, to point to this new config file

## Linux
- download and configure kubectl
  ```
    curl -LO https://dl.k8s.io/release/v1.24.0/bin/linux/amd64/kubectl
    chmod +x ./kubectl
  ```
# KUBECONFIG
The KUBECONFIG environment variable should point to your config file that contains the contexts and cluster IP/certs.  

- https://kubernetes.io/docs/tasks/access-application-cluster/configure-access-multiple-clusters/

copy it to your profile.  This is on the kubernetes server but you can copy it to your windows or linux client as well.
```  
  mkdir .kube
  cp /etc/rancher/k3s/k3s.yaml .kube/config
  chmod 644 .kube/config
  export KUBECONFIG=.kube/config
```


# Troubleshooting

* E0704 11:52:15.237920  164635 portforward.go:406] an error occurred forwarding 8080 -> 80: error forwarding port 80 to pod 98537738421de64f944818a0dd766be2ce8b6a1323b96a24999117b889697436, uid : unable to do port forwarding: socat not found
  * need to install socat   
    ```yum install socat```

* Unable to connect to the server: dial tcp 192.168.1.211:6443: connectex: A connection attempt failed because the connected party did not properly respond after a period of time, or established connection failed because connected host has failed to respond.
  * this is probably a firewall issue.  Open the correct ports
  * https://rancher.com/docs/rancher/v2.5/en/installation/resources/advanced/firewall/
    