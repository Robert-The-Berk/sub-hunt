# Sub Hunt

A turn-based submarine hunt on a 40×26 sonar plotting table. An enemy sub is stalking a friendly convoy on its way west to the escape line; find it with active pings and passive sonobuoys, sink it with depth charges, and keep the convoy afloat.

The repository is a small static site, no build step and no dependencies beyond two Google Fonts:
- `index.html` — the site's front door: a landing page with **Play**, **The Wardroom** and a short pitch.
- `game.html` — the game itself. Open this directly if you just want to play.
- `wardroom.html` — your service record (rank, tonnage, every medal) as its own page, reading the same browser-saved data the game does.
- `site.css` — the shared look for the two site pages above; the game has its own styles built in.

## Era
At the top of the command screen, choose **Modern** or **World War II**. WWII is the Battle of the Atlantic: the same eight nations, but period hardware. Escorts are corvettes and destroyers hunting with **ASDIC, a Hedgehog ahead-throwing mortar and depth charges** (no torpedoes, no towed arrays); your own boat is a diesel fleet submarine (Gato, T-class, I-boat) that must manage its battery; the patrol aircraft are flying boats (Catalina, Sunderland, Canso) with depth charges and the first sonobuoys; and the enemy are **U-boats** — the Type VIIC workhorse, the long-range Type IX, the fast, quiet Type XXI *Elektroboot*, and the Seehund midget, every one diesel-electric and forced to surface or snorkel to charge. There is no helicopter in WWII. Everything else — the plotting table, the thermal layer, the depth-charge attack run, campaigns, difficulty and the service record — works the same.

### Day and night (WWII)
A day/night clock runs in the top corner of the plotting table, and the map darkens at night. The cycle changes how the U-boat fights, so the two halves of the day play very differently:

- **By day** the U-boat stays **submerged** on its battery — silent, slow, and hunted the classic way, on ASDIC and depth charges. The longer it runs down there the flatter its battery gets, and a flat battery with no one on top of it will force it to snorkel: shallow, slow and loud.
- **By night** it **surfaces** to run flat out for the convoy and recharge. On the surface it is **invisible to sonar** — pings and passive buoys get nothing — but it is a clear contact on **radar**, which sweeps automatically each turn and marks any surfaced boat within range of the escort. Because it is riding on the surface it is also shallow, so a shallow-set depth charge still kills.
- Catch it on the surface and it **crash-dives**, going deep and staying down a while before it dares come up again.

The rhythm is a real one: hunt the submerged boat by day, and by night watch the radar and pin it before it reaches the ships.

