List of terms associated with Kubernetes:

  - **Container** : virtualized environment that runs a single application   
  - **Controller** : 
    - Kubernetes resource to manage other resources.   
    - uses the K8s API to watch the system's status / desired state and repairs as needed.
  - **Deployments** : 
    - (Controller) manage Pods
    - K8s creates Deployments, Deployments create pods   
  - **Label** : 
    - key value pair like tags in AWS.
    - loosely couples resources.
    - can be applied during creation or removed / applied later
  - **Pod** : 
    - run containers.  Normally runs only one container but it can run multiple.
    - It is a unit of compute that runs on a single node in a cluster.  
    - Can communicate with other pods even if they run on other nodes.
  - **Node** : single kubernetes server