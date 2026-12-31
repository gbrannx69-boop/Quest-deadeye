# DEADEYE MANOR — Quest 3 VR horror pistol shooter (v2.4)
Original layout: gun calibration, explore the entrance hall, then
hall ambush -> corridor -> atrium barricade defence (3 waves) ->
target range finale (8 targets) -> crypt boss, the Warden.
Updated rats and spiders restored from the later builds: near-black,
smaller, hairy (fur texture + bristle shells, whiskers, dark skin,
no cartoon pink), articulated legs that join properly (rat
hip/shoulder + knee + foot, diagonal trot; spider coxa + femur +
knee + tibia, alternating tetrapod gait), burst-and-freeze rat
scurrying with weaving, bounding spine-flex gait, tail lashing and
rear-up sniffing pauses; lazy-built when approached. The v2.0
updated zombies (ribcage/fat/screamer/showcase, pre-colour-change)
are archived for later in
~/workspace/quest-horror-backups/zombies-pre-colour-v2.0/ and are
not in this build.
Controls VR: dual pistols, trigger fire, flick wrist down to reload
(grip fallback), left stick smooth move, right stick smooth turn,
no vignette. Calibration: right stick pitch/yaw, shoot bullseye.
Flat test: WASD/QE, mouse drag aim, click/Space fire, R reload.
?autostart=level skips calibration.
Single index.html (Three.js embedded). Needs top-level HTTPS
(GitHub Pages) for VR.

Play: https://gbrannx69-boop.github.io/Quest-deadeye/?v=2.4