### Hedgehog and Huff-Duff (WWII)
Escorts with a Hedgehog (most of them — Japan, Australia, the Soviet Union and China's river gunboats made do with depth charges alone) fire it as its own weapon, separate from depth charges, and it works nothing like them:

- It's **ahead-thrown**, a short-range mortar pattern, not a depth charge dropped astern over the datum.
- It's **contact-fuzed**: there's no depth to set, and no guessing which side of the thermal layer the boat is on — it only goes off on a direct hit, so a hit is a kill regardless of depth.
- A **miss is silent**. No blast, no shock wave, no spooked boat, no decoy, no crossing the layer — the contact holds and you can fire again right away. That's the real tradeoff against depth charges: a tighter kill radius, for a miss that costs you nothing but the round.

**Huff-Duff** (HF/DF, high-frequency direction-finding) catches the U-boat's own radio traffic. It's most likely to come through while the boat is **surfaced and running by night**, or **snorkelling to report in by day** — and unlike radar, it only ever gives a **bearing, never a range or an exact position**: a line on the plot, not a box around the boat.

## Title screen
Opening the game lands on a title screen, not straight into a hunt: **New hunt** (first time, this leads into choosing your command below; after that it jumps straight back into a fresh quick hunt with your last settings), **Continue campaign** (only shown when a campaign is actually under way), **Service record** and **How to play**. The in-hunt menu's **Resume hunt** becomes **Back to title** whenever no hunt is currently running, so you're never stuck looking at an empty plotting table.

## Choose your command
The first time you play, pick a **navy** and a **platform** (change them any time with **Change navy or platform**). Platforms are real types in service with each navy; in the game their numbers are rounded traits based on public descriptions, not real performance figures. The enemy is always a fictional opposing force.

| Navy | Surface ship | Submarine | Helicopter |
| --- | --- | --- | --- |
| United States Navy | Arleigh Burke-class destroyer: hull sonar, towed array, Mk 54 torpedoes, VL-ASROC | Virginia-class (nuclear) | MH-60R Seahawk: ALFS dipping sonar, Mk 54 torpedoes |
| Royal Navy | Type 23 frigate: Sonar 2087 towed array and variable-depth active sonar, Sting Ray torpedoes | Astute-class (nuclear) | Merlin HM2: FLASH dipping sonar, Sting Ray torpedoes |
| French Navy | FREMM (Aquitaine-class) frigate: CAPTAS-4 towed active/passive sonar, MU90 torpedoes | Suffren-class (nuclear) | NH90 Caïman (NFH): FLASH dipping sonar, MU90 torpedoes |
| Japan Maritime Self-Defense Force | Mogami-class frigate: OQQ-25 variable-depth and towed sonar, Type 12 torpedoes, Type 07 VLA | Taigei-class (diesel-electric) | SH-60K: HQS-104 dipping sonar, lightweight torpedoes |
| Royal Australian Navy | Anzac-class frigate: hull sonar only, MU90 torpedoes | Collins-class (diesel-electric) | MH-60R Seahawk: ALFS dipping sonar, Mk 54 torpedoes |
| Royal Canadian Navy | Halifax-class frigate: hull sonar and CANTASS towed array, Mk 46 torpedoes | Victoria-class (diesel-electric) | CH-148 Cyclone: HELRAS dipping sonar, Mk 46 torpedoes |
| Russian Navy | Udaloy-class destroyer: bow sonar and towed array, heavy torpedoes, Rastrub, RBU-6000 rockets | Yasen-class (nuclear) | Ka-27PL Helix: dipping sonar, lightweight torpedoes |
| People's Liberation Army Navy | Jiangkai II-class frigate: towed array and variable-depth sonar, Yu-7 torpedoes, Yu-8, Type 87 rockets | Shang-class (nuclear) | Z-20F: dipping sonar, MAD, Yu-7 torpedoes |

### Your opponent
After your navy, choose who you are fighting: any other navy, or the **fictional opposing force** (Leviathan, Whisper, Mako and Minnow, the original boats). A real opponent fields only the kinds of submarine it actually operates, and enemy warships in submarine missions use its real classes.

| Opponent | Ballistic-missile | Diesel-electric | Nuclear attack | Hunters (submarine missions) |
| --- | --- | --- | --- | --- |
| United States | Ohio-class | none | Los Angeles-class | Arleigh Burke-class destroyers |
| United Kingdom | Vanguard-class | none | Astute-class | Type 23 frigates |
| France | Triomphant-class | none | Suffren-class | FREMM frigates |
| Japan | none | Sōryū-class | none | Mogami-class frigate, Abukuma-class destroyer escort |
| Australia | none | Collins-class | none | Anzac-class frigates |
| Canada | none | Victoria-class | none | Halifax-class frigates |
| Russia | Borei-class | Kilo-class (Project 636.3) | Yasen-class | Udaloy-class destroyer, Steregushchiy-class corvette |
| China | Jin-class | Yuan-class | Shang-class | Jiangkai II-class frigate, Jiangdao-class corvette |

Chinese units go by their NATO reporting names (Jiangkai II is the Type 054A, Jiangdao the Type 056A, and Jin, Yuan and Shang the Type 094, 039A and 093). Each real boat behaves like its kind of submarine (a boomer like Leviathan, a diesel boat like Whisper, an attack boat like Mako) but carries its real name and approximate submerged displacement, which sets its size and how strongly it echoes. Midget subs exist only in the fictional force. A campaign mission that calls for a kind of boat your opponent doesn't have uses the nearest kind it does. Silent Dawn, the secret defector, is always fictional.

Platforms:
- **Task force (classic)**: the original all-seeing ASW commander with sonobuoys and depth-charge attack runs. Its campaign is Fleet ASW.
- **Surface ship**: command your navy's frigate or destroyer (below). Convoy escort, barrier patrol and time strike. Its campaign is Escort Group.
- **Submarine**: your navy's attack submarine in the hunter-killer mission (below). Its campaign is Silent Service. Diesel-electric boats are the quietest but slower at speed.
- **Helicopter**: fly your navy's ASW helicopter from a ship (below). Convoy escort, barrier patrol and time strike. Its campaign is Flight Quarters.
- **Patrol aircraft**: fly your navy's land-based maritime patrol aircraft (below). Convoy escort, barrier patrol and time strike. Its campaign is Maritime Patrol.
- **Task group** (below): command the frigate, her helicopter and a land-based patrol aircraft together in one mission, one turn at a time. A single stand-alone hunt, not yet part of the campaign system. Modern era only.

## Surface ship
You command your navy's frigate or destroyer (teal; a dotted line astern is its towed array). You see the surface picture, but the sub can hear you and may torpedo you.
- **Steer** (key 3) sets a course at **Slow** (1 square a turn, quiet, sonar sharp) or **Fast** (2 squares, loud, towed array nearly deaf). Orders are free.
- **Hull sonar** (HULL tab): short range, shallow. **Towed array** (TA tab, if fitted): streamed deep astern, long range, the best ear on the ship at Slow.
- **Ping** (key 1, unlimited) uses the hull sonar; ships with a variable-depth sonar ping deep, and further, when you set Deep. Everyone hears it.
- **Torpedo** (key 5): an aim point within 8 nmi of the ship; it runs there, switches on and searches 3 nmi around. **Stand-off** (key 6; VL-ASROC, Type 07 VLA, Rastrub or Yu-8): a rocket drops a torpedo, already searching, at any point within 20 nmi. **ASW rockets** (key 2; RBU-6000 or Type 87): close-in attack runs within 5 nmi. Set every weapon to the sub's depth. Lightweight torpedoes ignore surface ships.
- The sub hears the ship (especially at Fast), evades, and may fire at you inside 12 nmi; the ship streams a torpedo decoy twice. You lose if the ship is sunk or out of weapons, as well as by the mission's own conditions.

## Helicopter
You fly your navy's ASW helicopter (teal rotor) from a **home ship** marked **H** — it sails with the convoy, or holds station on the other missions. You see the surface picture; the submarine cannot hear or shoot a helicopter, but it hears your dipping sonar and your torpedoes going in. Each navy flies a real type (below), carrying a few torpedoes a sortie out of a larger magazine aboard the ship.
- **Fly** (key 3): click to fly there, 6 nmi a turn, straight over islands. Flying a leg costs a turn and a turn of **fuel**. Flying also raises the dipping sonar.
- **Dipping sonar** (key 1): flying, it **lowers the dome** and listens where you hover (a turn); dipped, key 1 **pings** out to 14 nmi — the best way to pin the sub down, but it hears the ping. Set it above or below the layer (Shallow/Deep) to match the sub. Fly to move and the dome comes back up.
- **Passive sonobuoys** (key 2): drop one within 6 nmi of the helicopter; it listens from where it lands. Set each above or below the layer.
- **Torpedo** (key 5): drop a lightweight torpedo within 6 nmi; it lands already searching 3.6 nmi around it. Set it to the sub's depth. Dip first to get a good datum, then lead the sub.
- **Fuel and rearming**: a sortie lasts 10–15 turns depending on the aircraft. At **bingo fuel** you get a warning; fly onto the home ship to land — it refuels and rearms you from the magazine (a status line shows fuel, torpedoes aboard and the magazine). **Run the tank dry while airborne and you ditch and lose.** You also lose if you spend every torpedo in the ship, or by the mission's own conditions.

## Patrol aircraft
You fly your navy's land-based maritime patrol aircraft (teal, with wings), airborne over the area from the first turn. It is fast and ranges the whole map, but it is land-based: it carries one load for the whole mission and **cannot rearm**. The submarine cannot hear or shoot it; it hears your sonobuoys ping.

| Navy | Aircraft | Close sensor |
| --- | --- | --- |
| United States / Australia | P-8A Poseidon | multistatic active acoustics (no MAD; longer-reaching active buoys) |
| United Kingdom | P-8A Poseidon (MRA1) | multistatic active acoustics |
| France | Atlantique 2 (ATL2) | MAD boom |
| Japan | Kawasaki P-1 | MAD boom |
| Canada | CP-140 Aurora | MAD boom |
| Russia | Il-38N | MAD boom |
| China | KQ-200 (Y-8Q) | MAD boom |

- **Fly** (key 3): 8 nmi a turn, straight over islands.
- **Active sonobuoys** (key 1) and **passive sonobuoys** (key 2): a large load, dropped within 8 nmi of the aircraft; they work like the classic game's buoys. The P-8's active buoys reach further than most.
- **MAD** (magnetic anomaly detector): fly straight over a submerged boat and the boom paints an **exact, silent** datum (a red diamond) — the surest way to localise, but you have to be right on top of it. The P-8 has no MAD and hunts by acoustics instead.
- **Torpedo** (key 5): drop a lightweight torpedo within 8 nmi; it lands already searching. No rearming, so make them count. You lose if you spend every torpedo, or by the mission's own conditions.

Note: the P-8A Poseidon really has no magnetic boom and relies on multistatic acoustics; the game reflects that by giving its sonobuoys extra reach instead. Endurance and exact loads are game balance, not published figures.

## Task group
Command all three ASW platforms in one mission: your navy's frigate, her helicopter and a land-based patrol aircraft, against one submarine defending a convoy. Each turn you declare an order for every unit — a course, a ping, a launch, a weapon — then click **Resolve turn** to play all three out together, the sub included. A tab above the plot switches between units; the chips below it show what each one is about to do.
- **Clematis (ship)**: set course, ping, and fire her torpedoes, stand-off weapon (if her navy carries one) or close-in rockets (Russia and China).
- **Wildcat (heli)**: launch from the ship, fly, dip for a contact, and drop torpedoes. Watch her fuel — run it dry airborne and she ditches for the rest of the hunt. Land her on the ship to refuel and rearm.
- **Catalina (aircraft)**: fly the whole map fast, seed active or passive sonobuoys, and drop torpedoes. Aircraft with a magnetic anomaly detector get an automatic, silent fix whenever they pass directly over the sub.
- Sink the sub to win. Lose if every ship in the convoy goes down, or if the hunt runs past its turn limit with the contact still at large.
- This is a single stand-alone mission for now — not yet wired into a campaign, and modern era only (the helicopter has no WWII counterpart in this game). The fundamentals (sensors, weapon ranges, fuel) are simplified versions of the single-platform numbers above, not the full attack-run or multi-leg torpedo simulation those modes use.

## Play online
Once GitHub Pages is switched on for this repository, the site is at **https://robert-the-berk.github.io/sub-hunt/** — the landing page, with **Play** leading to the game itself and **The Wardroom** to your service record. To switch it on: on GitHub open the repository's **Settings → Pages**, set *Source* to **Deploy from a branch**, pick **main** and **/ (root)**, and save. The site updates on every push to `main`. (On a free GitHub account the repository has to be public for Pages.)

## The screen
A bar across the top carries what you need every turn: the menu, the mission, your platform and difficulty, the turn, the day/night clock in WWII, your battery or fuel, and ships left. Under it the plotting table takes the room it needs and never scrolls during a hunt.

Beside the table is a dock of four tabs:

| Tab | What's in it |
| --- | --- |
| **Log** | The sonar log, newest first, with the two listening options. |
| **Boat** | Your battery or fuel gauge, the watch counters, and what you have left to drop or fire. |
| **Sonar** | The waterfall for the selected passive buoy. |
| **Target** | The dossier for whatever you are hunting. |

Everything you don't need mid-hunt is behind the **☰ menu**: starting a hunt or campaign, changing navy and platform, your service record, and this whole rulebook. Esc closes it. On a phone the dock drops below the table, so the order is table, tools, then tabs.

Two gauges appear in the **Boat** tab when they matter:
- **Battery** (submarine commanders with a diesel boat, including every WWII boat): the charge, a marker at the **snorkel line** (25%), how many turns you have at your current speed (and at Flank), what is happening right now, and a warning that turns amber then red and pulses. To recharge set Shallow and Quiet. The percentage also sits on your boat's label on the map and in the top bar.
- **Fuel** (helicopter): turns of fuel left, the **bingo** mark, how far the ship is and how many turns it takes to fly home, and the margin you will have when you arrive. It goes red when the margin hits zero. Turns left also sit in the top bar.

## Sensors
- **Active buoys** (6): drop one and it takes a turn to deploy, then pings every turn for 5 turns. A ping returns a range ring only if the sub is within 10 nmi, and only as often as the sub's size allows. If it never gets a single return in its whole life, it says so honestly on its last ping: whether the contact was simply never in its reach (your placement was off) or it was in range and you were just unlucky (small, quiet or lucky contacts can slip an active ping more than once) — so a dead buoy always tells you which kind of nothing it was.
- **Counter-detection**: the sub hears pings out to 24 nmi, much further than you can hear its echo. When it does, it sprints and steers to stay out of that buoy's range, so lay active buoys where it has to go.
- **Depth readout**: every active return says whether the contact is above or below the thermal layer, and the map tags the ring. Passive buoys give bearings only.
- **Depth charges** (6): aimed in an attack run (below). A charge sinks while the sub makes its move, then goes off. Set it shallow or deep (key D). Only a charge on the sub's side of the layer can sink it. One in the right place at the wrong depth reports a heavy shock and says whether the contact is above or below. Silent Dawn hails ignore depth.
- **Passive buoys** (8): silent, report a bearing up to 16 nmi. Fast subs are loud; slow subs are quiet.
- **A buoy that's got the contact keeps it**: once a passive buoy picks up the sub, it keeps reporting a fresh bearing every turn for as long as the sub stays within its range, instead of needing to re-roll detection from nothing each turn. Lose contact (the sub moves out of range) and it has to earn a new one the same way it earned the first.
- **Bearings and returns stay on the plot** well after other marks fade, so two or three readings from different buoys can still be on the table together to cross and triangulate. Past half their life they're drawn dashed — a reading that old is a hint about where the contact used to be, not something to cross against a fresh line as if both were taken at once.

## Mission types
- **Convoy escort**: protect the convoy while the sub runs west for the escape line.
- **Barrier patrol**: no convoy. The sub starts in the west and tries to cross the barrier line on the east edge.
- **Time strike**: no convoy, and a 30-turn limit. Sink the sub before it reaches its launch position; turns left show in the Watch panel and score 25 points each.

- **Hunter-killer**: no depth charges. You command the attack submarine **SSN Trident** (see below).

The campaign mixes them: *Quiet Water* is a barrier patrol and *Ghost* a time strike. Best scores are kept per target and mission type.

## Difficulty
Pick **Easy**, **Normal** or **Hard** under the mode toggle (it is remembered, and applies to quick hunts and campaigns alike). *Normal* is the original game. As the difficulty rises the submarine runs **quieter** (harder to hear), gives a **fainter echo** (harder to ping), is **bolder** (shoots more often and presses the convoy harder) and reaches the line **faster**; the enemy warships hunting your own boat get **deadlier**; time strikes give you **fewer turns**; and in the classic task force you carry **fewer buoys and charges**. In return, a win scores more: **Easy ×0.8, Hard ×1.3**, shown as a line in the debrief. Stars are judged on the raw score, so the thresholds don't move.

## Hunter-killer
You command **SSN Trident** (teal) with 4 torpedoes, 2 noisemakers and an active sonar you can ping as often as you dare. You are dived, so there is **no surface picture**: neutral ships, sea life, the enemy sub and the warships hunting you don't appear on the table until the hunt ends (the replay shows everything). Trident's towed sonar is your only ear, so you work out where things are by plotting bearings as you move, and identify them by sound.
- **Ping** (key 1, unlimited) gives range and depth to anything within 10 nmi (surface ships return as "at the surface"), but everyone hears it, including the enemy hunters.
- **Enemy hunters.** Two warships are hunting for Trident: **H1**, a frigate escorting the sub (fast, bright twin screws and a turbine whine), and **H2**, a corvette sweeping the water between you (a busy, buzzing diesel beat). Every turn each one listens for Trident on passive sonar, and every few turns it pings. They are unknown contacts until one goes active: then Trident designates it ("That's a warship. Designating H1, hostile frigate."), labels its contacts in the log and draws its bearings in red with its designation. If a hunter hears Trident (Flank speed, shallow running, your pings and torpedo launches all give you away), it speeds up (you may hear that) and comes for you, pinging every turn. Once a ping fixes Trident it runs in and drops depth charges. Running quiet and deep, Trident was found in about a third of test games; running fast and shallow, nearly always.
- **Set course** (key 3) steers her to the chosen spot at the chosen depth and **Quiet** (0.8 squares a turn, hard to hear) or **Flank** speed (1.6 squares a turn, loud). Orders are free; she moves every turn. Her towed sonar is the **SSN** tab on the waterfall, and it goes half-deaf at Flank.
- **Torpedo** (key 5) takes a turn: click an aim point within 28 nmi. Torpedoes home on whatever they find first: the enemy sub wins the mission, a hunter scores a bonus (+400, and 3,500 t for the frigate or 1,200 t for the corvette), and a neutral is a diplomatic incident (a second one gets you relieved of command). Set a torpedo **deep** and it will rarely take a surface ship. The torpedo runs out at 6 nmi a turn, switches on at the aim point, then carries on searching and homes on anything within 5 nmi, acquiring best at the depth you set. A decoy nearby can seduce it. Each shot's firing solution is rated by how far the sub was from the aim point when the torpedo switched on.
- **The enemy fights back.** It can hear Trident (much more at Flank and on the same side of the layer) and hears every launch. When it does it evades, and if you are within 12 nmi it may fire at you. Trident fires a noisemaker automatically, and being at Flank also helps you dodge.
- **Diesel boats carry a battery.** If your navy's boat is diesel-electric (Japan's Taigei, Australia's Collins, Canada's Victoria — the **SSK** waterfall tab), Flank running drains a battery fast and Quiet running sips it. When it is low, **snorkel**: vector shallow and Quiet to run the diesels and recharge — but you are loud and shallow while you do, so the hunters hear you much better. Run the battery flat and the boat is stuck at Quiet until you snorkel. The battery shows in the Vector hint. Nuclear boats (the **SSN** tab) have no such limit and run at any speed as long as they like.
- You lose if the sub escapes west, if Trident is sunk, or if you run out of torpedoes. Torpedoes left score 100 each and an undamaged Trident 300. The **First Fish** medal is for a kill with your first torpedo.

