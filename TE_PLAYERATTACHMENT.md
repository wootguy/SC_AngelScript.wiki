Attaches a sprite or model to the target player.

<img src="te_gifs/te_playerattachment.gif">

### [](#parameters)Parameters

<table>

<thead>

<tr>

<th>Type</th>

<th>Name</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>CBasePlayer@</td>

<td>target</td>

<td>Player to attach the sprite/model to</td>

</tr>

<tr>

<td>float</td>

<td>vOffset</td>

<td>Vertical sprite offset relative to the player's origin</td>

</tr>

<tr>

<td>string</td>

<td>sprite</td>

<td>Sprite to display (alpha transparency)</td>

</tr>

<tr>

<td>uint16</td>

<td>life</td>

<td>Time to display the attachement (seconds * 0.1)</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    void CBasePlayer::ShowOverheadSprite(const string& in szSpriteName, const float flZOffset, const float flLifeTime)

### [](#networkmessage-function)NetworkMessage Function

    void te_playerattachment(CBasePlayer@ target, float vOffset=51.0f, 
        string sprite="sprites/bubble.spr", uint16 life=16, 
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_PLAYERATTACHMENT);
        m.WriteByte(target.entindex());
        m.WriteCoord(vOffset);
        m.WriteShort(g_EngineFuncs.ModelIndex(sprite));
        m.WriteShort(life);
        m.End();
    }