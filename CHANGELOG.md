# SkillUp & Profit Forever

## 1.6.8

- No more pop-up windows after updates or reloads: the What's new window only appears for updates that are announced, and only once. A newer version is mentioned in chat, without a pop-up. `/csu news` shows the notes any time.

## 1.6.7

- Cheapest and Level + Earn: a grey icon button after Red / Yellow / Green also shows recipes that no longer give a skill-up (hidden by default, always listed last).

## 1.6.6

- Shift-click a recipe in the list, the Simple view or the recipe card to put the **recipe link** in chat (it shows the mats it needs). Ctrl+Shift-click links the made item. Shift-click a mat links the mat.
- If the chat box isn't open, it opens with the link in it.

## 1.6.5

- **Search box** in the recipe list header: matches part of a recipe name or of one of its mats. Esc or the x clears it.
- **MAKE column** right next to the recipe name: how many you can craft right now from the mats in your bags (all modes). Click the heading to sort by it.
- Recipe card: Craft / Craft all and the button beside it share the row without overlapping. When the text doesn't fit they switch to short icon labels (hammer, coin, tick, spyglass); hover shows the full text.

## 1.6.4

- **Item colour filter**: purple / blue / green / white squares next to the Mode button show or hide recipes by the colour of the item they make (white also hides grey). Enchants always show.
- **Best Profit grouped by item colour**: Epic (purple), Rare (blue), Uncommon (green), Common (white), most expensive first in each group. The Group button switches between item colour, type and off.
- Fixed: Blizzard's profession window came back without its Create button. It is now hidden off-screen at its normal size instead of being shrunk.

## 1.6.3

- Fixed: switching to Blizzard's profession window was blocked by the game ("Interface action failed because of an AddOn") and left it closed. The profession is no longer reopened on a timer.
- Craft, Craft all and Enchant in the addon window open the profession out of sight, so Blizzard's window doesn't pop up, even if you last switched to it.

## 1.6.2

- **Craft all**: the recipe card's gold button crafts everything your bags have mats for, with Craft x1 on its left. The Craft Queue button is now Craft all (N).
- Crafting from the queue or the Simple view opens the profession out of sight: no Blizzard window and no big addon window popping up.
- **One window at a time**: Blizzard's profession window or SkillUp & Profit. A SkillUp & Profit button on Blizzard's title bar and a Blizzard Window button in the addon switch between them.
- **Mats From Bank** button next to Mats From Bags (same switch as Count bank items).
- **Sell crafted** on the Auction House: posts what you crafted, 1 silver under the cheapest other seller. Mats you make for other recipes, soulbound items and things worth more at a vendor are left alone. Right-click skips an item.
- Auction House buttons are now small icons on the top border, with hover explanations.
- Errors: only the red box above the crafting bar, fading out after 4 seconds, no sound.
- The crafting bar shows the made item's icon (the game gave crafts the WoW logo).

## 1.6.1

- **Simple view**: filters (Can make, the four colours), a search box, and recipes sorted like Blizzard's list (highest level first).
- Click a recipe in the Simple view to see its mats with have / need, a tick box to use or switch off each one, and the Buy / Make switch for mats you can make.
- Fixed: switching to the Blizzard profession window no longer leaves it squashed.

## 1.6.0

- **Make your own mats**: when a recipe needs something you can make yourself (Bolt of Silk Cloth, cured hides, Bronze Tubes, bars from Mining), each such mat gets a **Buy / Make** switch. Make shows the raw mats under it with their own Buy buttons, the Buy button becomes **Make N**, and Craft makes them first. Until you choose, the cheaper way is used.
- Making those mats counts toward your skill points in the cost per point.
- **Enchanting**: an **Enchant** button puts the enchant on gear with no enchant (in your bags or worn), or on your own gear (asks for a second click). One click per skill-up.
- **Craft Queue** puts the mats you make yourself in front of the recipe that needs them.
- **Simple view**: a small window with just your recipes, how many you can make from your bags, and a Craft / Enchant button on each (Shift-click crafts all). Switch with Simple / Full; remembered. `/csu simple`.
- **Crafting bar**: recipe icon, crafts left and seconds. Drag it anywhere; on/off and size in Options (`/csu bar` to move it).
- **Clear errors**: no materials, no anvil, no cooking fire and other crafting errors show in red above the crafting bar and on the window. Craft (0) tells you what's missing.
- **What's new** window after an update (`/csu news`), and a notice when someone in your guild or group has a newer version.
- **Graphite** theme (dark grey) is the new default. Mats bought on the AH show **In Mail** until you take them out.

## 1.5.0 (first public release)

- Four modes: **Normal** (every recipe A to Z), **Cheapest** (cheapest mats per skill point), **Level + Earn** (skill up and sell what you make at the vendor or the AH, whichever pays more) and **Best Profit** (most gold per craft).
- **Real profit** counts the Auction House: the 5% cut comes off, and the deposit is shown (8h auction by default, `/csu ah 2|8|24` to change; you get it back when the item sells) with what you lose if it doesn't sell.
- Clear numbers for every recipe: what the mats cost, what comes from your bags (and what those would sell for), what the item sells for, and the profit.
- **Mats From Bags**: OFF / ON (mats you have count as free) / Only Bag Items (only what you can make from the items you tick in the bag list).
- Scan AH, then buy exactly the cheapest ones you need in one click. If someone was faster, it goes back to Scan AH. What you bought counts as yours while it waits in the mailbox, so Buy only asks for what's still missing.
- Groups (Chest, Legs, Potion, Elixir...), hide gear below a level, resizable window.
- **Craft Queue**: queue recipes and amounts; it adds up all the mats and shows bags, bank, mailbox and what's left to buy, with a Buy button per mat. **Count bank** makes bank items count as yours, and when you open your bank the mats the queue still misses go to your bags by themselves (just enough, stacks are split). **Craft next** crafts down the queue.
- **Options**: five layouts (Classic, list and recipe side by side, bag items as a tab, list on top, profession tabs) and a scale for the whole addon (window, icon, arrow).
- Tells you when you can learn the next rank (Journeyman, Expert, Artisan) and where: trainer, book or quest, for your faction.
- **Show the way**: a step-by-step route to the trainer (walk, fly, boat, zeppelin, portal) with a map pin and its own on-screen arrow (like TomTom's) pointing at the next stop: green ahead, yellow to the side, red behind, plus distance and time to arrive. No TomTom needed. `/csu arrow` shows or hides it.
- Craft from this window: Blizzard's profession window stays open but hidden (switch back with the Window button).
- Floating icon; X hides the window into it and keeps everything open.
- Fishing, Herbalism and Skinning are left out (nothing to craft).
