Welcome to the engineers-nightmare wiki!

TODO: Tidy this up, and split it into sensible pages discussing specific things;

Scope creep: the video game.
 
Properties to keep things exciting for engineers
 
- Massive excess reactivity -- antimatter, nuke, etc.
    - Always better if it explodes when mishandled (or blows up other things connected)
    - Instability lends itself well to 'random' failures
- Hazardous conditions -- radiation, etc
- Requirement for active containment
- Ill-behaved if power requirement changes quickly
    - RL Jet engine has this in the form of rpm/fuel-flow coupling -- changing power demands
     too aggressively yields either far too much or far too little fuel for the amount of air the
      compressor is delivering => flame goes out.
    - In antimatter process, perhaps electromagnetic containment power is normally provided by
     the engine itself; requirement varies with fuel flow
     - (antimatter process: rapid changes in output power => rapid changes in field strength => 
     nasty transients in electrics => damage to other attached systems
- Ill-behaved starts
    - (RL Jet: introducing fuel before there's sufficient rpm and so airflow through the engine
     allows combustion to migrate into places it shouldnt be -- exceeds limits very quickly)
- Heavy coupling to other systems (e.g. controlling system goes down, engine begins to fail)
- Requiring maintenance
    - byproducts of reaction requiring disposal / collection
        - possibly automatic collection into finite containers that have to be rotated
    - keeping containment field up
    - semi-consumable catalysts internally, damaged by operating out of limits (even if not
         catastrophic failure) ?
 
 
So, player design considerations:
    - Isolating other systems as much as reasonable
    - Redundancy for control/power/etc
    - Sensors all through the thing so explosion isnt the first sign of misbehavior
        - How is information reported to the player? warning systems? a HUD?
            - And of course the warning systems have to be able to fail
    - How to disassemble for maintenance
    - Is automation possible?
        - Range of possibilities from "no" to "set something up with PID controllers" to "magic"
 
 
How are other systems tied to this?
    - Electrical?
        - incompatibilities in power supply output and engine intake
            - e.g. requiring smoothing
        - wiring throughout ship, various degrees of failure (OK, completley severed, damaged and intermittently faulty)
        - player choice about how to isolate parts of electrical system so spikes dont destroy things
            - space / cost / isolation tradeoffs
            - what constitures isolation
    - Plasmas (enables plasma-to-the-face from random points in the ship)
        - vents throughout ship carrying various substances used and produced by the engine
    - How does actual propulsion work?
 
 
Variation in designs
    - Player can assemble something reasonable out of assorted parts, that fits the theory
    - granularity of player components
    - is the player constrained by a set of finite resources for his ship building?

--

cjh: specifically because of the game being first person, a lot of thought has to go into how information is shown to the player

11:54 chrisf: i think we probably allow the player to put any parameters they like on display consoles

11:54 cjh: in FTL because of the bird's eye view, once you have sensors, you are never information constrained

11:54 cjh: whereas first person it is possible to have limited information

11:55 chrisf: i expect the engineering part of this to only appeal to a pretty small group of players... other roles less crazy

11:55 cjh: yes

11:55 cjh: I guess you can have various warning systems in place that flare sirens and alert the crew to various failure states

11:56 cjh: this is largely a game for engineers :)

12:10 cjh: combustion in places it shouldn't be, got a laugh out of me.

12:10 chrisf: its a real thing

12:11 chrisf: close to the quickest way to spend ~$100k, hot-starting a jet engine

12:11 cjh: hahahah

12:13 chrisf: this is going to require something a LOT better than 'one thing per block', just to get the cables and pipes routing sensibly

12:14 cjh: yes, although that also depends somewhat on the side of your voxel / block

February 22, 2015

21:18 chrisf: damnit, wrong key.

21:18 chrisf: ^W does bad things to browser windows

21:18 cjh: could also have specific blocks that are more complex (takes up one space but links to a more complex block array

21:18 cjh: hahahha

21:19 chrisf: conduits perhaps have placement points on block faces

21:19 cjh: other than wiring you also have things such as bolts, screwes, joints, etc.

21:19 cjh: which you may want to be able to interact with individually

21:19 cjh: say when taking something apart

21:19 chrisf: certainly down to 'take the panel off' so you can frob things on the other side

21:20 cjh: which means at some level you are going to have to get more fine grained than the minecraft block interaction system

21:20 chrisf: yep

21:21 chrisf: ok, so most of that really fine-grained stuff is insert/remove object

21:21 cjh: /me nods

21:21 chrisf: possibly with a specific tool (screwdriver)

21:21 cjh: possibly orientation

21:21 cjh: say for pipes / joins

21:22 chrisf: flexible pipe objects where you just attach to the ends, and we route it automatically?

21:22 cjh: that could simplify

21:22 cjh: same for wiring then? as that always within a single block or over a larger distance?

21:23 chrisf: well, we have to be able to wire things the length of the ship

21:23 cjh: yes, and we want to avoid too much tediousness

21:23 cjh: I  think ingame you want to be able to interact with wires in a somewhat  finer grained way, say to find and then fix a broken section

21:24 cjh: but building itself doesn't have to be tedious

21:25 chrisf: right, so can possibly have the panels off for a whole run and just place the endpoints

21:25 chrisf: we can show what it would do, so the player isnt surprised

21:26 cjh: /me nods

21:26 cjh: user feedback is always good

21:26 chrisf: with constraints that it be through a straight line of blocks

21:26 cjh: /me nods

21:26 cjh: that makes pathing simpler

21:27 cjh: I  was thinking if we did anything more complex and the player wasn't  pleased. they could just undo and then reconstruct the path they want  using smaller auto-routed sections

21:27 cjh: but straight lines keep it simple for us :)

