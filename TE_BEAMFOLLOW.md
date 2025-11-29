A beam trail that follows a moving entity. The trail will kill itself if the entity is stopped and doesn't start moving within 1 second, **or** if the beam catches up with itself after the entity has stopped moving.

<img src="te_gifs/te_beamfollow.gif">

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

<td>CBaseEntity@</td>

<td>target</td>

<td>Entity target for the beam to follow</td>

</tr>

<tr>

<td>string</td>

<td>sprite</td>

<td>Sprite used to display the beam</td>

</tr>

<tr>

<td>uint8</td>

<td>life</td>

<td>Time before the trail fades out (seconds * 0.1)</td>

</tr>

<tr>

<td>uint8</td>

<td>width</td>

<td>Width of the beam (units * 0.1)</td>

</tr>

<tr>

<td>Color</td>

<td>c</td>

<td>Color and brightness of the beam</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_trail(CBaseEntity@ target, string sprite="sprites/laserbeam.spr", 
        uint8 life=100, uint8 width=2, Color c=PURPLE,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_BEAMFOLLOW);
        m.WriteShort(target.entindex());
        m.WriteShort(g_EngineFuncs.ModelIndex(sprite));
        m.WriteByte(life);
        m.WriteByte(width);
        m.WriteByte(c.r);
        m.WriteByte(c.g);
        m.WriteByte(c.b);
        m.WriteByte(c.a);
        m.End();
    }