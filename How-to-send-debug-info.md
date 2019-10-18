Integrating Honeywell's undocumented API into Home Assistant is not a trivial exercise (just look at the code) - issues may still occur, especially with edge cases.

To resolve your issue, I might ask to see your raw JSON - if you're willing to do that, then add the following to Home Assistant's **configuration.yaml**:
```yaml
logger:
  default: info  # turn off debug messages, generally...
  logs:
    homeassistant.components.evohome: debug
```

When you restart HA with the above logging, you will see two (quite long) lines of raw JSON:

```
2019-10-10 19:05:52 DEBUG (MainThread) [homeassistant.components.geniushub] Raw JSON:

client._zones = [{'bHeatEnabled': False, 'bIsActive': ...

client._devices = [{'addr': '10', 'childNodes': {'_cfg': {'addr':  ...
```

Using a text editor, or simply via cut-and-paste, copy each line to its own file, say **raw_zones.json** and **raw_devices.json**. Alternatively, you could:
```bash 
cat ~/.homeassistant/home-assistant.log | grep client._zones | head -n 1 > raw_zones.json
cat ~/.homeassistant/home-assistant.log | grep client._devices | head -n 1 > raw_devices.json
```