21:28 chrisf: these things are going to turn into rat's nests of power and network...

21:28 chrisf: :)

21:28 cjh: hahahha of course, that makes debugging fun!




21:29 chrisf: dumped the chat into the pad, as it's transient

21:29 cjh: was just thinking it might be good to capture this

21:29 chrisf: hello unnamed yellow person

21:30 cjh: we had a temporary unnamed red person earlier, but they DCed quickly

21:30 dom: hello

21:30 cjh: Willkommen

21:31 dom: In SS13 you can now also create a thermal engine

21:31 cjh: oh? I haven't played in a very long time

21:31 dom: by ordering a "supermatter shard" from cargo

21:31 dom: you have to delaminate it and cool it

21:31 dom: otherwise it starts spewing radiation and vaporizing people on touch

21:32 cjh: hahahha

21:32 chrisf: how are we going to do control & sensor wiring?

21:34 cjh: is a sensor a pre-built part a player picks to install?

21:34 chrisf: i  think the sane thing is probably to have everything on network, and  addressable -- when you place controls and displays, you can bind them

21:34 cjh: and if so, does that then have terminals for power / signal ?

21:34 cjh: /me nods

21:34 cjh: PoE :P

21:34 chrisf: i think sensors themselves would be prebuilt parts, or integrated

21:35 cjh: I guess certain components may have a 'sensor out' connection or similar

21:35 chrisf: yep

21:35 chrisf: then you get to think about whether your engine control network is connected to the rest of the ship at all

21:35 cjh: them being on a network is nice

21:35 cjh: yes

21:35 cjh: also means you can have various failure states

21:36 cjh: faulty wire, faulty network component, faulty sensor, etc,

21:36 chrisf: probably need some forwarding components that can bridge between networks and only pass certain things

21:36 dom: Would  be nice if you attach components together like "temperature sensor"  --> "threshold 200celcius" --> "radio 'engine on fire' " 

21:36 chrisf: /me nods

21:36 cjh: +1

21:37 cjh: makes sense to have some 'centralised' component that 'does something' with all the signals

21:37 cjh: log them, report them, or take action on them

21:37 cjh: broadcast network possibly

21:37 cjh: so that you can have many components making decisions based on received signals

21:38 cjh: there are both sensors and control units of course, and you may want to put these on independent networks

21:38 cjh: e.g. read only sensors (engine is temp x), and writable inputs (fire engine)

21:38 dom: that way you can build a turing machine based on a atmos simulation

21:39 chrisf: this means we need multiple colors of network cabling

21:39 cjh: yes, one colour per network

21:39 dom: if you allow one output to control a valve for instance

21:39 cjh: yay message passing event driven systems

21:40 chrisf: ok, how does one debug this nightmare?

21:40 cjh: to: engine, content: fire please.

21:40 cjh: chrisf: get a new ship.

21:40 cjh: when I was initially thinking of debugging I was thinking of it being more electrical than programattic

21:41 chrisf: do we need one of the tools to be some kind of network probe?

