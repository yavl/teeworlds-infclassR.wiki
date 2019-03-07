
### Introduction


- the configuration variables can be found at: `src/engine/shared/`
- entities like weapons are located in: `src/game/server/entities/`
- most of the time weapons are called by an character object:
- its definition can be found here: `src/game/server/entities/character.cpp`
- this demo shows how to spawn a white-hole-weapon with another weapon object (scientist-laser)
- first we need a header file for definitions
- then we proceed with the weapon class file
- finally it is shown how to spawn the white-hole




### Write the header file called white-hole.h


```
// Define some inclusion guards to stop multiple inclusion
#ifndef GAME_SERVER_ENTITIES_WHITE_HOLE_H
#define GAME_SERVER_ENTITIES_WHITE_HOLE_H

// a weapon is an entity, so let it be the child from entity class
#include <game/server/entity.h>

class CWhiteHole : public CEntity
{

private:
	void StartVisualEffect();
	void MoveParticles();
	void MovePlayers();
	
public:
	// constructor and destructor
	CWhiteHole(CGameWorld *pGameWorld, vec2 CenterPos, int OwnerClientID);
	virtual ~CWhiteHole();

	// the snapshot method draws the weapon into the game on each server tick
	virtual void Snap(int SnappingClient);

	// the Reset method destroys the object when it is time to disappear.
	virtual void Reset();

	// the Tick method updates the weapon behaviour every server tick
	virtual void Tick();
	
	// getter functions for public access by other objects
	int GetOwner() const;
	int GetTick() { return m_LifeSpan; }

private:
	
	// define some constants for the entity
	
	// physics
	float m_PlayerPullStrength; // will be set with a config var
	const float m_RadiusGrowthRate = 6.0f; // how fast the hole growths when it is created
	const float m_PlayerDrag = 0.9f;
	// visual
	const float m_ParticleStartSpeed = 1.1f; 
	const float m_ParticleAcceleration = 1.01f;
	int m_ParticleStopTickTime; // when X time is left stop creating particles - close animation

	// the white hole has many particles so we need a number and an array containing IDs for every particle
	int m_NumParticles; // will be set with a config var
	int *m_IDs;
	
	vec2 *m_ParticlePos;
	vec2 *m_ParticleVec;
	
	bool isDieing;
	
public:
	int m_StartTick;

	// every weapon has its owner
	int m_Owner;
	int m_LifeSpan;
	int m_Radius; // changes overtime - grows when created - shrinks when dieing
};

#endif
```

### Write the header file called white-hole.cpp

