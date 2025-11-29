Shoots multiple tracers in some direction, affected by gravity.

<img src="te_gifs/te_streak_splash.gif">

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

<td>Vector</td>

<td>dir</td>

<td>Direction of the tracers</td>

</tr>

<tr>

<td>uint8</td>

<td>color</td>

<td>Tracer color (index in [Engine Pallete #2](Temporary-Entities#engine-pallete-2))</td>

</tr>

<tr>

<td>uint16</td>

<td>count</td>

<td>Number of tracers to spawn</td>

</tr>

<tr>

<td>uint16</td>

<td>speed</td>

<td>Initial tracer speed</td>

</tr>

<tr>

<td>uint16</td>

<td>speedNoise</td>

<td>Amount to randomize speed and direction</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_streaksplash(Vector start, Vector dir, uint8 color=250, 
        uint16 count=256, uint16 speed=2048, uint16 speedNoise=128, 
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_STREAK_SPLASH);
        m.WriteCoord(start.x);
        m.WriteCoord(start.y);
        m.WriteCoord(start.z);
        m.WriteCoord(dir.x);
        m.WriteCoord(dir.y);
        m.WriteCoord(dir.z);
        m.WriteByte(color);
        m.WriteShort(count);
        m.WriteShort(speed);
        m.WriteShort(speedNoise);
        m.End();
    }