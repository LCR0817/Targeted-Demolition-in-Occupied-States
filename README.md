# Targeted Demolition in Occupied States

**English** · [简体中文](./README.zh-CN.md)

*Victoria 3 1.15.x · Single-player · English and Simplified Chinese*

During a war, you can demolish building levels belonging to a single owner in an enemy state your country partially or fully occupies. Other owners keep their levels.

For example, if a company owns 10 levels of a level 15 steel mill and you demolish 4 of its levels, the company keeps 6. The mill drops to level 11, and the other owners keep all 5 of their levels.

## How to use

1. **Make a separate save and pause the game.** Demolition cannot be undone.
2. Right-click a supported building and choose **Targeted Demolition**.
3. Select an owner on the left. Use the keypad on the right to enter how many levels to remove. **Clear** resets the number. **All** selects the owner's entire share.
4. Check the owner and the remaining levels, then click **Demolish** once. The panel warns you if this will destroy the entire building.

If the total is unverified, reopen the panel and check the ownership breakdown. If needed, advance one day and check again. **Do not confirm a second time.** Your selection expires when the day changes.

## Supported buildings and owners

The mod supports [44 building types](./common/scripted_triggers/dob4.txt#L1-L48), including steel mills, coal mines, farms, and shipyards. You can select governments, company headquarters, financial districts, manor houses, and the building's workforce. Owners can be from your country, an enemy country, or a third country.

If the panel cannot apply the remaining level count, try a different amount. The [supported ranges](./common/scripted_triggers/dob4.txt#L76-L103) depend on the owner type and, in some cases, the owner's location.

Avoid enabling other mods that replace `right_click_menu.gui` or `building_details_panel.gui` at the same time.
