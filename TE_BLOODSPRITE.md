A downward spray of sprites with an animated sprite in the center.

<img src="te_gifs/te_bloodsprite.gif">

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

<td>Center point of the effect</td>

</tr>

<tr>

<td>string</td>

<td>sprite1</td>

<td>Animated sprite in the center (alpha transparency)</td>

</tr>

<tr>

<td>string</td>

<td>sprite2</td>

<td>Animated sprites sprayed down from the center point (alpha transparency)</td>

</tr>

<tr>

<td>uint8</td>

<td>color</td>

<td>Sprite color (index in [Engine Pallete #1](Temporary-Entities#engine-pallete-1))</td>

</tr>

<tr>

<td>uint8</td>

<td>scale</td>

<td>Sprite scale * 0.1</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_bloodsprite(Vector pos, string sprite1="sprites/bloodspray.spr",
        string sprite2="sprites/blood.spr", uint8 color=70, uint8 scale=3,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_BLOODSPRITE);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteShort(g_EngineFuncs.ModelIndex(sprite1));
        m.WriteShort(g_EngineFuncs.ModelIndex(sprite2));
        m.WriteByte(color);
        m.WriteByte(scale);
        m.End();
    }