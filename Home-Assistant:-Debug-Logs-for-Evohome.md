Integrating Honeywell's undocumented API into Home Assistant is not a trivial exercise (just look at the code) - issues may still occur, especially with edge cases.

To resolve your issue, I might ask to see your raw JSON - if you're willing to do that, then add the following to Home Assistant's **configuration.yaml**:
```yaml
logger:
  default: info  # turn off debug messages, generally...
  logs:
    homeassistant.components.evohome: debug
```

When you restart HA with the above logging, you can then search the log file as follows:
```bash
cat ~/.homeassistant/home-assistant.log | grep evohome
```
... and you'll see something like:
```
2019-10-18 17:24:34 DEBUG (MainThread) [evohomeasync2] Debug mode is not explicitly enabled (but may be enabled elsewhere).
2019-10-18 17:24:34 DEBUG (MainThread) [evohomeasync2] No/Expired/Invalid access_token, re-authenticating.
2019-10-18 17:24:34 DEBUG (MainThread) [evohomeasync2] Authenticating with the refresh_token...
2019-10-18 17:24:35 DEBUG (MainThread) [evohomeasync2] refresh_token = 39eogHYnXL6OcG ...
2019-10-18 17:24:35 DEBUG (MainThread) [evohomeasync2] access_token = hap4vlI8RkIACxR ...
2019-10-18 17:24:35 DEBUG (MainThread) [evohomeasync2] access_token_expires = 2019-10-18 17:54:34
2019-10-18 17:24:35 DEBUG (MainThread) [homeassistant.components.evohome] Config = {'systemId': '343 ...
2019-10-18 17:24:36 DEBUG (MainThread) [evohomeasync] Session expired, re-authenticating...
2019-10-18 17:24:36 DEBUG (MainThread) [evohomeasync] sessionId = 27758CC0 ...
2019-10-18 17:24:36 DEBUG (MainThread) [homeassistant.components.evohome] Temperatures = {'3449703': ...
2019-10-18 17:24:36 DEBUG (MainThread) [homeassistant.core] Bus:Handling <Event component_loaded[L]: component=evohome>
2019-10-18 17:24:36 DEBUG (MainThread) [homeassistant.core] Bus:Handling <Event platform_discovered[L]: service=load_platform.climate, platform=evohome, discovered=>
2019-10-18 17:24:36 INFO (MainThread) [homeassistant.components.climate] Setting up climate.evohome
2019-10-18 17:24:36 DEBUG (MainThread) [homeassistant.components.evohome.climate] Found the Location/Controller (EvoTouch), id=3432522, name=My Home (location_idx=0)
2019-10-18 17:24:36 DEBUG (MainThread) [homeassistant.components.evohome.climate] Found a RadiatorZone (HeatingZone), id=3432521, name=Main Room
2019-10-18 17:24:36 DEBUG (MainThread) [homeassistant.components.evohome] Schedule['Bedroom'] = {'DailySchedules': ...
```
