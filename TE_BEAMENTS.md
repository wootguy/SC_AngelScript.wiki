An additive sprite beam between two moving entities.

<img src="te_gifs/te_beaments.gif">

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

<td>start</td>

<td>Entity target for the beam to follow (start)</td>

</tr>

<tr>

<td>CBaseEntity@</td>

<td>end</td>

<td>Entity target for the beam to follow (end)</td>

</tr>

<tr>

<td>string</td>

<td>sprite</td>

<td>Sprite used to display the beam</td>

</tr>

<tr>

<td>uint8</td>

<td>frameStart</td>

<td>Starting frame for the beam sprite</td>

</tr>

<tr>

<td>uint8</td>

<td>frameRate</td>

<td>Frame rate of the beam sprite (FPS * 0.1)</td>

</tr>

<tr>

<td>uint8</td>

<td>life</td>

<td>How long to display the beam (seconds * 0.1)</td>

</tr>

<tr>

<td>uint8</td>

<td>width</td>

<td>Width of the beam (units * 0.1)</td>

</tr>

<tr>

<td>uint8</td>

<td>noise</td>

<td>Noise amplitude (units * 0.1)</td>

</tr>

<tr>

<td>Color</td>

<td>c</td>

<td>Beam color and brightness</td>

</tr>

<tr>

<td>uint8</td>

<td>scroll</td>

<td>Scroll rate of the beam sprite</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_beaments(CBaseEntity@ start, CBaseEntity@ end, 
        string sprite="sprites/laserbeam.spr", int frameStart=0, 
        int frameRate=100, int life=10, int width=32, int noise=1, 
        Color c=PURPLE, int scroll=32,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_BEAMENTS);
        m.WriteShort(start.entindex());
        m.WriteShort(end.entindex());
        m.WriteShort(g_EngineFuncs.ModelIndex(sprite));
        m.WriteByte(frameStart);
        m.WriteByte(frameRate);
        m.WriteByte(life);
        m.WriteByte(width);
        m.WriteByte(noise);
        m.WriteByte(c.r);
        m.WriteByte(c.g);
        m.WriteByte(c.b);
        m.WriteByte(c.a); // actually brightness
        m.WriteByte(scroll);
        m.End();
    }