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

### Step 0: Prerequisites...

Have HA up and running with a terminal (SSH) installed. 

Have the **evohome** integration setup/working OK, with a set `location_idx: 0` and a default `scan_interval:`.

Write down what version of HA you're running. You may want to upgrade to the latest version.

### Step 1: Start with a clean setup...

Go to the terminal, and change to the config directory, then:
 - `cd ~/config`
 - `mkdir -p custom_components`
 - `cd custom_components`

Ensure that there are no other **evohome** custom integrations left over from before:
 - `cd ~/config/custom_components`
 - `ls evohome*`

If you do have any such folders, you should remove them:
 - `cd ~/config/custom_components`
 - `rm -rf evohome*`

### Step 2: Then...

Copy the integration folder (you can repeat this with evohome_2, etc.):
 - `cd ~/config/custom_components`
 - `git clone --filter=blob:none --sparse https://github.com/home-assistant/core`
 - `cd core`
 - `git sparse-checkout add homeassistant/components/evohome`

Now (and whenever you upgrade HA) you can checkout the specific version you need:
 - `cd ~/config/custom_components/core`
 - `git fetch --all`
 - `git checkout 2023.8.2`

... and copy it across to the custom components folder:
 - `cd ~/config/custom_components`
 - `rm -rf evohome_1`
 - `cp -r core/homeassistant/components/evohome evohome_1`
 
Make the necessary changes to get the integration working as a custom component:
 - `cd ~/config/custom_components/evohome_1`
 - `sed -i '/domain/ s/evohome/evohome_1/' manifest.json`



## References:
See: https://community.home-assistant.io/t/workaround-evohome-multiple-concurrent-locations


