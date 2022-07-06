



## Troubelshooting

- **External IP is pending**
  - This seems to indicate the internal or the external LB is not functioning normally.  In my test environment with a Single Node Cluster, the interal svclb is throwing errors.  To view this run the following.   
     ```kubectl get all -n kube-system``` : 
     this will give you a list of all resources running in the kube-system namespace.  Notice the svclb-xxxxxxxxxx pods and daemonsets.     
      ```kubectl get pod svclb-xxxxxxxx -n kube-system``` : 
      run this against one of the pending svclb pods.  Look at the events.  Most likely you will see an event stating that the requested ports are in use.  
  - svclb uses the builtin serverlb Klipper loab balancer.  Which is very limited in use.  Once you move from learning to real clusters you more than likely need to disable Klipper and move to MetalLB, another virtual LB or an external LB.
  - so how to fix: 
    - delete the daemonset.apps resource.  This will also remove the pod   
      ```kubectl delete deamonset svclb-xxxxxxxx -n kube-system```

- Links:
  - https://github.com/k3s-io/k3s/issues/1969   
  - https://rancher.com/docs/k3s/latest/en/networking/#service-load-balancer
  - Description of the bug (may need to follow link at end for more info) : https://github.com/k3s-io/klipper-lb/issues/3  


