
# Troubleshooting

* E0704 11:52:15.237920  164635 portforward.go:406] an error occurred forwarding 8080 -> 80: error forwarding port 80 to pod 98537738421de64f944818a0dd766be2ce8b6a1323b96a24999117b889697436, uid : unable to do port forwarding: socat not found
  * need to install socat   
    ```yum install socat```
    