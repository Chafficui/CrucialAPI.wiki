## setStack
_Returns a wanted ItemStack._  
  
**example**  
setStack(Material material)  
`ItemStack stack = Stack.setStack(Material.BIRCH_WOOD);`  
or  
setStack(Material material, String name)  
`ItemStack stack = Stack.setStack(Material.BIRCH_WOOD, "Birch");`  
or  
setStack(Material material, String name, List<String> lore)  
`ItemStack stack = Stack.setStack(Material.BIRCH_WOOD, "Birch", Arrays.asList("This is a birch."));`  
or  
setStack(Material material, String name, List<String> lore, boolean shiny) **@Deprecated**  
`ItemStack stack = Stack.setStack(Material.BIRCH_WOOD, "Birch", Arrays.asList("This is a birch."), true);`  
or  
setStack(String head, String name, List<String> lore)  
`ItemStack stack = Stack.setStack("Steve", "Head", Arrays.asList("This is Steve's head."));`  