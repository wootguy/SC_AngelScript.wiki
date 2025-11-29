Spawns sprites along a line or from a single point. Sprites float upwards and disappear once they reach their max height.

The max height is set as the lowest point on the line plus the height value.

<img src="te_gifs/te_bubbletrail.gif">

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

<td>Spawn line start</td>

</tr>

<tr>

<td>Vector</td>

<td>end</td>

<td>Spawn line end (can be same as start)</td>

</tr>

<tr>

<td>string</td>

<td>sprite</td>

<td>Sprite to display (alpha transparency)</td>

</tr>

<tr>

<td>float</td>

<td>height</td>

<td>Height at which sprites disappear</td>

</tr>

<tr>

<td>uint8</td>

<td>count</td>

<td>Number of sprites to spawn</td>

</tr>

<tr>

<td>float</td>

<td>speed</td>

<td>Upward speed.</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    void CUtility::BubbleTrail(const Vector& in vecFrom, const Vector& in vecTo, int iCount)

### [](#networkmessage-function)NetworkMessage Function

    void te_bubbletrail(Vector start, Vector end, 
        string sprite="sprites/bubble.spr", float height=128.0f,
        uint8 count=16, float speed=16.0f, 
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_BUBBLETRAIL);
        m.WriteCoord(start.x);
        m.WriteCoord(start.y);
        m.WriteCoord(start.z);
        m.WriteCoord(end.x);
        m.WriteCoord(end.y);
        m.WriteCoord(end.z);
        m.WriteCoord(height);
        m.WriteShort(g_EngineFuncs.ModelIndex(sprite));
        m.WriteByte(count);
        m.WriteCoord(speed);
        m.End();
    }