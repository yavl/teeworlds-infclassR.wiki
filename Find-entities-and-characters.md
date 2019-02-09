*** 

**Function:** find_entities
* Finds entities close to a position and returns them in a list.

**Arguments:**
* pos - Position.
* radius - How close the entities have to be.
* ents - Pointer to a list that should be filled with the pointers to the entities.
* max - Number of entities that fits into the ents array.
* type - Type of the entities to find.
 
**Returns:**
* Number of entities found and added to the ents array.

**Header:**
* int FindEntities(vec2 Pos, float Radius, CEntity **ppEnts, int Max, int Type);

**Example:**

```
CCharacter *apEnts[MAX_CLIENTS];

int Num = m_World.FindEntities(Pos, Radius, (CEntity**)apEnts, MAX_CLIENTS, CGameWorld::ENTTYPE_CHARACTER);

for(int i = 0; i < Num; i++)
{
	int[Num] id = apEnts[i]->GetPlayer()->GetCID()
	apEnts[i]->TakeDamage(...);
}
```

*** 

**Function:** interserct_Character
* Finds the closest CCharacter that intersects the line.

**Arguments:**
* pos0 - Start position
* pos2 - End position
* radius - How for from the line the CCharacter is allowed to be.
* new_pos - Intersection position
* notthis - Entity to ignore intersecting with
 
**Returns:**
* Returns a pointer to the closest hit or NULL of there is no intersection.

**Header:**
* class CCharacter *IntersectCharacter(vec2 Pos0, vec2 Pos1, float Radius, vec2 &NewPos, class CEntity *pNotThis = 0);

**Example:**

```
CCharacter *pHit = GameServer()->m_World.IntersectCharacter(m_Pos, To, 0.f, At, pOwnerChar);
```

*** 

**Function:** for each loop
* Find all entities of one type

**Example:**
```
for(CMyWeaponClass* pMyWeapon = (CMyWeaponClass*) GameWorld()->FindFirst(CGameWorld::ENTTYPE_MY_WEAPON); pMyWeapon; pMyWeapon = (CScientistMine*) pMyWeapon->TypeNext())
{
	// Do something()
}
```


*** 

**Function:** closest_point_on_line
* Returns a position vector containing the nearest point to a line


**Example:**
```
#include <game/gamecore.h>

for(CCharacter *p = (CCharacter*) GameWorld()->FindFirst(CGameWorld::ENTTYPE_CHARACTER); p; p = (CCharacter *)p->TypeNext())
{
	vec2 IntersectPos = closest_point_on_line(m_Core.m_Pos, m_Core.m_HookPos, p->m_Pos);
	float Len = distance(p->m_Pos, IntersectPos);
	if(Len < p->m_ProximityRadius)
	{				
		// Do something()
	}
}
```

