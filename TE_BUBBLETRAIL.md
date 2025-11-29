Spawns sprites along a line or from a single point. Sprites float upwards and disappear once they reach their max height.

The max height is set as the lowest point on the line plus the height value.

<img src="te_gifs/te_bubbletrail.gif">

## Parameters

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

<td>const char*</td>

<td>sprite</td>

<td>Sprite to display (alpha transparency)</td>

</tr>

<tr>

<td>float</td>

<td>height</td>

<td>Height at which sprites disappear</td>

</tr>

<tr>

<td>uint8_t</td>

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

## Example Usage

    void te_bubbletrail(Vector start, Vector end, 
        const char* sprite="sprites/bubble.spr", float height=128.0f,
        uint8_t count=16, float speed=16.0f, 
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_BUBBLETRAIL);
        WRITE_COORD(start.x);
        WRITE_COORD(start.y);
        WRITE_COORD(start.z);
        WRITE_COORD(end.x);
        WRITE_COORD(end.y);
        WRITE_COORD(end.z);
        WRITE_COORD(height);
        WRITE_SHORT(MODEL_INDEX(sprite));
        WRITE_BYTE(count);
        WRITE_COORD(speed);
        MESSAGE_END();
    }