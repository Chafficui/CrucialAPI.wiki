# Create a custom Item
`CrucialItem item = new CrucialItem();`    
`item.setName("MyItem");`    
`item.addLore("A basic Item");`    
`item.setMaterial("DIRT");`    
`//for heads:`    
`//item.setMaterial("HEAD:just_felixx");`    
`item.setCrafting(new String[]{AIR, AIR, AIR, AIR, DIAMOND, AIR, AIR, AIR, AIR});`    
`item.setType("STANDARD");`    
`item.register();`    
    
# Get the ItemStack of a custom drug
`item.get();`

# Remove Item
`item.delete();`    
**or**    
`CItem.deleteItem(item)`

# Get custom Item
_Get one custom Item by name_    
`CrucialItem item = CItem.getCrucialItemByName("MyItem");`    
    
_Get all custom Items_    
`CrucialItem[] items = CItem.getRegisteredCrucialItems();`