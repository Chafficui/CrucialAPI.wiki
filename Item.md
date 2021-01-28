## addCustomItem
_Adds a custom item which can be crafted ingame._  
_Returns whether it was successful._  

**example**  
ItemStack addCustomItem(String id, String name, String material, String[] ingredients)  
//id => identifier to access the recipe later: "name + id".  
//name => name of the Item  
//material => name of the material  
//ingredients => List of all ingredients:  
// 0 1 2  
// 3 4 5  
// 6 7 8  
`return Item.addCustomItem("1", "birch", "BIRCH_LOG", new String[]{AIR,BIRCH_WOOD,AIR,AIR,BIRCH_WOOD,AIR,AIR,BIRCH_WOOD,AIR});`  
  
_You can also add a lore or use your own ItemStack:_  
  
**example**  
addCustomItem(String id, String name, List<String> lore, String material, String[] ingredients)  
//lore => Lore of the item  
`return Item.addCustomItem("1", "birch", Arrays.asList("This is birch"), "BIRCH_LOG", new String[]{AIR,BIRCH_WOOD,AIR,AIR,BIRCH_WOOD,AIR,AIR,BIRCH_WOOD,AIR});`  
or  
addCustomItem(String id, ItemStack stack, String[] ingredients)  
//stack => ItemStack that was already created  
`return Item.addCustomItem("1", new ItemStack(Material.BIRCH_LOG), new String[]{AIR,BIRCH_WOOD,AIR,AIR,BIRCH_WOOD,AIR,AIR,BIRCH_WOOD,AIR});`  
## addCustomHead
_Adds a custom head which can be crafted ingame._  
_Returns whether it was successful._  

**example**  
ItemStack addCustomHead(String id, String name, List<String> lore, String head, String[] ingredients)  
//id => identifier to access the recipe later: "name + id".  
//name => name of the Item  
//lore => Lore of the item  
//head => name of the a playerhead  
//ingredients => List of all ingredients:  
// 0 1 2  
// 3 4 5  
// 6 7 8  
`return Item.addCustomHead("1", "head", Arrays.asList("This is head"), "Steve", new String[]{AIR,SKULL,AIR,AIR,BIRCH_WOOD,AIR,AIR,BIRCH_WOOD,AIR});`  