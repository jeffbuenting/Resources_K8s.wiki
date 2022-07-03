Installation

# Install RHEL
  - Update RHEL   
    ```sudo yum check-update```

# Install Docker
  - docker does not support RHEL on anything other than an IBM, so use the CENTOS install method
    https://docs.docker.com/engine/install/centos/   
  - start docker and configure it to start automatically
  ```
    sudo systemctl start docker
    sudo systemctl enable docker.service
    sudo systemctl enable containerd.service
  ```

# Install K3s
  - Note: K3s currently has is using a depricated encryption method SHA1.  Need to enable this in order to correctly install or will get a GPG check failed error.  https://github.com/k3s-io/k3s/issues/5588   
  ``` 
    update-crypto-policies --set DEFAULT:SHA1   
    reboot
  ```
  - install K3s
  ```curl -sfL https://get.k3s.io | sh -s - --docker --disable=traefik --write-kubeconfig-mode=644```   

## Troubleshooting
  - The connection to the server localhost:8080 was refused - did you specify the right host or port?
    - https://devops.stackexchange.com/questions/16013/k3s-the-connection-to-the-server-localhost8080-was-refused-did-you-specify-t   
    - chmod should be 644 for kube/config

