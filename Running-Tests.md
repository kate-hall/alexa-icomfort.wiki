## Tests available:

1. **getSystemsInfo** - Retrieves appliance ID for later lookups and system name for Alexa device naming.

2. **getThermostatInfoList** - Contains current temperature parameters to overwrite when changing temperature.

3. **getGatewayInfo** - Returns data on min and max temperatures of your unit, not used in Alexa Skill.

4. **setThermostatInfo** - _CAUTION: changes your thermostat settings!_ Pass in a new configuration object to adjust your thermostat.

## To Run:

In Terminal:

1. `export ICOMFORT_USERNAME='your icomfort username'`
2. `export ICOMFORT_PASSWORD='your icomfort password'`
3. `yarn test` (alternately, `npm run test`)