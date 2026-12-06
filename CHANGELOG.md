# Changelog

## Unreleased
- Vending keypad has letters and numbers (A-D and 1-2: slots A1 to D2, X clears, OK buys). New config `config/realplugs-common.toml`: `tvsNeedPower` (default true) turns the power requirement of Cartridge and CineBloco TVs and consoles on or off.
- CineBloco integration written against the real mod: its screens (tv, tv_parte, tv_crt, monitor, monitor_preto, quadro, telao, telao_parte, projetor) need power from a Real Plugs outlet and are switched off through CineBloco's own POWER control without it. Vending machine: restocking also pulls matching stacks from the inventory, and the item tooltip explains how to restock.
- Vending machine is two blocks tall (both halves full blocks, either half works, new models; machines placed before stay one block). New smart devices: Siren, Sprinkler, Motion Sensor, Heater. Smart Link Tool: the Smart Thermostat now runs linked devices and A/C units (heaters on when cold, fans on when hot, ...). Network Tester item. Case Fan circuit component (a load that cools the whole board while it runs). Optional Cartridge and CineBloco integration: the Real Plugs game console is removed in favour of Cartridge's consoles, an HDMI Link Cable links a console to a TV, and consoles and TVs need power from a Real Plugs outlet. The `cartridge_mod` and `cinebloco` mods are optional dependencies.
- The Raw Computer block is gone: its parts are now Create: Power Grid circuit-board components (Motherboard, CPU, RAM Stick, GPU, SSD, PSU, Battery Pack) you place in the Circuit Design Table. They load the circuit, heat up and overheat like Power Grid's own parts; CPU and GPU have a Cooling setting. The CPU Cooler item was removed (cooling is a CPU/GPU setting, or a Create fan on the board; the Case Fan came back as a board component), and the desktop PC / MOS-on-a-computer feature went with the block.
- Payroll Desk + Paycheck, Multicolor Printer + Printed Page, Parking Permit, Wi-Fi Mesh Node. Vending machine keys fixed: Diegesis anchors a node's model at (8, 0, 8) by default, so the keys floated away from the keypad; they now use anchor (0, 0, 0).
- A/C fixes: 12 V is now full power and 3 V starts an appliance (it needed 6 V before), the A/C shows snow / flame / cloud particles and hums while it runs, the click message shows the voltage, and Cold Sweat is driven through its real API (a world-temperature modifier) instead of potion effects. Game Console redesigned as an NES, TV has two HDMI ports, Vending Machine with an optional Diegesis keypad.
- Home and car update: A/C (window, wall, central), oven, Smart Thermostat, Air Vent, five smart switches, 12 furniture and 12 car blocks, A/C Remote (key bindings, on-item screen), MPocket (MagSafe), Smart Home app, working buttons and knobs on the A/C, oven and thermostat, a TV with two HDMI ports and a bigger picture. See README "Home, climate and car parts". The Java for this was only syntax-checked outside the game (no Minecraft jars here): the first CI build is the real compile test.
- Phones, game consoles, TVs and handhelds. A CHIP-8 virtual machine (`com.realplugs.emu.Chip8`, tested in `tests/emu`) runs real CHIP-8 ROM files (`.ch8`).
  - **Phone**: no GUI. Hold right-click and the phone comes up to your face (first-person animation; the screen lights up, a thumb taps while you left-click). Action bar: time, battery, best Wi-Fi. `/phone text <player> <message>`. Rechargeable: right-click a USB-A, USB-C, Micro-USB or Lightning socket (2 %/s, stay within 8 blocks; it does not draw Power Grid current).
  - **Game Cartridge**: holds a ROM name; sneak + right-click in the air for the next game. Built-in demos `bounce` and `catch`; put your own `.ch8` files (up to 3584 bytes) into `<world>/realplugs_roms/`. No commercial games are included.
  - **Handheld Console**: cartridge in the other hand + right-click inserts, sneak + right-click ejects, right-click plays: the screen shows in the corner, no menu. Rechargeable like the phone (1 % per 30 s of play).
  - **Game Console** and **TV** blocks (one HDMI socket each): put a cartridge in, right-click the body to switch on and take the controls, sneak + right-click ejects. Connect an HDMI cord from the console to the TV and the picture appears on the TV's glass. The TV is whatever is at the other end of the console's HDMI cord.
  - Keys while playing (normal key bindings are off): Q W E R / A S D F / Z X C V / T Y U I are the 4x4 keypad, arrows and Space also work, Backspace stops.
  - Scripts: `scripts/chip8asm.py` (tiny assembler used for the demo ROMs), `scripts/gen_game_blocks.py`.
