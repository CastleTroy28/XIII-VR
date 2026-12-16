# Changelog

The version is in `Install-XIII-VR.ps1`, `src/Plugin.cs` and `src/XIII.XRBootstrap.csproj`.

## 0.1.258

- **Empty hands are held thumb up, as on a gun.** A free hand lay flat at the controller, its palm down, the game's own hand at rest; a hand on a gun stands upright. An empty hand is now turned the same way about its length: the thumb up, the palm toward the other hand, as a real hand holds the controller. The hand still points where the controller points, and a fist punches upright. Punches, buttons, a grenade's pin and an enemy's gun are touched with the hand as it is drawn. Turn the back of the wrist toward you to read a watch, as on a real one. A hand holding something keeps its hold as before (a magazine, shells, a medkit, a key or lockpick, a knife, a grenade, a thing taken from the level). Config `[VR] FreeHandRollDegrees` (90 = the thumb up, the default; 0 = flat as before; config file only).

## 0.1.257

- **The AK, the M16 and the crossbows a little larger.** They looked small. They are now drawn 10% larger than the game draws them against its own hand: the AK 94 cm long (was 85), the M16 1.09 m (was 99 cm), the harpoon gun 1.13 m, the tactical crossbow 1.01 m and the crossbow 98 cm. The hand holding them stays the size it was, its fist where it was on the grip, so it does not grow as you take one. The other guns are unchanged.
- **World scale 100% by default** (was 120%): the world as big as it is. A world scale still at the old 120% is moved to 100% once on the first start; one you chose otherwise stays. VR SETTINGS > World scale changes it as before.

## 0.1.256

- **The belt's pouch in the middle.** The ammunition belt is now worn turned round: its pouch in the middle of the front (magazines and rockets are taken there) and a row of eight shotgun shells on each hip. A right-hander's shells are used from the left hip first, front to back, then the right hip's; a left-hander's from the right hip first.
- The weapon places moved off the belt: the long gun on the belly hangs 10 cm further forward, in front of the pouch (it went through it), and the pistols on the belt 5 cm (right) and 2 cm (left) further out, outside the shells. A place you moved yourself moves with them.

## 0.1.255

- **A new ammunition belt.** The belt round your waist is now a 3D model made for the mods (the same belt the classic XIII mod wears): an olive canvas belt with a pouch, two rows of eight shotgun shells in loops and a buckle behind, at its own size. It is worn with the pouch on the left hip and a row of shells across the front, so a right-hander's left hand finds them while the right holds the gun; a left-hander wears it mirrored, the pouch on the right hip. Magazines and rockets are taken at the pouch, shells at their heads. The shells in the loops are your shotgun reserve, up to sixteen, the easiest to reach first; a used shell leaves its loop empty.
- The old built belt (the brown leather bag, its eight loops) is gone. The log says when the belt is made (`BELT the ammunition belt ...`).

## 0.1.254

