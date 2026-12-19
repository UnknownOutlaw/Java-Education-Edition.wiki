# Education Edition
 
**Education Edition** is a mod for Fabric, NeoForge and Forge that brings the chemistry and classroom features of Minecraft Education to Java Edition. It stays as close to the original as possible.
 
This page covers mod version **2.2.3** for **Minecraft 26.1.2**, **Minecraft 26.3**, **Minecraft 1.21.1**, and **Minecraft 1.20.1** on **Fabric**, **NeoForge** and **Forge**, and for **Minecraft 1.12.2** on **Forge**.

### What's new in 2.2.3

- **Minecraft 1.20.1:** A port to Minecraft 1.20.1 on Fabric and Forge.
- The Chemistry Guide is now the Education Edition guide book.
- No more eating sound or crumbs when you shake a glow stick or light a sparkler on 1.21.1 and 1.12.2. They only make their own sounds now, like on 26.1.2 and 26.3.
 
### What's new in 2.2.2
 
- **Minecraft 1.12.2:** a Forge port for 1.12.2, with the same features. See [On Minecraft 1.12.2](#on-minecraft-1122).
- **Board:** it goes up centred on the block you aim at. See [Chalkboards](#chalkboards).
- **Slate recipe:** one stick in the bottom middle, instead of two in the corners.
- **Camera recipe:** gold ingots instead of copper ingots.
### What's new in 2.2.1
 
- **NeoForge and Forge:** the mod now runs on NeoForge and Forge as well as Fabric, on all three Minecraft versions. It's the same mod on every loader.
- **One jar per version:** JEI support is built into every jar and only switches on when JEI is installed. See [Which jar to download](#which-jar-to-download).
- **The Agent Spawn Egg** puts the Agent down facing away from you.
- **Mod list:** the mod's description shows which Minecraft versions and loaders it runs on, and which one the installed jar is for.
### What's new in 2.2.0
 
- **The Agent:** your own robot helper, controlled with `/agent` commands or from Code Builder. See [The Agent](#the-agent).
- **Code Builder:** press **C** to open MakeCode for Minecraft in your web browser, connected to your world. See [Code Builder](#code-builder).
- **NPCs** now press pressure plates, set off tripwires and go through portals, like mobs do.
- **Control tips:** the controls panel shows the Code Builder key.
- **Chemistry Guide:** new pages for the Agent and Code Builder.
## Contents
 
- [Getting started](#getting-started)
  - [Requirements](#requirements)
  - [Which jar to download](#which-jar-to-download)
  - [Installing](#installing)
  - [Turning Education Edition on](#turning-education-edition-on)
  - [Chemistry Guide](#chemistry-guide)
  - [Creative inventory](#creative-inventory)
- [Lab equipment](#lab-equipment)
  - [Element Constructor](#element-constructor)
  - [Compound Creator](#compound-creator)
  - [Lab Table](#lab-table)
  - [Material Reducer](#material-reducer)
- [Elements](#elements)
- [Compounds](#compounds)
- [Lab Table reactions](#lab-table-reactions)
- [Medicines](#medicines)
- [Products](#products)
- [Classroom tools](#classroom-tools)
  - [Chalkboards](#chalkboards)
  - [Permission blocks](#permission-blocks)
  - [World Builder](#world-builder)
  - [NPCs](#npcs)
  - [Camera and Portfolio](#camera-and-portfolio)
- [The Agent](#the-agent)
- [Code Builder](#code-builder)
- [Chemist villager and village labs](#chemist-villager-and-village-labs)
- [Control tips](#control-tips)
- [Commands and game rules](#commands-and-game-rules)
- [JEI](#jei)
- [On Minecraft 1.12.2](#on-minecraft-1122)
- [FAQ](#faq)
- [Reporting bugs](#reporting-bugs)
---
 
## Getting started
 
### Requirements
 
| | Minecraft 26.1.2 | Minecraft 26.3 | Minecraft 1.21.1 | Minecraft 1.12.2 |
| --- | --- | --- | --- | --- |
| [Fabric](https://fabricmc.net/use/) | Fabric Loader 0.19.3 or newer, and [Fabric API](https://modrinth.com/mod/fabric-api) | Fabric Loader 0.19.3 or newer, and Fabric API | Fabric Loader 0.16.0 or newer, and Fabric API | Not available |
| [NeoForge](https://neoforged.net/) | 26.1.2 or newer | 26.3 or newer | 21.1 or newer | Not available |
| [Forge](https://files.minecraftforge.net/) | 64 or newer | 66 or newer | 52 or newer | 14.23.5.2847 or newer |
| Java | Java 25 | Java 25 | Java 21 | Java 8 |
| [JEI](https://modrinth.com/mod/jei) | Optional | Optional | Optional (a recent JEI 19 version) | Optional (JEI 4.16) |
| Internet connection | Only for Code Builder | Only for Code Builder | Only for Code Builder | Only for Code Builder |
 
You need one of the loaders, not all of them.
 
### Which jar to download
 
Each release has ten jars: one for each Minecraft version and loader. Pick the one that matches your Minecraft version and loader.
 
| Minecraft | Fabric | NeoForge | Forge |
| --- | --- | --- | --- |
| 26.1.2 | `education-edition-<version>+26.1.2-fabric.jar` | `education-edition-<version>+26.1.2-neoforge.jar` | `education-edition-<version>+26.1.2-forge.jar` |
| 26.3 | `education-edition-<version>+26.3-fabric.jar` | `education-edition-<version>+26.3-neoforge.jar` | `education-edition-<version>+26.3-forge.jar` |
| 1.21.1 | `education-edition-<version>+1.21.1-fabric.jar` | `education-edition-<version>+1.21.1-neoforge.jar` | `education-edition-<version>+1.21.1-forge.jar` |
| 1.12.2 | | | `education-edition-<version>+1.12.2-forge.jar` |
 
Every jar has JEI support built in. It switches on when JEI is installed, and without JEI the mod works just the same. (Before 2.2.1, JEI support was in separate `-jei` jars.)
 
### Installing
 
1. Install your loader for your Minecraft version: Fabric Loader (and put Fabric API in your `mods` folder), NeoForge or Forge.
2. Put one Education Edition jar, the one for your Minecraft version and loader, in your `mods` folder. Don't install more than one.
3. Start the game and create a world with Education Edition turned on (see below).
On a server, the mod goes on the server and on every player's game, with the same loader.
 
### Turning Education Edition on
 
Everything in the mod is tied to a world setting, like the Education Edition toggle on Bedrock. It's **off by default**, and while it's off nothing from the mod works: the creative tab is hidden, the stations don't work, village labs don't generate, control tips don't show, and the Agent and Code Builder are switched off.
 
| Where | How |
| --- | --- |
| New world | **Create New World → Game** tab → **Education Edition: ON** (under Allow Commands) |
| Existing world | Run `/gamerule edu:education_features true` |
 
The setting is the game rule `edu:education_features`, so it can be switched off again the same way.
 
### Chemistry Guide
 
The **Chemistry Guide** is an in-game book with every recipe in the mod, with pictures, and how the stations, classroom tools, the Agent and Code Builder work. Bookmarks on the side jump to each chapter, and the book opens where you left off.
 
**Recipe:** Book + Glass Bottle (shapeless). It's unlocked by picking up a book.
 
### Creative inventory
 
Everything is in the **Education Edition** creative tab. Its side tabs split it into **Education**, **Lab Equipment**, **Elements**, **Compounds** and **Products**, in the same order as Education Edition. The Agent Spawn Egg is under **Education**. The tab only shows in worlds with Education Edition turned on.
 
---
 
## Lab equipment
 
Four stations do the chemistry. Three can be crafted; the Material Reducer can't.
 
| Station | Recipe (top / middle / bottom row) | What it does |
| --- | --- | --- |
| Element Constructor | Iron Ingot · Glass · Iron Ingot<br>Redstone · Amethyst Shard · Redstone<br>Iron Ingot · Iron Ingot · Iron Ingot | Builds any of the 118 elements from protons, neutrons and electrons |
| Compound Creator | Glass · Glass · Glass<br>Iron Ingot · Cauldron · Iron Ingot<br>Iron Ingot · Redstone · Iron Ingot | Combines elements into compounds |
| Lab Table | Glass Bottle · Glass Bottle · Glass Bottle<br>Iron Ingot · Iron Ingot · Iron Ingot<br>Iron Ingot · (empty) · Iron Ingot | Reacts elements and compounds into new items |
| Material Reducer | No recipe | Breaks blocks and compounds back down into elements |
 
### Element Constructor
 
Set the number of **protons**, **electrons** and **neutrons** with the three sliders (or their + and − buttons). The protons decide which element it is, and the picture shows the atom as you build it. When the numbers make a real element, take it from the output slot.
 
- Changing the neutrons makes an **isotope**: the same element with a different mass. Carbon with 8 neutrons is Carbon-14.
- For a neutral atom, the electrons should match the protons.
### Compound Creator
 
Put elements into the 3×3 grid in the right amounts. If they make a compound, it appears in the output slot, with its formula underneath.
 
The **recipe book** button lists every compound you've unlocked and can fill the grid for you.
 
### Lab Table
 
Put up to nine ingredients on the table and press **Combine**.
 
- A known reaction makes its product (see [Lab Table reactions](#lab-table-reactions)).
- Anything else is used up and turns into **Garbage**, with a random harmless effect: a fizz, smoke, flames or a big (harmless) bang.
The Lab Table has a recipe book too. A Lab Table is also a Chemist's job site.
 
### Material Reducer
 
Put a block or compound in the input slot and the elements it's made of come out below. Most natural blocks can be reduced; for example, Sand gives Silicon and Oxygen. Items that can't be broken down get a red **Can't be reduced** warning.
 
The Material Reducer has no crafting recipe. Get it from the creative inventory, or from a Master Chemist (see [Chemist villager](#chemist-villager-and-village-labs)).
 
---
 
## Elements
 
All **118 elements** are in the mod, each as its own item. Each element has its own number of protons: its atomic number.
 
There are three ways to get elements:
 
- Build them in the **Element Constructor**.
- Break blocks and compounds down in the **Material Reducer**.
- Buy Carbon, Hydrogen, Oxygen, Helium and Sodium from a **Chemist**.
---
 
## Compounds
 
Make compounds in the **Compound Creator** by putting the right elements, in the right amounts, into the grid.
 
| Compound | Formula | Made from | Used for |
| --- | --- | --- | --- |
| Aluminum Oxide | Al₂O₃ | 2 Aluminum, 3 Oxygen | Hardened Glass |
| Ammonia | NH₃ | 1 Nitrogen, 3 Hydrogen | Super Fertilizer |
| Barium Sulfate | BaSO₄ | 1 Barium, 1 Sulfur, 4 Oxygen | |
| Benzene | C₆H₆ | 6 Carbon, 6 Hydrogen | |
| Boron Trioxide | B₂O₃ | 2 Boron, 3 Oxygen | Hardened Glass |
| Calcium Bromide | CaBr₂ | 1 Calcium, 2 Bromine | |
| Calcium Chloride | CaCl₂ | 1 Calcium, 2 Chlorine | Orange Sparkler |
| Cerium Chloride | CeCl₃ | 1 Cerium, 3 Chlorine | Blue Torch, Blue Sparkler |
| Crude Oil | C₉H₂₀ | 9 Carbon, 20 Hydrogen | |
| Glue | C₅H₅NO₂ | 5 Carbon, 5 Hydrogen, 1 Nitrogen, 2 Oxygen | |
| Hydrogen Peroxide | H₂O₂ | 2 Hydrogen, 2 Oxygen | Glow Stick, Elephant Toothpaste |
| Hypochlorite | ClO | 1 Chlorine, 1 Oxygen | |
| Iron Sulfide | FeS | 1 Iron, 1 Sulfur | |
| Latex | C₅H₈ | 5 Carbon, 8 Hydrogen | Balloon |
| Lithium Hydride | LiH | 1 Lithium, 1 Hydrogen | |
| Luminol | C₈H₇N₃O₂ | 8 Carbon, 7 Hydrogen, 3 Nitrogen, 2 Oxygen | Glow Stick |
| Lye | NaOH | 1 Sodium, 1 Oxygen, 1 Hydrogen | |
| Magnesium Nitrate | Mg(NO₃)₂ | 1 Magnesium, 2 Nitrogen, 6 Oxygen | |
| Magnesium Oxide | MgO | 1 Magnesium, 1 Oxygen | |
| Mercuric Chloride | HgCl₂ | 1 Mercury, 2 Chlorine | Red Torch, Red Sparkler |
| Polyethylene | (C₂H₄)₅ | 10 Carbon, 20 Hydrogen | Glow Stick |
| Potassium Chloride | KCl | 1 Potassium, 1 Chlorine | Purple Torch, Purple Sparkler |
| Potassium Iodide | KI | 1 Potassium, 1 Iodine | Elephant Toothpaste |
| Salt | NaCl | 1 Sodium, 1 Chlorine | Heat Block, Magnesium Salts |
| Soap | C₁₈H₃₅NaO₂ | 18 Carbon, 35 Hydrogen, 1 Sodium, 2 Oxygen | Elephant Toothpaste |
| Sodium Acetate | C₂H₃NaO₂ | 2 Carbon, 3 Hydrogen, 1 Sodium, 2 Oxygen | Ice Bomb |
| Sodium Fluoride | NaF | 1 Sodium, 1 Fluorine | |
| Sodium Hydride | NaH | 1 Sodium, 1 Hydrogen | |
| Sodium Hypochlorite | NaClO | 1 Sodium, 1 Chlorine, 1 Oxygen | Bleach |
| Sodium Oxide | Na₂O | 2 Sodium, 1 Oxygen | |
| Sulfate | SO₄ | 1 Sulfur, 4 Oxygen | |
| Tungsten Chloride | WCl₆ | 1 Tungsten, 6 Chlorine | Green Torch, Green Sparkler |
| Water | H₂O | 2 Hydrogen, 1 Oxygen | Bleach, Heat Block |
 
### Natural compounds
 
The Compound Creator can also make three everyday items:
 
| Item | Formula | Made from |
| --- | --- | --- |
| Charcoal | C₇H₄O | 7 Carbon, 4 Hydrogen, 1 Oxygen |
| Ink Sac | FeSO₄ | 1 Iron, 1 Sulfur, 4 Oxygen |
| Sugar | C₆H₁₂O₆ | 6 Carbon, 12 Hydrogen, 6 Oxygen |
 
**Magnesium Salts** (MgSO₄) can only be made at the Lab Table, and **Garbage** is what a failed Lab Table reaction leaves behind.
 
---
 
## Lab Table reactions
 
Put the ingredients on the Lab Table and press **Combine**.
 
| Product | Ingredients | What it does |
| --- | --- | --- |
| Bleach | 3 Water, 3 Sodium Hypochlorite | Turns dyed items white (see [Products](#products)) |
| Ice Bomb | 4 Sodium Acetate | Throw it to freeze the water where it lands |
| Super Fertilizer | 1 Ammonia, 1 Phosphorus | Like bone meal, but one use fully grows a sapling or crop |
| Heat Block | 1 Iron, 1 Water, 1 Charcoal, 1 Salt | Melts snow and ice within 2 blocks, without giving off light |
| Magnesium Salts | 1 Magnesium, 1 Salt | A compound only the Lab Table makes |
| Elephant Toothpaste | 1 Soap, 1 Potassium Iodide, 1 Hydrogen Peroxide | A big foamy reaction that leaves Garbage behind |
| Medicines | 1 Awkward Potion, 1 element | See [Medicines](#medicines) |
 
---
 
## Medicines
 
Each medicine cures one status effect. They can be made at the Lab Table, or brewed in a normal **Brewing Stand**: an Awkward Potion plus one element.
 
| Medicine | Element | Cures |
| --- | --- | --- |
| Antidote | Silver | Poison |
| Elixir | Cobalt | Weakness |
| Eye Drops | Calcium | Blindness |
| Tonic | Bismuth | Nausea |
 
---
 
## Products
 
Products are made on a normal **Crafting Table**. Recipes are listed as top / middle / bottom row.
 
| Product | Recipe | What it does |
| --- | --- | --- |
| Hardened Glass (×3) | Aluminum Oxide ×3<br>Glass ×3<br>Boron Trioxide ×3 | As tough as obsidian against explosions |
| Hardened Glass Pane (×3) | Aluminum Oxide ×3<br>Glass Pane ×3<br>Boron Trioxide ×3 | |
| Hardened Stained Glass (×3) | Aluminum Oxide ×3<br>Stained Glass ×3 (one colour)<br>Boron Trioxide ×3 | All 16 colours, and panes too |
| Colored Torch | Chloride<br>Torch | Burns in the chloride's colour (see below) |
| Underwater Torch | Magnesium<br>Torch | Stays lit under water |
| Underwater TNT | Sodium<br>TNT | Unlike normal TNT, still breaks blocks under water |
| Sparkler | Chloride<br>Magnesium<br>Stick | Sparks in the chloride's colour |
| Glow Stick | Polyethylene down both sides (×6)<br>Middle column: Hydrogen Peroxide, Dye, Luminol | A light you can carry. Hold use to shake it |
| Balloon | Latex down both sides (×6)<br>Middle column: Dye, Helium, Lead | Floats; ties to mobs, boats and fences |
| White wool, carpets and more | Bleach + the dyed item (shapeless) | Bleaches wool, carpets, beds, banners, bundles, harnesses and leather armour white (on 1.21.1: wool, carpets, beds, banners and leather armour, since 1.21.1 has no coloured bundles or harnesses) |
 
### Chloride colours
 
| Chloride | Colour | Torch | Sparkler |
| --- | --- | --- | --- |
| Cerium Chloride | Blue | ✔ | ✔ |
| Mercuric Chloride | Red | ✔ | ✔ |
| Potassium Chloride | Purple | ✔ | ✔ |
| Tungsten Chloride | Green | ✔ | ✔ |
| Calcium Chloride | Orange | | ✔ |
 
### Colours
 
- **Balloons** come in all 16 dye colours.
- **Glow sticks** come in 14 colours: any dye except light gray and black.
### Balloons
 
- Use a balloon on a fence, a boat or a mob to tie it on.
- Light mobs float away with it; heavy ones stay put.
- Punch the balloon to push it, and whatever is tied to it.
- Right-click the balloon or the fence to untie it.
- Ceilings and arrows pop balloons. If one pops high up, whatever was tied to it falls back down.
---
 
## Classroom tools
 
Tools for building lessons and adventure maps.
 
### Chalkboards
 
| Chalkboard | Size | Recipe |
| --- | --- | --- |
| Slate | 1×1 | Green Terracotta ×3<br>Planks ×3 (any wood)<br>(empty) · Stick · (empty) |
| Poster | 2×1 | Two Slates side by side |
| Board | 3×2 | Two Posters, one above the other |
 
- Place a chalkboard on a wall, or on the floor to stand it on legs.
- Slates and Posters grow to the right and up from the block you aim at. A **Board** is centred: its bottom-middle block goes where you aim, and it spreads one block to each side and one block up. All of its blocks have to be free, or it won't place.
- Use it to write on it. The text looks like it does in Education Edition.
- World Builders can **lock** a chalkboard so only World Builders can edit it.
- Chalkboards placed by a World Builder can only be broken by World Builders.
### Permission blocks
 
| Block | Effect |
| --- | --- |
| Allow | Anyone can build above it, even in an immutable world |
| Deny | No one can build above it |
| Border | No one can pass through its column |
 
World Builders ignore all three. The Agent follows them too (see [The Agent](#the-agent)).
 
### World Builder
 
World Builders can build anywhere, edit NPCs and locked chalkboards, and ignore permission blocks. Use `/wb` to give or take it (see [Commands](#commands-and-game-rules)).
 
Only the world's host can use World Builder commands, or owner-level operators on a dedicated server. Players who join someone else's world can't give it to themselves.
 
**Immutable world:** with the `edu:immutable_world` game rule on, only World Builders can change the world, except above Allow blocks.
 
### NPCs
 
- World Builders place NPCs with the **NPC Spawn Egg**.
- Each NPC can have a name, a skin (60 skins in 9 packs, such as scientists, teachers and builders), dialogue, and buttons that run commands.
- Anyone can talk to an NPC. NPCs turn to watch players who come close.
- NPCs press **pressure plates** (every kind, including stone ones), set off **tripwires** and go through **nether portals, end portals and end gateways**, like mobs do. An NPC standing on a plate keeps it pressed, which is handy for holding redstone on.
### Camera and Portfolio
 
| Item | Recipe |
| --- | --- |
| Camera | Planks · Paper · Planks<br>Flint · Redstone · Flint<br>Gold Ingot ×3 |
| Portfolio | Book + Paper (shapeless) |
 
- **Place** the Camera to set it up on its tripod, then click it: it turns to face you, flashes and takes your picture.
- **Sneak and use** the Camera in your hand to take a close-up of what you're looking at.
- Pictures are square, sized to fit a map.
- Every picture goes into your **Portfolio**, where you can add captions or delete pictures.
- **Save as Photo** turns a picture into a **Photo** item, with its caption as the tooltip. **Add Photo** puts photo items back into a portfolio.
- Hold a photo like a map to see its picture: in both hands when the other hand is empty, otherwise in one. Use it to look at it full screen.
- Put a photo in an **item frame** and the picture fills the frame, the way a map does.
- **Export Portfolio** saves all the pictures and captions as a PDF in your `screenshots` folder. Pictures stay sharp in the PDF.
---
 
## The Agent
 
The **Agent** is a small robot that does what you tell it, one block at a time, just like in Education. Every player has their own Agent.
 
### Getting your Agent
 
| How | Where it appears |
| --- | --- |
| **Agent Spawn Egg** (Education tab of the creative inventory) | Where you use the egg, facing away from you |
| `/agent create` | Where you stand, facing the way you're looking |
| Code Builder | Where you stand, when a program that uses the Agent starts |
 
You only ever have one Agent: using the egg or `/agent create` again brings your Agent over instead of making a second one.
 
**Right-click** your Agent to open its **27-slot inventory** (only you can open your own Agent's). It places blocks from it, and keeps what it collects.
 
### Agent commands
 
Directions are `forward`, `back`, `left`, `right`, `up` and `down`, from the Agent's point of view. Slots are numbered 1 to 27.
 
| Command | What it does |
| --- | --- |
| `/agent create` | Brings your Agent to you (and makes one if you haven't got one) |
| `/agent tp` | Brings your Agent to you |
| `/agent tp <x y z> [turn]` | Sends your Agent to a position, optionally facing a direction (in degrees) |
| `/agent move <direction>` | Moves one block |
| `/agent turn left` or `right` | Turns a quarter turn |
| `/agent attack <direction>` | Attacks whatever is there |
| `/agent destroy <direction>` | Breaks the block there; it drops as if mined with the right tool (pick it up with `collect`) |
| `/agent till <direction>` | Tills grass or dirt into farmland, like a hoe |
| `/agent place <slot> <direction>` | Places the block from that slot |
| `/agent collect all` or `<item>` | Picks up nearby items (all of them, or one kind) |
| `/agent drop <slot> <amount> <direction>` | Drops items from a slot |
| `/agent dropall <direction>` | Drops everything it's carrying |
| `/agent transfer <slot> <amount> <slot>` | Moves items from one slot to another |
| `/agent detect <direction>` | Says whether there's a solid block there |
| `/agent detectredstone <direction>` | Says whether there's a redstone signal there |
| `/agent inspect <direction>` | Says which block is there |
| `/agent inspectdata <direction>` | Says the block's data value there |
| `/agent getitemcount <slot>` | Says how many items are in a slot |
| `/agent getitemspace <slot>` | Says how many more items fit in a slot |
| `/agent getitemdetail <slot>` | Says which item is in a slot |
| `/agent getposition` | Says where your Agent is |
| `/agent setitem <slot> <item> <count>` | Puts items straight into a slot (needs cheats) |
 
In command blocks, run Agent commands with `/execute as <player> run agent ...`. From Code Builder, the Agent can also use doors, trapdoors, buttons and levers.
 
### What the Agent can and can't do
 
- It builds and breaks only where its owner could: permission blocks, Immutable World and World Builder all apply. It can't break unbreakable blocks or permission blocks, and only a World Builder's Agent can place permission blocks.
- It stops at Border columns, unless its owner is a World Builder.
- It presses **pressure plates** (every kind), sets off **tripwires**, and goes through **nether portals, end portals and end gateways**. `/agent tp` brings it back from any dimension.
- It keeps the area around it loaded while its owner is online, so it keeps working even far away. When its owner comes back to the world, it picks up where it left off.
- Explosions don't hurt it and it can't be pushed. `/kill` removes it, and it leaves its items behind.
---
 
## Code Builder
 
**Code Builder** connects **MakeCode for Minecraft** to your world, like Education's Code Builder. You write a program with blocks, JavaScript or Python, press Run, and it happens in the game.
 
### Using it
 
1. Open a world with Education Edition turned on.
2. Press **C**. MakeCode opens in your web browser. A link is also posted in chat, in case the browser doesn't open by itself.
3. Make a new project, or open one, and write your program.
4. Press **Run** (the green play button). Press it again to restart, or the stop button to stop.
Code Builder needs an internet connection, since the editor is the MakeCode website. The **C** key can be rebound under **Miscellaneous** in Key Binds.
 
### What programs can do
 
| | Examples |
| --- | --- |
| The Agent | Move, turn, place, destroy, till, attack, collect, drop, use doors and levers, inspect and detect blocks, read its inventory |
| Building | Place and fill blocks, clone areas, test for blocks |
| Mobs and items | Spawn mobs, kill, give items, apply effects, enchant |
| Players | Teleport, say and tell, show titles, change game mode |
| The world | Set the time and weather, change game rules and difficulty |
| Events | Chat commands, blocks broken or placed, mobs killed, the player dying, arrows shot, items used, walking, teleporting, bouncing on slime, taking a picture with the Camera |
 
MakeCode speaks Bedrock's commands, and Code Builder turns them into their Java versions, including Bedrock's block, item and mob names. A few Bedrock-only commands, such as structures and chunk data, have no Java version; MakeCode says they aren't available.
 
### Permissions
 
- Code Builder runs commands as you, so they need the same permissions as typing them in chat.
- The world's **host** and **World Builders** can use operator commands from Code Builder, even in a world without cheats, like in Education.
- World Builder commands only work for the host, as usual.
### Your projects
 
MakeCode keeps your projects in your web browser. The mod opens the editor at the same address every time (normally `http://127.0.0.1:19131`), so the same browser shows the same projects. A different browser has its own list.
 
The editor runs through a small web server the mod starts on your computer, which only your own computer can reach. Only the MakeCode page the mod opened can send commands to your game.
 
### Multiplayer
 
On a server with the mod, each player can open Code Builder on their own computer. Each player's programs run as them, and control their own Agent.
 
### On 1.21.1
 
Blocks and mobs added to Minecraft after 1.21.1 (such as the pale garden blocks, resin, harnesses, the creaking and the happy ghast) don't exist there, so programs that use them get an "unknown block" answer.
 
---
 
## Chemist villager and village labs
 
A villager without a job who finds a **Lab Table** becomes a **Chemist**. Chemists wear a lab coat and goggles.
 
Villages can generate a **Chemist's lab**, with its own design for each village type: plains, desert, savanna, snowy and taiga. Each lab has a Lab Table, a loot chest of chemistry supplies and a villager to move in. Labs only generate in worlds with Education Edition turned on.
 
### Trades
 
At each level, a Chemist offers **two** of the trades listed for that level, picked at random.
 
| Level | Trades |
| --- | --- |
| Novice | 15 Coal → 1 Emerald<br>24 Sand → 1 Emerald<br>1 Emerald → 6 Carbon<br>1 Emerald → 6 Hydrogen<br>1 Emerald → 6 Oxygen |
| Apprentice | 8 Glass Bottles → 1 Emerald<br>2 Emeralds → 6 Helium<br>2 Emeralds → 4 Sodium<br>1 Emerald → 4 Salt<br>1 Emerald → 4 Red Torches |
| Journeyman | 12 Quartz → 1 Emerald<br>2 Emeralds → 2 Luminol<br>3 Emeralds → 1 Bleach<br>3 Emeralds → 1 Lime Glow Stick<br>3 Emeralds → 1 Orange Sparkler |
| Expert | 3 Blaze Powder → 1 Emerald<br>5 Emeralds → 4 Ice Bombs<br>5 Emeralds → 1 Red Balloon<br>6 Emeralds → 1 Antidote<br>6 Emeralds → 1 Tonic<br>8 Emeralds → 2 Underwater TNT |
| Master | 4 Emeralds → 4 Super Fertilizer<br>10 Emeralds → 1 Elixir<br>32 Emeralds → 1 Material Reducer |
 
Because each Master Chemist only offers two of its three trades, not every Master sells the Material Reducer. Try another Chemist if one doesn't.
 
---
 
## Control tips
 
Education Edition's on-screen control tips, using your own key bindings. They only show in worlds with Education Edition turned on.
 
- **Right side:** what your buttons do right now, such as Place, Mine, Attack, Trade, Eat or Drop. The list follows what you're looking at and holding, and moves up out of the way of closed captions.
- **Left side:** press **H** to open a panel of the movement and menu keys, including the **Code Builder** key, and number every hotbar slot with its key. Press **H** again to hide it.
**Turning control tips off:** the **Control Tips** toggle is in **Options → Controls → Key Binds**, the button above Reset Keys and Done.
 
The **H** key (**Show/Hide Control Tips**) and the **C** key (**Code Builder**) are listed under **Miscellaneous** in Key Binds, and can be rebound there.
 
---
 
## Commands and game rules
 
### Commands
 
| Command | What it does |
| --- | --- |
| `/wb` | Turns World Builder on or off for yourself |
| `/wb <players>` | Turns it on or off for those players |
| `/wb <players> true` or `false` | Sets it for those players |
| `/agent ...` | Controls your Agent (see [Agent commands](#agent-commands)) |
 
`/worldbuilder` works the same way as `/wb`. The World Builder commands also work in command blocks, functions and the server console. Only the world's host can run them, or owner-level operators on a dedicated server.
 
### Game rules
 
| Rule | Default | What it does |
| --- | --- | --- |
| `edu:education_features` | `false` | Turns all of the mod's content on or off |
| `edu:immutable_world` | `false` | Only World Builders can build, except above Allow blocks |
 
---
 
## JEI
 
With [JEI](https://modrinth.com/mod/jei) installed, JEI shows:
 
- Element Constructor, Compound Creator, Lab Table and Material Reducer recipes, each in its own category.
- The medicines in JEI's brewing tab.
- An information page for the Agent Spawn Egg.
- Recipe books are kept clear of JEI's item list.
The mod doesn't need JEI to play. On 1.21.1, use a recent JEI 19 version. JEI support works the same on Fabric, NeoForge and Forge.
 
---
 
## On Minecraft 1.12.2
 
The 1.12.2 jar is for **Forge 14.23.5.2847 or newer** and has the same features as the other versions: the chemistry tables, elements and compounds, the products and medicines, chalkboards, NPCs, the Camera and Portfolio, the permission blocks and World Builder, the Agent, Code Builder, control tips, Chemist villagers and their labs, and JEI support (JEI 4.16).
 
A few things work differently, because Minecraft 1.12.2 is older:
 
- **Turning it on:** in **Create New World → More World Options**, click **Education Edition: ON**. In an existing world, run `/gamerule edu:education_features true`.
- **Recipes:** items that came to Minecraft after 1.12 are swapped for the nearest 1.12 ones. The Element Constructor uses **Nether Quartz** in place of an Amethyst Shard. Black, brown, blue and white dye are **ink sacs, cocoa beans, lapis lazuli and bone meal**.
- **Bleach** works on wool, carpets, beds, banners and leather armour (1.12 has no bundles or harnesses).
- **Village labs:** 1.12 has plains, desert, savanna and taiga villages, but no snowy ones, so there's no snowy lab. The labs use torches and glowstone where newer versions have lanterns, plain logs for stripped ones, and regular sandstone for cut and smooth sandstone.
- **Commands:** `/wb [player] [true|false]` and `/agent ...` work as in the other versions.
- **Code Builder:** Bedrock's block names are turned into 1.12's. Blocks and mobs added after 1.12 don't exist there, so programs that use them get an "unknown block" answer.
---
 
## FAQ
 
**Nothing from the mod shows up.**
Education Edition is off by default. Turn it on when you create the world, or run `/gamerule edu:education_features true` in an existing one.
 
**Where can a Material Reducer be found?**
It has no crafting recipe. Take it from the creative inventory, or buy it from a Master Chemist. Not every Master Chemist sells it.
 
**`/wb` won't run.**
Only the world's host (or an owner-level operator on a dedicated server) can use World Builder commands.
 
**Pressing C doesn't open Code Builder.**
Code Builder only works in worlds with Education Edition turned on. Check that C isn't bound to something else in Key Binds, and look in chat: the link to the editor is posted there too. If chat says Code Builder couldn't start, the game log says why.
 
**MakeCode says "Open a world to run your code".**
Programs run in the world you're playing in. Open a world, then press Run again.
 
**MakeCode says a command isn't available in this version of the game.**
That command is Bedrock-only and has no Java version (structures and chunk data, for example).
 
**My MakeCode projects are gone.**
They're saved in the web browser. Open Code Builder in the same browser you used before.
 
**My Agent disappeared.**
Use `/agent tp` to bring it back to you, even from another dimension. If it was removed with `/kill`, its items are where it was, and `/agent create` gives you a new one.
 
**Where did the Control Tips setting go?**
It's in the Key Binds menu. See [Control tips](#control-tips).
 
**Which jar is the right one?**
The one ending in your Minecraft version and loader, such as `+26.1.2-fabric`, `+26.3-neoforge`, `+1.21.1-forge` or `+1.12.2-forge`. JEI support is in all of them. See [Which jar to download](#which-jar-to-download).
 
---
 
## Reporting bugs
 
Found a bug, or something that doesn't match Education Edition? Open an issue on the repository's **Issues** tab, with your mod version, Minecraft version, loader and the other mods you have installed.
 
*This is a fan port, not affiliated with Mojang or Microsoft. Code Builder opens Microsoft's MakeCode for Minecraft website, which isn't part of the mod.*