## Data available:

By running `yarn getData`, you can retrieve your appliance ID for running further data retrievals/running the [icomfort-js mocha tests](https://github.com/deHugo/icomfort-js#testing). All but the first are commented out by default.

1. **getSystemsInfo** - Retrieves appliance ID for later lookups and system name for Alexa device naming.

2. **getThermostatInfoList** - Contains current temperature parameters to overwrite when changing temperature.

3. **getGatewayInfo** - Returns data on min and max temperatures of your unit, not used in Alexa Skill.

4. **setThermostatInfo** - _CAUTION: changes your thermostat settings!_ Pass in a new configuration object to adjust your thermostat.

## To Run:

In Terminal:

1. `yarn getData` (copy Gateway_SN from response)
2. `export ICOMFORT_USERNAME='your icomfort username'`
3. `export ICOMFORT_PASSWORD='your icomfort password'`
4. `export ICOMFORT_GATEWAY_SERIAL='your gateway serial'` (from Step 1)
5. `yarn test` (alternately, `npm run test`)