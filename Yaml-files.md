# Methods
## setupYaml

_Creates a yaml file in a defined path of a plugin folder, if not already exists._
_You must pass the plugin folder of your own plugin with getDataFolder() and the name of the file, or a path._
_It returns the FileConfiguration you can work with._

**example**  
setupYaml(File dataFolder, String name)  
`FileConfiguration file = Files.setupYaml(plugin.getDataFolder(), "lol.yml");`  
or  
setupYaml(File dataFolder, String path, String name)  
`FileConfiguration file = Files.setupYaml(plugin.getDataFolder(), "hello\lol.yml");`