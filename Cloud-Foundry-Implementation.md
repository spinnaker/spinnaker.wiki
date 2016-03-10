Maintainer: [@gregturn](https://www.github.com/gregturn)

Note - this is meant to serve as a technical guide to the Cloud Foundry implementation. A more general walkthrough can (soon) be found on [spinnaker.io](http://spinnaker.io).

# Authentication

The provider specification in `spinnaker-local.yml` is as follows:

```
  cf:
    # If you want to deploy some services to Cloud Foundry (cf),
    # set enabled and provide primary credentials for deploying.
    # Enabling cf is independent of other providers.
    enabled: true
    defaultOrg: spinnaker
    defaultSpace: production
    primaryCredentials:
      name: prod
      api: https://api.ivory.springapps.io
      console: https://apps.ivory.springapps.io
    # You must also supply cf.account.username and cf.account.password through env properties
```

> **NOTE**: You can simply add `cf.account.username` and `cf.account.password` here, or supply them as environment variables (e.g. `CF_ACCOUNT_USERNAME` or `CF_ACCOUNT_PASSWORD`).

Authentication is handled by the clouddriver service and works with any compliant Cloud Foundry provider, thanks to the [cf-java-client](https://github.com/cloudfoundry/cf-java-client) library.

The Cloud Foundry provider will poll the designation organization and space for applications and cache the results. Anything you do directly in Cloud Foundry will eventually be displayed inside Spinnaker.

# Infrastructure

## Server Groups

Spinnaker Server Groups map 1-to-1 with Cloud Foundry applications.

Below are the server group operations and their implementations

### Create

* Ad-hoc creation - you supply repository and artifact details to deploy
* Pipeline deploy stage - you supply repository and artifact details to deploy
* Pipeline find image - you point to an already deployed server group and use its artifact details

Install a new server group.

### Clone

Not supported yet

### Resize

* Ad-hoc
* Pipeline stage

Change number of instances through a Cloud Foundry "scale" operation.

### Enable/Disable

* Ad-hoc
* Pipeline stage
* Part of certain pipeline deploy strategies

Enable - Startup the Cloud Foundry application and map the route to receive traffic.

Disable - Shutdown the Cloud Foundry application and unmap the route so no traffic is routed to it.

### Destroy

* Ad-hoc
* Pipeline stage
* Part of certain pipeline deploy strategies

Delete the Cloud Foundry application.

## Load Balancers

In Cloud Foundry, Load Balancers are routes assigned to an application. It is not something you can talk to or gather health status. It's either there or it's not. Each server group has metadata indicating which load balancer(s) its associated with, which makes it possible to map/unmap routes.

# Caching and Presenting Infrastructure

Clouddriver is in charge of caching all infrastructure for the accounts it manages. In order to scale Clouddriver while sharing the caching work, it is recommended to use the [Netflix CATS API](https://github.com/spinnaker/clouddriver/tree/master/cats).

It allows the consumer of the API to define a number of "caching agents", identifiable by some ID string. Every 30 seconds, each agent will independently try to acquire a lock under its ID. The agent that gets the lock will cache the resources it has declared it is in charge of, and then give up the lock signifying that no other agents with that ID need to run, until the next cycle.

The agent must also declare for each resource type (instance, server group, etc...) whether it is `INFORMATIVE` or `AUTHORITATIVE`. Agents marked as `INFORMATIVE` for some type will only have visibility over a subset of that type's resources. For example, a load balancer caching agent will only be aware of and cache the instances that are attached to load balancers, therefore the caching framework should not flush instances from the cache no longer reported by the load balancer caching agent (it is possible that an instance was removed from a load balancer, even though it still exists). So while a load balancer caching agent is `INFORMATIVE` for type instances, it is `AUTHORITATIVE` for type load balancers, as it should report every load balancer for the account is is associated with, and if any load balancer is no longer reported by the caching agent, it can be flushed from the cache.

In order to allow for parts of the cache to be updated on demand, (it is nice to see a server group show up shortly after creation), additional work was done to support cache safe cache updates. This alleviates the case following race condition:

```
             _____________________________________________________________________             
            |                                  __                                 |
            |                                 |  |                                |
<-----------+---------------------------------+--+--------------------------------+--------------------->
     loadData() starts and         onDemand(R) is started                  loadData() finishes, and 
     retrieves the state of        and immediately after writes            writes the state of resource
     resource R at time t0         the state of resource R at              R at time t0 (Bad!)
                                   time t1
```

Since `loadData()` is in charge of reading and storing far more data than a single `onDemand(R)` update, this is a pretty common race condition. 