## Attack runs
Clicking a square with **Depth charge** selected commits a charge and opens the **attack run**: a zoomed 7×7 view around that square with your attack sonar sweeping it in real time. If it picks the sub up, its blip moves along the track the sub is really taking this turn, but only the first part of it, because the charge has to go in before the sub finishes its move. Lead the target: click where the sub **will be**. Echoes from one contact are joined into a dotted track with an arrow showing its heading, and the header says whether the sonar has an echo yet. Set shallow or deep in the window (or press D); arrow keys and Enter work too, and when the timer runs out the charge drops at your aim. **Stand down** (or Esc) closes the window and keeps the charge, but the turn still passes and the sub may hear your attack sonar. Decoys and whales can show as blips, and surface ships are marked (a neutral inside the pattern is flagged).

The charge kills within about 2 nmi of the aim (0.9 squares) at the right depth. Every attack is rated by how far it landed from the sub: **Bullseye** (under 0.6 nmi), **Excellent** (1.2), **Good** (1.8), **Close** (3.2) or **Wide**. The killing shot earns +300, +200 or +100 for Bullseye, Excellent or Good, the debrief shows your average miss and best attack, and a **Bullseye** medal goes to sinking the sub with a bullseye. Silent Dawn hails skip the attack run.

## Neutral shipping
Every hunt has two fishing trawlers that wander and stop to fish, and neutral freighters that cross the area (new ones keep arriving). They show on the table as grey outlined hulls, and as grey ticks on the waterfall. They keep at least 3 squares from convoy ships and stay off the convoy route while it is near, stopping to give way if they have to.
- **They're loud.** Passive buoys log them as ordinary contacts. A trawler's diesel beats at almost the same rate as a slow sub's screws; listen for its brighter rattle, wandering tempo and winch clanks.
- **The sub hides under them.** When spooked, or now and then when one is close, it tucks in under a neutral for a few turns, where the neutral's noise masks it (passive buoys hear it at about 40%).
- **Rules of engagement.** If a neutral is inside a depth charge's blast area, the aiming box turns amber and the first click only warns you; click again to fire anyway. Hitting a neutral is a diplomatic incident: −600 points and the ship is left dead in the water. A second one gets you relieved of command and ends the hunt.
- **Clean Hands** medal: win after the sub hid under a neutral, without ever hitting one.