21:41 cjh: say an engine has an on input and that wire can be 0 or 1`

21:41 cjh: almost certainly

21:41 cjh: also need to be able to inspect various sytems

21:41 cjh: which quickly gets insane :)

21:41 cjh: the problem I have with everything just being digital wires is that makes wiring a nightmare

21:42 cjh: the network system is more complex on the wire, but the wiring itself is simpler (shared bus)

21:43 cjh: we are going to need jefferies tubes

21:44 chrisf: so,  sensible players will route things through places that have  crawlspaces, rather than just (possibly unpressurized) voids in the hull

21:44 cjh: yes

21:44 chrisf: or in some cases, on the outside?

21:44 cjh: also means sensible players will have to be careful around unavoidable blockages (say wiring passing through a wall)

21:45 cjh: /me nods

21:45 cjh: space walks makes debugging more fun

21:45 cjh: in game you should also be able to cut wire and reroute things

21:45 chrisf: i think that will be intentionally "fun" :)

21:45 cjh: say if a section is knowingly bad, cut it and wire up an alternative route

21:45 chrisf: right, so another tool

21:46 cjh: one for cutting, one for soldering

21:46 cjh: could always combine and perform each action depending on context

21:46 cjh: we can see

21:46 cjh: e.g. a unified wiring tool

21:46 chrisf: what other systems do we need?

21:46 chrisf: we'd already talked about DIY airlocks

21:47 cjh: life support

21:47 cjh: mixing and distributing gases

21:47 cjh: so also need venting for this

21:47 chrisf: pumps, more conduits, outlets, temp/pressure sensors

21:48 cjh: /me nods

21:48 chrisf: storage

21:48 cjh: yes, and potentially valves for determining mixes

21:48 chrisf: operated via the network system?

21:48 cjh: e.g. controlling oxygen/nitrogen/foo ratios if you want to (say to conserve low oxygen)

21:48 cjh: that makes sense

21:49 chrisf: yet another thing you put on its own network..

21:49 cjh: heh

21:49 chrisf: gravity?

21:49 cjh: main network failure: power and life support offline

21:49 cjh: /me nods

21:49 cjh: artificial gravity generator ?

21:49 chrisf: generator, or some kind of floor plating?

21:49 cjh: we get to make up how that works

21:50 cjh: yeah I was thinking a distribution network for it

21:50 cjh: possibly various emitter sites

21:50 cjh: for our magical gravity

21:50 chrisf: what do we do about food?

21:50 cjh: a lot of canned spaghetti

21:51 chrisf: "all characters will eat MREs, forever"

21:51 cjh: so we have to model player health

21:51 cjh: at least with regards to vacuum = death

21:51 cjh: breathing = good

21:51 cjh: but possibly also food, rest, various injuries (electrical shock)

21:51 chrisf: radiation bad

21:52 cjh: heh or good, extra pair of hands could be helpful.

21:52 cjh: /me has read enough comics to know how this works

21:52 chrisf: aha

21:52 chrisf: going to have to have some kind of suit mechanic

21:52 cjh: yeah

21:53 cjh: with breathing instruments, going back to life support

21:53 cjh: having to refill tanks from a centralised (and finite) supply

21:54 chrisf: heh, just saw the title

21:54 cjh: :)

21:55 chrisf: it all sounds very buildable though

21:55 chrisf: just piles of work

21:55 cjh: oh yes, nothing impossible

21:55 cjh: we are just making a very large backlog :)

21:55 cjh: so prioritisation will be importation

21:56 cjh: so a lot of the detail discussed will go under 'nice to haves'

21:58 dom: chrisf, have you played SS13 before?

21:58 chrisf: yeah

22:00 chrisf: cjh: so this is enough to make a functional ship, we also need game stuff :)

22:00 dom: Another fun component are the various AI characters in ss13 and their lawsets

22:00 dom: ie. when you play as a cyborg and your laws get replaced

22:01 dom: or  when you are dead you can come back a drone, having a lawset to not  interact with any non-drone and maintain the stations integrity

22:01 cjh: hahahha

22:01 cjh: yeah the AI part of the game in insane

22:02 cjh: chrisf: so that mostly comes from confrontations, incidents, choices, etc.

22:02 cjh: need some content

22:02 dom: I think as a human, having a "tasklist" that your superviser sets would be a cool thing 

22:03 cjh: +1

22:03 cjh: outbreak of space fungus, enemy ship, space pirate boarders, trading stations and taking on various missions,

22:03 cjh: picking the path through space

--

cjh: have to think about how time passes

22:04 cjh: is  this a jump engine that instantly moves between 2 locations? are we  always moving at a single constant speed? are there various speeds  ('normal' and 'warp'), etc.

22:04 dom: for  instance the head of your department puts out a task with reward to the  first person to punch the bartender in the face (who presumably annoyed  him)

22:05 cjh: dom: how ss13

22:05 chrisf: instant or near instant jumping is nice for keeping things moving along

22:05 dom: the task list doesn't exist in ss13 yet

22:06 cjh: chrisf: instant jumping is nice, maybe a maximum jump distance to give more chances for encounters

22:06 cjh: possibly with a cooldown time in each of these places

22:06 chrisf: fuel burn will limit it a bit

22:06 cjh: dom: I more meant the example of a HoD asking someone to assault the bartender

22:06 cjh: /me nods

22:06 dom: cjh: right.

22:07 chrisf: also, how will players learn this thing?

22:07 chrisf: (or even learn a ship they didnt build from scratch)

22:07 cjh: by reading our 2047 page manual

22:07 cjh: the game is free, but the manual costs.

22:07 cjh: muahahahha

22:07 chrisf: heh

22:07 dom: I just wanted to give a example of a interaction that was player created (not a objective set by the game)

22:07 cjh: in all seriousness possibly a small, simple and prebuilt ship

22:07 cjh: with a guided tutorial

22:08 cjh: taking them through each of the major tasks of the major roles

22:08 cjh: and a wiki page with further details

22:09 chrisf: so we currently have: engineer!

22:09 cjh: then later on a ship design tutorial

22:09 chrisf: presumably someone is flying it

22:09 cjh: tutorials could just be youtube videos if we get lazy programming

22:09 chrisf: im always lazy programming :)

22:09 cjh: this game needs some of the 3 virtues ;)

22:10 cjh: at least initially time spent programming a tutorial could be better spent

22:10 cjh: so initially just a wiki

22:10 cjh: later we can hope to find a non-programmer who wants to help and ask them to make videos

22:10 cjh: #outsourcing

22:10 chrisf: heh

22:13 chrisf: so, flying, engineering, engineering, more engineering, shooting things, negotiating?

22:14 cjh: making decision

22:14 chrisf: ah yes, need someone to blame

22:14 cjh: decisions: path to take, whether or not to allow a negotiator onboard, 

22:14 cjh: whether or not to investigate a planet / abondoned ship

22:14 cjh: picking which of the various needs gets priority over the finite resources available

22:15 cjh: possibly internal politics

22:15 cjh: mutuny ?

22:16 cjh: mutiny *

22:16 cjh: inter-departmental politics

22:16 cjh: engineering wants more.. screws, supply refuse to give them

22:16 cjh: engineering think the captain is stupid, security backs captain

22:16 cjh: engineering goes on strike...

22:17 cjh: depends on what you want the game to focus on

22:18 cjh: oh yes, weapon systems

22:18 cjh: ship structures (scaffolding, hull material, armour, sheilds?)

22:21 chrisf: yeah, internal disputes are probably good fun

22:21 chrisf: weapon systems... we'll have to invent some things :)

22:22 chrisf: i think we'll definitely have various kinds of material better than interior walls

22:23 cjh: /me nods

22:24 chrisf: weapons and shields should probably both put massive demands on power systems

22:25 chrisf: (and so either require careful isolation or be prone to causing other things to fail)

22:26 cjh: awesome

22:26 cjh: so energy based weapons

22:26 cjh: huge fluctuations in requirements

22:26 chrisf: (and possibly projectile weapons with complex mechanisms)

22:27 chrisf: [i imagine that actually keeping a torpedo room running smoothly is no easy feat, for example]

22:27 cjh: true

22:27 cjh: projectiles also have a nice finite ammo property too

22:27 dom: that  would be a good tool for player interaction (tension): captain tries to  route more power to the shields and a engineer cuts power to the  shields as otherwise the engine would explode under stress

22:28 cjh: dom: good point, engineer just wants his machinery working, captain just wants everyone alive

22:28 cjh: dom: possibly a foreign diplomat on board who wants the ship to take various actions (help possible ally)

22:29 dom: would be cool if there were two diplomats each trying to get the station to do what they want without committing any crimes

22:30 dom: so if they have conflicting objectives, they have to try ally with particular departments to try politically do their thing

22:31 cjh: hhaha

22:31 chrisf: as PCs, or characters owned by the DM?

22:31 dom: but without directly sabotaging (ie killing) the opposing side

22:32 cjh: dom: or even possible direct sabotage

22:32 dom: cjh: nations game mode did exist in SS13 and apparently it was horrible

22:32 chrisf: will be very possible to do things without being noticed in this game..

22:33 dom: I'm trying to increase player interaction without resulting to robusting your opponent

22:33 dom: because that's where I think the unique fun in this sort of game comes from

22:34 cjh: it depends

22:34 cjh: ss13 is heavily role playing focussed

22:34 cjh: so this game could take that same direction

22:34 dom: since it's a role playing game and not so much focused on how much skill you have in killing your opponent

22:34 cjh: but it could also be more focussed on engineering or more focussed on external issues

22:35 cjh: the initial pitch was crew vs DM

22:35 dom: right

22:35 cjh: so have to consider how much internal crew conflict we want

22:36 cjh: ss13 is full of interesting ideas, but I don't think this game should "just be" a "ss13 but in 3d first person and with voxels"

22:37 dom: there's just hard to continue to create new events when players are playing your game 24/7

22:37 dom: it's just hard*

22:37 cjh: /me nods

22:37 cjh: the initial pitch relied heavily on the DM (human player) as story teller

22:37 cjh: creating conflict, external events

22:37 cjh: internal systems failures, etc.

22:39 cjh: my migraine is thumping so going to call it a night

22:39 dom: sleep well

22:39 chrisf: ok, i'll grab a copy of all this
