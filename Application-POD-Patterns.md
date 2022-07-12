As stated Pods control containers.

- **Single Pod** : 
  - one app container.

- **Multi container Pod** : 
  - **Sidecar** :  
    - helper container that provides something to or does something from the app container.
    - run in parallel to app container
 
  - **Init Container** : 
    - initializes the environment ( usually config files on a shared volume ) for the app container.  
    - Once it has done its job, the init container shuts down and the app container starts.
    - can be used to adapt legacy app that uses a config file from a known location to use Config mappings / environment variables supplied at build time.

  - **Adapter Containers** : 
    - Adapt legacy app so that it acts like a modern app.
    - examples 
      - logging by converting app's log file to output to stdout
      - creating health and metric APIs for the app

  - **Ambassador Containers**
    - simplify outgoing connections from your app
    - proxy container
      - can do service discovery, load balancing, retries and encryption
  