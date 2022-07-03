Installation

# Install RHEL
  - Update RHEL   
    ```sudo yum check-update```

# Install Docker
  - docker does not support RHEL on anything other than an IBM, so use the CENTOS install method
    https://docs.docker.com/engine/install/centos/
    
# Install K3s
  - Note: K3s currently has is using a depricated encryption method SHA1.  Need to enable this in order to correctly install or will get a GPG check failed error.  https://github.com/k3s-io/k3s/issues/5588   
  ``` 
    update-crypto-policies --set DEFAULT:SHA1   
    reboot
  ```