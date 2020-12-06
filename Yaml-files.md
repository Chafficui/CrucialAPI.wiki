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

## saveYaml **(Deprecated)**

_Saves FileConfiguration into local file._

**example**  
saveYaml(FileConfiguration file, File dataFolder, String path)  
    Files.saveYaml(file, plugin.getDataFolder(), "lol.yml");    

# Example  
    FileConfiguration file = Files.setupYaml(getDataFolder(), "lol.yml");  
        file.addDefault("hello", "1");  
        file.addDefault("bye", "2");  
        Files.saveYaml(file, getDataFolder(), "lol.yml");    