Helm is a package manager for Kubernetes.  It is a command line tool that interacts with repository servers to find and download application packages.  But, it is not intended for ongoing management of applications.

Helm is an abstraction of a application

Helm is a **Client-side** tool.

Helm Terms:
- **chart** : 
  - application package
  - contain kubernetes YAML manifests
- **repository** : 
  - local or pubic collection of charts
- **release** : 
  - what you do when you install a chart
  - can install multiple instances of same chart with different releases

https://helm.sh/
https://rancher.com/docs/k3s/latest/en/helm/

## Installation 
- ```choco install -y kubernetes-helm```

or

- ```curl https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 | bash```

- you then need to configure a repo
  ```helm repo add ......```