## Listening
Passive contacts don't say what they are: the log gives only the buoy, bearing and strength, with a ▶ button to play what was heard. Use your ears:
- **Submarine**: a steady thumping rhythm (its screws) over a machinery hum. A faster boat beats faster. Silent Dawn's jet drive is a smooth, low rumble with no beat.
- **Merchant ship** (convoy or neutral freighter): a slow, deep, heavy churn.
- **Fishing trawler**: a rattly diesel beat close to a slow sub's, but its tempo wanders and the winch clanks.
- **Decoy**: a flat broadband hiss with no rhythm.
- **Torpedo**: a rising whine.
- **Humpback whale**: long moans and sweeping tones. **Sperm whale**: slow, regular clicks. **Dolphins**: whistles and buzzing click trains. **Snapping shrimp**: crackle.

Everything plays over sea noise, and weak contacts sit down in it. The strongest contact each turn plays automatically (you can turn that off), and **Listen** under the waterfall plays everything the selected buoy heard last turn, mixed at its real levels. For playing without sound, **Describe sounds in text** in the sonar log brings back written descriptions. Ears, when on watch, still names the sea life.

## Decoys
When a ping catches it or a depth charge lands close, the sub may drop a noisemaker and creep away deep and slow for a few turns, holding its torpedoes. A decoy echoes like the sub on active buoys, but there are tells: passive buoys report broadband noise with **no clear blade rate**, its waterfall trace is broad and smeared, it barely moves, and a buoy may catch a **short mechanical transient** when one is launched. A charge on a decoy reports the noise cutting out with no breaking-up sounds. With Ears on watch, he calls them out.

