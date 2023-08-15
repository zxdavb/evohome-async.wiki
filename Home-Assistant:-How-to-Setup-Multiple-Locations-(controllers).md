Home Assistant's (HA) integration for **Honeywell/Resideo Total Connection Comfort (EU)**, [evohome](https://www.home-assistant.io/integrations/evohome/), was written for systems with only a single Temperature Control System (TCS). 

This wiki item describes a means to have multiple TCC TCSs (evohome systems) per HA instance. The instructions are intended for **evohome** systems, but should work with any TCC system available via the [Honeywell/Resideo TCC](https://international.mytotalconnectcomfort.com/Account/Login) website.

> NOTE: This document is currently a WIP... It may become out of date, as HA is developed over time. Please submit an issue if these instruction no longer work for you.

If you have multiple **evohome** controllers (either via multiple accounts, or multiple locations, or simply multiple TCSs per location), then you can only have one of them available by the integration. Which TCS is defined by the `location_idx` parameter:
```yaml
# Example configuration.yaml entry
evohome:
  username: !secret TCC_USERNAME
  password: !secret TCC_PASSWORD
  location_idx: 3
```

To work around this limitation, you must:
 - create a custom control for each additional TCS/controller, and _keep the copy up-to-date as you update HA_

### Step 1:

... more coming...


## References:
See: https://community.home-assistant.io/t/workaround-evohome-multiple-concurrent-locations


