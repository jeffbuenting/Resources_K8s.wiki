
## Overview
https://kubernetes.io/docs/concepts/storage/persistent-volumes/  

K8s uses storage provisioners (plugins) to communicate with storage.  you will probably need to install the one for your protocol/device.

### Important Terms

Container => 
  - file system within container.

Pod => 
  - persistent within pod.  
  - Container reloads do not affect storage
  - Storage resides on node so in order for the Pod to use the storage it has to remain on that node.

PersistentVolumes =>
  - distributed storage
  - persistent with Pod/container/Service recycles
  - across nodes

## Persistent Storage

Persistent storage across all nodes in the cluster is the goal

PersistentVoluemes and PersistentVolumeClaims pair together to accomplish this.

### Provisioning
#### Static
- manually created and waiting to be used

#### Dynamic 
- volume created by yaml   
- based on Storage Classes 


#### Binding
- Users create a PVC with specific requirements ( size, type, speed, etc ).
- The controller then attempts to match the PVC with a PV ( or, in the case of dynamic, it creates one).
  - matches will be for at least what is requested but maybe more.
- once matched the controller binds the PVC to the PV for exclusive control.
- a PVC in a **'Pending'** status indicates there was not a matching PV.




## Storage object in use Protection
- prevents deletion by cluster if PV is in use or bound
- deleting the storage will not take place immediately.  It will delay until the PV is unbound.

# Configuring NFS Storage
Follow these instructions on installing the NFS Storage provider
- https://github.com/kubernetes-sigs/nfs-subdir-external-provisioner


OR

https://www.phillipsj.net/posts/k3s-enable-nfs-storage/

## Install NFS on linux distro
## Deploy NFS Provisioner (which also creates a storage class)
- K8s uses storage provisioners to communicate with the storage devices
- using the Helm Controller to install NFS Provisioner
  - copy the helm chart manifest from this repos storage folder to _/var/lib/rancher/k3s/server/manifes/nfs.yaml_ (or wherever your k8s manifests are located)
  - **Note**: the nfspath needs to be the exact path as listed with ```showmount --exports [server]```
- after a few minutes the new storageclass should show up    
    ```kubectl get storageclass```

- now all you need to use it is include the following in your application yaml  
  ```
    apiVersion: v1
    kind: PersistentVolumeClaim
    metadata:
      name: nfsclaim
    spec:
      accessModes:
        - ReadWriteOnce
      storageClassName: nfs
      resources:
        requests:
          storage: 100Mi
  ```
