An additive sprite beam between two static points.

<img src="te_gifs/te_beampoints.gif">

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

<td>start</td>

<td>Starting position of the beam</td>

</tr>

<tr>

<td>Vector</td>

<td>end</td>

<td>End position of the beam</td>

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

    void te_beampoints(Vector start, Vector end, 
        string sprite="sprites/laserbeam.spr", uint8 frameStart=0, 
        uint8 frameRate=100, uint8 life=10, uint8 width=32, uint8 noise=1, 
        Color c=PURPLE, uint8 scroll=32,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_BEAMPOINTS);
        m.WriteCoord(start.x);
        m.WriteCoord(start.y);
        m.WriteCoord(start.z);
        m.WriteCoord(end.x);
        m.WriteCoord(end.y);
        m.WriteCoord(end.z);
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