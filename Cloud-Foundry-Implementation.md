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

> **NOTE**: You can simply add cf.account.username and cf.account.password here, or supply them as environment variables (e.g. **CF_ACCOUNT_USERNAME** or **CF_ACCOUNT_PASSWORD**).