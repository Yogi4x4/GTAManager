## GTA V Manager Changelog

* * *

### v0.58 (2026-12-23)
* All pages:
  * Fix: visitors no longer get the browser's question „Access other apps and services on this device”. The automatic In game check now runs only for the owner's account, on the PC where it is switched on (Settings → Production Manager).
* Job Manager:
  * Change: Kortz Center board like the game: Scope Out is OPTIONAL (5 mandatory preps instead of 6), and bought Extras show PURCHASED.
  * Add: Kortz target picked from all 27 paintings, with its value (4 times more on the first sale of the week), or typed by hand; „Secondary targets scoped” under it.
  * Fix: on phones, the Kortz target picked from the list is now saved.
  * Change: EMP Charges is an empty slot, like in the game, until you photograph the electrical box at the Scope Out; click the slot to see how.

### v0.57.1 (2026-11-20)
* Job Manager:
  * Change: Money Fronts after Mihai's safe screen: you type the game's „Total daily income” (at the safe, Q); the app keeps the part from your other businesses and adds the three fronts live ($750, $1,500 after 15 missions, $0 at max Heat). Each front at max Heat, the Car Wash included, only takes out its own part.
  * Change: Heat shows as 5 boxes, like the HEAT bar in the game (a laundering mission is half a box); tap a box to set it.
  * Change: Heat rising on its own (about 8% a game day) is on by default: Smoke on the Water and Higgins Helitours reached max Heat without laundering.

### v0.57.0 (2026-11-20)
* Job Manager:
  * Change: Money Fronts is a working screen. On top the shared Car Wash safe (fills while In game, $100,000 cap, “full in”, bell when almost full and full, Collected, and the daily amount from the game) and the clean money by the bed (a 10-minute timer that starts by itself after a laundering mission, with the bell).
  * Change: every front has its own Heat in %: +10% per laundering mission and per Mr. Faber Work, +5% for one left unfinished, one legal job (Car Wash, Helicopter Tour, Weed Delivery) brings it back to 0; tap a box to set it as in the game. At 100% the front stops paying into the safe (not a raid, as it said before) and can't launder.
  * Add: the 4 laundering missions of each front by name, with how many times you did them; the count to 15 for the double safe ($750 → $1,500 a day), where Mr. Faber Work counts for all three fronts; Mr. Faber Work (the 6 missions, picked from the front you start it from); Red Harvest today (0–10 bags, resets every day); Undo the last one.
  * Add: an optional switch for Heat rising on its own (8% a game day), until it is checked in the game.
  * Change: the Money Fronts card shows the safe and the highest Heat, or how many fronts are stopped; the Property Manager cards and the map show each front's Heat.
  * Add: new pictures for LSA Operations, Clubhouse Contracts, Money Fronts, the Casino story missions and the Agency Work page.

### v0.56.0 (2026-11-17)
* Production Manager:
  * Change: automatic In game / Off waits before switching on: in the loading screen the game already has connections open, so it used to switch on too early. Now the switch turns yellow, “Connecting…” (the time does not run), and turns on about 1½ minutes after you joined; leaving or a click cancels it. The first time the detector is found, a short note explains this and that a very long or stuck loading screen needs a click to Off.
  * Add: Nightclub: the DJ, Troublemaker, VIP and Promote Club buttons are in the small window from the left menu too, with the same cooldowns and bell.
  * Change: the In game / Off switch shows on every page, the Job Manager pages included.

