## getVersion
_Basic method to test wether the server software version is compatible to the plugin._  
_Returns true or false._  
  
**example**  
getVersion(String[] validVersions)  
`if(Server.getVersion(new String[]{"1.16", "1.15"}));`

## getLogger
_Basic method to get a Logger._  
  
**example**  
getLogger(String name)  
`Server.getLogger("CrucialAPI").info("Enabled");`