- **3D watches on the wrists, the same as in the classic XIII mod.** Each hand now wears a digital wristwatch made for the mods (a 3D model, 1541 points, the same one the classic XIII mod has), its strap round the wrist as the hand's own section is fitted, its face on the back of the wrist. The face is an LCD drawn by the mod: a light olive screen in a red line, the numbers in seven segments with the unlit ones faint, a cross and a shield, cartridges, and short labels in the game's language (all 8). The left watch shows the health and the armour, the right one the rounds in the weapon and the rest (a left-hander's the other way round). With a gun in each hand the lower row shows the other hand's rounds and its letter; during a manual reload the lower row writes the step (INSERT, RACK, CHEST...); the M16's grenades are shown small beside the rounds. The face is read like a watch with the arm held before the chest: the rows along the forearm, the top away from you. It is lit by the scene and glows a little, so it reads in dark places too, and it is drawn only while it faces you.
- The old flat-topped watch, its separate strap and the digits made of small squares are gone. The face is drawn again only when one of its numbers changes (about half a millisecond; the parts that stay are drawn once).
- The log says how each watch was built (`WATCH 3D on the left wrist: ...`).

## 0.1.253

- **Every thing to take is taken with either grip alone, wherever it lies, and its hint says so.** A bottle in the prison's laundry needed Grip + A, and its hint showed Grip + A. The mod took it for a door because of the names of the level's objects above it (grouped like the lockers and doors), or a door above it in the level. Anything the game gives to take (bottles, chairs, weapons, ammunition, keys, medkits, documents) is now never a door. Doors, cabinets, lockers, hatches and vents keep Grip + A.
- A grip press at a thing that takes nothing writes why in the log (`INTERACTION GRIP ... not taken (...)`). A thing whose place in the level looks like a door's or a locker's is noted there once.

## 0.1.252

- **The tactical crossbow's scope picture fills its eyepiece and lies on its glass.** The eyecup of that scope is wider than the scope's tube, and the picture's size was measured only within the tube. It was 2.8 cm across in a 3.6 cm cup, 8 mm in front of the model's green glass, which showed around it. The scope's own flat glass across the eyepiece is now found, and the picture is placed just in front of it, centred on it and as wide as the cup's opening. A scope without such a glass, or with only a narrow lens deep inside, keeps the picture at the rim as before.
- **The tactical crossbow's crosshair is level.** A 6-degree turn measured for the crossbow's scope was also applied to the tactical crossbow and the harpoon gun, so the cross stood turned clockwise. They now follow their own level, measured from their bones. The crossbow keeps its turn.

## 0.1.251

- **The tactical crossbow's scope shows its picture again.** The search that finds a crossbow's scope in its mesh was measured on the crossbows drawn 72 cm long. With the tactical crossbow drawn 92 cm (0.1.250), its slanted eyecup no longer closed within that search. A narrower ring further inside was taken, so the picture was half as wide and hidden inside the scope. The scope is now searched on the crossbow brought back to 72 cm, and the result is grown back with it. The picture sits at the eyecup again and fills it, on all three crossbows.
- **The harpoon gun's bands stretch when a harpoon is loaded.** Its two bands stayed as the game left them, slack after a harpoon was put in by hand. They are now drawn like a crossbow's string: stretched to the harpoon as it is slid in, stretched while it is loaded, and let go to about a third of their length when it is shot. Their stretched shape is taken from a harpoon gun picked up loaded.
- Each crossbow keeps its own bolt placement and string shape in the config folder. One crossbow picked up loaded no longer overwrites another's, which, picked up empty, had its bolt drawn in the rig's bind pose. The crossbow's files keep their names.
- The mod writes each crossbow's mesh once a game to the config folder (`XIII-XR-mesh-crossbow*.txt`, `XIII-XR-mesh-harpoon_gun.txt`), and the log collector includes them.

## 0.1.250

- **The harpoon gun and the crossbows at their real size, and the hand holding them too.** The game's three crossbows (the crossbow, the tactical crossbow and the harpoon gun) share one weapon slot and were all drawn 72 cm long. The hand holding the harpoon gun was 0.69 of the free hand's size, on the crossbow 0.79 and on the tactical one 0.77. Each is now drawn at its own length: the harpoon gun 1.03 m, the tactical crossbow 92 cm and the crossbow 89 cm. The hand on each stays its size, as on the pistols and rifles.
- **A clean cut where the forearm ends.** The end of the arm was closed by a fan of the points around the cut, each with its own spot of the texture. Through a sleeve made of layers (an outer cloth with its lining or a glove's cuff, as on the military outfit in the last base missions), inner and outer points alternated. The cap became a jagged star with gaps, and the texture was smeared across it in streaks. The cut is now closed by one flat cap over the whole outline, in one colour taken from the sleeve at its edge. This applies with the forearms shown and with the hands only.

## 0.1.249

- **Shotguns at their real size, and the hand holding them too.** The pump gun and the double-barrel were drawn 0.95 m long, smaller than the game draws them against its own hand. The hand on them was 0.87 and 0.85 of the free hand's size. They are now drawn 1.08 m long, and the hand stays its size, as on the pistols and rifles.

## 0.1.248

- **Aim dot** in VR SETTINGS: off (the default), a dot, or a dot and a laser. A small red dot shows where the gun's shot goes, on the same line the shot takes: from the muzzle along the gun, stopped by what stops a shot. It covers the same small angle at any distance. With the laser, a thin red line runs from the muzzle to it. It shows for the guns in your hands, including the second pistol, but not for knives, grenades or held things; the bazooka keeps its own. The game's crosshair is made for a flat screen and stays hidden, and the game's own aim assist does nothing in VR. Config `[VR] AimDot` (0/1/2).

## 0.1.247

- **Doors with more than one interaction open by hand.** A door can list only one of its interactions, such as `door_13_b` in the Emerald base, which lists one marked "- all". The player's own interaction, "- player only", was the one Grip+A used but was not on that list. That listed one did not let the player through, so the hand could neither push nor pull the door. A door now also takes every interaction that moves its leaf, and the one the game targets for you as you reach it. The hand may move a door when Grip+A could open it: one of its interactions is for the player, switched on and not blocked. An interaction meant for the AI, or one switched off or blocked beside the player's own, no longer keeps it shut. A lock not yet opened (key, card, lockpick) still does.

## 0.1.246

- **Doors the game had not set up open by hand too.** Some doors (the toilet doors in the Emerald base) have an empty list of interactions on the game's own door, so the hand could neither push nor pull them and only Grip+A opened them. Such a door now takes the interaction that moves its leaf when used, found under the door, around the leaf or above the collider touched; it opens by a push or the grip like every other door, and the game's locks still decide. A door with no such interaction (a gate the story opens) stays shut as before; one found later (the game setting the door up) is picked up while you are near it.
- Moving such a door no longer stops the hands on every door: the game has no door info for it, and updating that info threw an error that let go of all doors. Its leaf now moves without that info.

## 0.1.245

- **Forearms** in VR SETTINGS: shown up to the elbow (the default), or the hands only, cut just behind the watch. The forearm medkits sit on the cut either way. Config `[VR] Forearms`.
- **The game's story movies stand still too** (the comic-panel films, such as the arrest after the bank). They were drawn in front of the head and tilted with it; now they are on a screen in front of where you faced when the movie began, as the cutscenes are, and their subtitles stay on it. "The film's" cutscene camera keeps the old way.
- One grip press no longer takes a weapon from the ground and a thing behind it as well: a hand holding a weapon taken from the ground or the body, or one whose grip has just taken one, picks nothing else up (a revolver and a broom ended up in one hand).
- A weapon just selected has the game's own first-person model hidden at once. A chair taken showed that model, drawn small at the game's size, for up to a second.

## 0.1.244

- **A blow breaks what the game breaks when used.** The vent behind the leaves at the sanctuary's entrance is broken by Grip+A in the game; a fist, or the hand with a weapon, only damaged it and it stayed whole. A real swing that lands on a thing whose use breaks it (`DestructableObjectHandle`) now uses it, as Grip+A at it would: the game's own breaking, sound and what follows. The game's own checks still decide (a block, a key or lockpick it needs, the player), and a thing that takes or carries, raises the alarm, moves a door or a cabinet's leaf is never used by a blow. A light touch still breaks nothing.
- The Uzi is drawn 35 cm long (it was 46). The hand holding it was 1.29 of the free hand's size, big beside the pistol in the other hand; it is now the same as on the pistol.

## 0.1.243

- **Handguns at their real size, and the hand holding them too.** The pistol's silencer, hidden when it is not screwed on, is shrunk by the game to a point outside the gun, and that point was left in the pistol's fit. The plain pistol came out 17 cm long instead of 22, and the hand holding it at 0.76 of the free hand's size, so it shrank as you took the pistol. The hidden silencer is now left out of the fit, as the screwed-on one already was: the plain pistol is the same size as the silenced one and the hand stays its size (0.98, as on the rifles).
- The revolver is drawn 37 cm long (it was 28), its size against the game's own hand. The hand holding it was 0.74 of the free hand's size and is now the same as the free hand. How far its cylinder swings out, where the rounds go in and where the cases drop from grow with it.

## 0.1.242

- A magazine changed with rounds left keeps the round in the chamber, as in a real gun. The new magazine goes in ready to fire, with no bolt, slide or charging handle to work. Only an emptied gun, one never racked, or an empty magazine put in still needs it. Pistols, rifles, the Uzi, the M60 and the sniper rifle all work this way; the shotgun and the crossbow are unchanged.

## 0.1.241

- The revolver's cylinder and the double-barrel stay open until you shut them: B (Y in the left hand) again, or a flick. The revolver's flick was measured against the head, so looking down at the pouch for rounds shut the cylinder by itself. Both flicks are now measured in the room, and they never count while the other hand is at the pouch, holds a round, or has just taken or put one in.

## 0.1.240

- F9 does nothing while VR is running. VR starts by itself; F9 used to start it a second time over the running session, which could crash the game.

## 0.1.239

- **World scale 120%** by default, and moved to 120% once in every config: before 0.1.238 the eyes were not drawn apart at all, so no earlier value had any effect.

## 0.1.238

- **Real depth.** Both eyes were drawn from the middle of the head: Unity's XR display ignores the eye matrices the mod set. The world looked flat and huge, and the world scale could change nothing. The camera is now moved to each eye as Unity draws it. The `STEREO CHECK` of 0.1.237 showed it: the two pictures differed only by their fields of view, at any eye distance. Config `[VR] StereoEyePositions` (on).
- **World scale** changes only the distance between the eyes again, so it makes the world itself smaller or bigger. The eye height change of 0.1.237 is gone.
- **Cutscenes play on a screen that stands still** (VR SETTINGS "Cutscene camera", the default). The film turns its camera as it likes, and turning your head looks at another part of the screen without moving the picture. Round the frame everything is black. The other choices are "steady" (0.1.234) and "the film's" (the picture follows the head); config `[VR] CutsceneCamera` 0/1/2.

## 0.1.237

- **World scale** changes the eye height too: the world is scaled about the floor under you, so at 90% your eyes are 11% higher (at most 45 cm up or down). On Quest 3 the eye distance alone, 50% or 150%, made no visible difference.
- `STEREO CHECK` in the log: when VR SETTINGS opens and after a world scale change, the two eyes' pictures are compared. The line says how far things move between the eyes and whether that follows the eye distance.

## 0.1.236

- The start screen ("press any button") moves on with any controller button even when the game's window is not in front. With Virtual Desktop and the game started from Steam, Steam stayed in front, so the key the mod typed never reached the game and the start screen waited for the mouse. The mod now does what the game itself does on a button.
- The game's window is brought to the front at the start of VR also when Windows refuses it at first. The mod now checks the window really in front, not Unity's focus flag, which stays on for a game started behind another window.

## 0.1.235

- **World scale works.** In 0.1.233 the log showed the mod's own eye matrices changing, yet the picture stayed the same: Unity's OpenXR plugin evidently renders from its own eye positions. Now `xiii_openxr.dll` moves the plugin's eyes apart or together as well. The log's `TRACKING` line says how far apart they are drawn.

## 0.1.234

- **Steady cutscenes** (VR SETTINGS "Cutscene camera", on by default; config `[VR] SteadyCutscenes`). The film camera no longer turns or tilts your view, and you look around with your head. At each cut the view turns to where the film camera looks. "The film's" brings the old view back.
- **Weapon places** in VR SETTINGS. Every weapon place except the two on the back shows as a ball around your body. Point at one with the controller ray, hold the trigger and move it; the stick moves it further or nearer. The weapons on your body follow it. It is saved in the config (`[WeaponPlaces]`, centimetres) and mirrored for left-handers. "Reset this place" and "Reset all places" put them back.

## 0.1.233

- **World scale** in VR SETTINGS (50–150%, default 100%; config `[VR] WorldScale`). It changes the eye distance the game is drawn with, so 90% makes the world look 10% smaller. Players on Quest 3 found the world too big. The log's `TRACKING` line gives the real and the drawn eye distance.
- **Weapon inertia** in VR SETTINGS (off to 200%, default 100%; config `[Weapons] InertiaStrength`). Off removes the weapons' weighty, "rubbery" follow.

## 0.1.232

- The installer checks the package before it does anything. If the plugin file is missing, it now says why. The usual cause is GitHub's "Source code" archive instead of `XIII-VR-<version>.zip`. Other causes are a run from inside the zip, a half-unpacked folder or an antivirus. The old message blamed an earlier install inside `BepInEx\plugins` even when that wasn't the cause.

## 0.1.231

- The hand on the bazooka's handle (the grip with the trigger) sits up at the trigger. The trigger is measured from the bazooka's model, and the hand moves up until the index fingertip is level with it. It moves at most 4 cm, never down, and never above the handle's top. The front grip is unchanged.
- The README's controls table is complete and up to date.

## 0.1.230

- In the last mission, the opening of the memory in the house can be skipped with the right trigger. The skip now also fast-forwards story timelines that aren't the game's cutscenes.
- Nobody can be taken hostage, punched or grabbed in a memory. The game itself takes no hostages there, but Kim could be taken by pointing at her.

## 0.1.229

- The bazooka stays in the hands after a shot. The game's recoil, reload and empty-pose animations moved the whole bazooka up to 15 cm off the hands. It is now drawn as it was when taken, and only its rocket still moves with the game.
- Every few seconds the log has a `BAZOOKA HOLD` line. It says where each hand is and why one isn't on its grip.

## 0.1.215 – 0.1.228

- **0.1.228** Every bazooka is the same size, because it is sized without its rocket. The thumb wraps round the bazooka's handle.
- **0.1.227** The bazooka's hands are fitted to its grips, each finger closed onto the grip. The rocket lies along the fingers.
- **0.1.226** The bazooka's hands are placed on its measured grips. The thumb stays out of the rocket.
- **0.1.225** The bazooka's hands take the game's own holds instead of mirrored ones.
- **0.1.224** "Smarter enemies" is gone from VR SETTINGS. They stay on, and the config still has `[VR] SmarterEnemies`.
- **0.1.223** Bolts, slides and charging handles are worked with the grip. The M60's box goes back in easily, and its cover can be pressed shut by hand. The bazooka's real handle is found.
- **0.1.222** Grab and throw in one motion. Bottles no longer get stuck in the hand.
- **0.1.221** Ammo comes from the belt pouch with the grip. While the gun needs rounds, the pouch comes before the holster.
- **0.1.220** Picking a lock takes the game's own time, with its HUD timer and sound.
- **0.1.219** The hands close on the bazooka's grips.
- **0.1.218** Allies, like Major Jones, are left alone: no hostage, punches or grabs.
- **0.1.217** The rocket is held in the fist and shows in the tube after a hand reload. The marker ball no longer shows on the zipline.
- **0.1.216** A hard punch in the back knocks an enemy out. A hostage is taken with a still grip.
- **0.1.215** The pause menu has a VR CONTROLS page. Keys come out on the stick click, and hints show controller icons. The bazooka is reloaded by hand and has an aim dot.

## 0.1.204 – 0.1.214

- **0.1.214** A landing ring for throws. The next knife comes at once. Right A closes the weapon wheel tutorial.
- **0.1.213** A hostage is taken by pointing a free hand at him from behind.
- **0.1.210 – 0.1.212** The installer runs on a default Windows. The start screen and the weapon wheel tutorial answer the controllers. Door and breakable prompts show only the game's icon.
- **0.1.209** A smaller package: only the log collector goes into the game folder.
- **0.1.208** Lift buttons and alarm switches are pressed by touch.
- **0.1.207** The scope is steady at the eye (`[Weapons] ScopeSteadiness`).
- **0.1.206** Held chairs, brooms and clubs strike again after a touch.
- **0.1.205** Police, FBI and guards hold fire while you hold a hostage, and bullets aimed at you hit the hostage.
- **0.1.204** The installer installs over files left by an earlier install.

## 0.1.203 — first public release

- Story doors open through the game when moved by hand. Keycards are held to the reader.

## 0.1.191 – 0.1.202

- Long guns held by the barrel as clubs, the zipline, the grappling hook in either hand, double-barrel and Uzi manual reloading, two pistols reloaded against the chest, hostages held by the neck, a selectable Russian voice-over, and many melee fixes.

## Earlier

Versions before 0.1.191 were private test builds. They covered rendering, tracked hands, weapons, holsters, melee, doors, keys, locomotion, menus, the installer and the OpenXR/OpenVR runtimes.
