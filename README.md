# Shepherd's Kill Feed

Shepherd's Kill Feed — the Discord bot that runs your DayZ server: kill feed, stats, economy, shop, casino, bounties, factions and 218 commands. Console & PC.

**Watch the videos:** [Shepherd's Kill Feed — the videos](https://github.com/kingshep/kingshepherd-test-server/releases) — Shep's Kill Feed Setup, Shep's Kill Feed Commands, Shep's Kill Feed Channels, and the TikTok short.

**Get it on your server:** join the Discord — https://discord.gg/pyQUmWv8nh

---

## 🎮 CONSOLE EDITION

### SETUP — ONE COMMAND, STEP BY STEP

Shepherd's Kill Feed is a Discord bot for DayZ server owners. Add it to your Discord, run one command — !install — and it sets itself up with you, step by step. From then on it watches your game server's log around the clock and posts what happens into your Discord: who killed who, who joined and left, who built what — plus player stats and leaderboards, a server economy and shop, bounties, factions, base alarms, and a full set of owner tools for running your server from Discord. Nothing is downloaded or run on your machine; the bot runs on our side.

- Where it works: PlayStation and Xbox DayZ servers hosted on Nitrado. The bot reads your server through Nitrado's own system, using a token you create in your Nitrado account. The token is a key, not your password, and you can cancel it at any time from the same page — cancelling it stops the bot instantly.
- The key step, kept private: the token is pasted only in the private #setup-private channel. The moment you paste it, the bot deletes your message, stores the token encrypted, and never shows it again — not even to you. It then checks the token live: if Nitrado says no, the bot shows you Nitrado's reason and builds nothing until a key checks out.
- The wizard, step by step: starter channels — your token — pick your server from the list your token can see (automatic when there is only one; the bot reads the platform off the server itself, so a console server gets the console layout and console commands only) — the channel layout — the three log switches — name your server currency — a test post in every channel — done. Pause at any step by typing stop; run !install again and it picks up where you left off. Only the owner drives setup.
- Three switches in Nitrado feed the log: Player list (who is online and where), Build actions (who built or dismantled what), and Placements (traps, tents, fireplaces). The bot reads your log and tells you exactly which ones are still off; flip them later and the feed picks the extra events up on its own, no re-setup needed.
- The channel layout, built in one go: one category with a channel for every feature, plus live counter channels — or the same layout without counters, or point the bot at channels you already have. Anything you already have with the same name is left alone, never duplicated. If a channel cannot be created or a test post cannot land, the bot names the failure and the fix; it never records a channel that does not exist.
CHANNELS, ONE JOB EACH: Kill Feed — Hit Feed — Death Feed — Joins and Leaves — Players Online — Building — Game Chat (it sits unused on console: console logs carry no chat lines for it to post) — Stats and Leaderboards — Heat Maps — Shop — Catalogue — Car Dealership — Casino — Bank — Robberies — Bounties — Factions — Base Alerts — Server Web Page — Admin Alerts — Bot Control — Ask the Bot — Bot Commands — Owner How-To. Four counter channels rename themselves with live numbers: Discord members, players online, kills today, and server status.

- Channels added by a later update arrive on their own: the next time the bot starts, it creates the missing ones in the category, fills them with their usual posts, and leaves a note in Bot Control saying what was added. You never re-run setup to get them, and nothing you already have is changed, moved or renamed.

### THE TOP SIX — THE FEEDS EVERY SERVER RUNS ON

- KILL FEED — Posts every player kill as it happens: killer, victim, weapon and distance. What it upholds: the server's public record of every fight's outcome — who is dangerous, who is climbing, and proof the server is alive with action.
- HIT FEED — Posts every hit that lands on a player: who fired it, the damage and the body part. What it upholds: the evidence trail behind every kill — the record players and admins can point to when a fight is disputed.
- DEATH FEED — Posts every death, including the ones no player caused: infected, animals, falls, landmines, bleeding, suicide and the environment. What it upholds: a complete record of how the server takes its toll, with careful credit — a death is never handed to a killer who did not earn it.
- JOINS — Posts every player who connects to the server. What it upholds: visible proof of the server's activity — who showed up, and when the world is busy.
- LEAVES — Posts every player who disconnects, with their session time, and flags a disconnect that lands shortly after taking damage. What it upholds: an honest attendance record — sessions are accounted for, and combat logging is brought into the open for admins.
- BUILDING FEED — Posts building and placing as it happens: who built, placed or dismantled, and what. What it upholds: a public construction record — bases and work are attributed to the players who did them, and changes do not happen in the dark.

### THE FEEDS — EVERYTHING THE LOG SEES, POSTED

- Kill feed: killer, victim, weapon, distance and hit location where the log gives it. Headshots and long kills get called out; kill streaks are tracked as they build. Your admin copy of a kill or death post can carry a See it on the map link that opens the spot on the iZurvive map for Chernarus, Livonia, Sakhal and Nasdara.
- Hit feed: every hit — who shot whom, how much damage, which body part. It is the evidence feed for disputes, usually pointed at a staff channel.
- Death feed: the deaths that are not player kills — infected, animals, falls, landmines, bleeding out, suicide, environment. Attribution is careful: a suicide is never credited as anyone's kill, and a bleed-out after a fight is credited to the attacker only when the damage trail is fresh and clear, and marked as a bleed-out. When in doubt, the bot does not credit.
- Joins and leaves: connects and disconnects with session times, and a combat-log flag when someone disconnects shortly after taking damage.
- Build feed: built, dismantled and placed — who put it there and who took it down, with positions in the admin copy. It needs the Build actions and Placements log switches on.
- Unconscious feed: knockouts, kept separate — going unconscious is never counted as a kill or a death.
- Feed controls: every feed turns on or off on its own with !feed, the death feed can be filtered by cause (infected, animal, suicide, bleedout, environment), fight cards can group each fight's hits into one card post instead of a line per hit, and public detail can be reduced — weapon, distance and damage hidden — while the admin copy keeps everything.
- Stated plainly: the console feed runs a few minutes behind the live game, because Nitrado releases the log in batches. Nothing is lost — the bot catches up and posts everything with its real in-game time — but no console bot can honestly promise instant.

### STATS, LEADERBOARDS, MAPS AND THE WEB PAGE

- Per-player stats: kills, deaths, K/D, headshot kills, longest kill, best streak and playtime — check any player with !stats, and their score and standing with !rank. Records are tracked by account ID from the log, never by name alone, so a name change never splits a player's record.
- Leaderboards: top killers, best scores, top weapons, top builders, faction standings, longest survival, and daily, weekly and monthly boards — with !top or !leaderboard. A living leaderboard board stands in the Stats and Leaderboards channel on its own: the bot posts it and keeps it edited with the current numbers, no schedule needed, and any scheduled auto-posts you set still work on top.
- Players online: one post in the private Players Online channel that the bot keeps editing with who is on the server. On console it is built from the log's player-list snapshots, so it is near-live — a few minutes behind the game — and the post itself says so. !players answers the same list wherever you type it. !server gives the server name, the online count and the last restart; !restarts shows the scheduled restart times.
- Seasons: archive the current leaderboard as a named season whenever you want a fresh board. All-time stats are kept, and players can browse the archived seasons with !season.
- Heat maps — six kinds, each a picture built from the positions recorded in your server log, posted on demand with !heatmap and the kind you name: KILLS, where kills happened; DEATHS, where players died; DAMAGE, where damage landed; LOCATIONS, where players were seen in the log's 5-minute snapshots; BUILD, where building happened; and GUNFIRE, where shots connected, drawn glowing over the heat. Owner-only by default, because positions are sensitive; the owner can open them to players. Stated plainly, as the build states it: these are last known positions from the log, not live tracking.
- The heat map rollout: while someone is online on your server, a fresh heat map posts itself every 10 minutes by default — the owner can set any interval from 5 to 60 minutes, or off, with !heatmap rollout. Nobody online, no post. The gunfire map draws where shots connected, glowing over the heat — and only shots that hit: the log records hits, never misses, so a clean miss leaves nothing on that map.
- Positions map: !pinmap is an owner-only extra, off by default — a map pinning every player's last known position from the newest log snapshot, labelled with how old the reading is. There is no public mode for it, however the heat maps are set. Older snapshots can be rendered too (!pinmap 30m, !pinmap 2h), rebuilt from the recorded positions.
- Weekly recap card: the week's top killer and totals, posted as a picture, on a schedule if you set one. The counter channels keep the headline numbers — members, players online, kills today, server status — renaming themselves as the numbers change.

### THE WEB PAGE — YOUR SERVER, OPEN IN ANY BROWSER

Every server gets its own web page — a page anyone can open in a browser, no Discord needed to follow your server. It carries your server's status, its stats, the leaderboard, and the latest kill-feed highlights from the last 7 days.

- The leaderboard on the page is the same board as the one in your Discord — the same players, the same order, the same numbers: kills, deaths, hits and K/D, all drawn from the one set of records behind the !leaderboard command and the living channel board. The three can never drift apart.
- The page rebuilds itself as your server plays: the bot regenerates it from the server's records on its regular cycle, and !webpage republishes it on demand. On console the who's-online count comes from the log's player-list snapshots, so it runs a few minutes behind the game — the same as the Discord list.
- Automatic publishing: set it up once with two commands in Bot Control — !webpage github with your owner/repo, then !webpage githubtoken — and from then on the bot pushes the page to your GitHub Pages repo itself whenever the data changes. The token is stored in the bot's encrypted vault, never in the config, never in a log, never echoed. If publishing is not set up, or a push fails, that is logged in plain words and noted in Bot Control — never silent — and a failed push is retried on the next cycle.
- Privacy on the page: player names are off by default — turn them on with !webpage names on if you want them shown. Positions are never published, on any setting. A second, simpler web leaderboard page (totals and ranks only) carries a private token in its filename, so your link opens only your server's page; !webboard rebuilds that one on demand.

### CREDITS — EARN, SPEND, PLAY

- Your server's own currency: the owner names it at setup — until then the bot calls it credits. Players earn credits from kills, kill-streak bonuses, building and placing, and time played. !balance shows what a player holds, !pay sends credits to another player, and !daily claims a daily bonus. Owners can hand out credits with !give (event prizes, refunds) or take them back with !take, and turn the whole economy on or off with !economy.
- The casino: coin flip, dice, slots, blackjack, roulette and the prize wheel, played with server credits in the Casino channel. The games play in that channel — typed anywhere else, they answer with a pointer there. The owner switches the casino on or off, and a daily betting limit per player keeps it in bounds.
- Bounties: a player puts a bounty on another player with !bounty, a player name and an amount. The amount comes out of the placer's own credits up front, and the bot holds it. Whoever kills that player collects the bounty automatically when the kill lands in the feed. !bounties lists who is wanted, and for how much.
- Bounty refunds, in full: the placer can cancel their own bounty with !bounty cancel and the amount comes straight back; an unclaimed bounty expires after 7 days by default and refunds in full. A suicide collects nothing — no killer, no claim. The auto-bounty, switched on by the server owner: the server itself puts a bounty — 100 credits by default — on the player holding the longest kill streak once they reach a 5-kill streak by default. Both numbers are the owner's to change.
- Daily contracts: !challenges shows today's contract — the first player to the day's kill target wins the prize.
- The Crown: kill the holder to take it. Holding the Crown pays a prize on a timer, and it drops if the holder stays offline past the owner's window. The owner switches it on per server.
- Hostage situations: !hostage take starts one with a ransom in server credits; !hostage pay settles it, !hostage cancel calls it off. It is a Discord-tracked social game — the bot cannot restrain anyone in-game, and every post says so. The owner switches it on per server.
- Betting and the auction house: escrowed head-to-head bets that settle when both players agree the winner (or the owner settles), owner-run yes/no betting books settled across everyone who staked, and an auction house where outbid players are refunded instantly and the winner's item is delivered in-game at the next restart like a shop purchase. The owner switches them on per server.
- XP, levels and the Battle Pass: XP from kills, headshots, long-range kills, survival hours, building and bounties, with anti-farm rules; levels with !xp and a board with !xptop. The Battle Pass runs a season of tiers earned with season XP, plus weekly missions — credit rewards pay instantly, and item rewards are recorded as claims for the owner to hand over, never a faked delivery.
- Reputation and Hype: reputation is earned by clean kills, completed bounties, settled ransoms and faction life, on a published formula with daily caps. Hype gives every player a referral code — !refer names who brought you to the server, and credit for promoting the server is claimed with !hype claim; only an owner's approval ever releases it.

### THE SHOP — YOUR SERVER'S OWN STORE

Every server gets its own shop, stocked by the owner. This is where the credits players earn turn into gear.

- How it looks: one post per item in the Shop channel, with the item's picture when the bot has one, its price in the server's credits, and two Buy buttons under it. Buy — bag: the order packed into one bag. Buy — courier: the trader's courier zombie carries it, placed wearing your order — you kill it and loot it.
- How buying works: tap a Buy button, or type it — !shop browses the shelf, !shop with a number shows one item up close with your own balance beside the price so you can see whether you can afford it, and !buy with the number buys it (add bag or trader to pick the delivery style). Buying delivers in-game at the next restart, at your last known position. Every delivery is one-shot: it arrives at that restart only and never repeats.
- How the owner runs it: !shopadd with a price, a class name and a display name stocks an item; the bot warns if the class name is not one it recognises, so a typo gets caught before a player buys, and a class name ending in .p3d is refused outright — a model file is not a spawnable item. Repricing and removing are just as easy, from the commands or the buttons on the owner's own item view — players never see the management tools.

### THE CATALOGUE — 2,629 ITEMS, STOCKED BY NUMBER

The built-in item catalogue is where the shop is stocked from: 2,629 spawnable items the bot already knows, in seven categories — Weapons, Military, Clothing, Gear, Containers, Explosives, Vehicles. Every item carries its picture and a recommended price in credits.

- Browsing: the owner works in the Catalogue channel — catalogue commands only work there. !catalog with a category walks it 20 items per page, each item on its own line with its picture and its recommended price; !catalog view shows one item up close; !catalog find searches every category by part of a class name.
- Stocking by number: !catalog add with the category and the item's number puts that item into your shop under its class name — no class names to type, so no typos. Leave the price off and the item stocks at its recommended price; give one and it stocks at yours, and the confirmation says which happened, with the item's picture.
- The shelf: !catalog post lays the whole catalogue out in the channel as a shelf your members can scroll — every category header and every item with its picture and recommended price. The channel is read-only for members, so the shelf stays a shelf. It posts at Discord's pace; !catalog post status reports progress, a stop or a bot restart resumes exactly where it left off with no duplicates, and !catalog repost clears the recorded shelf and posts it fresh after a pricing update.

### THE CAR DEALERSHIP — VEHICLES, DELIVERED

Whole cars, sold from the Car Dealership channel in your Discord. Every listing carries the car's own picture, its name, what it takes in server credits, and a Buy button. The shelf is read-only for members — the listings stay a shelf, and buying happens on the buttons. The console shelf holds nine cars.

Pictured, with the vehicles' own listing photos:
- Ada 4x4 (OffroadHatchback.jpg)
- Sarka 120 (Sedan_02.jpg)
- M3S Covered Truck (Truck_01_Covered.jpg)
- Olga 24 (CivilianSedan.jpg)
- …and many more

- How buying works, step by step: browse the listings in Discord and tap Buy on the car you want — or type !dealer buy with the car and your spot. The popup asks for the delivery spot: a town name, or map coordinates. Your credits are charged from what you carry, and the order goes to the server owner in Bot Control with the file entries it needs.
- Delivery: the owner adds the order's entries to the server files and restarts — the car arrives in-game at the next restart, at your spot, complete, every part fitted: the order carries a one-car dealer event for events.xml, its spawn point for cfgeventspawns.xml, and the car's entry for cfgspawnabletypes.xml with every part set to spawn. One purchase is one car — once the owner confirms delivery with !dealer delivered, the bot hands back the removal entries, the spawn point comes out at the next restart and never refills, and the delivered car stays in the world like any other car.
- Stated plainly, the one exception: the Transit Bus has no entry in the game's own spawnable-types files, so its orders carry the event and the spawn point only, and the bus arrives with its built-in parts. No listing promises completeness its delivery files do not back.
- Names you can trust: every car's display name was audited against the DayZ wiki and corrected to its proper name — Olga 24, Gunter 2, Sarka 120, Ada 4x4, the M1025 Humvee, the M3S Covered Truck — and every listing picture shows the complete car, all parts fitted, never a bare shell. The owner can adjust any car's listing at any time, and !dealer post re-posts the shelf by replacing it: when a bot update changes the catalogue, the old listings are removed and the corrected shelf is posted in their place automatically — never two shelves.
> Have you ever wanted to have an Ada or a Sarka or this truck spawned, hand delivered to you? Well now you can, with Shepherd's Kill Feed.


### THE BANK — WHERE YOUR BOUNTY SITS SAFE

> This is where you hold your bounty. Deposit your credits so they can't be robbed, withdraw when you need them, and check your balances — carried, banked and total.

- Every player has a personal bank account next to their wallet, and the Bank channel is where it runs. !deposit moves carried credits into the bank — give an amount, or all; ask for more than you carry and it deposits everything you have and says so. !withdraw moves banked credits back to carried, the same way. !balance shows three figures: carried, banked, and total.
- The wallet commands live in the Bank channel — !balance, !pay, !daily, !deposit, !withdraw, !rob. Typed anywhere else in a server that has a bank channel, they answer with one pointer to the bank and take no action. A standing post in the channel explains the bank and how credits are earned, with the playtime rate read from the server's own settings.
- Spending draws on carried credits — the shop, the catalogue, the casino and the dealership all take what you carry. The bank is savings: withdraw first, then spend. What sits in the bank cannot be looted, robbed or touched by anyone but you.

### ROBBERIES — CARRIED CREDITS ARE AT RISK

> You ever been out there surviving, collecting your credits, just surviving, living — and then somebody comes along and robs it all. Now you have it marked in the Discord who robbed you, and how much they robbed you for. And if you want, you can get revenge — rob them back with the !rob command, up to 100 credits.

- The mechanic, plainly: credits you carry are at risk. When another player kills you, the killer loots the credits you were carrying — by default all of them. The server owner can set the share, or turn the steal off. Banked credits are never touched, and the normal kill reward still pays on top. Suicide, infected and environment deaths loot nothing — there is no player killer.
- The !rob command: !rob with a player name and an amount takes that player's carried credits — banked credits untouchable, exactly like the kill loot. One rob moves at most 100 credits; ask for more and it is cut to the cap and the reply says so. If the target carries less, the rob takes only what they carry. Each robber waits 10 minutes between robs, and the command refuses during the wait and says how long is left. Robbing yourself is refused.
- Every theft is posted in the robberies channel: a kill loot names the killer, the victim and the amount, and says it was looted on a kill; a !rob names the robber, the victim and the amount taken. A theft of nothing posts nothing, and refused robs are replies only — the channel is the standing record of real thefts, and it is read-only for members.

### THE OWNER AND ADMIN SIDE — RUN THE WHOLE SERVER FROM DISCORD

The other half of the Kill Feed: the owner and the admins run the whole server from Discord — setup, commands, alerts and evidence — while the players get their own channels and their own alerts. Nothing about running the server needs the game open.

- THE OWNER'S MANUAL: every server owner gets the manual with the bot. When setup completes, the bot creates your private Owner How-To channel and posts the full guide into it — the edition for your platform, PC or console: installing step by step, every channel explained, every feature, the command lists, and troubleshooting. It stays there as your reference for the life of the server.
- THE FULL COMMANDS LIST: every bot command, listed for the owner. The full lists are posted into your Bot Commands channel at the end of setup — the player list for everyone, and the owner list for you — and !help in Discord shows the list that fits who is asking: players see the player list, owners get the owner list as well.
- BOT CONTROL: the admins' Bot Control channel — private, owner and bot only, with staff roles addable. This is where owner and admin commands live: feed switches, restarts, economy and shop controls, dealer orders, service status, and the working tools of the server. Owner commands are checked fresh every single time, and do nothing for anyone else.
- ADMIN ALERTS: the admin feed, in its own private channel. Behaviour flags, auto-ban notices, watchdog alerts, and staff-only copies of feed posts with exact positions land here — the alerts admins need, kept away from players. A behaviour flag is a lead for a human to review, never proof, and the bot never acts on one by itself.
- ASK THE BOT: a dedicated Ask the Bot channel. Players ask the bot questions in plain words about the server and the bot itself — no command needed — and the bot answers what it knows. Anything it cannot answer gets flagged for a human instead of guessed. Questions about DayZ coding, mods and server files get one signpost to King Shepherd's hub.
- BASE ALERTS: arm a zone around a base with !zone and the bot watches it — anyone entering the zone, a kill inside it, or building, placing or dismantling inside it raises the alert on the server's Base Alerts side. Players on the zone's allowlist come and go without tripping it. The full zone tools — circles, polygons, hot-zone multipliers, per-zone auto-ban — are in the Guarding section below.
- FACTIONS HAVE THEIR CHANNEL TOO: the layout carries a Factions channel where the standings and rosters live. The full rundown — creating a faction, colours and roles, the faction bank, alliances and wars — is in the Factions and Wars section below.

### FACTIONS AND WARS

- Factions: players run their own. !faction create with a name starts your own faction, and you are its officer; the owner can also create and manage factions. If the name is already taken on that server, the bot tells you it is taken and you pick another. !factions shows the standings: each faction's members, kills, deaths and K/D added up; !faction with a name shows one faction's roster, member by member.
- Faction colours: !faction color sets your faction's colour — a colour name or a #hex value. The colour becomes a coloured Discord role, handed to the faction's members and kept in sync by the bot. If the colour is already taken on that server, the bot tells you it is taken and you pick another. Members link their Discord to their in-game name with !link — the same link that powers death-report DMs and faction roles.
- The faction bank: every faction has a treasury. !faction bank shows the balance, !faction deposit pays your own credits in, !faction withdraw takes credits out.
- Alliances: faction leaders propose, accept, decline and dissolve alliances with !alliance. Allied factions cannot place bounties on each other.
- Faction Wars, switched on by the owner: a declared war between two factions, scored on kills, bounties, flags and holding named regions the owner sets, with an optional pot held from a faction bank and settled when the war ends. !war standings keeps the score, !war board posts it.

### GUARDING YOUR BASE AND YOUR SERVER

- Base-zone alarms: draw a circle around a base with !zone add, or a polygon with !zone addpoly, corner points in order. After that, a player entering the zone, a kill inside it, or building, placing or dismantling inside it pings your admin channel. Allowlists keep your own people from tripping the entry alarm, and a zone can carry a kill-reward multiplier — a hot zone.
- Auto-ban: off by default, and always the owner's choice. Per zone and per offence — kill, build, entry, combat-logout — the owner can arm an automatic ban with !zone autoban. Every auto-ban is written to the audit record with the rule that fired, and posted to the admin channel.
- Behaviour alerts: the bot flags suspicious log patterns to your admin channel — kills from impossible distances, teleport-like jumps between the 5-minute snapshots, players recorded at impossible heights, bursts of item placement, spawn-kill timing, disconnects shortly after taking a hit. A flag is a lead for a human to review, never proof: every pattern has innocent explanations, and the bot never acts on a flag by itself.
- Crash watchdog, switched on by the owner: it watches for your game server going down and reports it — and, only if you separately allow it, restarts the server when it finds it down.
- Base catalogue: every base the bot has recorded from build events — size, piece count, who built it, days since last activity — plus a clean-up worklist of bases idle past their threshold. The decay figures are activity estimates, not types.xml lifetimes, and the bot never deletes anything itself. Staff-only: it carries positions.
- Airdrops, switched on by the owner: scheduled supply drops — crate, loot and smoke delivered together as a spawner file at points you set. Players hear the search area only; the exact spot goes to the admin feed.
- Raid windows: the owner posts the raid windows and players check them with !raidwindow. Announced only — the bot never edits your server's damage settings.

### RUNNING THE SERVER FROM DISCORD — OWNER TOOLS

- Server control: scheduled restarts through Nitrado with warning posts, plus !restart now and !stop. !botstatus is the first check when anything seems quiet: is the token working, when was the log last read, when did the last event post.
- Ban and unban through your Nitrado ban list, including timed bans that lift themselves. Stated honestly: on console this is a list edit, not an instant in-game kick — console gives no bot a way to kick a player in the moment, and the server applies its lists as it reads them. Whitelist and priority lists run through Nitrado too, and are also tracked by the bot: temporary entries that prune themselves, bulk import and export.
- Warnings and staff files: !warn records a warning with its reason; !dossier pulls the full staff file on a player in one view — stats, playtime and sessions, first and last seen, faction, balance, linked Discord account, last known position, warnings, behaviour flags and staff notes. Staff add notes with !note; notes are per server and staff-only.
- Investigation: search the bot's stored log events with !logsearch, export them with !logexport, or download the raw ADM log with !logdownload as dispute evidence. Alt-account reports show facts about accounts that look linked, with the innocent explanations — shared console, household, borrowed account — printed on every report. Route, sessions and seen-with reports show where a player has travelled and who they are repeatedly seen with; distances are stated as at least, and every report says being seen together is not proof of teaming.
- Shared bans, off by default: across your own servers only — a ban or unban on one of your servers applies on your others with the switch on. It never shares anything with anyone else's servers.
- Unlinked-player rules, off by default: a player with no linked Discord account gets a staff warning on join, then a ban once the grace period passes still unlinked. The link itself — !link with your in-game name — is what powers death-report DMs and faction colour roles.
- Death-report DMs: linked players get a private message with their death report when they die, carrying a Dispute button. The staff case lands in the admin channel and the owner rules on it with Uphold and Overturn buttons.
- File check: attach a types.xml or JSON file to !validate and the bot checks it before it reaches your live server — a broken file caught before a restart, not after. Read-out only: it never changes the file.
- Ask the bot, and the player helper: the bot answers questions about itself — setup, feeds, the shop, bounties, troubleshooting — in the Ask the Bot channel or with !ask, and the player helper can walk new players through a short starter guide and answer with topics the owner adds. Questions about DayZ coding, mods and server files get one signpost to King Shepherd's hub. Anything the bot cannot answer is flagged for a human; it never makes an answer up.
- The lock on all of it: every owner command is checked fresh, every single time — the bot confirms the person typing is the server owner, or an admin role the owner set up, before it acts. Owner commands do nothing for anyone else, and almost every owner action — bans, list changes, zone, shop and faction changes — is written to an audit log as it happens, so there is always a record of who changed what. Each server's token, settings and stats live in their own compartment: no server can ever see another server's anything, and tokens are stored encrypted and never shown back.

### CONSOLE LIMITS — STATED PLAINLY

- The bot knows only what your server's log knows. It is a very fast, very tireless reader, not a window into the live game. Positions come from the log's player-list snapshots, taken every 5 minutes — always last known position, never live tracking.
- Some things cannot exist on console at all, because console has no way in — no bot can do them: no in-game chat relay, no putting an item straight into a player's hands, no teleporting or healing a live player, no kicking a player in the exact moment. Where console has a slower road to the same result — list changes, next-restart delivery — this card has said so instead of dressing it up.
- If the feed ever goes quiet, !botstatus answers most of it: token working, log last read, last event posted. And if the bot itself is down for a while, it backfills when it returns — re-reading the log from where it stopped, so kills from the gap still post with their real in-game times.

## 🖥️ PC EDITION

### SETUP — ONE COMMAND, STEP BY STEP

Shepherd's Kill Feed is a Discord bot for DayZ server owners. Add it to your Discord, run one command — !install — and it sets itself up with you, step by step. From then on it watches your game server's log around the clock and posts what happens into your Discord: who killed who, who joined and left, who built what — plus player stats and leaderboards, a server economy and shop, bounties, factions, base alarms, and a full set of owner tools for running your server from Discord. Nothing is downloaded or run on your machine; the bot runs on our side.

- Where it works: PC DayZ servers on any host, including a server you host yourself. The bot connects through your host's file access (FTP or SFTP) to read the server log; a PC server hosted at Nitrado can instead connect with the same Nitrado token the console setup uses. Setup offers both roads.
- The key step, kept private: connection details are given only in the private #setup-private channel. The moment you paste them, the bot deletes your message, stores the details encrypted, and never shows them again — not even to you. It then connects live and lists your server's log files. No proven connection, no layout: a connection that does not prove itself builds nothing.
- The wizard, step by step: starter channels — server pick on the Nitrado road — the channel layout — optional RCon — optional Shepherd's Bridge — name your server currency — a test post in every channel — done. Pause at any step by typing stop; run !install again and it picks up where you left off. Only the owner drives setup, and re-running !install is also how you hand the bot fresh connection details.
- The channel layout, built in one go: one category with a channel for every feature, plus live counter channels — or the same layout without counters, or point the bot at channels you already have. Anything you already have with the same name is left alone, never duplicated. If a channel cannot be created or a test post cannot land, the bot names the failure and the fix; it never records a channel that does not exist.
CHANNELS, ONE JOB EACH: Kill Feed — Hit Feed — Death Feed — Joins and Leaves — Players Online — Building — Game Chat — Stats and Leaderboards — Heat Maps — Shop — Catalogue — Car Dealership — Casino — Bank — Robberies — Bounties — Factions — Base Alerts — Admin Alerts — Bot Control — Ask the Bot — Bot Commands — Server Bridge — Server Web Page — Owner How-To. Four counter channels rename themselves with live numbers: Discord members, players online, kills today, and server status.

- Channels added by a later update arrive on their own: the next time the bot starts, it creates the missing ones in the category, fills them with their usual posts, and leaves a note in Bot Control saying what was added. You never re-run setup to get them, and nothing you already have is changed, moved or renamed.

### THE TOP SIX — THE FEEDS EVERY SERVER RUNS ON

- KILL FEED — Posts every player kill as it happens: killer, victim, weapon and distance. What it upholds: the server's public record of every fight's outcome — who is dangerous, who is climbing, and proof the server is alive with action.
- HIT FEED — Posts every hit that lands on a player: who fired it, the damage and the body part. What it upholds: the evidence trail behind every kill — the record players and admins can point to when a fight is disputed.
- DEATH FEED — Posts every death, including the ones no player caused: infected, animals, falls, landmines, bleeding, suicide and the environment. What it upholds: a complete record of how the server takes its toll, with careful credit — a death is never handed to a killer who did not earn it.
- JOINS — Posts every player who connects to the server. What it upholds: visible proof of the server's activity — who showed up, and when the world is busy.
- LEAVES — Posts every player who disconnects, with their session time, and flags a disconnect that lands shortly after taking damage. What it upholds: an honest attendance record — sessions are accounted for, and combat logging is brought into the open for admins.
- BUILDING FEED — Posts building and placing as it happens: who built, placed or dismantled, and what. What it upholds: a public construction record — bases and work are attributed to the players who did them, and changes do not happen in the dark.

### PC LIVE CONTROL — RCON

- RCon is what lets the bot act in the moment on PC: server messages, kicks, and the live player list. Setup asks for the RCon port, the RCon password and the BattlEye port from your server's BattlEye config, then logs in live — RCon only counts as connected when the server answers its players check. Skip it and the feeds, stats and economy still work; the in-the-moment commands wait until it is connected.
- With RCon connected, owner commands land when you send them: !say messages the whole server, !kick removes a player on the spot, !lock and !unlock close and open joins, !shutdown shuts the server down, and bans — including timed bans that lift themselves — act on the live server, not on a list it reads later.
- The players-online list reads live while RCon or the Bridge is connected; without them it falls back to the log's latest 5-minute snapshot, and the post says which one it is. The unlinked-player rule can also kick a joining player on the spot over RCon instead of waiting out a grace period.

### THE FEEDS — EVERYTHING THE LOG SEES, POSTED

- Kill feed: killer, victim, weapon, distance and hit location where the log gives it. Headshots and long kills get called out; kill streaks are tracked as they build. Your admin copy of a kill or death post can carry a See it on the map link that opens the spot on the iZurvive map for Chernarus, Livonia, Sakhal and Nasdara.
- Hit feed: every hit — who shot whom, how much damage, which body part. It is the evidence feed for disputes, usually pointed at a staff channel.
- Death feed: the deaths that are not player kills — infected, animals, falls, landmines, bleeding out, suicide, environment. Attribution is careful: a suicide is never credited as anyone's kill, and a bleed-out after a fight is credited to the attacker only when the damage trail is fresh and clear, and marked as a bleed-out. When in doubt, the bot does not credit.
- Joins and leaves: connects and disconnects with session times, and a combat-log flag when someone disconnects shortly after taking damage.
- Build feed: built, dismantled and placed — who put it there and who took it down, with positions in the admin copy.
- Game chat feed: the in-game chat, posted from your log's chat lines into the Game Chat channel. PC logs carry chat, so this feed works on PC. It is off by default and switched with !feed.
- Unconscious feed: knockouts, kept separate — going unconscious is never counted as a kill or a death.
- Feed controls: every feed turns on or off on its own with !feed, the death feed can be filtered by cause (infected, animal, suicide, bleedout, environment), fight cards can group each fight's hits into one card post instead of a line per hit, and public detail can be reduced — weapon, distance and damage hidden — while the admin copy keeps everything.

### STATS, LEADERBOARDS, MAPS AND THE WEB PAGE

- Per-player stats: kills, deaths, K/D, headshot kills, longest kill, best streak and playtime — check any player with !stats, and their score and standing with !rank. Records are tracked by account ID from the log, never by name alone, so a name change never splits a player's record.
- Leaderboards: top killers, best scores, top weapons, top builders, faction standings, longest survival, and daily, weekly and monthly boards — with !top or !leaderboard. A living leaderboard board stands in the Stats and Leaderboards channel on its own: the bot posts it and keeps it edited with the current numbers, no schedule needed, and any scheduled auto-posts you set still work on top.
- Players online: one post in the private Players Online channel that the bot keeps editing with who is on the server — live while RCon or the Bridge is connected, otherwise the log's latest snapshot, and the post says which. !players answers the same list wherever you type it. !server gives the server name, the online count and the last restart; !restarts shows the scheduled restart times.
- Seasons: archive the current leaderboard as a named season whenever you want a fresh board. All-time stats are kept, and players can browse the archived seasons with !season.
- Heat maps — six kinds, each a picture built from the positions recorded in your server log, posted on demand with !heatmap and the kind you name: KILLS, where kills happened; DEATHS, where players died; DAMAGE, where damage landed; LOCATIONS, where players were seen in the log's 5-minute snapshots; BUILD, where building happened; and GUNFIRE, where shots connected, drawn glowing over the heat. Owner-only by default, because positions are sensitive; the owner can open them to players. Stated plainly, as the build states it: these are last known positions from the log, not live tracking.
- The heat map rollout: while someone is online on your server, a fresh heat map posts itself every 10 minutes by default — the owner can set any interval from 5 to 60 minutes, or off, with !heatmap rollout. Nobody online, no post. The gunfire map draws where shots connected, glowing over the heat — and only shots that hit: the log records hits, never misses, so a clean miss leaves nothing on that map.
- Positions map: !pinmap is an owner-only extra, off by default — a map pinning every player's last known position from the newest log snapshot, labelled with how old the reading is. There is no public mode for it, however the heat maps are set. Older snapshots can be rendered too (!pinmap 30m, !pinmap 2h), rebuilt from the recorded positions.
- Weekly recap card: the week's top killer and totals, posted as a picture, on a schedule if you set one. The counter channels keep the headline numbers — members, players online, kills today, server status — renaming themselves as the numbers change.

### THE WEB PAGE — YOUR SERVER, OPEN IN ANY BROWSER

Every server gets its own web page — a page anyone can open in a browser, no Discord needed to follow your server. It carries your server's status, its stats, the leaderboard, and the latest kill-feed highlights from the last 7 days.

- The leaderboard on the page is the same board as the one in your Discord — the same players, the same order, the same numbers: kills, deaths, hits and K/D, all drawn from the one set of records behind the !leaderboard command and the living channel board. The three can never drift apart.
- The page rebuilds itself as your server plays: the bot regenerates it from the server's records on its regular cycle, and !webpage republishes it on demand. On PC the who's-online side of the page is live while RCon or the Bridge is connected; without them it reads the log's latest snapshot, the same as the Discord list.
- Automatic publishing: set it up once with two commands in Bot Control — !webpage github with your owner/repo, then !webpage githubtoken — and from then on the bot pushes the page to your GitHub Pages repo itself whenever the data changes. The token is stored in the bot's encrypted vault, never in the config, never in a log, never echoed. If publishing is not set up, or a push fails, that is logged in plain words and noted in Bot Control — never silent — and a failed push is retried on the next cycle.
- Privacy on the page: player names are off by default — turn them on with !webpage names on if you want them shown. Positions are never published, on any setting. A second, simpler web leaderboard page (totals and ranks only) carries a private token in its filename, so your link opens only your server's page; !webboard rebuilds that one on demand.

### CREDITS — EARN, SPEND, PLAY

- Your server's own currency: the owner names it at setup — until then the bot calls it credits. Players earn credits from kills, kill-streak bonuses, building and placing, and time played. !balance shows what a player holds, !pay sends credits to another player, and !daily claims a daily bonus. Owners can hand out credits with !give (event prizes, refunds) or take them back with !take, and turn the whole economy on or off with !economy.
- The casino: coin flip, dice, slots, blackjack, roulette and the prize wheel, played with server credits in the Casino channel. The games play in that channel — typed anywhere else, they answer with a pointer there. The owner switches the casino on or off, and a daily betting limit per player keeps it in bounds.
- Bounties: a player puts a bounty on another player with !bounty, a player name and an amount. The amount comes out of the placer's own credits up front, and the bot holds it. Whoever kills that player collects the bounty automatically when the kill lands in the feed. !bounties lists who is wanted, and for how much.
- Bounty refunds, in full: the placer can cancel their own bounty with !bounty cancel and the amount comes straight back; an unclaimed bounty expires after 7 days by default and refunds in full. A suicide collects nothing — no killer, no claim. The auto-bounty, switched on by the server owner: the server itself puts a bounty — 100 credits by default — on the player holding the longest kill streak once they reach a 5-kill streak by default. Both numbers are the owner's to change.
- Daily contracts: !challenges shows today's contract — the first player to the day's kill target wins the prize.
- The Crown: kill the holder to take it. Holding the Crown pays a prize on a timer, and it drops if the holder stays offline past the owner's window. The owner switches it on per server.
- Hostage situations: !hostage take starts one with a ransom in server credits; !hostage pay settles it, !hostage cancel calls it off. It is a Discord-tracked social game — the bot cannot restrain anyone in-game, and every post says so. The owner switches it on per server.
- Betting and the auction house: escrowed head-to-head bets that settle when both players agree the winner (or the owner settles), owner-run yes/no betting books settled across everyone who staked, and an auction house where outbid players are refunded instantly and the winner's item is delivered in-game at the next restart like a shop purchase. The owner switches them on per server.
- XP, levels and the Battle Pass: XP from kills, headshots, long-range kills, survival hours, building and bounties, with anti-farm rules; levels with !xp and a board with !xptop. The Battle Pass runs a season of tiers earned with season XP, plus weekly missions — credit rewards pay instantly, and item rewards are recorded as claims for the owner to hand over, never a faked delivery.
- Reputation and Hype: reputation is earned by clean kills, completed bounties, settled ransoms and faction life, on a published formula with daily caps. Hype gives every player a referral code — !refer names who brought you to the server, and credit for promoting the server is claimed with !hype claim; only an owner's approval ever releases it.

### THE SHOP — YOUR SERVER'S OWN STORE

Every server gets its own shop, stocked by the owner. This is where the credits players earn turn into gear.

- How it looks: one post per item in the Shop channel, with the item's picture when the bot has one, its price in the server's credits, and two Buy buttons under it. Buy — bag: the order packed into one bag. Buy — courier: the trader's courier zombie carries it, placed wearing your order — you kill it and loot it.
- How buying works: tap a Buy button, or type it — !shop browses the shelf, !shop with a number shows one item up close with your own balance beside the price so you can see whether you can afford it, and !buy with the number buys it (add bag or trader to pick the delivery style). Buying delivers in-game at the next restart, at your last known position. Every delivery is one-shot: it arrives at that restart only and never repeats.
- How the owner runs it: !shopadd with a price, a class name and a display name stocks an item; the bot warns if the class name is not one it recognises, so a typo gets caught before a player buys, and a class name ending in .p3d is refused outright — a model file is not a spawnable item. Repricing and removing are just as easy, from the commands or the buttons on the owner's own item view — players never see the management tools.

### THE CATALOGUE — 2,629 ITEMS, STOCKED BY NUMBER

The built-in item catalogue is where the shop is stocked from: 2,629 spawnable items the bot already knows, in seven categories — Weapons, Military, Clothing, Gear, Containers, Explosives, Vehicles. Every item carries its picture and a recommended price in credits.

- Browsing: the owner works in the Catalogue channel — catalogue commands only work there. !catalog with a category walks it 20 items per page, each item on its own line with its picture and its recommended price; !catalog view shows one item up close; !catalog find searches every category by part of a class name.
- Stocking by number: !catalog add with the category and the item's number puts that item into your shop under its class name — no class names to type, so no typos. Leave the price off and the item stocks at its recommended price; give one and it stocks at yours, and the confirmation says which happened, with the item's picture.
- The shelf: !catalog post lays the whole catalogue out in the channel as a shelf your members can scroll — every category header and every item with its picture and recommended price. The channel is read-only for members, so the shelf stays a shelf. It posts at Discord's pace; !catalog post status reports progress, a stop or a bot restart resumes exactly where it left off with no duplicates, and !catalog repost clears the recorded shelf and posts it fresh after a pricing update.

### THE CAR DEALERSHIP — VEHICLES, DELIVERED

Whole vehicles, sold from the Car Dealership channel in your Discord. Every listing carries the vehicle's own picture, its name, what it takes in server credits, and a Buy button. The shelf is read-only for members — the listings stay a shelf, and buying happens on the buttons. On PC the shelf holds 34 vehicles: the standard cars, and the full DayZ Expansion Vehicles section under its own divider.

Pictured, with the vehicles' own listing photos:
- Merlin Helicopter (ExpansionMerlin.jpg)
- UH1H Helicopter (ExpansionUh1h.jpg)
- Utility Boat (ExpansionUtilityBoat.jpg)
- Vodnik (ExpansionVodnik.jpg)
- …and many more

- The Expansion section: Landrover — UAZ, UAZ Roofless, UAZ Cargo and UAZ Cargo Roofless — Tractor — Vodnik — Expansion Bus — Zodiac Boat — Utility Boat — Gyrocopter — MH-6 Little Bird — UH1H — Merlin — and the pack's own coloured variants of the M3S Covered Truck, the Sarka 120 and the Gunter 2 — and many more on the shelf.
- How buying works, step by step: browse the listings in Discord and tap Buy on the vehicle you want — or type !dealer buy with the vehicle and your spot. The popup asks for the delivery spot: a town name, or map coordinates. Your credits are charged from what you carry, and the order goes to the server owner in Bot Control with the file entries it needs.
- Delivery: the owner adds the order's entries to the server files and restarts — the vehicle arrives in-game at the next restart, at your spot. The standard cars arrive complete, every part fitted: their orders carry the car's cfgspawnabletypes entry with every part set to spawn. One purchase is one vehicle — once the owner confirms delivery with !dealer delivered, the bot hands back the removal entries, the spawn point comes out at the next restart and never refills, and the delivered vehicle stays in the world like any other vehicle.
- Stated plainly, the two exceptions: the Transit Bus has no entry in the game's own spawnable-types files, so its orders carry the event and the spawn point only, and the bus arrives with its built-in parts. The Expansion vehicles' own spawnable types live inside the mod's files, so their orders carry the event and the spawn point with a plain note — they arrive with the parts the DayZ Expansion Vehicles pack gives them, exactly as their listings say. No listing promises completeness its delivery files do not back.
- Names you can trust: every vehicle's display name was audited against the DayZ wiki and corrected to its proper name — Olga 24, Gunter 2, Sarka 120, Ada 4x4, the M1025 Humvee, the M3S Covered Truck — and every listing picture shows the complete vehicle, all parts fitted, never a bare shell. The owner can adjust any vehicle's listing at any time, and !dealer post re-posts the shelf by replacing it: when a bot update changes the catalogue, the old listings are removed and the corrected shelf is posted in their place automatically — never two shelves.
> Have you ever wanted any one of these things just to be delivered to you? Well now you can — Shepherd's Kill Feed.


### THE BANK — WHERE YOUR BOUNTY SITS SAFE

> This is where you hold your bounty. Deposit your credits so they can't be robbed, withdraw when you need them, and check your balances — carried, banked and total.

- Every player has a personal bank account next to their wallet, and the Bank channel is where it runs. !deposit moves carried credits into the bank — give an amount, or all; ask for more than you carry and it deposits everything you have and says so. !withdraw moves banked credits back to carried, the same way. !balance shows three figures: carried, banked, and total.
- The wallet commands live in the Bank channel — !balance, !pay, !daily, !deposit, !withdraw, !rob. Typed anywhere else in a server that has a bank channel, they answer with one pointer to the bank and take no action. A standing post in the channel explains the bank and how credits are earned, with the playtime rate read from the server's own settings.
- Spending draws on carried credits — the shop, the catalogue, the casino and the dealership all take what you carry. The bank is savings: withdraw first, then spend. What sits in the bank cannot be looted, robbed or touched by anyone but you.

### ROBBERIES — CARRIED CREDITS ARE AT RISK

> You ever been out there surviving, collecting your credits, just surviving, living — and then somebody comes along and robs it all. Now you have it marked in the Discord who robbed you, and how much they robbed you for. And if you want, you can get revenge — rob them back with the !rob command, up to 100 credits.

- The mechanic, plainly: credits you carry are at risk. When another player kills you, the killer loots the credits you were carrying — by default all of them. The server owner can set the share, or turn the steal off. Banked credits are never touched, and the normal kill reward still pays on top. Suicide, infected and environment deaths loot nothing — there is no player killer.
- The !rob command: !rob with a player name and an amount takes that player's carried credits — banked credits untouchable, exactly like the kill loot. One rob moves at most 100 credits; ask for more and it is cut to the cap and the reply says so. If the target carries less, the rob takes only what they carry. Each robber waits 10 minutes between robs, and the command refuses during the wait and says how long is left. Robbing yourself is refused.
- Every theft is posted in the robberies channel: a kill loot names the killer, the victim and the amount, and says it was looted on a kill; a !rob names the robber, the victim and the amount taken. A theft of nothing posts nothing, and refused robs are replies only — the channel is the standing record of real thefts, and it is read-only for members.

### THE OWNER AND ADMIN SIDE — RUN THE WHOLE SERVER FROM DISCORD

The other half of the Kill Feed: the owner and the admins run the whole server from Discord — setup, commands, alerts and evidence — while the players get their own channels and their own alerts. Nothing about running the server needs the game open.

- THE OWNER'S MANUAL: every server owner gets the manual with the bot. When setup completes, the bot creates your private Owner How-To channel and posts the full guide into it — the edition for your platform, PC or console: installing step by step, every channel explained, every feature, the command lists, and troubleshooting. It stays there as your reference for the life of the server.
- THE BRIDGE (PC SERVERS): the in-game half of the bot. With the Shepherd's Bridge mod installed on the server and proven in setup, the owner runs the live game from Discord: !bridgestatus checks the Bridge is answering, !teleport moves a live player, !heal restores one, !giveitem puts an item straight into a player's hands, and !inventory shows what a player is carrying — with live positions behind the players-online list and the maps. The full Bridge rundown is in its own section below.
- THE FULL COMMANDS LIST: every bot command, listed for the owner. The full lists are posted into your Bot Commands channel at the end of setup — the player list for everyone, and the owner list for you — and !help in Discord shows the list that fits who is asking: players see the player list, owners get the owner list as well.
- BOT CONTROL: the admins' Bot Control channel — private, owner and bot only, with staff roles addable. This is where owner and admin commands live: feed switches, restarts, economy and shop controls, dealer orders, service status, and the working tools of the server. Owner commands are checked fresh every single time, and do nothing for anyone else.
- ADMIN ALERTS: the admin feed, in its own private channel. Behaviour flags, auto-ban notices, watchdog alerts, and staff-only copies of feed posts with exact positions land here — the alerts admins need, kept away from players. A behaviour flag is a lead for a human to review, never proof, and the bot never acts on one by itself.
- ASK THE BOT: a dedicated Ask the Bot channel. Players ask the bot questions in plain words about the server and the bot itself — no command needed — and the bot answers what it knows. Anything it cannot answer gets flagged for a human instead of guessed. Questions about DayZ coding, mods and server files get one signpost to King Shepherd's hub.
- BASE ALERTS: arm a zone around a base with !zone and the bot watches it — anyone entering the zone, a kill inside it, or building, placing or dismantling inside it raises the alert on the server's Base Alerts side. Players on the zone's allowlist come and go without tripping it. The full zone tools — circles, polygons, hot-zone multipliers, per-zone auto-ban — are in the Guarding section below.
- FACTIONS HAVE THEIR CHANNEL TOO: the layout carries a Factions channel where the standings and rosters live. The full rundown — creating a faction, colours and roles, the faction bank, alliances and wars — is in the Factions and Wars section below.

### FACTIONS AND WARS

- Factions: players run their own. !faction create with a name starts your own faction, and you are its officer; the owner can also create and manage factions. If the name is already taken on that server, the bot tells you it is taken and you pick another. !factions shows the standings: each faction's members, kills, deaths and K/D added up; !faction with a name shows one faction's roster, member by member.
- Faction colours: !faction color sets your faction's colour — a colour name or a #hex value. The colour becomes a coloured Discord role, handed to the faction's members and kept in sync by the bot. If the colour is already taken on that server, the bot tells you it is taken and you pick another. Members link their Discord to their in-game name with !link — the same link that powers death-report DMs and faction roles.
- The faction bank: every faction has a treasury. !faction bank shows the balance, !faction deposit pays your own credits in, !faction withdraw takes credits out.
- Alliances: faction leaders propose, accept, decline and dissolve alliances with !alliance. Allied factions cannot place bounties on each other.
- Faction Wars, switched on by the owner: a declared war between two factions, scored on kills, bounties, flags and holding named regions the owner sets, with an optional pot held from a faction bank and settled when the war ends. !war standings keeps the score, !war board posts it.

### GUARDING YOUR BASE AND YOUR SERVER

- Base-zone alarms: draw a circle around a base with !zone add, or a polygon with !zone addpoly, corner points in order. After that, a player entering the zone, a kill inside it, or building, placing or dismantling inside it pings your admin channel. Allowlists keep your own people from tripping the entry alarm, and a zone can carry a kill-reward multiplier — a hot zone.
- Auto-ban: off by default, and always the owner's choice. Per zone and per offence — kill, build, entry, combat-logout — the owner can arm an automatic ban with !zone autoban. Every auto-ban is written to the audit record with the rule that fired, and posted to the admin channel.
- Behaviour alerts: the bot flags suspicious log patterns to your admin channel — kills from impossible distances, teleport-like jumps between the 5-minute snapshots, players recorded at impossible heights, bursts of item placement, spawn-kill timing, disconnects shortly after taking a hit. A flag is a lead for a human to review, never proof: every pattern has innocent explanations, and the bot never acts on a flag by itself.
- Crash watchdog, switched on by the owner: it watches for your game server going down and reports it — and, only if you separately allow it, restarts the server when it finds it down.
- Base catalogue: every base the bot has recorded from build events — size, piece count, who built it, days since last activity — plus a clean-up worklist of bases idle past their threshold. The decay figures are activity estimates, not types.xml lifetimes, and the bot never deletes anything itself. Staff-only: it carries positions.
- Airdrops, switched on by the owner: scheduled supply drops — crate, loot and smoke delivered together as a spawner file at points you set. Players hear the search area only; the exact spot goes to the admin feed.
- Raid windows: the owner posts the raid windows and players check them with !raidwindow. Announced only — the bot never edits your server's damage settings.

### RUNNING THE SERVER FROM DISCORD — OWNER TOOLS

- Server control: scheduled restarts with warning posts, !restart now and !stop for the game server, and the RCon commands above. !botstatus is the first check when anything seems quiet: file access working, RCon answering, when the log was last read, when the last event posted.
- Lists: whitelist and priority are tracked by the bot as well as pushed to your server — temporary entries that prune themselves, bulk import and export. On PC the bot also keeps your server's priority queue in step through the priority.txt file your server itself reads.
- Warnings and staff files: !warn records a warning with its reason; !dossier pulls the full staff file on a player in one view — stats, playtime and sessions, first and last seen, faction, balance, linked Discord account, last known position, warnings, behaviour flags and staff notes. Staff add notes with !note; notes are per server and staff-only.
- Investigation: search the bot's stored log events with !logsearch, export them with !logexport, or download the raw ADM log with !logdownload as dispute evidence. Alt-account reports show facts about accounts that look linked, with the innocent explanations — shared PC, household, borrowed account — printed on every report. Route, sessions and seen-with reports show where a player has travelled and who they are repeatedly seen with; distances are stated as at least, and every report says being seen together is not proof of teaming.
- Shared bans, off by default: across your own servers only — a ban or unban on one of your servers applies on your others with the switch on. It never shares anything with anyone else's servers.
- Unlinked-player rules, off by default: a player with no linked Discord account gets a staff warning on join, then a ban once the grace period passes still unlinked — or, on PC with RCon connected, a kick on join with a message telling them to link first.
- Death-report DMs: linked players get a private message with their death report when they die, carrying a Dispute button. The staff case lands in the admin channel and the owner rules on it with Uphold and Overturn buttons.
- File check: attach a types.xml or JSON file to !validate and the bot checks it before it reaches your live server — a broken file caught before a restart, not after. Read-out only: it never changes the file.
- Ask the bot, and the player helper: the bot answers questions about itself — setup, feeds, the shop, bounties, troubleshooting — in the Ask the Bot channel or with !ask, and the player helper can walk new players through a short starter guide and answer with topics the owner adds. Questions about DayZ coding, mods and server files get one signpost to King Shepherd's hub. Anything the bot cannot answer is flagged for a human; it never makes an answer up.
- The lock on all of it: every owner command is checked fresh, every single time — the bot confirms the person typing is the server owner, or an admin role the owner set up, before it acts. Owner commands do nothing for anyone else, and almost every owner action — bans, list changes, zone, shop and faction changes — is written to an audit log as it happens, so there is always a record of who changed what. Each server's details, settings and stats live in their own compartment: no server can ever see another server's anything.

### THE BRIDGE TIER — SHEPHERD'S BRIDGE (PC)

Some things need hands inside the game, and the log alone cannot give them. Shepherd's Bridge is a small server-side mod — a -serverMod, so your players download nothing — that the bot works through once it is installed on your server and proven in setup: the bot checks for a fresh heartbeat file carrying your bridge key, and the tier only counts as connected when that heartbeat is there.

- Teleports: !teleport with a player name and coordinates moves a live player.
- Heals: !heal restores a live player.
- In-hand delivery: !giveitem with a player name and a class name puts an item straight into that player's hands — also the fast road for shop delivery, instead of the next-restart road.
- Inventory viewing: !inventory shows what a player is carrying.
- Live positions: with the Bridge answering, the players-online list and the maps read live positions instead of the log's 5-minute snapshots.
- !bridgestatus tells you whether the Bridge is answering and how fresh its last heartbeat is. The Bridge status and its messages land in the private Server Bridge channel.
- The honest label for the whole tier: built and self-tested, and proven live in setup on your server before any Bridge feature counts as on. The mod ships with the bot as source, with plain packing steps, and setup asks about it near the end — the step can be skipped and added later.