```
// to access the GameServer() object:
#include <game/server/gamecontext.h>

// to use config variables:
#include <engine/shared/config.h>

// each cpp has its definitions:
#include "white-hole.h"

// to access the growingexplosion object
#include "growingexplosion.h"

// every weapon object constructor needs some informations
	// GameWorld object
	// Position to be spawned
	// ID of the Owner

// every entity constructor also wants to know
	// the GameWorld object
	// Entity types (defined in gameworld.h)


// the constructor
CWhiteHole::CWhiteHole(CGameWorld *pGameWorld, vec2 CenterPos, int OwnerClientID)
: CEntity(pGameWorld, CGameWorld::ENTTYPE_WHITE_HOLE)
{

	// initialize each variable with the proper parameter
	m_Pos = CenterPos;
	GameWorld()->InsertEntity(this);
	m_StartTick = Server()->Tick();
	m_Owner = OwnerClientID;
	
	// this is the first config variable, it is defined in src/engine/shared/config_weapons.h
		// Config variables can be set with ingame rcon console by "inf_white_hole_life_span 30"
	m_LifeSpan = Server()->TickSpeed()*g_Config.m_InfWhiteHoleLifeSpan;
	m_Radius = 0.0f;
	isDieing = false;
	m_PlayerPullStrength = g_Config.m_InfWhiteHolePullStrength/10.0f;

	// some variables for the particle effect
	m_NumParticles = g_Config.m_InfWhiteHoleNumParticles;
	m_IDs = new int[m_NumParticles];
	m_ParticlePos = new vec2[m_NumParticles];
	m_ParticleVec = new vec2[m_NumParticles];
	
	// every particle (CNetObject) that you can see ingame needs an ID from the ID-Pool
	for(int i=0; i<m_NumParticles; i++)
	{
		m_IDs[i] = Server()->SnapNewID();
	}
	
	// if nothing is called here the server will procede with Tick() on each tick
	StartVisualEffect();
}

void CWhiteHole::Tick()
{
	// leave the tick function if the game has ended, freeze the weapon
	if(m_MarkedForDestroy) return;
	
	// decrease the lifespan
	m_LifeSpan--;
	
	// the white hole explodes when it is about to die
	if(m_LifeSpan < 0)
	{
		new CGrowingExplosion(GameWorld(), m_Pos, vec2(0.0, -1.0), m_Owner, 20, GROWINGEXPLOSIONEFFECT_BOOM_INFECTED);
		Reset();
	}
	
	// or update the object regularly by growing / shrinking / MovePlayers / MoveParticles
	else 
	{
		if (m_LifeSpan < m_ParticleStopTickTime) // shrink radius
		{
			m_Radius = m_LifeSpan/(float)m_ParticleStopTickTime * g_Config.m_InfWhiteHoleRadius;
			isDieing = true;
		}
		else if (m_Radius < g_Config.m_InfWhiteHoleRadius) // grow radius
		{
			m_Radius += m_RadiusGrowthRate;
			if (m_Radius > g_Config.m_InfWhiteHoleRadius)
				m_Radius = g_Config.m_InfWhiteHoleRadius;
		}
		
		// read the file on how to move particles in detail
		MoveParticles();
		MovePlayers();
	}
}


void CWhiteHole::MovePlayers()
{
	vec2 Dir;
	float Distance, Intensity;
	
	// this is a typical way to find an entity of type charachter and do something with it
		// find a player to pull
	for(CCharacter *pPlayer = (CCharacter*) GameWorld()->FindFirst(CGameWorld::ENTTYPE_CHARACTER); pPlayer; pPlayer = (CCharacter *)pPlayer->TypeNext())
	{
		if(!g_Config.m_InfWhiteHoleAffectsHumans && pPlayer->IsHuman()) continue; // stops humans from being sucked in, if config var is set
		
		// calculate the distance to the white hole
		Dir = m_Pos - pPlayer->m_Pos;
		Distance = length(Dir);
		
		// if the player is in the white hole pull the player into its center
		if(Distance < m_Radius)
		{
			Intensity = clamp(1.0f-Distance/m_Radius+0.5f, 0.0f, 1.0f)*m_PlayerPullStrength;
			pPlayer->m_Core.m_Vel += normalize(Dir)*Intensity;
			pPlayer->m_Core.m_Vel *= m_PlayerDrag;
		}
	}
}

// draw ParticleEffect
void CWhiteHole::Snap(int SnappingClient)
{
	
	// each particle has be acced individually by a loop
	for(int i=0; i<m_NumParticles; i++)
	{
		if (!isDieing && distance(m_ParticlePos[i], m_Pos) > m_Radius) continue; // start animation
		
		// draw a particle object of type projectile
		CNetObj_Projectile *pObj = static_cast<CNetObj_Projectile *>(Server()->SnapNewItem(NETOBJTYPE_PROJECTILE, m_IDs[i], sizeof(CNetObj_Projectile)));
		
		// tell the object how to behave
		if(pObj)
		{
			pObj->m_X = (int)m_ParticlePos[i].x;
			pObj->m_Y = (int)m_ParticlePos[i].y;
			pObj->m_VelX = 0;
			pObj->m_VelY = 0;
			pObj->m_StartTick = Server()->Tick();
			pObj->m_Type = WEAPON_HAMMER;
		}
	}
}

// each object has to be properly destroyed
CWhiteHole::~CWhiteHole()
{
	// free allocated IDs to make room for other entities:
	for(int i=0; i<m_NumParticles; i++)
	{
		Server()->SnapFreeID(m_IDs[i]);
	}
	delete[] m_IDs;
	delete[] m_ParticlePos;
	delete[] m_ParticleVec;
}

void CWhiteHole::Reset()
{
	// the gameworld object has to know to remove an object:
	GameServer()->m_World.DestroyEntity(this);
}


```

### Call the white-hole constructor from another object (scientist-laser.cpp)

```
	// create a white hole entity if scientist activate his laser rifle
	if(m_OwnerChar && m_OwnerChar->m_HasWhiteHole)
	{

		// create an explosion
		new CGrowingExplosion(GameWorld(), m_Pos, vec2(0.0, -1.0), m_Owner, 5, GROWINGEXPLOSIONEFFECT_BOOM_INFECTED);

		// create a white hole at position "m_Pos"
		new CWhiteHole(GameWorld(), m_Pos, m_Owner);
		
		// make the white hole unavailable until a new one is collected
		m_OwnerChar->m_HasWhiteHole = false;
		m_OwnerChar->m_HasIndicator = false;
		m_OwnerChar->GetPlayer()->ResetNumberKills();
	}
```