## Sonar waterfall
The waterfall shows what one passive buoy hears: bearing across, time going down, newest at the top. Pick the buoy from the tabs. Convoy ships, torpedoes and whales all leave traces, and white ticks mark the friendly bearings. The sub's trace appears even when it is too faint for a logged contact, so a weak line holding a steady bearing is worth acting on. Hover to read a bearing, and click to plot it on the map.

## Plot pencil
Press **4** or pick **Plot** to mark up the table yourself. It's free and doesn't use a turn. Pick a pencil in the bar under the table:
- **Point**: click a square to drop a guess mark labelled with the current turn; click it again to erase it.
- **Line**: draw a straight line by dragging, or by clicking the start and then the end (which also works on a touch screen and from the keyboard: arrow keys and Enter, twice). Its length in nmi and its bearing are written beside it.
- **Arrow**: the same, with a head on it, for a course.
- **Erase**: click a mark, line or arrow to rub it out. Esc cancels a line you have started.

**Undo** and **Clear plot** tidy up. Bearings plotted from the waterfall use the same pencil colour, and the replay shows your plot alongside the sub's real track.

## Fast-forward
Press **F** or **Fast-forward**, next to Wait, to let turns pass on their own until something happens — a contact, a ship hit, bingo fuel, the hunt ending — instead of clicking Wait over and over through a quiet stretch. It plays out exactly the turns it skips, just without making you click through each one; a message says how many passed. It stops the moment anything worth your attention shows up in the log, so you never lose a beat you'd have caught by hand.

## Replay
When a hunt ends, **Watch replay** plays it back turn by turn: the sub's course, every buoy drop, ping return, bearing, torpedo and depth charge, with that turn's events underneath. Scrub with the slider or pause. To check a kill against the range it really had, the replay draws each torpedo's whole run, a ring for its **seeker range** where it picked up its target, the last leg it homed in on, and the **blast to scale**, labelled with how far it homed (a heavyweight torpedo's seeker reaches 5 nmi, a lightweight's 3). Depth charges and Hedgehog patterns show their blast radius and how far off the sub was.

## How the sub thinks
- **It hears splashes.** A buoy dropped within about 8 nmi (5 nmi if the sub is below the layer) may alert it. It remembers roughly where the buoy went in and steers around it. Drop buoys well ahead of it or off its track.
- **It weaves, but it cannot spin on the spot.** It runs to the escape line in legs and changes its escape point now and then, more often after a scare. A boat turns about 45 degrees a turn when cruising and 90 when evading, never a sudden reversal (the Crazy Ivan is the one deliberate hard turn).
- **It flanks the convoy.** It comes in from one side, aiming ahead of the ships, then closes for the shot.
- **It reacts in character.** When spooked by a splash, a ping or a charge, the quiet boats (Whisper, Minnow, Silent Dawn) usually go silent and creep away; Leviathan and Mako usually sprint in a short, loud burst.
- **Diesel boats snorkel.** A diesel-electric boat (Whisper, and any real diesel opponent such as the Sōryū, Kilo, Collins, Victoria or Yuan) runs silent on its battery, but the battery drains — faster when it hurries — and every so often it must **snorkel**: come shallow, slow down and run its diesels to recharge. While it does it is **loud and shallow** for a few turns — a passive buoy in range reports a "loud diesel — snorkelling" contact, and a ping or MAD finds it easily. Catch it in that window. If you spook it while it snorkels it crash-dives, but its battery is still low, so it will have to try again soon.

## Thermal layer
A strong thermal layer splits the ocean into shallow and deep water. Set each buoy **shallow** or **deep** before dropping it (the toggle under the toolbar, or key **D**). Deep buoys are marked ↓.
- Across the layer, passive buoys hear about a third as well, and active pings reach only 6 nmi (instead of 10) with a weaker echo. The sub's own hearing of your pings is cut across the layer too, from 24 nmi to 14.
- Each sub has a side it prefers. When it's pinged from its own side, it may slip across the layer, and a nearby buoy may hear its **hull popping** as it changes depth. It also drifts across now and then.
- Shallow buoys hear the convoy loudly; deep buoys hear it much less, which cuts the clutter on the waterfall.

## Sea life
A humpback whale, a sperm whale, a dolphin pod and snapping shrimp beds on the rocks all make noise. Each has its own sound, log description and waterfall texture: humpback song comes and goes in broad bands, the sperm whale clicks in a broken line down deep, dolphins flicker and move fast, and shrimp crackle in a wide steady smear. Whales can return a false echo on active buoys. With Ears on watch (type `ears`), they name them and their bearings are drawn in purple. The replay shows where each creature was.

