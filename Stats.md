## addChart
_Adds a chart to your bstats site._

### Stat creation
1. Go to https://bstats.org and register an account.  
2. Press add plugin and after filling in your plugin name press add plugin.  
3. Copy your plugin id.  
4. Add the following to your main class:  
`Stats.addChart(pluginid, this, pluginname, nameofstat, provideddata);`