Maintainer: [@ashleykasim](https://github.com/ashleykasim)

This document meant to serve as a technical guide to the OpenStack implementation.
A more general walkthrough can be found on [Spinnaker.io](http://www.Spinnaker.io).

* [Configuring OpenStack](http://www.spinnaker.io/v1.0/docs/target-deployment-configuration#section-openstack)
* [OpenStack Source to Prod](http://www.spinnaker.io/docs/openstack-source-to-prod)

# OpenStack Services and Versions

The OpenStack provider for Spinnaker is developed and tested against the OpenStack Mitaka release.
OpenStack is made up of several services, some of which are required to work with Spinnaker:

* [Keystone (Identity) v3](https://www.openstack.org/software/releases/mitaka/components/keystone)
* [Nova (Compute) v2](https://www.openstack.org/software/releases/mitaka/components/nova)
* [Neutron (Networking) v2](https://www.openstack.org/software/releases/mitaka/components/neutron)
* [LBaaS (Load Balancer) v2](https://wiki.openstack.org/wiki/Neutron/LBaaS)
* [HEAT (Orchestration)](https://www.openstack.org/software/releases/mitaka/components/heat)
* [Ceilometer (Telemetry)](https://www.openstack.org/software/releases/mitaka/components/ceilometer)
* [Glance (Image Service) v2](https://www.openstack.org/software/releases/mitaka/components/glance)

Spinnaker connects to OpenStack using the [OpenStack4J](http://www.openstack4j.com/) library.

# Authentication
Provider specification is as follows:
```
openstack:
   enabled:            # set to true to deploy to Openstack
   primaryCredentials:
     name:             # used to identify this set of credentials later
     authUrl:          # URL of the Keystone v3 API e.g. https://openstack.example.com:5000/v3
     username:         # username to connect to Openstack
     password:         # password for the user
     projectName:      # name of the project to manage
     domainName:       # name of the domain to manage
     regions:          # comma separated list of regions manage, may be a subset of all available regions
     insecure:         # skip SSL verification when connecting to Openstack, defaults to false
```

Authentication is handled by the Clouddriver microservice, specifically in
[OpenstackIdentityV3Provider](https://github.com/spinnaker/clouddriver/blob/master/clouddriver-openstack/src/main/groovy/com/netflix/spinnaker/clouddriver/openstack/client/OpenstackIdentityV3Provider.groovy).
The OpenStack session is scoped to the Domain and Project specified in the
account in the Spinnaker Openstack configuration.

# Infrastructure Operations

## Server Groups

### Create

Clouddriver: TODO

Deck: TODO

### Clone
mapping???

Clouddriver: TODO

Deck: TODO

### Resize

Clouddriver: TODO

Deck: TODO

### Enable/Disable

Clouddriver: TODO

Deck: TODO

### Destroy

Clouddriver: TODO

Deck: TODO

### Autoscaling

Senlin Scale In/Out Policy?

### Health checking

TBD

## Load Balancers

LBaaS v1 is deprecated in Liberty. Do we need to support it or just offer v2?

### Upsert

Clouddriver: TODO

Deck: TODO

### Destroy

Clouddriver: TODO

Deck: TODO

## Security Groups
Map 1:1 to openstack security groups

### Upsert

Clouddriver: TODO

Deck: TODO

### Destroy

Clouddriver: TODO

Deck: TODO

## Caching and Presenting Infrastructure

TBD
