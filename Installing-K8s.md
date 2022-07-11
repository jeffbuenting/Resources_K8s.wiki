Installation

# Install RHEL
  - Update RHEL (you will need to register first)    
    ```sudo yum update```   



  - Note: K3s currently has is using a depricated encryption method SHA1.  Need to enable this in order to correctly install or will get a GPG check failed error.  https://github.com/k3s-io/k3s/issues/5588   .  Good news is this can be changed back after if desired.
  ``` 
    update-crypto-policies --set DEFAULT:SHA1   
    reboot
  ```

# Install Docker
  - docker does not support RHEL on anything other than an IBM, so use the CENTOS install method
    https://docs.docker.com/engine/install/centos/   
    - Set up Repo
      ```
      sudo yum install -y yum-utils
      sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
      ```
    - Install Docker Engine   
      ```sudo yum install docker-ce docker-ce-cli containerd.io docker-compose-plugin --allowerasing```   

    - start docker and configure it to start automatically
      ```
      sudo systemctl start docker
      sudo systemctl enable docker.service
      sudo systemctl enable containerd.service
      ```
    - Verify Docker is working   
      ```sudo docker run hello-world```

# Install K3s
  
  ```curl -sfL https://get.k3s.io | sh -s - --docker --disable=traefik --write-kubeconfig-mode=644```   

  - Check status   
    ```systemctl status k3s```

  - more than likely the service will fail.  take a look at the log and you may need to fix the cgroup driver.  (See troubleshooting section)   
    ```journalctl -u k3s```
  - if you had to make changes to the cgroup you need to either reboot or restart the k3 service   
    ```systemctl restart k3s```

# Install kubectl
  - download and configure kubectl   
  ```
    curl -LO https://dl.k8s.io/release/v1.24.0/bin/linux/amd64/kubectl
    chmod +x ./kubectl
  ```
  - Remember the config
  ```
    mkdir .kube
    cp /etc/rancher/k3s/k3s.yaml .kube/config
    chmod 644 .kube/config
    export KUBECONFIG=.kube/config
  ```
    

## Troubleshooting
  - The connection to the server localhost:8080 was refused - did you specify the right host or port?
    - Need to point kubectl to the correct config that is for your cluster.  when working on the server copy the created yml to your .kube/config file.
       ```
         mkdir .kube
         cp /etc/rancher/k3s/k3s.yaml .kube/config
         chmod 644 .kube/config
         export KUBECONFIG=.kube/config
       ```
    - kubectl should work now

    - Links:    
      - https://k3s.io/
      - https://devops.stackexchange.com/questions/16013/k3s-the-connection-to-the-server-localhost8080-was-refused-did-you-specify-t   
      - https://www.thegeekdiary.com/troubleshooting-kubectl-error-the-connection-to-the-server-x-x-x-x6443-was-refused-did-you-specify-the-right-host-or-port/   
      - https://pet2cattle.com/2020/12/k3s-installation-raspberry    
      -

  - cgroups for docker doesn't match cgroups for k3s
    - https://stackoverflow.com/questions/45708175/kubelet-failed-with-kubelet-cgroup-driver-cgroupfs-is-different-from-docker-c   
    - https://codehunter.cc/a/kubernetes/kubelet-failed-with-kubelet-cgroup-driver-cgroupfs-is-different-from-docker-cgroup-driver-systemd
    - in my case I set docker to use cpgroupfs driver   
      - /etc/docker/daemon.json did not exist so I created it
        ```touch /etc/docker/daemon.json```   
      - entered this in the file
        ```
          {
            "exec-opts": ["native.cgroupdriver=cgroupfs"]
          }
        ```
      - restart docker
        ```
           sudo systemctl daemon-reload
           sudo systemctl restart docker
        ```




