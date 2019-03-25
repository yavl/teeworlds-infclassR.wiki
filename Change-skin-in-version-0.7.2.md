**In order to change a player's skin:**
- update `m_apPlayers[ClientID]->m_TeeInfos` 
- and call `CGameContext::SendSkinChange(ClientID)`.
- Teeinfo has 6 entries: 0-5 are `body`, `marking`, `decoration`, `hands`, `feet`, `eyes`

**To change the color of body do:**
- m_apPlayers[ClientID]->m_TeeInfos.m_aUseCustomColors[0] = 1
- m_apPlayers[ClientID]->m_TeeInfos.m_aSkinPartColor[0] = color (HSL format)

**More general approach:**

		// change some skin parameters of (a) player(s)
		for(int p = 0; p < 6; p++)
		{
			str_copy(pPlayer->m_TeeInfos.m_aaSkinPartNames[p], SkinPartNames[p], 24);
			pPlayer->m_TeeInfos.m_aUseCustomColors[p] = UseCustomColors[p];
			pPlayer->m_TeeInfos.m_aSkinPartColors[p] = YourColors[p];
		}

		// tell your client to update skin parameters for all connected ClientIDs
		for(int i = 0; i < MAX_CLIENTS; ++i)
		{
			// if is not empty,, not a dummy and ingame -> update
			if(!m_apPlayers[i] || (!Server()->ClientIngame(i) && !m_apPlayers[i]->IsDummy()) || Server()->GetClientVersion(i) < MIN_SKINCHANGE_CLIENTVERSION)
				continue;

			GameServer()->SendSkinChange(i);
		}

```
void CGameContext::SendSkinChange(int ClientID) 
 { 
 	CNetMsg_Sv_SkinChange Msg; 
 	Msg.m_ClientID = ClientID; 
 	for(int p = 0; p < 6; p++) 
 	{ 
 		Msg.m_apSkinPartNames[p] = m_apPlayers[ClientID]->m_TeeInfos.m_aaSkinPartNames[p]; 
 		Msg.m_aUseCustomColors[p] = m_apPlayers[ClientID]->m_TeeInfos.m_aUseCustomColors[p]; 
 		Msg.m_aSkinPartColors[p] = m_apPlayers[ClientID]->m_TeeInfos.m_aSkinPartColors[p]; 
 	} 
 	Server()->SendPackMsg(&Msg, MSGFLAG_VITAL|MSGFLAG_NORECORD, ClientID); 
}
```