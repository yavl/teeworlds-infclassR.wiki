
**The idea:**
It is always good to know which classes exist to have them at hand while coding.

***

**available human classes:** in game/server/classes.h

`PLAYERCLASS_MERCENARY`
`PLAYERCLASS_MEDIC`
`PLAYERCLASS_HERO`
`PLAYERCLASS_ENGINEER`
`PLAYERCLASS_SOLDIER`
`PLAYERCLASS_NINJA`
`PLAYERCLASS_SNIPER`
`PLAYERCLASS_SCIENTIST`
`PLAYERCLASS_BIOLOGIST`
`PLAYERCLASS_LOOPER`

***

**available zombie classes:** in game/server/classes.h

`PLAYERCLASS_SMOKER`
`PLAYERCLASS_BOOMER`
`PLAYERCLASS_HUNTER`
`PLAYERCLASS_BAT`
`PLAYERCLASS_GHOST`
`PLAYERCLASS_SPIDER`
`PLAYERCLASS_GHOUL`
`PLAYERCLASS_SLUG`
`PLAYERCLASS_VOODOO`
`PLAYERCLASS_WITCH`
`PLAYERCLASS_UNDEAD`


***

**entity types** in game/server/gameworld.h

`ENTTYPE_PROJECTILE`
`ENTTYPE_LASER`
`ENTTYPE_GROWINGEXPLOSION`
`ENTTYPE_FLYINGPOINT`
`ENTTYPE_CHARACTER`
`ENTTYPE_ENGINEER_WALL`
`ENTTYPE_SOLDIER_BOMB`
`ENTTYPE_SCIENTIST_MINE`
`ENTTYPE_SCIENTIST_LASER`
`ENTTYPE_MERCENARY_BOMB`
`ENTTYPE_SCATTER_GRENADE`
`ENTTYPE_MEDIC_GRENADE`
`ENTTYPE_HERO_FLAG`
`ENTTYPE_BIOLOGIST_MINE`
`ENTTYPE_SLUG_SLIME`
`ENTTYPE_BOUNCING_BULLET`
`ENTTYPE_LOOPER_WALL`
`ENTTYPE_WHITE_HOLE`
`ENTTYPE_SUPERWEAPON_INDICATOR`
`ENTTYPE_LASER_TELEPORT`

***

**net object types** in game/generated/protocol.h

`NETOBJTYPE_PROJECTILE`
`NETOBJTYPE_LASER`
`NETOBJTYPE_PICKUP`
`NETOBJTYPE_FLAG`
`NETOBJTYPE_CHARACTER`

***

**Cnet object types** in game/generated/protocol.h

`CNetObj_Projectile`
`CNetObj_Laser`
`CNetObj_Pickup`
`CNetObj_Flag`
`CNetObj_GameInfo`
`CNetObj_GameData`
`CNetObj_CharacterCore`
`CNetObj_Character`
`CNetObj_PlayerInfo`
`CNetObj_ClientInfo`
`CNetObj_SpectatorInfo`

***

**net event types** in game/generated/protocol.h

`NETEVENTTYPE_COMMON`
`NETEVENTTYPE_EXPLOSION`
`NETEVENTTYPE_SPAWN`
`NETEVENTTYPE_HAMMERHIT`
`NETEVENTTYPE_DEATH`
`NETEVENTTYPE_SOUNDGLOBAL`
`NETEVENTTYPE_SOUNDWORLD`
`NETEVENTTYPE_DAMAGEIND`

***

***
**Tuning parameters for entity behaviour** in game/tuning.h

```
MACRO_TUNING_PARAM(GroundControlSpeed, ground_control_speed, 10.0f)
MACRO_TUNING_PARAM(GroundControlAccel, ground_control_accel, 100.0f / TicksPerSecond)
MACRO_TUNING_PARAM(GroundFriction, ground_friction, 0.5f)
MACRO_TUNING_PARAM(GroundJumpImpulse, ground_jump_impulse, 13.2f)
MACRO_TUNING_PARAM(AirJumpImpulse, air_jump_impulse, 12.0f)
MACRO_TUNING_PARAM(AirControlSpeed, air_control_speed, 250.0f / TicksPerSecond)
MACRO_TUNING_PARAM(AirControlAccel, air_control_accel, 1.5f)
MACRO_TUNING_PARAM(AirFriction, air_friction, 0.95f)
MACRO_TUNING_PARAM(HookLength, hook_length, 380.0f)
MACRO_TUNING_PARAM(HookFireSpeed, hook_fire_speed, 80.0f)
MACRO_TUNING_PARAM(HookDragAccel, hook_drag_accel, 3.0f)
MACRO_TUNING_PARAM(HookDragSpeed, hook_drag_speed, 15.0f)
MACRO_TUNING_PARAM(Gravity, gravity, 0.5f)

MACRO_TUNING_PARAM(VelrampStart, velramp_start, 550)
MACRO_TUNING_PARAM(VelrampRange, velramp_range, 2000)
MACRO_TUNING_PARAM(VelrampCurvature, velramp_curvature, 1.4f)

MACRO_TUNING_PARAM(GunCurvature, gun_curvature, 1.25f)
MACRO_TUNING_PARAM(GunSpeed, gun_speed, 2200.0f)
MACRO_TUNING_PARAM(GunLifetime, gun_lifetime, 2.0f)

MACRO_TUNING_PARAM(ShotgunCurvature, shotgun_curvature, 1.25f)
MACRO_TUNING_PARAM(ShotgunSpeed, shotgun_speed, 2750.0f)
MACRO_TUNING_PARAM(ShotgunSpeeddiff, shotgun_speeddiff, 0.8f)
MACRO_TUNING_PARAM(ShotgunLifetime, shotgun_lifetime, 0.20f)

MACRO_TUNING_PARAM(GrenadeCurvature, grenade_curvature, 7.0f)
MACRO_TUNING_PARAM(GrenadeSpeed, grenade_speed, 1000.0f)
MACRO_TUNING_PARAM(GrenadeLifetime, grenade_lifetime, 2.0f)

MACRO_TUNING_PARAM(LaserReach, laser_reach, 800.0f)
MACRO_TUNING_PARAM(LaserBounceDelay, laser_bounce_delay, 150)
MACRO_TUNING_PARAM(LaserBounceNum, laser_bounce_num, 1)
MACRO_TUNING_PARAM(LaserBounceCost, laser_bounce_cost, 0)

MACRO_TUNING_PARAM(PlayerCollision, player_collision, 0)
MACRO_TUNING_PARAM(PlayerHooking, player_hooking, 1)
```
***