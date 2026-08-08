Integrating Honeywell's _undocumented_ API into Home Assistant is not a trivial exercise (just look at the code) - issues may still occur, especially with edge cases.

> **_NOTE:_**  The following logging should be anonymized (i.e. names, addresses removed), except for the ID numbers, which are not personally identifiable. Please consider not redacting the ID numbers, as it can make debugging more difficult. 

To resolve your issue, I might ask to see your raw JSON - if you're willing to do that, then add the following to Home Assistant's **configuration.yaml**:
```yaml
logger:
  # default: info  # turn off debug messages, generally...
  logs:
    homeassistant.components.evohome: debug
    homeassistant.components.evohome.climate: debug
    homeassistant.components.evohome.water_heater: debug
```

When you restart HA with the above logging, you can then search the log file as follows:
```bash
cat ~/.homeassistant/home-assistant.log | grep evohome
```
... and you'll see something like:
```
2023-09-15 15:36:09.373 DEBUG (MainThread) [homeassistant.components.evohome] Config = {'locationInfo': {'timeZone': {'timeZoneId': 'GMTStandardTime'...
2023-09-15 15:36:13.557 DEBUG (MainThread) [homeassistant.components.evohome] Temperatures = {'3432579': 128.0, '3449740': 21.3, '3432521': 128.0...
2023-09-15 15:36:13.708 DEBUG (MainThread) [homeassistant.components.evohome] Status = {'locationId': '2738909', 'gateways': [{'gatewayId': '2499896'...
2023-09-15 15:36:13.722 DEBUG (MainThread) [homeassistant.components.evohome.climate] Found the Location/Controller (EvoTouch), id=3432522, name=My Home (location_idx=0)
2023-09-15 15:36:13.723 DEBUG (MainThread) [homeassistant.components.evohome.climate] Adding: RadiatorZone (HeatingZone), id=3432577, name=Front Room
2023-09-15 15:36:13.723 DEBUG (MainThread) [homeassistant.components.evohome.climate] Adding: RadiatorZone (HeatingZone), id=3432578, name=Kitchen
2023-09-15 15:36:13.723 DEBUG (MainThread) [homeassistant.components.evohome.climate] Adding: RadiatorZone (HeatingZone), id=3432579, name=Bathroom
2023-09-15 15:36:14.129 DEBUG (MainThread) [homeassistant.components.evohome] Schedule['Front Room'] = {'DailySchedules': [{'DayOfWeek': 0...
```

Of particular use will be the lines with `Config =`, `Temperatures =` (is optional), and `Status =`. I may also need `Schedule[...] =` too.

> **_NOTE:_** The logged JSON _does not_ include any personally identifiable information, other than your time zone and ID numbers.

### Active Faults
It would be helpful if you looked for any 'Active fault' warnings like so:
```
2024-08-01 22:15:50.524 WARNING (MainThread) [evohomeasync2] Active fault: Zone(id='3432576'): TempZoneActuatorCommunicationLost, since 2022-03-02T15:56:01
2024-08-01 22:15:50.524 WARNING (MainThread) [evohomeasync2] Active fault: Zone(id='3432577'): TempZoneActuatorLowBattery, since 2022-03-02T04:50:20
```
... and included them in your submission.

Under certain cirumstances, we may need additional logging:
```yaml
logger:
  logs:
    _evohome: debug
    evohomeasync: debug
    evohomeasync2: debug
```