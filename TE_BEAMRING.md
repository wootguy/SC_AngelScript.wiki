A circular beam drawn between two moving entities. Unlike the other circular beam effects, this one can be rotated to different orientations.

<img src="te_gifs/te_beamring.gif">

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

<td>Sprite used to draw the beam</td>

</tr>

<tr>

<td>uint8</td>

<td>startFrame</td>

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

<td>Time to display the beam (seconds * 0.1)</td>

</tr>

<tr>

<td>uint8</td>

<td>width</td>

<td>Width of the beam / height of the torus</td>

</tr>

<tr>

<td>uint8</td>

<td>noise</td>

<td>Noise amplitude of the beam (units * 0.1)</td>

</tr>

<tr>

<td>Color</td>

<td>c</td>

<td>Color of the beam sprite</td>

</tr>

<tr>

<td>uint8</td>

<td>scrollSpeed</td>

<td>Scroll speed of the beam sprite</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_beamring(CBaseEntity@ start, CBaseEntity@ end, 
        string sprite="sprites/laserbeam.spr", uint8 startFrame=0, 
        uint8 frameRate=16, uint8 life=8, uint8 width=8, uint8 noise=0, 
        Color c=PURPLE, uint8 scrollSpeed=0, 
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_BEAMRING);
        m.WriteShort(start.entindex());
        m.WriteShort(end.entindex());
        m.WriteShort(g_EngineFuncs.ModelIndex(sprite));
        m.WriteByte(startFrame);
        m.WriteByte(frameRate);
        m.WriteByte(life);
        m.WriteByte(width);
        m.WriteByte(noise);
        m.WriteByte(c.r);
        m.WriteByte(c.g);
        m.WriteByte(c.b);
        m.WriteByte(c.a);
        m.WriteByte(scrollSpeed);
        m.End();
    }