### v0.55.1 (2026-11-17)
* Production Manager:
  * Change: CEO warehouse special items are counted from the per-type list again (as before 0.55); the fields for the game's number and total value are gone. The game's sell screen jumps between values (a game bug: it showed $470,000, it paid $410,000, which is exactly the list's Ornamental Egg + Large Diamond + Rare Pocket Watch).

### v0.55.0 (2026-11-17)
* Production Manager:
  * Add: automatic In game / Off on your PC: a small helper (gta_detector.ps1, started with Windows) sees whether GTA is running and has an Online session open (only Windows' list of processes and connections, nothing from the game). When you enter a private or public session the switch turns on by itself; when you leave or get the AFK kick it turns off and the time stops at the moment you left, not when it noticed. The switch shows “auto” and 🌐 public / 🔒 private; a click still works; without the helper (or on the phone) everything stays manual.
  * Add: CEO warehouse special items: you can type the number and the total value exactly as the game shows them; they win over the per-type list (which stays for those who know the types).

### v0.54.0 (2026-11-17)
* Production Manager:
  * Add: Nightclub: a fourth popularity button, Promote Club +25% (the Nightclub Management mission from the laptop or from Tony), next to DJ, Troublemaker and VIP, on the Nightclub page and in the quick window.
  * Add: Nightclub: the “Bonus week ×2” switch: while on, Promote Club gives +50%; it turns itself off at the next weekly reset (Thursday).
  * Add: Nightclub: you choose under which popularity the bell rings (95 %, 90 %, 80 %, 70 %, 50 % or never); the message reminds you of Promote Club.
  * Add: Nightclub cooldowns: after Promote Club the button is grey for 5 minutes, after a Troublemaker or a VIP both are grey for 48 minutes (one in-game day), counting down; still pressable after a question; the bell rings when they are free again. The DJ has no cooldown.

### v0.53.0 (2026-11-16)
* Job Manager:
  * Add: Casino: when a board is done you stay on it and the next board's tab blinks until you open it (Prep after Setup, Finale after Prep).
  * Add: Casino: after Done the 48-minute heist cooldown starts: the Setup board shows the minutes left and the time it ends, the Job Manager chip too, and the bell rings when it's over.
  * Add: Casino: a note under Player Take about the host's first finale of the week paying ×1.86 (since July 2026).
  * Fix: every tick and every pill on the three Casino boards can be undone with another tap (checked on all of them).
  * Change: the Casino boards use Black Ops One for the titles and the app's plain font for everything else (no more handwriting).

### v0.52.0 (2026-11-16)
* Job Manager:
  * Change: The Diamond Casino Heist boards redone (idea 158, mockup 1 of 5): no game pictures, the same look on all three boards — a white board with boxes per category. Setup: Scope Out and the target, the approach (the one played last time crossed out), the access points found by group, P.O.I. 1–10, the extras with prices. Prep: gunman, driver and hacker as tap-to-pick pills with cut, skill, how to unlock, the gunman's weapons and the driver's car; mandatory and optional prep work with what each one gives (Big Con: the entry disguise). Finale: entrance, exit (only the access points found are full), buyer, optional, the money and every player's cut.
  * Change: the boards keep their normal size on PC and scroll; on phones the boxes stack in one column.

### v0.51.1 (2026-11-15)
* Job Manager:
  * Fix: on phones the Casino boards were wider than the screen and cut off on the right; now everything fits one column.
  * Change: the Setup board looks like the game's: the 6 access points (Main Door, Side Doors, Sewer Tunnel, Roof Terrace, Security Tunnel, Roof) with ‹ › for the ones that have several, the target with ‹ ›, the 10 P.O.I. scoped, the extras with PURCHASED and the price, the approaches with their picture and description. Pictures from your screenshots, including Sewer Tunnel, Security Tunnel and Vault Door.
  * Fix: on PC the Casino boards no longer shrink to fit the screen height (the Big Con prep board was unreadable); they fill the width and the page scrolls.

### v0.51.0 (2026-11-15)
* Job Manager:
  * Add: The Diamond Casino Heist is a planning screen like in the Arcade basement (idea 158, variant A): three tabs, 1 Setup · 2 Prep · 3 Finale, the right one opens by itself; the pictures come from your screenshots.
  * Add: Setup: Scope Out Casino and Vault Contents, the 11 access points (tick the ones you photographed), the target (Cash, Artwork, Gold, Diamonds), the extras with prices and the approach (the one played last time is marked: the game doesn't allow it twice in a row).
  * Add: Prep: the support crew with ‹ › like in the game (all 15, cut, skill, how to unlock them; Chester can't be both gunman and driver), each gunman's two loadouts for the chosen approach, each driver's four cars, each hacker's vault time; the mandatory and optional prep work of the approach (Big Con: the entry disguise), the general prep work, Security Pass level 1 / 2, Masks.
  * Add: Finale: entrance, exit and buyer with ‹ ›, Gunman Decoy and Clean Vehicle; type the Potential Heist Take from the board and the screen works out the buyer, the crew + Lester cut and every player's money (min. 15 %). START → Done records the finale and starts the next one (undo in the message).
  * Add: the heist in progress shows at the top of the Job Manager.

### v0.50.0 (2026-11-14)
* Vehicle Manager:
  * Add: Service vehicles page (idea 145, variant B): the list on the left (Kosatka, Mobile Operations Center, Avenger, Terrorbyte, Acid Lab, Galaxy Super Yacht), the chosen one on the right: owned or not, where it is kept, its upgrades with prices, what it unlocks and where it shows in the app. Open it from the button next to Filters or from the pages menu.
  * Add: only the upgrades that change something in the game (researched 14.11.2026): Kosatka (Sonar Station, Guided Missiles, Weapon Workshop, Sparrow, Kraken Avisa), MOC (cab, the three bays, rear turrets), Avenger (workshops, Operations Terminal, Thruster, Stealth Module or Missile Lock-on Jammer, turrets, machine guns, missiles), Terrorbyte (four stations and the four Bureau Tech upgrades of the Garment Factory), Acid Lab (Equipment Upgrade, the same tick as in Production Manager), Galaxy Super Yacht (Orion, Pisces or Aquarius). The total shows what the vehicle is worth with its upgrades.
  * Add: where it is kept: the MOC in the Bunker, the Avenger in a Facility (one of the nine) or the Hangar, the Terrorbyte in the Nightclub or the Garment Factory, the Acid Lab in the Freakshop, the yacht at one of the 12 moorings, the Kosatka wherever you write.
  * Add: in the car window one tap on a service vehicle (or typing its model) fills brand, class and type; the garage gives way to where it is kept and its upgrades.
  * Add: service vehicles are cards with a blue frame and the Service tag, their place instead of the garage, and they take no garage space; a new Service filter; the picture opens the service card. Paste (Ctrl+V), file and photo studio work on the service page too.
* Job Manager:
  * Change: in “Needs: …” the Kosatka, MOC, Avenger (and its Operations Terminal), Terrorbyte, Acid Lab and Galaxy Super Yacht turn green with ✓ when they are in your Vehicle Manager; on a page they open the service card.
* Property Manager:
  * Add: Kosatka and Galaxy Super Yacht cards; they open the service card.

### v0.49.0 (2026-11-13)
* Job Manager:
  * Change: the eight hub titles are all the same size; long names go on two lines (variant B).
  * Add: the Bail Office is now a working screen (idea 160): the board of three standard targets (caught alive or dead, with the pay; after the third one a 48-minute timer for the new board), the Most Wanted of the day (the six targets with their extra task, which ones you caught, a 24-hour timer), the agents (0–2, a 48-minute timer each, the holding-cell time), the safe (what is in it, Collected) and the daily Madrazo Hit. Every timer rings the bell when it ends.
  * Add: the seven Odd Jobs are working screens too: log a run (how many, how much, how long), totals, money per run and per hour, the last runs with undo, the cooldowns (Pizza This...: each restaurant waits 48 minutes after five deliveries), all the unlocks and awards with their progress (trade prices, outfits, liveries), how they pay and good-to-know facts.
  * Add: the running timers show up at the top of the Job Manager and on the cards.
  * Add: every mission in the story strands and property operations has its details: where it starts, what you do, what it needs (players, property, unlocks) and what it gives (17 series, over 100 missions, from gtabase.com, gta.wiki, gtaboom.com, gtaboss.gg).
  * Fix (checked): Special Vehicle Work's sixth mission is Coast Guard Duty; Lowriders, Short Trips, Special Vehicle Work and Mobile Operations cannot be played solo; Client Jobs are six; the Clubhouse has 13 contracts; Payphone Hits now wait 10 minutes and pay $15,000 + $30,000 bonus.
  * Add: working screens for Payphone Hits (bonus or not, the 10-minute wait with a bell, the 8 trophies), Client Jobs (Done starts the 30-minute timer for that job and the 5-minute one for the others), the Salvage Yard (tows, a 48-minute reminder to keep the reputation up, the safe) and Oscar Guzman (the one-hour wait after The Titan Job starts by itself).
  * Add: details for the five original heists (every setup: what, where, players, what it unlocks) and the Cluckin' Bell Farm Raid (start, gangs, approaches, pay, the one-hour wait that now starts by itself).
  * Add: Auto Shop customer cars (low / mid / high, by you or the staff, the Special Delivery award), FIB Files (this week's Priority File done or not, the Garment Factory safe), Fooligan Jobs as a new card in Property Operations (job done → the 48-minute wait with a bell, 0/10 to the Acid Lab Equipment Upgrade), and unlock counters for Mobile Operations (Bunker resupplies stolen) and Special Vehicle Work (Vehicle Cargo cars stolen) that show which missions are open and which is next.

### v0.48.0 (2026-11-13)
* Job Manager:
  * Change: the Job Manager has eight categories instead of four (idea 159, after a check of all GTA Online missions): Heists, Contracts, Story Operations, Story Missions, Property Operations, Agency Work, Odd Jobs and Arena Wars, each with its own page and picture on the hub.
  * Add: Oscar Guzman Flies Again (6 missions), the FIB Files (4), eleven story strands with every mission to tick (Lowriders, Gerald's Last Play, Premium Deluxe Repo Work, Casino Story Missions, A Superyacht Life, Short Trips, Operation Paper Trail, First Dose, Last Dose, Project Overthrow, Mr. Faber Work), the property operations (Mobile Operations, Special Vehicle Work, Client Jobs, LSA Operations, Clubhouse Contracts), Payphone Hits (8) and the seven Odd Jobs.
  * Change: new pictures for almost every card (ChatGPT, from Mihai), with the title written by the app; the Kortz Center planning board has real pictures for all its methods.
  * Change: Dr. Dre, the Cluckin' Bell Farm Raid and KnoWay Out moved to Story Operations; the Agency and Security Contracts to Agency Work; Money Fronts to Property Operations. Old links to the Jobs page open Agency Work.
  * Fix: when this week's update comes from gtaboss.gg, the Job Manager now also reads the Salvage Yard cars and the FIB Priority File (a chip at the top), and shows the Kortz paintings without the repeated "Kortz Center Heist".

### v0.47.2 (2026-11-12)
* Home:
  * Fix: the weekly card shows the 2X / 3X / 4X bonuses on top again, grouped by multiplier, also when the week comes from gtaboss.gg (which lists them as lines inside one section); the site's menus and page title are no longer shown as sections.

### v0.47.1 (2026-11-11)
* Job Manager:
  * Add: on the Kortz Center board you tick each entry point you photographed in the Scope Out (click its picture or its box); not scoped = gray, the red frame = the entry of the Infiltration Gear you picked; the TODO line shows how many entries are scoped, and a method whose entry is not scoped says so in its note. Also on phones (in step 1).
  * Add: drawn pictures for the methods that had none (Tactical Equipment, Alpha Mail, Hazmat, Security, Military, Armored Caracara, Annihilator Stealth), until there are pictures from the game.
  * Change: the whole board fits the screen (on a 1080p monitor without scrolling): it scales to the space under the header, and the header of the page is shorter.

### v0.47.0 (2026-11-11)
* Job Manager:
  * Change: The Kortz Center Heist has a planning board like the one in the game (idea 158). On a PC: a white board with the entry points, the target, TODO / optional lists, the required prep work with ‹ › (or Enter) to change the method, the optional prep work, the extras and START. On phones: the same as steps (Scope Out, required, optional, finale).
  * Add: every prep now has its real mission: what it gives (which entry it opens, which weapons), the steps and a tip, in a note that opens when you click its picture; all 17 preps, the Scope Out and the extras.
  * Add: the target of the week. The first run is always La Dernière Débauche (it must be sold); after that you pick this week's painting (from the weekly post, also an event that locks it in) and see its value, whether this week's bonus (first sale ×4) is still free (it comes back on Thursday) and the paintings you kept in the Mansion (4 places).
  * Change: after START (the finale) you say whether the painting was sold or kept; the prep work starts over, like in the game (with undo).

### v0.46.0 (2026-11-09)
* Vehicle Manager:
  * Add: 208 vehicles now say they can take the Missile Lock-On Jammer (Imani Tech, Agency Vehicle Workshop; aircraft in the Hangar workshop): the 50-car lists of Agents of Sabotage, Money Fronts, A Safehouse in the Hills and The Kortz Center Heist, plus its new cars. For example the Übermacht Sentinel Classic. On those cars the Remote Control Unit can't be chosen (only the 20 Imani Tech cars take it).
  * Add: the nine new cars of The Kortz Center Heist in the suggestions of the car window (Cartuccia GT, LRC GT, Läufer, Merula, E-Stride, Warden, Horus, Ignus Pursuit, Caracara Armored).
  * Change: letters with marks count as the plain letter when you search or type a first letter: "U" finds Übermacht, "franken" finds Fränken Stange; a brand typed without marks takes the right spelling. Also in the Export Tracker, the Vehicle Warehouse search and every list you choose from.
* Job Manager:
  * Fix: on phones the Arena Wars cards (and other text cards) went over each other; they now grow as tall as their text needs.
  * Fix: on phones the strip on top of a category page now really shows the current category (it sometimes stayed at the start).

### v0.45.0 (2026-11-09)
* Settings:
  * Add: a Job Manager tab with the card size for the category pages (Heists, Contracts, Jobs, Arena Wars): Big (3 in a row, as before), Medium (4), Small (5), Very small (6); on phones 2 or 3 in a row. Kept on each device. On Small and Very small the number of players is hidden so the cards don't get crowded.

### v0.44.1 (2026-11-09)
* Job Manager:
  * Change: on the category pages (Heists, Contracts, Jobs, Arena Wars) the cards are big: three in a row on a PC, two on tablets and phones; under the mouse they grow a little (6%) so they don't cover each other.
  * Change: the nine heist pictures are sharper (900×600 instead of 600×400), so they stay crisp on the bigger cards.

### v0.44.0 (2026-11-09)
* Job Manager:
  * Change: the Job Manager page is now a hub of four big cards with Mihai's new pictures: Heists, Contracts, Jobs and Arena Wars (model 4: Mihai's font "Serious", a small spaced line with a colored bar, the name solid, about a quarter of the card's height, low in the bottom-left corner and never cut; a thin white frame; the number of cards inside in the corner). A tap opens the category's own page.
  * Change: each category has its own page and address (#heists, #contracts, #jm-jobs, #arena), with a strip on top to go back to Job Manager or to another category; the phone's back button goes back to the hub. The All / Heists / Contracts / Jobs tabs and the old category emblems are gone.
  * Change: a heist or contract page goes back to its category; Agency and Money Fronts go back to Jobs; Dr. Dre to Contracts.
  * Add: Arena Wars: the Arena Workshop (owned or not; $995,000, gives Arena Points and the Arena career) and the nine modes, each with what it is: Carnage, Flag War, Games Masters, Here Come the Monsters, Hot Bomb, Tag Team, Wreck It, Buzzer Beater, Bomb Ball.
  * Add: when you own the Arena Workshop, it has its pin on the Job Manager map and on the Property Manager map (Maze Bank Arena; drag it if it's not exactly right, "put the pin back" on the Arena Wars page).
  * Change: the pages menu lists the four categories under Job Manager; the Job Manager tour shows the new hub.
  * Fix: opening the app straight on a Job Manager page (a link, a reload) showed the "In game" switch, which has no meaning there.

### v0.43.1 (2026-11-09)
* Job Manager:
  * Fix: the heist cards were much darker than Mihai's pictures (a dark layer over the left side and the bottom, there to make the title readable). Now only a small soft shade sits in the bottom-left corner, under the title (variant B); the rest of the picture shows as it is.
  * Change: Job Manager cards grow a bit more under the mouse (15% instead of 8%).

### v0.43.0 (2026-11-09)
* Job Manager:
  * Change: the nine heist cards have Mihai's new pictures without text, and the app writes the title on them (variant A): a red "Heist" box and the name in two lines, Bebas Neue, over a darker left side. The title grows and shrinks with the card.
  * Change: Job Manager cards grow a little under the mouse, like the pictures in the Vehicle Manager.
  * Add: KnoWay Out (A Safehouse in the Hills), under Contracts: Avi Schwartzman's five missions in order (Negative Press, Inside Job, Tunnel Vision, Trash Talking, A Clean Break) and Home Sweet Home, with a Mansion; no property needed, solo is fine; the finale's pay (more on the first one after Thursday's reset). Its card has its name for now, until it gets a picture.
* Production Manager:
  * Change: the MC Business menu on the left shows only the short names (Clubhouse, Weed, Cash, Cocaine, Doc. Forgery, Meth); the whole name is on the MC Business page and when you rest the mouse on it.

### v0.42.0 (2026-11-08)
* Home:
  * Change: Twitch Drops, strict (Mihai's choice): only Rockstar's own Twitch Drops page and the official weekly post are believed, and only when they give explicit dates; today has to be inside them. Reddit questions and news articles are no longer read (a player's question titled "Twitch Drops" made it say drops were on). Needs the new .github/workflows/drops.yml. If the next real drop is still wrong, the feature goes.
* Job Manager:
  * Fix: the new card pictures were darker at the bottom: they shared a class name with the left menu's tiles, whose dark gradient covered them. They now show as they are.

### v0.41.0 (2026-11-08)
* Job Manager:
  * Change: Mihai's new pictures on the cards of the 14 heists and contracts (the five classic heists, Doomsday, Diamond Casino, Cayo Perico, Kortz Center, Dr. Dre, Auto Shop Contracts, Salvage Yard Robberies, Cluckin' Bell Farm Raid, Bail Office Bounties); the cards fill with them. The pages keep the emblems.
* Property Manager:
  * Add: a Mansion's garage in the Vehicle Manager (named like it, with the levels B1, B2, Driveway, Podium) fills its cars on show by itself: what you put on the Podium and the Driveway shows with its VM photo; your screenshot and font still go on top. The two driveway places can change places: drag one onto the other, or "⇄ Swap" in the car's window; the order is kept.
  * Add: on the mouse, a car on show tells what it is: make and model, class, Imani Tech, HSW, Benny's, modified, garage and level, and "tap to edit", in the showroom's colours.
  * Change: the three figures (cars on show, boost, upgrades) are small, at the top of the right column; the upgrades have gold frames like the cars; the Armory is a real rifle, no longer a toy; the "Cars on show" title and the "Driveway 1 / 2" labels are gone.

### v0.40.0 (2026-11-03)
* Production Manager:
  * Change: every business window has three tabs (variant B): Production, open by default (state, supplies with Stash House, stock, sale, resupplied / sold, boosts, Mutt), Upgrades (what the business has) and Settings (owned, pin, location, map layer, value from the game, alert, advanced numbers, timers). The Clubhouse too: bar and bike shop in Production, bed, bike shop and gun locker in Upgrades, timers in Settings. A business you don't own shows only its settings.
  * Add: a gun locker mark next to the Clubhouse's name (like the bed and the bike shop) and a Gun locker tick on the CEO Office page. The Agency's gun locker comes with its Armory, a Mansion's with its Armory.
  * Change: Stash House, Yohan and Business Battle are small icons of the same size, without text (what they are: rest the mouse on them); Yohan's wait is a small number on his icon. The Business Battle crate is green on a clear background.
  * Fix: the "Page" link in the MC Business menu stayed on the page after the menu closed; it now comes and goes with the menu, with a page icon.

### v0.39.0 (2026-11-02)
* Production Manager:
  * Fix: on the Nightclub page and in its window, the popularity % above the bar and the "Below 95%" line follow the bar while you drag it; letting go updates the rest of the page at once (it used to wait a few seconds).
  * Change: Nightclub popularity in 2.5% steps (each box split in four).
  * Add: the Nightclub's resident DJs (Solomun, Tale Of Us, Dixon, The Black Madonna), ticked when you have them; the Clubhouse's Gun locker.
  * Add: Stash House (the purple icon from the map) next to Supplies of the MC businesses, the Bunker and the Acid Lab: the daily raid refilled that business to 100% (one a day, with Undo).
  * Add: Nightclub goods from Yohan and from Business Battles (his portrait and a green crate): pick the type and how many crates, they go into the warehouse; Yohan counts down his 20 minutes and a notification says when he can be called again.
  * Add: Acid Lab in the pages menu under Production Manager: the map with the Acid Lab's big window open, on its pin. The MC Business card of the left menu has a link to the MC Business page.

### v0.38.0 (2026-11-02)
* Property Manager:
  * Add: a screenshot put on a car on show in a Mansion opens a photo studio, like in the Vehicle Manager: move and resize the 16:9 frame (corners, drag, a tap elsewhere, the wheel or two fingers), zoom, brightness, contrast, saturation, vibrance, warmth. The original and the settings are kept, so "✂ Edit the screenshot" in the car's window continues from where you left it.

### v0.37.0 (2026-11-02)
* Production Manager:
  * Change: the Nightclub's popularity has three round buttons, like the blips in the game, all blue, each with how much the bar goes up: rebook a DJ (+10%), a troublemaker thrown out (the blue dot, +25%) and a VIP taken home or to hospital (the blue figure, +25%). Both 25% values checked by Mihai in the game. Hold a button for what it is.

### v0.36.2 (2026-11-02)
* Home:
  * Change: the Twitch Drops card is small and sits right on top of "This week in GTA Online", moving with it when you open or fold it (on narrower screens, right above it in the page). One short line with the dates ("Twitch Drops · 30 Oct – 1 Nov"), the claim date under it. It shows only while there are drops to watch or a reward to claim; otherwise it is hidden.

### v0.36.1 (2026-11-01)
* Property Manager:
  * Fix: on a phone, the name of a car on show was partly under its photo (the make and "Car podium" hidden). An old phone rule from the small cards capped the photo's box at 150 px while the picture kept its full height and spilled over the name. The showroom cards keep their whole 16:9 photo now, and the handwritten name has room for its tall letters.
* Home:
  * Fix: Twitch Drops said "period unknown" although Rockstar's page gives October 30 – November 1. That page is built by scripts, so its text is inside the page's data, which the check used to throw away; it now reads it. It also reads the full articles of two GTA news sites (rockstarintel.com, gtaboom.com) and Rockstar Support's wording ("until November 1 … to claim the drop on Twitch", "until November 11 … to log in and claim … in-game"). Needs the new .github/workflows/drops.yml.

### v0.36.0 (2026-11-01)
* Property Manager:
  * Change: the Mansion page, all new (variant A of the mockups): a banner with the house's photo behind its emblem, name, price and the upgrades (yours lit); three small figures (cars on show, the boost that's on, upgrades); then the showroom, the podium car big with the two driveway places next to it (empty places are dashed boxes you tap to fill), and beside it the boost and, folded, what a Mansion has and the rules. On a phone everything stacks in one column.
* Home:
  * Fix: Twitch Drops showed made-up dates (1–4 November instead of 30 October – 1 November). When a drop was found only through a news article with no dates, the check took the article's day as the start and added three days. Now dates are only read, never made up: Rockstar's own Twitch Drops page is tried first, "between October 30 – November 1" and "Oct. 30-Nov. 1" are understood, and so is the day you can claim the reward in the game until. The card says "watch on Twitch 30 October – 1 November · claim in the game until 11 November", keeps showing the claim date after the watching is over, and says "period unknown" when no date was found. Needs the new .github/workflows/drops.yml.

### v0.35.2 (2026-11-01)
* Property Manager:
  * Fix: the Vinewood Residence page showed mostly the hills above it: a new, closer photo of the whole Mansion (Mihai's), and a Mansion's photo is never cut any more (shown whole, at the page's width).

### v0.35.1 (2026-11-01)
* Property Manager:
  * Change: the cars on show in a Mansion are only the photo and the name now, with no buttons on them. A tap on a car opens its edit window: a big preview, 📋 screenshot / 🖼 from the device / Ctrl+V while the window is open, back to the Vehicle Manager photo, the font (each one shows the car's name written with it), change or remove the car.

### v0.35.0 (2026-11-01)
* Property Manager:
  * Fix: the map showed no property. A class name added in 0.33 for the progress bars of the Job Manager cards was the same as the map pins' own, so it squashed them (the Job Manager map had the same problem).
  * Change: how you arrange the page stays on the device where you arrange it (not saved to GitHub); the other devices show the default arrangement. The arrangement saved so far moved to the first device that opened this version.
  * Add: the cars on show in a Mansion look like a showroom: a big photo, and under it the make and model written by hand. Pick the car from the Vehicle Manager first; then 📋 Screenshot (or Ctrl+V after touching the car, or 🖼 a file) puts your own screenshot on it, ↺ brings back the Vehicle Manager photo, and you choose the font: Great Vibes, Allura, Parisienne, Pinyon Script, Dancing Script, Cinzel or Playfair Display. Screenshots are kept in their own file, data/photos.json.

### v0.34.0 (2026-11-01)
* Property Manager:
  * Add: the Garages card opens its own page (no longer the Vehicle Manager): the garages for your personal vehicles, separate from the garages of the other properties. Each one shows how many spaces are taken and free, from the Vehicle Manager garage it is linked to. Add one from the list of every Dynasty 8 garage (2, 6 or 10 vehicles, with prices) and the Eclipse Boulevard Garage (50), or type another. The Eclipse Boulevard Garage you already have in the Vehicle Manager is added by itself.
* Job Manager:
  * Add: heist cards show the fewest players needed, with a small person icon in the corner ("2+" when it can also be done with more).

### v0.33.0 (2026-11-01)
* Job Manager:
  * Change: a new page layout. Tabs on top (All, Heists, Contracts, Jobs); under All, "In progress" (what you've started, with how far you are) and "This week" (the Salvage Yard cars, the Kortz Center targets, the Most Wanted bounty); then each category with its emblem, a line about what it is, and its cards. A started heist or contract has a progress bar on its card.
  * Add: every mission on the heist and contract pages has a short line about what it is, and every heist / contract a few words on top.
  * Add: emblems for the five classic heists (The Fleeca Job, The Prison Break, The Humane Labs Raid, Series A Funding, The Pacific Standard Job).
* Property Manager:
  * Fix: on a phone, arranging was slow and cards changed places by themselves. A card is now dragged only after a long press (a short buzz); a swipe scrolls the page, a tap opens the list of the place. Nothing redraws while you arrange, and the page is much lighter (the emblems are no longer copied into it at every redraw).
  * Add: the five MC businesses as properties: Weed Farm, Counterfeit Cash Factory, Cocaine Lockup, Methamphetamine Lab, Document Forgery Office (their name on the card until they have an emblem; they open the MC Business page).
* Vehicle Manager:
  * Add: a "Special Upgrades" button next to Filters, to the page of HSW / Imani Tech / Benny's vehicles (before, it was only in the pages menu).
* Home:
  * Change: Twitch Drops: when none are on, a small line says so and when it was last checked; if the automatic check stops running, it says that too.
  * Fix: the Twitch Drops check missed the Grotti Turismo Omaggio drop (Oct 30 – Nov 1, 2026), announced only on Rockstar's Newswire and X. It now also reads the news sites (Google News, last 10 days) and the weekly post, understands dates like "Oct. 30-Nov. 1", and notes a check at least once a day. Needs the new .github/workflows/drops.yml.

### v0.32.1 (2026-11-01)
* Job Manager:
  * Change: the three categories are one under the other, Heists, Contracts, Jobs, all the same size: full width, the same emblem height and the same card height (they were side by side and uneven).

### v0.32.0 (2026-11-01)
* Job Manager:
  * Change: heists and contracts sorted as in the game. Heists: the five classic ones (The Fleeca Job, The Prison Break, The Humane Labs Raid, Series A Funding, The Pacific Standard Job), Doomsday, Diamond Casino, Cayo Perico, Kortz Center. Contracts: Dr. Dre (VIP Contract), Auto Shop Contracts, Salvage Yard Robberies, Cluckin' Bell Farm Raid, Bail Office Bounties. Jobs keeps the businesses (Agency, Auto Shop, Bail Office, Garment Factory, Money Fronts); the Agency is a container like Money Fronts, and its Security Contracts (jobs, not contracts) are on the Agency page, with their emblem.
  * Add: every heist and contract opens its own page with its missions in order (scope out, tasks / preps, planning, finale; optional ones marked): tick them as you go, "Finale done" counts the run and starts the ticks over (with Undo). Doomsday has its three acts, Auto Shop its eight contracts with their payouts, the Salvage Yard its five robberies.
  * Add: the Salvage Yard page shows this week's three robberies and their cars, read by itself from the weekly post; the other two are faded. On a new week the robbery ticks start over and a notification says which cars are on.
  * Add: the Kortz Center page shows this week's primary targets; Bail Office Bounties shows this week's Most Wanted target and FIB Priority File.
  * Add: heists and contracts without an emblem yet have a card with their name (and what they need), until the emblem comes.
  * Fix: the Contracts emblem has its top back (it was cut off in the picture itself; the frame's tip is redrawn).

### v0.31.0 (2026-10-31)
* Job Manager:
  * Add: a third category, Contracts (Mihai's emblem), under Heists and Jobs, across the whole width. For now it holds Security Contracts (opens its page; shows how many you've done, or that it needs the Agency); more contracts come here as their emblems arrive.
  * Change: the Agency page shows its two cards big, each with its emblem on top and centred: Security Contracts (new emblem) and Dr. Dre Contract, whose emblem was hard to see before. The Security Contracts page has the new emblem at the top.
* Property Manager:
  * Add: the Garage card (Mihai's emblem; opens the Vehicle Manager) and the McKenzie Field Hangar card (coming soon).

### v0.30.0 (2026-10-31)
* Characters:
  * Add: two characters, like in GTA Online (⋮ → Settings → Characters → Create the second character). Each one has its own businesses, properties, vehicles and garages, timers, contracts and export list; only the bank is shared in the game. Character 1 keeps all the data you have now.
  * Add: once the second character exists, a round button with its initial in the top bar switches between them. Switching stops "In game" for the character you leave and starts it for the other one.
  * Add: on GitHub the second character's data is in data/c2/; the names are in data/characters.json. A notification about the other character offers to switch to it.
* Property Manager:
  * Add: cards have a height too (↕, 1 to 4 rows) besides the width (↔): small cards now fill the room next to a tall one, for example a big card on the left with two rows of small ones on its right.
  * Add: Templates: 15 ready-made layouts (Big + 2, Big left + 4, Big in the middle, Banner, Mosaic, Magazine, Tall + 6 and more). Tap a place to choose what goes there, drag a card onto another place to swap them; the others can show below. On a phone the layout rearranges itself.
  * Add: the Apartment and Facility cards (Mihai's emblems), coming soon.
* Settings:
  * Add: ⋮ → ⚙ Settings: one window for General, Look, Notifications, Characters, Account and, under Pages, each page's own settings, every row with a line on what it does. The ⋮ menu is shorter.
  * Add: Look → Cards: how see-through the cards are on every page, with a slider; while you hold it the window steps aside and you see the page change live.
  * Add: Backgrounds: "▶ Show now" under each picture; it stays one whole interval, then the pictures change again by themselves.
* Updates:
  * Fix: copies of the app (forks) now also receive the Twitch Drops Action (.github/workflows/drops.yml).

### v0.29.0 (2026-10-31)
* Maps:
  * Change: a pin moves only after you hold it for half a second (it lifts, the phone buzzes); a normal drag, even one starting on a pin, moves the map. A short tap on a pin still opens its window. On every map.
  * Fix: "Show on the map" opens the map centred on that property (it opened somewhere else, around the Nightclub), with its pin pulsing.
  * Add: "Show on the map" on the Nightclub, Bunker, Hangar and MC pages (the Production Manager map, on that business) and on each Money Front.
  * Add: the three Money Fronts are on the Job Manager and Property Manager maps (places approximate: hold a pin and drag it). Hands On Car Wash and the CEO Office have Mihai's icons.
* Production Manager:
  * Add: the Nightclub, Bunker, Hangar and MC pages have a "← Production Manager" button.
* Property Manager:
  * Change: the CEO Office card shows the new emblem (the tower outside).
  * Change: no more Money Fronts card: Hands On Car Wash, Higgins Helitours and Smoke on the Water have their own; Auto Shop and Bail Office are there, faded, coming soon.
  * Add: ✎ Arrange: drag the cards into any order and give each one of 5 sizes; Mansions and CEO Office start smaller. Saved with your data.
* Vehicle Manager:
  * Add: the Special upgrades page (pages menu, under Vehicle Manager): every vehicle that takes HSW, Imani Tech or a Benny's version; pick one or more, with "has all picked" / "has any", a search and "only my vehicles".
* Home:
  * Add: Twitch Drops: a new GitHub Action ("Twitch Drops") looks for them a few times a day; while they are on, a small card on Home and one notification in the bell per drop.

### v0.28.0 (2026-10-30)
* Property Manager:
  * Change: the Property Manager page shows only emblems, one for everything you can own: Mansions and CEO Office big on top, then Agency, Nightclub, Bunker, Hangar, MC Clubhouse, Acid Lab, CEO Warehouses, Vehicle Warehouse and Money Fronts. The ones you own are bright (with how many you have), the others faded; each opens its page.
  * Change: Mansions has its own page (#mansions): the three villas and, on the right, the boost, what is bought once for all and the rules. A villa's page goes back to it.
  * Add: the CEO Office page (Mihai's emblem): you own it or not, which of the four buildings (Maze Bank Tower, Arcadius, Lombank West, Maze Bank West, with prices), its pin on the Property Manager map, and the CEO warehouses and Vehicle Warehouse you run from it.

### v0.27.1 (2026-10-30)
* Job Manager:
  * Change: the Agency has a new emblem (the music studio, the Agency tower and the security team), on the Job Manager card and the Agency pages.

### v0.27.0 (2026-10-30)
* Property Manager:
  * Change: the Property Manager is redone like the Job Manager: a Mansions section (the MANSIONS emblem and a card for each villa: the ones you own bright, with their upgrades as small icons, the others faded) and a section with every business you own in the other Managers, each opening its own page.
  * Change: adding a Mansion opens a small window where you tick its upgrades once; later they change from ⚙ Settings on its page (also where you remove it). Art Studio and Security Team are ticked the same way, once for all.
  * Change: the boost, the things bought once for all and the rules are small cards on the right, the rules with icons.
  * Change: a Mansion's page: its emblem, the upgrades as small icons, the photo of the villa, the cars on show (small buttons until a car is set; a set car is a small card, the podium a bit bigger) and on the right the boost, what a Mansion has (as chips) and the rules. The page arranges itself by what is set.

### v0.26.0 (2026-10-30)
* Everywhere:
  * Add: every button has a short hint saying what it does: with a mouse, rest on the button for half a second; on a phone, hold it (the button is not pressed then, only the hint shows).
* Job Manager:
  * Fix: Dr. Dre Contract: Undo and Clear the ticks stopped working after the data was loaded from GitHub or changed in another tab (the page kept working on the old data). The same fix covers the Agency and Property Manager pages.
  * Add: Dr. Dre Contract: "I didn't finish it" takes back the last recorded finale at any time (the weekly bonus and the replay timer come back), not only during the few seconds of the Undo message.
  * Fix: the Job Manager map shows only the Job Manager places (the Agency), no more Mansions.
* Property Manager:
  * Fix: a Mansion's car picker no longer says there are no cars before you visit the Vehicle Manager: the cars start loading as soon as a property page opens, the picker says they are loading and fills itself when they arrive.
  * Change: the Property Manager has its own map and title, with everything you own: the Mansions, the Agency and the Production Manager businesses placed on its map (each with a button to its page).
  * Fix: the Mansion cards showed "Upgrades 4 / undefined".

### v0.25.0 (2026-10-29)
* Property Manager:
  * Add: the Property Manager opens (Home card, pages menu): the three Mansions (Richman Villa, The Vinewood Residence, The Tongva Estate); adding one suggests the three, the ones you own greyed out with (Owned).
  * Add: a page for each Mansion: the cars on show (the Car Podium, big, and the two driveway places under it), picked from the Vehicle Manager by garage and level, with the photo next to the mouse; the room upgrades; the AI Concierge production boost; everything a Mansion has, by area; the rules for owning several (one AI and one boost for all, Security Team and Art Studio count for all).
  * Add: the Mansions you own are on the map (the same map as the Job Manager), with a pin you can drag.
* Job Manager:
  * Add: the Kortz Center Heist card says whether you can host it (a Mansion with the Art Studio) and opens the Property Manager.
  * Fix: the In game switch now also shows on the Job Manager pages.

### v0.24.0 (2026-10-29)
* Everywhere:
  * Add: the In game switch is on every page, at the same place as in the Production Manager (on narrow phones only its track shows).
* Vehicle Manager:
  * Add: when you add a car, after the brand the models of that brand are suggested (every GTA Online vehicle), and picking one fills in the class.
  * Add: the car window says what special upgrades the model takes: HSW (30 cars), Imani Tech (20 cars), the Benny's version it turns into (or that it is one), the Arena Workshop version, hydraulics; the HSW / Benny's / Imani Tech boxes that apply are lit up.
* Agency:
  * Add: the Agency upgrades Armory, Accommodation and Vehicle Workshop, with prices and what they give.
  * Add: Security Contracts: pick the type (6) and the difficulty (Professional, Specialist, Specialist+, with their pay) before pressing I finished a contract; they are noted in a list with a count per type.
  * Add: Call Franklin: you can ask him by phone for a random Security Contract from anywhere on the map.
  * Change: the Agency pin line says the pin is on the map by itself; See on the map, and Back to the game's place only after you moved it.
* Home:
  * Change: the weekly bonuses robot tries every hour on Thursdays (12:17 to 20:17 in Romania), because GitHub sometimes skips a scheduled run.

### v0.23.2 (2026-10-29)
* Job Manager:
  * Change: the Agency pin shows the Agency icon from the game map (the white building), drawn so it stays sharp at any zoom.

### v0.23.1 (2026-10-29)
* Guided tours:
  * Fix: on phones the tour window goes across the screen again, at the bottom or at the top (whichever covers less of what it shows); it no longer sits in the middle of the business list on the left.

### v0.23.0 (2026-10-28)
* Vehicle Manager:
  * Change: the car cards are as see-through as the Home cards, so the background shows behind them.
* Guided tours:
  * Fix: the tour window no longer covers what it shows: it takes the free place next to the lit-up part (below, above, at the side or in a corner), on every page, also on phones (it used to stay at the bottom of the screen).

### v0.22.1 (2026-10-28)
* Job Manager:
  * Fix: on a PC, dragging on the Job Manager map no longer selects the pin's text or drags it along with the mouse (the map got stuck).
  * Change: the map works like the Production Manager map: drag the Agency pin to move it, then Move / Cancel; click or tap the pin for its small window (office safe, Security Contracts, Open Agency); double click or double tap zooms in.
  * Change: Place on the map opens the map on the pin, which pulses until you drag it.

### v0.22.0 (2026-10-28)
* Look:
  * Add: backgrounds on every page, not only Home (⋮ → Backgrounds): pick which ones are shown, how often the picture changes (never, every 1 to 60 minutes, with a soft fade) and whether it shows on every page. A new Los Santos day-and-night picture.
  * Add: your own background (logged in): the window says the right format (landscape, ideally 16:9, at least 1280 px wide); the picture is cut to 16:9, made smaller and saved only in your own repository.
* Vehicle Manager:
  * Change: in the ⋮ menu, the Cars and Garages import / export take one line, Import/Export, which opens by itself under the mouse (a tap on a phone).
* Job Manager:
  * Fix: the Job Manager map no longer leaves empty blocks on Android phones.
  * Change: the Agency pin looks like the Production Manager pins (round, with the office safe ring, the name and the safe under it).
  * Change: placing the pin: move the map under the circle in the middle and press Put it here.
  * Add: the four map styles (Satellite, Atlas, Road, Dark) in the Job Manager map.

### v0.21.0 (2026-10-28)
* Job Manager:
  * Change: the Agency page is now two small cards: Security Contracts (the office safe and the contracts, as before) and Dr. Dre Contract.
  * Add: the Dr. Dre Contract page (also from the HEISTS card): the 13 missions by stage with ticks and a short tip each for the fastest way, the fastest order, progress, what the finale pays now ($1,099,800 on the week's first finale, then $900,000) and a bell when it can be replayed (about 48 minutes). The two setups are done once and skipped on replays.
* Vehicle Manager:
  * Fix: the garage and car windows no longer close on a click outside while they have unsaved changes; a click outside, ✕ or Esc asks Save / Discard / Stay.
  * Add: a vehicle type of your own (e.g. a bicycle): ➕ Another type… in the car window, with a name and an emoji; it shows on the card and in the type filter.

### v0.20.0 (2026-10-28)
* Job Manager:
  * Add: the Agency page (from the Agency card): owned, area (4 Agencies with prices), the office safe and the Security Contracts.
  * Add: Agency safe like the Nightclub's: it fills while “In game” is on, by what the Security Contracts done give ($500 a day for every 5, up to $20,000), holds $250,000; the amount, the contracts and the daily value can be typed or slid; a bell when it is nearly full and when it is full.
  * Add: “I finished a contract”: counts it and rings after the 5 minutes between two Security Contracts.
  * Add: the Job Manager map: a round button at the bottom right grows into a medium window with the map and the Agency on it (its pin can be moved), and shrinks back into the button when closed.
  * Change: Dr. Dre Contract moved to the HEISTS card.

### v0.19.0 (2026-10-27)
* Vehicle Manager:
  * Add: the details on a car's card are filters: click the manufacturer (e.g. Canis), the class, the vehicle type, the garage, the level or an icon (Imani, Benny's, HSW, Modified, Favorite) to see only the cars with it; click again to take it off.
  * Add: a level filter next to the garage filter (with how many cars are on each level), shown when the chosen garage has levels.
  * Add: the filters in use show as chips above the cards, each with ✕, plus Clear all.
* Everywhere:
  * Change: new versions are looked for every 3 hours (was once a day).

### v0.18.0 (2026-10-27)
* Everywhere:
  * Add: every copy of GTA V Manager (a fork on another GitHub account) updates itself. When a new version is out, its owner (logged in) is asked “Update now?”; on Yes the new files are copied from the original repository into theirs, the ones already the same are skipped, and the page reloads by itself once GitHub has published it. Their data/ and login (auth.json) are never touched.
  * Add: “Not now” keeps it for later: ⋮ → Update to … asks again. Visitors who aren't logged in are not asked.
  * Add: update.json in the original repository lists the files a copy takes, so new files can be added later without changing the copies.

### v0.17.1 (2026-10-27)
* Everywhere:
  * Fix: saving to GitHub no longer warns at the first failure (a phone waking up, Chrome back from the background, a short network drop): it tries again quietly after 5 s, 15 s, then every 30 s, and right away when you come back to the app. The warning shows only if it still fails after 2 minutes, with the reason, and a note confirms when it is saved.
  * Fix: when another device saved the same file in between, the save reads GitHub again (fresh, not a cached copy) and tries up to 3 times.

### v0.17.0 (2026-10-26)
* Everywhere:
  * Add: GTA V Manager can be installed as an app (PWA): its own icon and window on Android, iPhone / iPad, Windows, Mac, Linux and ChromeOS. ⋮ → Install as an app uses the browser's own install when it offers one, otherwise shows the steps for this device (and the others).
  * Add: it opens without internet, with the last saved copy; changes are kept on the device and sent to GitHub as soon as the connection is back (no more failed-save warnings while offline).
  * Change: a new version shows up on a normal reload; Ctrl+F5 is no longer needed.
  * Add: app shortcuts (long press on the icon): Vehicle Manager, Production Manager, Job Manager. The app's title bar takes the theme's colour.

### v0.16.0 (2026-10-26)
* Job Manager:
  * Change: the page is split in two big cards, HEISTS (Cayo Perico, Cluckin' Bell Farm Raid, Diamond Casino, Doomsday, Kortz Center) and JOBS (Agency, Auto Shop, Bail Office, Dr. Dre Contract, Garment Factory, Money Fronts), each with its own emblem.
  * Change: Money Fronts is a card like the others, showing how many fronts you own; it still opens its page.

### v0.15.0 (2026-10-26)
* Production Manager:
  * Add: the Hangar has its own page (from its list and its window): the laptop, the source cooldowns, Rooster and a table of the bonus and the cooldown for each group of cargo.
  * Add: source cooldown reminder for the Hangar: pick the cargo type and how many crates you brought (1 to 4), press the bell, and it rings when that type can be sourced again (2 to 7 minutes, as in the game).
  * Change: the Hangar sale is shown big as the game's laptop shows it, and small under it what you get after Ron's 5%.
  * Change: owning Hands On Car Wash adds 35% to Counterfeit Cash sales and Smoke on the Water 35% to Weed Farm sales (MC sales only, not the Nightclub).
  * Fix: coming back from another page starts with a clean map, without the last window still open.
  * Fix: the Hangar's crates bar no longer sticks to the cargo type list above it.
* Job Manager:
  * Add: the Job Manager page (from its Home card, still marked Coming soon): one card for every job emblem.
  * Add: the Money Fronts page: Hands On Car Wash, Higgins Helitours and Smoke on the Water, each with owned, Heat (laundering missions and legal jobs), the 15 missions that double its safe income, and notifications at 80% and 100% Heat.
* Vehicle Manager:
  * Add: a garage can be a Hangar: 20 places for planes and helicopters, named after your Hangar in Production Manager; a car put in a Hangar, or an aircraft in a garage, gets a warning.
* Everywhere:
  * Change: in the pages menu, the pages of a manager are always shown under it, a little to the right; Hangar and Job Manager / Money Fronts added.

### v0.14.0 (2026-10-26)
* Production Manager:
  * Add: the Hangar: pick it from the game's 5, Air Freight Cargo crates (0 / 50) with a switch between Simple (one type or mixed) and Exact (a counter for each of the 8 types), the same-type bonus by type, Higgins Helitours (+10%), Ron's 5% taken off, Invite only and Public 20+, Rooster with a timer and notifications, hangar almost full / full.
* Vehicle Manager:
  * Add: photo studio: paste a screenshot with Ctrl+V (or the Paste button), crop it with a fixed format (16:9, 9:16, 4:3, 3:4, 3:2, 2:3, 1:1, 21:9 or free), move and resize the frame, zoom with the slider, the mouse wheel or two fingers; Vibrance added to the colour sliders; the last format is remembered.
* Home:
  * Fix: dragging the cards is calm again: a card takes the place it is over and the others slide once, without jumping back and forth.
* Everywhere:
  * Add: when a new version of GTA V Manager is out, a small window says so once (for a copy kept on the computer or a fork too).

### v0.13.0 (2026-10-25)
* Home:
  * Add: drag the cards to put them in your own order (on a phone, hold a card first); the order is remembered and "Default order" brings it back.
  * Change: the cards are more see-through, so the background shows better.
  * Change: after Show all, Show less is always in the top bar of the weekly bonuses window.
* Production Manager:
  * Add: every business is picked from the game's own list (Clubhouse, Weed Farm, Counterfeit Cash, Cocaine Lockup, Document Forgery, Meth Lab, Nightclub, Vehicle Warehouse) and shows its full in-game name.
  * Change: every business shows its sale the same way: Invite only and Public 20+ (+50%) in big, selling nearby (no bonus) small.
  * Add: the Nightclub page opens from the list and from its window; the Bunker page opens from the list too.
  * Fix: clicking another pin while a window is open now opens that business (a long name no longer covers the pin next to it).
* Bunker:
  * Fix: research can be set to 60; letting go there finishes the project (with Undo).
  * Change: "Research projects finished" shows X / 51 (the game's total) and stops there; add "All research is done", which puts the staff on Manufacturing.
  * Change: the sale shows Invite only and Public 20+ directly, without the players slider.
* CEO Warehouses:
  * Add: the special items (Amir Group Investments in the game) are shown and edited from the list too, and their value is shown next to the sale.
  * Change: a delivery vehicle upgrade ticked on one warehouse is ticked on all of them, like in the game.
* Vehicle Manager:
  * Change: a visitor sees one example garage (Auto Shop), marked as a preview, and one button, Create my own collection, which starts an empty collection; the same option is in the ⋮ menu, with a confirmation.
  * Fix: a full garage is no longer a notification under the bell; the same notification is never repeated within 10 minutes.

### v0.12.0 (2026-10-24)
* Production Manager:
  * Add Bunker: pick yours from the game's 11 bunkers, staff on manufacturing, research or both, research progress with an alert when a project is done, Equipment / Staff / Security, bed, Mansion boost.
  * Add the Bunker advanced view (Disruption Logistics bars, staff planner, sale) in the window and as its own page, #bunker, in the Production Manager submenu.
  * Add: pointing at a business in the menu lights up its pin and brings it to the middle of the free map; the map goes back when the menu closes.
  * Fix the CEO Warehouses tile showing the MC Business text.

### v0.11.0 (2026-10-24)
* Add Property, Financial and Job Manager to Home as coming soon.
* Home:
  * Change cards: no title under the emblem, one line of text, see-through.
  * Fix a leftover piece of another emblem under Vehicle Warehouse.
* Weekly bonuses:
  * Change order: 2X first, then 3X.
  * Show all 2X and 3X when the window opens; Show less goes back to that size.
  * Add a bigger button to make the window small.
* Production Manager:
  * Add short lists for every business on phones, with Open all settings.
  * Add a bar of boxes for CEO crates (click or drag).
  * Add Add another warehouse in the CEO window; the new warehouse opens straight away.
  * Change the empty CEO slot in the menu into a small + button.
  * Change map rings: red when empty, orange at half, light green when full.
  * Add a Stock label to the value in the top bar.
  * Add alerts when the Acid Lab daily boost is used up and when it is available again.
  * Change phone menu tiles: smaller, emblem only.
  * Fix windows jumping to the top after ticking a box.
  * Fix the map switching to Satellite while zooming on another style.
  * Fix leftover pieces around the CEO, Hangar, Acid Lab and Vehicle Warehouse emblems.
* Vehicle Manager:
  * Add a photo editor: brightness, contrast, saturation, hue, warmth, rotate, mirror.
  * Change the Garages button icon.
* Add a highlighted Start here button for first-time visitors.
* Change Vehicle Export Tracker: Invite only and Public 20+ shown side by side.
* Change the version history to this format; versions renumbered (1.0 and 1.1 became 0.9 and 0.10).

### v0.10.0 (2026-10-24)
* Production Manager:
  * Add CEO Warehouses: the game's 22 warehouses, crates, sale value, staff timer, special items, delivery vehicle upgrades.
  * Add Acid Lab: production, Mutt's supplies timer, daily boost, upgrades.
  * Add the Mansion production boost (x3 for 24 hours) for MC businesses and Acid Lab.
  * Add typing the Nightclub safe amount.
  * Add a bed mark for the Vehicle Warehouse.
* Add what you earn to Vehicle Export Tracker (Invite only / Public 20+, after the modification cost), also in Production Manager.
* Add garage levels to Vehicle Manager, picked from a list when adding a vehicle.
* Home:
  * Add the background poster.
  * Add this week's GTA Online bonuses, read every Thursday by a GitHub Action.
  * Add the Getting started guide.
* Add a guided tour to every page.
* Fix the Production Manager submenu closing too fast.
* Change: no car emoji next to the Vehicle Manager title.

### v0.9.0 (2026-10-23)
* Change: rewritten as one clean page: one top bar, one theme system, one language switch, one login, one notifications bell, one tour engine for all sections.
* Change login to a real form in the page, so the browser offers to save the password.
* Same data and the same files on GitHub: nothing to move.

### v0.8.0 (2026-10-23)
* Change: one file, GTA_V_Manager.html; index.html only redirects to it.
* Change: everything saved to GitHub lives in data/ (vehicles, garages, production, warehouse); older files moved automatically.
* Add one version history for the whole project.

### v0.7.0 (2026-10-22)
* Add all sections in one page: Vehicle Manager, Production Manager, MC Business, Nightclub, Vehicle Export Tracker.
* Change: Car Manager renamed Vehicle Manager, with vehicle types (car, moto, plane, heli, boat, yacht, other).
* Add exported collections in the tracker (✓ Exported, folded, moved to the end).
* Add sticky top bars and the Production Manager submenu in the pages menu.
* Add new emblems and the gold M icon.

### v0.6.0 (2026-10-21)
* Nightclub:
  * Add popularity, goods value (private / public lobby), safe, floors, technicians and assignments.
  * Add the Advanced view (mixer, Optimize, sale planner) and its own page.
* Add Vehicle Warehouse, linked with the Vehicle Export Tracker, with quick add of export cars.
* Change: exact values and finer bars.

### v0.5.0 (2026-10-21)
* Add login with user and password (the GitHub token encrypted in auth.json); data saved to GitHub.
* Add notifications in every section.

### v0.4.0 (2026-10-19)
* Add themes and English / Romanian everywhere.
* Add map styles: Satellite, Atlas, Road and Dark; pins keep their place on every style.
* Add guided tours.
* Add pin layers (Front / Normal / Back, plus automatic) and a confirmation before moving a pin.
* Fix the map tearing on phones when zooming out (smaller map copy while zoomed out).

### v0.3.0 (2026-10-18)
* Add MC Business complete: supplies, stock, timers, alerts, upgrades.
* Add the Clubhouse: bar resupply and earnings bag, Custom Bike Shop.

### v0.2.0 (2026-10-18)
* Change: Production Manager rebuilt from scratch, with a cascading menu and a real map of Los Santos.

### v0.1.0 (2026-10-17)
* Add Car Manager: cars, garages with slots, filters, photos.