- Cable types: Cat5, Cat6 and Fibre cables (`realplugs:cat5_cable`, `cat6_cable`, `fibre_cable`), RJ45 on both ends. Each adds delay per hop (2, 1, 0 ticks) and caps packets per second per end (40, 200, none); maximum lengths are 12, 24 and 64 blocks (`data/realplugs/powergrid/wire_types/`). Packets over a cap wait in a queue and are lost only after waiting 5 s. The plain Ethernet cord is unchanged. `getCable(slot)`.
- Quality of service: `setQos(slot, packetsPerSecond, extraDelayTicks)` / `getQos(slot)` limit what leaves a port (also a switch port); saved with the block.
- Firewall log: `getFirewallLog()` / `clearFirewallLog()` (last 64 stopped packets with the rule that stopped them); `rpmon blocked`.
- Lua: `rpweb` pages are stopped after 2 s (also a loop wrapped in `pcall`), cookies in the browser and the server, `session()`, `users_add` / `users_check` for logins, `<button>`, `color` / `bgcolor` / `align` and `style="color:...; background:...; text-align:..."` on div, p, span, font, td, th, center, h1-h3; the browser asks a dynamic DNS server named in `.rpweb_ddns` for names the network does not know.
- New programs: `rpntp` (time server and sync), `rpmail` (SMTP-style server, mailbox server and webmail at `/mail`), `rpbalance` (load balancer: round robin, least connections or sticky, health checks, `X-Served-By`), `rpddns` (dynamic DNS), `rpprint` (print server for CC printers), `rpinstall` (installs all `rp*.lua` from an `rpfiles` server), `rplab` (test-lab web server). Datapack `datapacks/realplugs_testlab` builds a router, switch, access point and two computers with `/function realplugs_lab:build`.
- Wi-Fi roaming: a Wi-Fi port stays on its access point while it is in range and moves only when another one (same name and password) is stronger by its margin (15 signal points; `setRoaming(slot, margin)`, `getRoaming(slot)`); access points are now compared by signal, not distance.
- Public address pools: `setPublicRange(slot, "isp"|"wide"|"compact")` / `getPublicRange(slot)` choose where an uplink's public address comes from (100.64.0.0/10, 44.0.0.0/8 or 198.18.0.0/15). Full IPv6 is not implemented: addresses are IPv4 throughout.
- Network Configurator item: right-click a router, switch, access point or socket to open a settings screen (firewall, DHCP range, per-port address, gateway, DHCP, VLAN, hostname, limits, roaming, Wi-Fi join, access point name/password/range/guest network, public pool). It runs the same methods as Lua, so it needs CC: Tweaked installed (not a computer). Packets `realplugs:config_open` / `config_apply`.
- Ponder scenes: home network, cable types, Wi-Fi roaming and the configurator (schematic `network_showcase.nbt`).
- Tests: `tests/netsim` (cable tiers, QoS, firewall log) and `tests/lua/services.lua`. The Java classes for cables were not compiled outside CI.
- VLANs (`setVlan`, `getVlan`): ports of a switch or the LAN ports of a router only share a segment inside the same VLAN.
- VPN tunnels between routers (`addTunnel`, `removeTunnel`, `getTunnels`): private LANs reach each other through the internet with a shared key.
- Port sniffing (`setSniffer`, `realplugs_sniff` events) and per-port statistics (`getStats`, `resetStats`).
- Wi-Fi: access points can be repeaters (`setUpstream`) and offer an isolated guest network (`setGuestNetwork`); new Wi-Fi Analyzer item that lists the networks around the player.
- Lua: `rpweb` 2 (dynamic `.lua` pages, forms and POST, pictures, tabs, bookmarks, find, directory / search engine with `--list`), `rpadmin` (router admin web page), `rpmon` (traffic monitor and sniffer), `rpfiles` (file server), `rpchat` (chat and mail), `rpdns` (DNS zone file). Tests in `tests/lua` and `tests/netsim` run in CI.
- Websites: `lua/rpweb.lua`, a single CC program with a web server (`rpweb serve`: serves `/www`, HTML pages with `{{hits}}`/`{{time}}`/`{{host}}`, 404 page, sub-folders), a text browser (`rpweb browse`: links, colours, lists, scrolling, mouse, back) and a starter site (`rpweb init`), over the existing TCP connections. Untested in a game; the address, protocol and page rendering code is tested outside CC.
- Wi-Fi Access Point block (`realplugs:wifi_access_point`): one RJ45 port bridged to every port that joined its network by radio within range. Works without a computer (an open network `RealPlugs-XXXX`, 24 blocks); `setAccessPoint`, `setWifiRange`, `getAccessPoint`, `getWifiClients`. Any RJ45 slot is a client: `scanWifi`, `joinWifi`, `leaveWifi`, `getWifi`; the nearest access point with the same name and password is used and a port reconnects when one is in range again. Recipe: Network Switch + lightning rod + redstone. Made by `scripts/gen_wifi_access_point.py`. Untested in-game.
- Firewall for routers and any socket with an uplink: ordered rules (allow / reject / drop; in, out or any direction; udp, tcp, icmp; source and destination address or network; destination port) and a default policy. Answers to traffic from the LAN are always let in; port forwards are checked against the `in` rules. `addFirewallRule`, `insertFirewallRule`, `removeFirewallRule`, `clearFirewall`, `setFirewallPolicy`, `getFirewallPolicy`, `getFirewallRules`, `getFirewallBlocked`. Pings now travel as ICMP so they can be filtered too.
- DHCP server upgrades: leases (a port keeps its address), reservations by MAC (`reserveAddress`, `removeReservation`), an address range (`setDhcpRange`, `getDhcp`), `getDhcpLeases`, `clearDhcpLeases`. Local DNS records on any socket (`addDnsRecord`, `removeDnsRecord`, `getDnsRecords`), resolved for the whole segment before the server-wide uplink names.
- Status lights on routers, switches and access points: a link light and an activity light per port (green / blue for an online WAN / amber blinking), and a radio light on the access point. Drawn by the block entity renderer over unlit lenses in the models (the old always-on green boxes are gone), synced only when something changes.
- Fix: the build failed because the compile-time CC: Tweaked stubs (`src/main/java/dan200`) were missing `LuaException`, `MethodResult` and `IComputerAccess`, and `IPeripheral.attach/detach`. Added them (still excluded from the jar).
- Fix: `PlugSocketBlockEntity` overrode `setRemoved()`, which is final in Create's `SmartBlockEntity`. Uplinks are now dropped in `onChunkUnloaded()` and a periodic sweep in `NetworkManager` removes the uplinks of broken sockets.
- Network Router block (`realplugs:network_router`): 3 LAN ports (one segment) + 1 WAN port. Works without a computer: LAN 192.168.1.1/24, DHCP on, always routing with NAT, and the WAN port goes online (ISP address) as soon as it has a cable. Configurable from CC (`setAddress`, `setDhcp`, `isRouter`). Recipe: Network Switch + redstone + gold ingot. Made by `scripts/gen_network_router.py`.
- Port forwarding on routers (`addPortForward`, `removePortForward`, `getPortForwards`); replies from a forwarded service leave through the same public port, so connections work end to end.
- Network Switch block (`realplugs:network_switch`): 4 RJ45 ports that are always one segment; its ports are not hosts. Recipe: 2 AV panels + an iron ingot. Made by `scripts/gen_network_switch.py` from the AV panel model.
- Networking: TCP-like connections (`listen`, `connect`, `tcpSend`, `tcpClose`, event `realplugs_tcp`) that go through routers, NAT and the internet; raw Ethernet frames inside a segment (`sendFrame`, event `realplugs_frame`); hostnames (`setHostname`, `resolve`; uplink names are server-wide) accepted everywhere an address is. Packets of equal delay are now delivered in the order they were sent.
- Networking for CC: Tweaked: every RJ45 slot is a network interface (own MAC and IP settings) and an Ethernet cord between two RJ45 slots is a link. Point-to-point links, LAN segments (bridge mode = switch), DHCP, routers with gateways and NAT, and a WAN: uplink ports (modems) get ISP addresses (100.64.0.0/10) and reach each other across the server with a latency that grows with distance. UDP-like datagrams arrive as `realplugs_packet` events; `ping` and `scan` included. New classes in `com.realplugs.net`, new methods on the `realplugs_socket` peripheral. Untested in-game.
- New public API, `com.realplugs.api.RealPlugsApi`: other mods can register blocks that accept Ports, and read the state of our sockets and chargers. The built-in port hosts (CC: Tweaked, LittleTiles) now go through it too.
- Ports can now also be stuck on LittleTiles blocks (matched by the `littletiles` registry namespace, like CC: Tweaked blocks: sneak + right-click with a port). Untested: LittleTiles was not available to build against.
- EV chargers: credit paid by card is refunded to the card's bank account when STOP is pressed (Numismatics' `BankAccount.deposit`), not as coins. Coin-paid credit still comes back as coins. Coins are used up first when both were paid. For an authorized sub-account card the money goes back into the main account.
- EV chargers: STOP gives change. Pressing it hands back the unused credit as coins (biggest first, from the coin tags), and takes it off the charger. Only the player who paid the credit gets the change; if somebody else presses STOP the credit stays for whoever paid. (Credit paid by card goes back to the card instead, see below.) Private chargers have no credit, so no change.
- Fix: pulling the cord out of a charger and plugging it into an EV port used up some OTHER plug cord from the inventory and left the Charger Cord item behind (Power Grid takes a cord's item cost from the first item of the same type in the inventory). The pulled-out cord is now its own item, `realplugs:charger_cord` (stack size 1, no recipe, not in the creative tab), so the cord that connects is the one that gets used up.
- EV chargers: pay by Create: Numismatics card. Tapping a card on the coin plate takes 10 minutes' worth (at least 16 spurs) from the card's account via Numismatics' own `IDeductable` API (the same one its depositor uses) and adds it as credit. Optional dependency: the mod still loads without Numismatics.
- Fix: after a Charger Cord was plugged into an EV port, the leftover item stayed in the inventory. A cord whose first end is gone is now deleted, and the charger lets go of its rope as soon as a Power Grid cord sits in its slot.
- EV chargers: the built-in cord can now be plugged into an EV port. Pulling it out gives you a Charger Cord (a real plug cord with its first end in the charger's slot); right-click an EV port with it to connect, or the charger's socket to put it back. The item is deleted whenever it is not its charger's pulled-out cord, so it cannot be used to make free cords.
- Fix: the plug cord and extension cable handlers looked for the cord's first end in the wrong place in Power Grid's cord data (`half` instead of `endpoint`), so the "second end must be the other connector" check never ran and the extension cable's second click could not place the strip.
- EV chargers are now two blocks high, like the pillars in a parking lot: the lower block has the connector socket, coin plate and cable gland; the upper block has a big screen and a button row (price -, price +, private-mode padlock, red STOP bar). Placing a charger needs two free blocks; both halves break together and drop one charger. New hidden blocks `ev_charger_<id>_top`.
- EV chargers: STOP button ends a session at any time (the built-in cord snaps back and the slot goes dead; unused credit stays on the charger). Pull the cord out, insert a plug or press STOP again to start a new session.
- EV chargers: owner and custom fees. Whoever places a charger owns it and can set its price per minute with the - / + buttons (sneak = steps of 8, 0 = free) and toggle private mode with the padlock. Private chargers only work for the owner, for free; Power Grid cords do not power a private charger.
- EV chargers: parking-lot look (hazard-striped plinth, canopy, light bar, bolt badge, framed screen, per-connector colours). `scripts/preview_ev_chargers.py` renders a preview without the game.
- EV chargers: new models (enclosure with hood, plinth, screen bezel, connector socket, gold coin plate, cable gland, status LED) and new 64x64 textures, one per connector with its own colour and pin layout (`scripts/gen_ev_charger_assets.py` regenerates them).
- EV chargers: built-in cord. The connector sits docked in the socket with a cable to the gland; right-click with an empty hand to pull it out (slot occupied and billed) and again to dock it.
- Fix crash "Ticking block entity" (NullPointerException on `tetherOwner`) when loading a world with sockets: Power Grid builds the circuit inside the block entity's super constructor, before our tether arrays existed. They are now created lazily.
- New connector standards: AU (Type I), Micro-USB, DisplayPort.
- New blocks: Wall Outlet (AU), Power Strip (UK), Power Strip (AU), Network & AV Wall Plate (2 Ethernet + 2 HDMI).
- New plugs: AU, Micro-USB, DisplayPort. New adapters: US to AU, AU to US, EU to UK, UK to EU, Micro-USB Wall, DisplayPort to HDMI.
- CC: Tweaked peripheral `realplugs_socket` on every outlet (read slot standards and what is plugged in).
- Plug Cord item (one per connector standard): a real Power Grid cord with a plug on each end. Each end is slot-specific: it fits a matching, free slot, closes that slot's contact and blocks the slot from taking a plug.
- 15 multi-standard plug cords with a different connector on each end (US to USB-A, HDMI to DisplayPort, and so on). The second end has to be the cord's other connector.
- Cords use one box per slot instead of one big box over the plate, and every cord end (including Power Grid's copper cord) is slot-specific.
- Power Grid copper cords also plug into every outlet, strip and panel.
- Ports: socket items (one per connector standard) you place at an exact spot on any CC: Tweaked block; a matching plug can be plugged in.
- Lightning connector: plug, port, Lightning cord, and US/USB-A/USB-C to Lightning cords.
- Ports are now chunky colour-coded boxes (they were thin grey plates that all looked the same).
- Cord ends in outlets, strips and panels are drawn with Real Plugs plug models, at the exact slot position.
- Pocket computer ports: every port is a CC: Tweaked pocket upgrade (craft it on or `pocket.equipBack()`), a matching plug can be plugged in, readable from Lua as `realplugs_port`.
- Fixed plugs and ports stuck on computers being impossible to click: their hitbox sat above the spot instead of centred on it, and is slightly larger.
- Ports are now just the port (a colour-coded bezel with the connector opening), not a box with a port on it, and an outline shows where one will be placed while you hold it.
- Fixed plugged ports always showing the Lightning model (the model overrides were in the wrong order).
- Outlet, strip and panel hot/neutral inputs are now small connectors on the sides of the plate instead of big bars across the front.
- Fixed the hitbox of blocks placed on the floor or ceiling being the wrong way round.
- Ponder scenes for outlets, strips, hubs, panels, plugs, adapters and cords, using the airport and house showcase schematics (camera turned 90 degrees).
- Plug cords (and copper cords) can be plugged into computer ports: a hidden anchor block in front of each port gives the cord something electrical to attach to.
- Fixed a crash when holding a cord and looking at a computer port (the hidden anchor block's shape was empty).
- Pocket computer ports: messages for plugging in and out, and holding a cord now explains that cords can't plug into a pocket computer instead of opening the screen.
- Pocket computer tether: right-click an outlet slot of the same connector with a port-equipped pocket computer to link them. A cable is drawn to your hand, the slot behaves as if a cord were in it, and it snaps when you walk away. Readable from Lua as `isLinked()` / `getLink()`.
- New connectors: VGA, 3.5 mm Aux, RCA, XLR and USB-B (plugs, ports, cords, pocket ports), plus six more two-connector cords (VGA to HDMI, VGA to DisplayPort, Aux to RCA, XLR to Aux, USB-A to USB-B, USB-C to USB-B).
- Extension cables: plug one end into a matching slot, place the strip end on any surface. Eight connectors (US, EU, UK, AU, USB-A, USB-C, HDMI, Ethernet).
- EV chargers: five pay-to-charge chargers (Wall Box Type 1 and 2, Fast Charger CCS and CHAdeMO, Supercharger NACS) and EV port blocks, with five new EV connectors (plugs, ports, cables, pocket ports). Pay with coins (item tags), per-minute billing, price screen. Card payment is not supported yet.
- Crafting recipes for all of the above.

## 1.0.0
- Wall outlets (US, EU, UK), DC jack panel, USB charging hub and three power strips, all real Power Grid electrical blocks.
- Plugs (US, EU, UK, USB-A, USB-C, HDMI, Ethernet, DC barrel) and ten adapters, with connector-standard checks.
- Plugs and adapters can be stuck onto CC: Tweaked computers (visual only).
- Crafting recipes for every block, plug and adapter.
- Metadata (version, dependency ranges) now comes from `gradle.properties`; Architectury is declared as a dependency.
- Build configuration no longer needs the network just to configure the project.
- CI validates models, blockstates, loot tables, recipes and lang entries; tagged releases publish the jar automatically.
- The unfinished placeholder plug/adapter no longer shows in the creative tab.

## Parking, game ROMs, build fix
- Fixed the compile error in `PlugSocketBlockEntity` (the `net` field hid the `net.minecraft` package).
- Parking: Self-Service Pay Station (pay on foot, pay and display receipts), Parking Ticket Dispenser, Parking Exit Station,
  Parking Barrier Gate, Parking Ticket. Coins or Create: Numismatics cards. Position-independent, so it works on Aeronautics ships.
- Games: new original demo games Pong and Breakout; ROM files (.ch8, .c8, .chip8, names with spaces allowed) load from the world's
  `realplugs_roms` folder and from `config/realplugs_roms`; `/roms` lists them. Emulator speed 600 -> 840 instructions per second.

## MOS (MPhone and MTab)
- The phone is now the MPhone and there is a new MTab. Right-click opens MOS: home screen, Clock, Calculator, Notes, Browser,
  App Store, Games, Wallet, Settings. Sneak + hold right-click keeps the old at-the-ear phone.
- App Store (needs Wi-Fi): search, categories, paging, buy with coins or a Numismatics card. Subscriptions (Arcade, Premium) with auto-renew.
- Any number of apps: CHIP-8 games from the ROM folders, `config/realplugs_apps/*.json`.
- Browser for the in-game web: `publishPage` / `unpublishSite` Lua functions on sockets and `config/realplugs_sites`.

## Wi-Fi, gate linking, kiosk models
- MOS Wi-Fi: open networks connect by themselves; tap the signal bars (or "Wi-Fi settings" on the offline screen), tap a network, type the password for locked ones.
- Parking Link Tool: right-click a dispenser/exit station, then each barrier gate; the kiosk opens its linked gates (up to 6). Redstone still works.
- Kiosks rebuilt as taller 3-part models (cabinet, keypad shelf, screen head, hood); rebranded "ParkPoint".

## Held device (first person)
- While MOS is open the MPhone/MTab is drawn in your hand in 3D: the MOS screen is rendered to a texture on a quad floating in front of the camera, with the world behind it, and the mouse taps the 3D screen. `/mosheld` turns it off (flat screen). Falls back to the flat screen by itself if the render fails.

## Ponder
- Added the missing Ponder texts (realplugs.ponder.<scene>.header / text_N) to the lang file; regenerate with scripts/gen_ponder_lang.py after editing a scene.

## Fixes and new things
- Fixed: the Parking Link Tool could not be used on a kiosk (the kiosk's own click handling took the click first).
- Fixed: tapping MOS: the experimental 3D held view is now OFF by default (`/mosheld` turns it on); the normal held view works as before.
- Kiosks use your Blockbench model (parking kiosk.json) with new 16x32 front textures.
- Kiosk options screen (sneak + empty hand on a kiosk, owner only): price, free minutes, time to leave after paying, maximum fee, lot name.
- MOS: lock screen with a PIN (Settings), Phone app (text online players, inbox), Bank app (Numismatics card balance, send money).
- MagSafe Puck: stick it on any surface at the exact spot you click; snap an MPhone/MTab on (right-click), it charges; empty hand opens MOS; sneak takes the device back.
- Portable Solar Generator: 4 built-in sockets, panels slide out and lift (5 fold stages) in daylight and fold shut at night; voltage and internal resistance are constants in PortableSolarBlock.