## The convoy
Four friendly merchant ships sail east along a marked route. The sub closes to within 8 nmi and fires torpedoes. Each launch is loud: the targeted ship reports a bearing, buoys hear it more easily, and the torpedo's run is shown, so you get one turn to answer. A sub that was just pinged or charged fires less often. You can't drop a depth charge on top of a friendly ship.

You have 6 active buoys, 8 passive buoys and 6 depth charges. You lose if every ship is sunk, if you run out of charges, or if the sub crosses the escape line. The Silent Dawn mission has no convoy.

## Debrief and scoring
Every hunt ends with a scored debrief:

| | Points |
| --- | --- |
| Sub sunk (or Silent Dawn found) | 1,000 |
| Each convoy ship saved | 300 |
| Speed, on a win | 5 × (90 − turns), never below 0 |
| Gear left, on a win | 60 per charge, 25 per active buoy, 15 per passive buoy |
| Silent hunter / Single ping | 200 / 150 |
| Not fooled by decoys (sub used decoys, you never charged one) | 150 |

A win earns 1 star, 2 stars from 2,000 points and 3 stars from 2,600 (1,250 and 1,500 on missions with no convoy). A loss earns no stars, but if you actually pressed an attack home, the closest one still earns up to 300 points on a sliding scale — a near-miss scores meaningfully better than a hunt where nothing was ever fired, instead of both reading the same as "ships saved" alone. Your best quick-hunt score for each target is saved, but only from a win: a lucky loss never sets or overwrites the record for a target you didn't actually catch.

## Campaigns
Pick a campaign in the Campaign panel; each keeps its own progress, saved in the browser and resumed when you come back. Every platform has one, and the classic task-force commander also runs the cross-platform **Grand Campaign**.

### Grand Campaign
Five missions, a **different platform each time** — the whole game in one arc. Select the **Task force (classic)** platform, then choose *Grand Campaign* in the panel. There is no shared supply pool: each mission gives a full standard loadout for whichever platform it hands you, and a lost mission just retries. Score and stars carry across the arc, and your best run is saved.

| Mission | You command | Target | Type |
| --- | --- | --- | --- |
| Opening Sweep | Patrol aircraft | Leviathan | convoy escort |
| Close Escort | Surface ship | Mako | convoy escort |
| Pouncer | Helicopter | Whisper | barrier patrol |
| The Net | Task force (classic) | Minnow | time strike |
| Counterstrike | Submarine | unknown | hunter-killer |

### Fleet ASW
Five missions in a row (**Shakedown**, **Quiet Water**, **Fast Mover**, **Needle** and **Ghost**) drawing from one supply pool: 18 active buoys, 26 passive buoys and 18 depth charges. Each mission takes up to the normal loadout from the pool. Unused gear goes back afterwards, and each win adds +2 active, +3 passive and +2 charges. You can retry a failed mission, but what you spent is gone. If the pool runs out of charges, the campaign is over. Progress, the campaign score and your best campaign are saved in the browser. Starting a mission takes its gear from the pool straight away, so leaving mid-mission forfeits it.

### Battle of the Atlantic (WWII, task force commander)
Five convoy battles with the same supply pool as Fleet ASW, escalating into **wolfpacks**. From the second mission on, extra U-boats are shadowing the same convoy alongside the one you're hunting:

| Mission | Target | Wolfpack |
| --- | --- | --- |
| First Contact | Type VIIC | none — a warm-up |
| Shadower | Type VIIC | one more boat closing |
| Night Attack | Type IX | one more, under a night radar/Huff-Duff scene |
| The Pack | Type XXI | two more, from different bearings |
| Last Boat Home | Seehund (midget) | one more |