v2.4: original v1.4 layout (as v2.3) with the updated rats and
spiders restored from v1.8/v2.0 (black, smaller, hairy, burst
scurry, jointed legs) at Gordon's direction. Updated v2.0 zombies
before the colour change archived for later (see above).
v2.3: revert to the v1.4 build (original hall/corridor/atrium/range/crypt
layout) at Gordon's direction; version bumped so cache/self-update
picks it up, content is v1.4.
v2.2: revert to the v2.0 build at Gordon's direction (version bumped
so cache/self-update picks it up; content is v2.0).
v2.1 (reverted): ribcage zombie gets a drawn ribcage texture (pale rib arcs,
near-black gaps, sternum/spine) and drawn limb bones/skull painted
onto the model atlas by vertex UV, on top of the carved geometry;
jackets and hair mixed up — ten jacket/trouser/skin/hair palettes
assigned randomly per zombie (showcase types fixed and visibly
different, boss in oxblood); level much darker (exposure 1.45->1.22,
hemisphere/room lights cut) with thicker atmosphere catching the
light (fog .008->.02, four haze layers, bigger light glows, more/
brighter dust motes, stronger moon shafts/pools); better old wood —
all props switched to the CC0 Medieval Wood / Rough Pine Door photo
textures (diffuse+normal+roughness, aged tints) plus upgraded object
models (beam corbels/straps, bookshelf cornice/plinth/pilasters,
table shelf/drawer, barrel staves, clock hood, candelabra drip
pans); rats and spiders smaller (rat .72->.52, spider .95/.62->
.68/.44, showcase critters scaled down too).
v2.0: major redesign (Gordon) — outside/graveyard, large spiders and
acid-spitting zombies scrapped; one boarded-up room, 10 waves
(6,8,10,12,15,18,21,25,29,34) then the Warden; hold-A board repair
with points; HUD wave/zombies remaining; between-wave ammo/herb
drops; start-screen rotating zombie showcase; ribcage and fat types
reshape/retexture the CC0 model geometry itself; screamer runner
type. Room lighting/mist/dust, rats/small spiders, ragdoll,
gore/severing retained.
v1.8: distance fogging removed (Gordon) — atmosphere now from
thicker low-lying flowing mist (five ground layers per graveyard
stretch, ~950 drifting mist puffs below knee height, denser indoor
haze). Rats rebuilt near-black and less cartoony: long low tapered
body, narrow head, small tucked ears, dark skin (no pink), whiskers,
feet; movement is burst-and-freeze scurrying with acceleration,
weaving, bounding spine-flex gait, tail lashing, rear-up sniffing
pauses, and flat-out fleeing.
v1.7: area streaming (load on the fly) — merged statics grouped
into six zones (far/mid/near graveyard, hall, atrium, crypt); only
the player's zone and its neighbours render/cast shadows, distant
zones are hidden, sky/mist/dust/flames/pickups/targets toggled by
area, critters lazy-built when first approached, zombies/giant
spiders built when their wave triggers, corpses disposed after
settling. Plainly: geometry/textures are embedded in the single
file and built at load, so this cuts draw/shadow cost per area
rather than unloading memory or fetching areas over the network.
v1.6: graveyard much longer and wider (one continuous area, divider
gates removed) with fog covering the distance; hi-res CC0 clear
night-sky dome (Qwantani Moon Noon Pure Sky, Poly Haven) with clouds
flowing gently past the bright moon; large bare black trees with
perched ravens; ambient rats/spiders black, smaller and hairy;
zombies partially stripped back to the bone (exposed ribs/spine/
skull/limb bones); naked fat zombies that vomit acid projectiles;
random giant hairy spiders (eight animated legs, fangs, eight eyes,
max 2 per graveyard stretch) that rear up and spit poison; doors no
longer auto-open — press A to open them once the area is cleared
(prompt shown, locked prompt otherwise); reload by pointing the gun
down and pressing B/Y (flick/grip retained as fallbacks); moon shadow
frustum follows the player at tighter range plus stronger contact
shadows for better zombie shadows.
v1.5: first level restructured outside — three graveyard areas
(gates/graveyard, crypts/path, manor front) leading up to the scary
manor facade with belfry + bell, spires/turrets, big double doors,
broken/boarded windows, lit flickering windows with a drifting
silhouette, gargoyles, ravens circling the belfry. Tombstones,
crosses, obelisks, iron fences/gates (auto-open between areas),
dead trees, mausoleums, lanterns, moon + stars. Plenty of fog
outside (denser than indoors) with animated low mist flowing round
the tombstones, and moonlight casting real shadows over the
graveyard (2048px directional shadow; tombstones/trees/fences/
manor/zombies cast, ground receives). Zombies climb out of graves
and step from mausoleums; crawlers included; rats/spiders outside
too. Entering the manor continues into the previous interior as
Level 2 (hall, corridor, atrium, range, Warden unchanged).
v1.4: ambient rats (8) and spiders (6, plus one lowering on a silk
thread in the hall) scurry about every room — wall-hugging wander,
sniff pauses, fleeing the player, gunfire and muzzle flash, faint
squeaks/skittering. Intro: after calibration you walk the entrance
hall with no zombies until you reach the far green doors, then the
ambush starts; corridor infected only spawn once the hall is cleared.
Progression doors rebuilt as proper hinged double leaves swinging
away from the player into the next room (creak + thud), opening
automatically when each section is cleared (hall, corridor, atrium
waves, target range), collider dropping as they part.
v1.3: THE WARDEN animated properly — intro + enrage roars (head back,
jaw wide, chest expanded, arms spread, pitched-down groan sample +
sub, screen shake, dust), wide alternating arm swings and overhead
slams up close, committed lunges at mid range, improved charge
(pawing telegraph, steering, speed ramp, footstep dust/thuds).
Every attack is telegraphed and ends in a recovery window where the
core is exposed and damage is +30%; enough poise damage interrupts a
telegraph into a stagger. Enrages at 66%/33% HP (faster, roars,
spawns adds, swing->slam combo). Facing locks during committed
attacks so they can be dodged.
v1.2: more fog (density .016 -> .023, denser illuminated haze/glows);
climb-out animations rebuilt — grip/struggle/heave/step-out with one
hand planted gripping the edge, the other scrabbling and slipping,
torso twist, hip weight shift, knee-up first, staged root motion with
pauses and heaves, scrape/groan/dust at each heave, longer emerge;
scenery stripped right back (far fewer crates/portraits/tables/chairs/
debris/barrels/skulls/statues/bookshelves/candelabra/cobwebs); hall
green glazed double doors moved to the side (x=1.9, light pool/shafts/
spot/dust follow); realistic old decor from real CC0 Poly Haven models
(gothic green armchair, gothic commode, ornate mirror — credits below)
and CC0 Medieval Wood / Rough Pine Door textures on doors/barricade.
v1.1: eye glow seated in the model's actual eye sockets (measured
from the GLB; v1.0 sat on the cheeks); gunshot replaced with the
louder front/echo 1911 takes layered with close-mic crack, low-mid
boom and hall slap echoes through a master compressor (v1.0 sounded
silenced/thin); crawlers now truly prone — torso low, hand-target IK
plants and drags hands on the floor, entrails trailing behind.
v1.0: ragdoll deaths (spring-damper joints, topple with floor bounce,
limbs flop and settle); lighting only from room lights (candles,
chandeliers, fireplace, moon windows, green glazed doors — player
torch removed) with flicker, illuminated fog/haze, light glows and
drifting dusty air; muzzle flash lights the room (one light per gun);
real sound samples (1911 gunshots/reload, zombie groans — credits
below) with modelled fallback; smoother animation (pose smoothing,
velocity-based movement); legless crawler zombies trailing entrails;
randomised head tilt direction/amount per zombie; Poly Haven CC0
roughness maps added to room materials; upgraded props (panelled
doors, fireplace surround/grate, staircase runner, battened crates,
barricade planks/sandbags, altar dressing, detailed tables/chairs);
best feasible shadows (4 room-light shadow spots, PCF-soft, door spot
2048px, others 1024px, contact blob shadows under zombies); pistols
scaled to ~50% (realistic hand size, muzzle/laser recalibrated).
v0.9: planted feet (foot targets + 2-bone IK, gait driven by measured
ground speed, heel-strike/toe-off, idle settle, smooth turning); four
zombie types from the same CC0 model (classic, bulky olive groundskeeper,
gaunt plum mourner, rust-coat drag-leg) via body proportions and runtime
clothing/skin recolour, each with its own gait/animation style (classic
shamble, lurch, hunched-fast, drag-leg limp). Mood pass from Gordon's
references: green glazed French doors with long pane-shadow light pool,
grand staircase with balustrade, arched gothic window, corridor arch
ribs, patterned tile floor, wainscot panel mouldings, column radiators,
extra cobwebs/debris, greener fog/ambient.
v0.8: undead rebuilt from a real free CC0 zombie model (auto-skinned onto the
game skeleton, shootable/severable limbs kept); full rooms redo with real CC0
photo textures and haunted-house shading (aged wallpaper, peeling paint, wood
wainscot/skirting/coving, parquet and stone floors, ceilings, drapes, fireplace).

