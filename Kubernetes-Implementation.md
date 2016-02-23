Maintainer: [@lwander](https://www.github.com/lwander)

Note - this is meant to serve as a technical guide to the Kubernetes implementation. A more general walkthrough can (soon) be found on [spinnaker.io](http://spinnaker.io).

# Authentication

The provider specification is as follows:

```
kubernetes:
  enabled:               # boolean indicating whether or not to use kubernetes as a provider
  accounts:              # list of kubernetes accounts
    - name:              # required unique name for this account
      kubeConfigFile:    # optional location of the kube config file
      namespaces:        # optional list of namespace to manage
      user:              # optional user to authenticate as that must exist in the provided kube config file
      cluster:           # optional cluster to connect to that must exist in the provdied kube config file
      dockerRegistries:  # required (at least 1) docker registry accounts used as a source of images
        - accountName:   # required name of the docker registry account
          namespaces:    # optional list of namespaces this docker registry can deploy to
```

Authentication is handled by the [Clouddriver](https://www.github.com/spinnaker/clouddriver) microservice, and was introduced by in [#214](https://github.com/spinnaker/clouddriver/pull/214), and refined in [#335](https://github.com/spinnaker/clouddriver/pull/335). 

The Kubernetes provider authenticates with any valid Kubernetes cluster using details found in a provided [kubeconfig file](http://kubernetes.io/v1.1/docs/user-guide/kubeconfig-file.html). By default, the kubeconfig file at `~/.kube/config` is used, unless the field `kubeConfigFile` is specified. The user, cluster, and singleton namespace are derived from the `current-context` field in the kubeconfig file, unless their respective fields are provided. If no namespace is found in either `namespaces` or in the `current-context` field of the kubeconfig file, then the value `["default"]` is used. Any namespaces that do not exist will be created.

The Docker Registry accounts referred to by the above configuration are also configured inside Clouddriver. The details of that implementation can be found [here](https://github.com/spinnaker/spinnaker/wiki/Docker-Registry-Implementation). The Docker authentication details (username, password, email, endpoint address), are read from each listed Docker Registry account, and configured as an [image pull secret](http://kubernetes.io/v1.1/docs/user-guide/images.html#specifying-imagepullsecrets-on-a-pod), implemented in [#285](https://github.com/spinnaker/clouddriver/pull/285). The `namespaces` field of the `dockerRegistry` subblock defaults to the full list of namespaces, and is used by the Kubernetes provider to determine which namespaces to register the image pull secrets with. Every created pod is given the full list of image pull secrets available to its containing namespace.

The Kubernetes provider will periodically (every 30 seconds) attempt to fetch every provided namespace to see if the cluster is still reachable.