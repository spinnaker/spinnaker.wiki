Maintainer: [@lwander](https://www.github.com/lwander)

Note - this is mean to serve as a technical guide to the Docker Registry implementation. A more general walkthrough can (soon) be found on [spinnaker.io](http://spinnaker.io).

The Docker Registry is not for deploying Docker containers, instead, it serves to cache and expose all the tags associated with a set of Docker image repositories. Furthermore, it assumes that the provided Registry is a compliant with the [v2 API](https://docs.docker.com/registry/spec/api/).

# Authentication

The provider specification is as follows:

```
dockerRegistry:
  enabled:          # boolean indicating whether or not to use docker registries as a provider
  accounts:         # list of docker registry accounts
    - name:         # required unique name for this account
      address:      # required address of the registry. e.g. https://index.docker.io
      username:     # optional username for authenticating with the registry
      password:     # optional password for authenticating with the registry
      email:        # optional email for authenticating with the registry
      repositories: # required (at least 1) repository names to be found in this registry
```

Authentication is handled by the [Clouddriver](https://www.github.com/spinnaker/clouddriver) microservice, and was introduced by in [#268](https://github.com/spinnaker/clouddriver/pull/268).

Clouddriver authenticates itself following the [official specification](https://docs.docker.com/registry/spec/auth/token/). The motivation for storing the credentials here, rather than loading them from `~/.docker/config`, was to allow the user to segregate accounts with access to the same Registry, but with different sets of permissions.

# Caching

For each listed repository the full list of tags is fetched from the `/v2/<name>/tags/list` endpoint, and stored using the [Netflix CATS API](https://github.com/spinnaker/clouddriver/tree/master/cats). The images can then be fetched at clouddriver endpoint: `/dockerRegistry/images/find?q=<image:tag>&account=<account>` endpoint. If either parameter `q` or `account` is left blank, it is assumed to mean `*` (everything). This was implemented in [#282](https://github.com/spinnaker/clouddriver/pull/282).

# Triggers

_Incoming late March 2016_

In the future, Clouddriver will associate content hashes with each tag to determine when images are updated. These updates will serve as triggers to kickoff pipelines, similar to existing Jenkins triggers.

