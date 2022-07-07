
## Overview
https://kubernetes.io/docs/concepts/storage/persistent-volumes/  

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