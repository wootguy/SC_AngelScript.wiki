Armor ricochet sprite and sound effect.

<img src="te_gifs/te_armor_ricochet.gif">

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

<td>Vector</td>

<td>pos</td>

<td>Center point for the effect</td>

</tr>

<tr>

<td>uint8</td>

<td>scale</td>

<td>Sprite scale * 0.1</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    void CUtility::Ricochet(const Vector& in vecPosition, float flScale)

### [](#networkmessage-function)NetworkMessage Function

    void te_ricochet(Vector pos, uint8 scale=10, 
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_ARMOR_RICOCHET);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteByte(scale);
        m.End();
    }