A wolfpack boat is never a sonar contact — ping and passive buoys get nothing from it. It's a real torpedo threat to the convoy, closing in surfaced by night (the actual Doenitz night-surface-attack tactic, and fast enough to actually catch a moving convoy) and submerged and cautious by day, firing once or twice before it breaks off. The only ways to know it's there are **radar** (if it's surfaced and in range), **Huff-Duff** (its own transmission — several boats sharing the air can put more than one bearing on the plot at once), or the bearing its own torpedo launch gives away. Land a depth charge or a Hedgehog pattern on that spot and it's a bonus kill — the hunt isn't over, the main contact is still out there, but one less boat is shooting at the convoy. A wolfpack's speed, aggression and how soon it shows up scale with difficulty, same as the primary sub.

## Sound and music
Every sound in the game, music included, is synthesized live in the browser with the Web Audio API — no audio files, nothing fetched over the network. Each sonar contact (sub, ship, frigate, decoy, torpedo, sea life, another boat's active ping) has its own distinct signature, always laid under a bed of sea noise, and separate stings mark a win, a loss, a medal and a promotion.

Music plays the same way: a quiet looping pad under the title and menu screens, and a slow, evolving drone under a hunt that quietly tracks danger turn to turn — it brightens, loudens, and adds a soft low pulse when a torpedo is in the water or the contact's bearing is fresh, and settles back down between dangerous moments. It fades out the instant a hunt ends and the title music picks back up once you're back at the menus. The mute button (top right) silences both music and sound effects together; there's no separate volume control.

**Sound reference.** The How to play screen (title screen or the in-hunt menu) has a *Sound reference* section: a button for every sea-life and mechanical contact in the game — submarine, merchant ship, frigate, corvette, trawler, decoy, torpedo, another boat's active sonar, a mechanical transient, a hull pop, and all four kinds of sea life — each with a short description. Clicking one plays that contact's exact in-game signature, so you can learn to tell them apart before a hunt is on the line.

## Accessibility
- **Keyboard play.** Tab to the plotting table (or use the *Skip to the plotting table* link), move a cursor with the arrow keys (Shift moves five squares) and press Enter to use the selected tool there. Number keys pick tools, D flips depth, W or Space waits. The attack run has its own arrow-key aiming, and focus returns to the table afterwards.
- **Screen readers.** New log entries are announced as they happen (only what's new, in order), the cursor announces its square and whatever is on it (ships, buoys, rocks, your own unit), and picking a tool announces how it works. The end-of-hunt box is a dialog that takes focus.
- **Sight.** All three lighting themes keep text at 6:1 contrast or better against the background. Radar, Huff-Duff, MAD and the other marks carry text labels, not just colour, and the day/night clock says DAY or NIGHT in words.
- **Touch.** Controls grow to comfortable tap size on touch screens, and a hint appears when the table is wider than the screen.
- Not yet covered: plotting your own bearing lines (drag) has no keyboard equivalent.

## Tonnage
Each sub class has a displacement (Leviathan 16,500 t, Mako 6,000 t, Whisper 2,400 t, Minnow 80 t) and each convoy ship a gross register tonnage (4,500–10,000 GRT). The debrief shows tonnage sunk and convoy tonnage lost, and the Service record keeps career totals compared with history. It leads with hunts played and win rate, then tons sunk — a short note spells out that this is the combined submerged displacement of every sub you've sunk across every hunt you've *won*, not a score — then subs sunk, convoy tonnage lost, and a note that GRT (a merchant ship's cargo volume) and a submarine's displacement are different scales and not directly comparable. Task group missions (see **Task group** below) count toward all of these the same way a single-platform hunt does, including convoy losses by GRT.

| Tonnage sunk | |
| --- | --- |
| 769 t | One Type VIIC U-boat, the workhorse of WWII (surfaced displacement) |
| ~116,000 t | USS Tang, top-scoring US submarine of WWII (33 ships) |
| ~273,000 GRT | Otto Kretschmer, top U-boat ace of WWII (47 ships) |
| ~454,000 GRT | Lothar von Arnauld de la Perière, top U-boat ace of WWI and of all time (194 ships) |

| Subs sunk | |
| --- | --- |
| 6 | USS England, 6 Japanese submarines in 12 days, May 1944 |
| ~20 | Capt. Frederic "Johnnie" Walker RN, top Allied U-boat hunter of WWII |
| ~178 | German U-boats lost to enemy action in WWI |
| ~785 | German U-boats lost in WWII |

Historical figures are approximate and sources differ; warship displacement and merchant GRT are different measures.

## Service record
Medals are saved in your browser and shown in the **Service record** card, each with its own small hand-drawn icon (an anchor, a torpedo, a whale's tail, a submarine silhouette, and so on) instead of a single character — 41 in all, drawn as inline SVG so they stay crisp at any size and never need a file of their own. The instant one is earned — mid-hunt for the rare few that can be (Whale Watcher), or right as a hunt ends for the rest — a "Medal earned" toast pops in at the top of the screen with its icon and name, fading out on its own after a few seconds; it doesn't block anything underneath. Several medals landing in the same instant (a big win can trip quite a few at once) collapse into one banner — "N medals earned" with the names and a promotion line if you ranked up — instead of a stack of toasts piling on top of the debrief. The end-of-hunt debrief lists any you earned in a highlighted callout of its own too, each with its own small chime, separate from the sonar and explosion sounds — a win or a loss gets its own fanfare too, and ranking up plays a bigger one on top. Winning this platform's task group for the first time (see **Task group** above) earns its own medal the same way.

The same record is also its own page: **`wardroom.html`**, "The Wardroom," linked from the title screen and the Service record panel. It reads the same browser-saved data straight out of `localStorage` — no server, nothing sent anywhere — so you can look at (or share a screenshot of) your rank, tonnage and every medal, earned or not, without opening the game itself. The four table-lighting chips there are live switches, not just a readout: click any unlocked one to put the whole Wardroom (and the game, next time it loads) in that lighting, with the active one highlighted; locked ones show the rank you need and stay inert until then.

**Dress whites.** Above the medal list, your earned medals are shown pinned to a Navy dress white uniform with actual sleeves, fitted (wide at the chest, narrower at the waist), and real US Navy sleeve rank stripes on each cuff — Ensign through Captain (O-1 to O-6) get one to four gold stripes, with a half-width stripe marking an "and a half" grade (Lieutenant (jg), Lieutenant Commander) and the traditional "executive curl" loop on the senior-most stripe, and the two flag ranks (Commodore, Rear Admiral) get a broad band with one or two stars instead. Ribbons sit on the left breast, full medals on the right, in both the Service record and the Wardroom. (Ribbons and medals land on the sides a real uniform wouldn't — this game uses the mirror image on purpose.) The 15 most prestigious medals (campaign completions, Fleet Ace, Combined Arms, Task Group Commander, the two secret medals, First Blood, and the four warfare qualification badges below) hang as full medals: a multi-stripe ribbon drape over a gold sunburst medallion bearing that medal's own icon. The other 30 show as compact ribbon bars, 3 to a row, each a deterministic multi-stripe pattern generated from its id (so the same medal always looks the same), drawn from a palette and a handful of real ribbon layouts (solid, center stripe, edge stripes, banded) rather than a flat block of colour — about 2 in 5 also carry a small gold, silver or bronze service star, again generated from the id, for variety. The uniform is bare until you've actually earned something — no locked placeholders. Click the uniform to see it full size in a lightbox.

**Warfare qualification badges.** Finishing a platform's campaign for the first time earns a proper US Navy warfare device, not just the generic Campaign Complete medal: Flight Quarters (Helicopter) earns Naval Aviator wings, Maritime Patrol (Patrol aircraft) earns Naval Flight Officer wings, Escort Group (Surface ship) earns the Surface Warfare Officer pin, and Silent Service (Submarine) earns the submarine "dolphins."

**Awards panel.** Below the uniform, an inspector panel (styled after the classic Battlefield-style awards screen) lists every medal you've earned as a clickable tile — a "Medals" grid of pendants and a "Ribbons" strip of bars, newest first — with a detail readout above showing the selected one's full art, description and the date you earned it.

| Medal | How |
| --- | --- |
| First Blood | Sink your first submarine |
| Convoy Intact | Win without losing a ship |
| Last Ship Standing | Win with only one ship left |
| Single Ping | Win using exactly one active buoy (task force or patrol aircraft) |
| Silent Hunter | Win without an active buoy (task force or patrol aircraft) |
| Sharpshooter | Win with your first depth charge (task force) |
| Quick Kill | Win by turn 25 |
| Shoestring | Win after dropping three sonobuoys or fewer (task force or patrol aircraft) |
| Not Fooled | Beat a sub that used a decoy without charging one |
| Second Time Lucky | Win after a charge went off at the wrong depth |
| Payback | Sink the sub within two turns of it firing a torpedo |
| Boomer Down, Diesel Silenced, Attack Boat Caught, Minnow Netted | Sink a ballistic-missile, diesel-electric, nuclear attack or (fictional only) midget submarine. In WWII they read Ocean Raider Down (Type IX), Workhorse Sunk (Type VII), Elektroboot Caught (Type XXI) and Seehund Netted |
| Ghost Buster | Win an unknown-contact hunt |
| Clean Hands | Win after the sub hid under a neutral, without hitting one |
| Bullseye | Sink the sub with a Bullseye-rated attack |
| First Fish | In a hunter-killer mission, sink the sub with your first torpedo |
| Escort Killer | In a hunter-killer mission, sink one of the enemy warships hunting you |
| Three Stars | Earn three stars on a hunt |
| Fleet Ace | Three stars against all four types |
| Whale Watcher | Hear all four kinds of sea life (unlocks a switch to put Ears, your sonar operator, on watch) |
| Campaign Complete, Perfect Campaign, Iron Captain | Finish a campaign; with every star; with no failed missions |
| Combined Arms | Win a hunt from all five platforms: task force, surface ship, submarine, helicopter and patrol aircraft |
| Task Group Commander | Win a hunt commanding a task group of ship, helicopter and aircraft together |
| Dip and Drop | Win a hunt flying your navy's ASW helicopter |
| Madman | Flying a patrol aircraft, sink a sub you pinned on the MAD boom |
| Running Silent | Win a hunter-killer mission in a diesel-electric (SSK) boat |
| Caught Charging | Sink a diesel boat while it was snorkelling |
| Caught on the Surface | Sink a U-boat while it is surfaced at night (WWII) |
| Hedgehog Hit | Sink a U-boat with a Hedgehog pattern (WWII) |
| Direction Finder | Sink a U-boat after Huff-Duff gave away its transmission (WWII) |
| Whole Pack | Win a Battle of the Atlantic mission with every wolfpack boat sunk as well |
| Battle of the Atlantic | Complete the Battle of the Atlantic campaign |
| Wolf Hunter | Sink a second U-boat while the main contact is still out there (Battle of the Atlantic) |
| Grand Slam | Complete the Grand Campaign |
| Two secret medals | Keep hunting |

Medals promote you: Ensign, Lieutenant (jg) at 2, Lieutenant at 5, Lieutenant Commander at 9, Commander at 13, Captain at 18, Commodore at 23 and Rear Admiral at 29. Four lightings, each with its own colours and style: *Sonar green* (the default), **Lieutenant** unlocks *Rig for red* (night-vision red only, square and stern, and the night wash goes dark rather than blue), **Lieutenant Commander** unlocks *Chart table* (a daylight paper chart: navy ink, pencil blue, tan land) and **Commander** unlocks *Amber CRT* (one amber phosphor, monospaced, scanlines and glow). **Reset service record** (two clicks) wipes medals, best scores and the theme.

### Silent Service
Four hunter-killer missions in SSN Trident against a growing screen of hunters, drawing torpedoes from one pool (12 to start, up to 4 per mission, +2 per win). Run out of torpedoes and the campaign is over.

| Mission | Target | Hunters |
| --- | --- | --- |
| First Patrol | Leviathan | one corvette |
| Wolf at the Door | Mako | a frigate |
| Two Hounds | Whisper | a frigate and a corvette |
| The Gauntlet | unknown | a frigate and two corvettes |

### Escort Group
Five missions in your navy's warship, drawing torpedoes from one pool (20 to start, up to 6 per mission, +3 per win). Each mission you also get your ship's full stand-off and rocket loadout — those don't come from the pool. Unused torpedoes go back afterwards; run the pool dry and the campaign is over.

| Mission | Target | Type |
| --- | --- | --- |
| Work Up | Leviathan | convoy escort |
| Datum | Mako | convoy escort |
| Choke Point | Whisper | barrier patrol |
| Hold the Line | unknown | time strike |
| Needle in the Screen | Minnow | convoy escort |

### Flight Quarters
Five sorties in your navy's ASW helicopter, drawing torpedoes from one pool (20 to start, up to 6 a mission, +4 per win). The pool is the whole mission's load — what the helicopter carries plus its ship magazine — so unused torpedoes (aboard and in the magazine) go back afterwards. Fuel refreshes every sortie and isn't part of the pool.

| Mission | Target | Type |
| --- | --- | --- |
| Flight Quarters | Leviathan | convoy escort |
| Sprint and Drift | Mako | convoy escort |
| Screen Ahead | Whisper | barrier patrol |
| Scramble | unknown | time strike |
| Last Light | Minnow | convoy escort |

### Maritime Patrol
Five sorties in your navy's patrol aircraft, drawing torpedoes from one pool (22 to start, up to 6 a mission, +3 per win). The aircraft can't rearm in a mission, so its torpedoes are the pooled resource; sonobuoys are refilled free each mission. Unused torpedoes go back to the pool afterwards.

| Mission | Target | Type |
| --- | --- | --- |
| First Sortie | Leviathan | convoy escort |
| Datum | Mako | convoy escort |
| The Gap | Whisper | barrier patrol |
| Prosecute | unknown | time strike |
| Deep Field | Minnow | convoy escort |

## Subs
| Sub | Size | Speed | Active | Passive | Torpedoes | Decoys | Prefers | When spooked |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Leviathan | Huge | Medium | Easy | Fair | 2 | 2 | Deep | Usually sprints |
| Whisper | Medium | Slow | Fair | Hard | 4 | 3 | Shallow | Usually creeps |
| Mako | Small | Fast | Hard | Easy | 4 | 3 | Deep | Usually sprints |
| Minnow | Tiny | Very slow | Very hard | Very hard | 2 | 1 | Shallow | Usually creeps |
| Silent Dawn (secret) | Huge | Medium | Easy | Very hard | 0 | 1 | Deep | Usually creeps |

## Credits and license
Sub Hunt is an original game. The secret *Silent Dawn* mission is an affectionate nod to Cold War submarine thrillers; its characters, boat and dialogue are original. Historical figures in the tonnage comparisons are approximate and drawn from commonly cited sources.

Released under the MIT License (see `LICENSE`).
