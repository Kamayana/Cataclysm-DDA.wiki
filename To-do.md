To-do:
* Baseballs fitting in plastic bottles, give them HARD. Probably many other things as well - there's already a convo about books getting stuffed in bottles for instance.
* Picking items up bypassing a container's weight limit if there are smaller containers inside that they're going into. Also affects insert, but the AIM changes fix that.
* Insert menu ignores a container's volume limits if it has smaller containers inside that could accept it. Throws an error if attempted. AIM changes fix this, but the insert menu will still erroneously show those items. Rather than remove that, the player should have the option to insert to sub-containers via a popup asking them.
* Check all other places where can_contain should be replaced with can_contain_directly.
* Snup: "Wait, damn. There's both inventory_holster_preset and holster_inventory_preset. The second one doesn't seem to be used?"
* Item_Locations getting lost during autosaves. Wasn't able to figure this out, and it's not the biggest issue in the world. Except for inserting, which crashes, make sure my PR fix of that gets through.
* Test AIM inserting from moving vehicle, stealing, etc., the same checks pickup_activity does.
* Make container weight/volume display take valid pockets into consideration, so a backback with only carabiner pockets remaining won't act as though it can accept a rock. The insert menu does this already.
* Refine move all to not enough room spot, it's dropping things on the pavement/beneath you right now.
* Charged items don't show "destination area has too many items" warning, it just silently fails.
* Plungers having rubber.
* Practice recipes should maybe specify they train the proficiencies, rather than just saying they're "missing".
* "Toggle Music" bind option in quick action menu.
* Pocket whitelist item assignment shows pseudo items.
* magic.md spray misspelling
* 6 minutes is still too much time for taking down things like the standing lamp.
* Allow peeking out of hiding places.
* display.cpp 669, {to_translation( "weariness description", "Very" ), c_red }, change "Very" for something better. Strained, Overwork, Fatigued, many options. And Extreme should probably be c_white_red.
* Add ° to temperature displays, #649 of weather.cpp. And fix how temp doesn't even fit in Narrow.
* AIM: moving liquids from inside bottles shows a message about "spilt" liquids. Should handle along with fixing other liquid interactions.
* Perhaps use "ret_val<void> Character::can_wear()"-style handling of insert failures? Or make better use of "make_failure( nullptr, pocket_contain_code.str() )"?
* Reword const std::string &explain = string_format( _( "Can't stash %s while it's not empty" )
* No documentation on "APPLIANCE" vp flag.
* Tow cables don't check for length if moving the towed vehicle.
* i_add_or_drop and put_into_vehicle_or_drop are separate, add an i_add_or_put_into_vehicle_or_drop
* insert_item_activity_actor processes items in the opposite order as wear/pickup/move and it's annoying