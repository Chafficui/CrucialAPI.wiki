# Create a custom Item
`CrucialItem cItem = new CrucialItem();`    
`cItem.setName("MyItem");`    
`cItem.addLore("A basic Item");`    
`cItem.setMaterial("DIRT");`    
`//for heads:`    
`//cItem.setMaterial("HEAD:just_felixx");`    
`cItem.setCrafting(new String[]{AIR, AIR, AIR, AIR, DIAMOND, AIR, AIR, AIR, AIR});`    
`cItem.setType("STANDARD");`    
`cItem.register();`    
    
# Get the ItemStack of a custom drug
`cItem.get()`

# Remove Item
`cItem.delete()`