## Sound credits
- 1911 pistol gunshots, magazine out and slide rack: recorded by
  Still North Media, public domain via DailySounds
  (https://dailysounds.org/sounds/20135 and
  https://dailysounds.org/sounds/20137 plus related 1911 takes;
  source collection: Free Firearm Sound Library, archive.org).
  v1.1 shot = echo/front takes layered with close-mic crack, added
  low-mid boom and hall echoes, trimmed and embedded.
- Zombie groans (6 samples): "Zombies Sound Pack" by artisticdude,
  CC0 1.0, OpenGameArt — https://opengameart.org/content/zombies-sound-pack
  Trimmed/mono-ised and embedded. Other sounds remain modelled.

## Decor model credits (CC0, v1.2)
Real models from Poly Haven, all CC0 (commercial use, no attribution
required — https://polyhaven.com/license), geometry quantized and
embedded, diffuse resized to 512px, normal to 256px:
- Green Chair 01 (Kirill Sannikov) — https://polyhaven.com/a/GreenChair_01
- Gothic Commode 01 (Kirill Sannikov) — https://polyhaven.com/a/GothicCommode_01
- Ornate Mirror 01 (James Ray Cock) — https://polyhaven.com/a/ornate_mirror_01
  (vertex-cluster decimated 14,246 -> 2,791 triangles for Quest perf)
Textures (CC0, diffuse 512px, normal/roughness 256px):
- Medieval Wood (Rob Tuytel) — https://polyhaven.com/a/medieval_wood
- Rough Pine Door (Dimitrios Savva) — https://polyhaven.com/a/rough_pine_door

## Model credit (CC0)
- "Realistic Zombie Man" by Mint — https://mint.gg/free-3d-models/realistic-zombie-man
  CC0 1.0 Universal (commercial use allowed, no attribution required).
  Static 19,762-triangle GLB, auto-rigged and embedded quantized in v0.8.

## Texture credits (CC0)
Photo textures from Poly Haven, all licensed CC0 (public domain; commercial
use allowed, no attribution required — https://polyhaven.com/license).
Downloaded 1K diffuse/normal maps, resized and embedded as data URIs.
v1.0 added the matching CC0 roughness maps (512px) for all ten room materials.
Rooms (v0.8):
- Decrepit Wallpaper (Rob Tuytel) — https://polyhaven.com/a/decrepit_wallpaper
- Peeling Painted Wall (Dimitrios Savva) — https://polyhaven.com/a/peeling_painted_wall
- Ceiling Interior (Dimitrios Savva) — https://polyhaven.com/a/ceiling_interior
- Dark Wooden Planks (Amal Kumar) — https://polyhaven.com/a/dark_wooden_planks
- Herringbone Parquet (Jenelle van Heerden, Sergej Majboroda) — https://polyhaven.com/a/herringbone_parquet
- Monastery Stone Floor (Amal Kumar) — https://polyhaven.com/a/monastery_stone_floor
- Medieval Blocks 05 (Rob Tuytel) — https://polyhaven.com/a/medieval_blocks_05
- Wood Cabinet Worn Long (Dimitrios Savva, Rico Cilliers) — https://polyhaven.com/a/wood_cabinet_worn_long
- Floral Jacquard (colormass, Rico Cilliers) — https://polyhaven.com/a/floral_jacquard
- Dirty Carpet (Rohit Seervi) — https://polyhaven.com/a/dirty_carpet
Earlier (v0.7, still in use):
- Brown Leather (Rob Tuytel) — https://polyhaven.com/a/brown_leather
- Rough Linen (colormass, Rico Cilliers) — https://polyhaven.com/a/rough_linen
- Brown Planks 03 (Rob Tuytel) — https://polyhaven.com/a/brown_planks_03
- Plastered Wall 02 (Charlotte Baglioni) — https://polyhaven.com/a/plastered_wall_02
- Stone Wall 02 (Charlotte Baglioni, Dario Barresi) — https://polyhaven.com/a/stone_wall_02
All other textures are procedural/original.
