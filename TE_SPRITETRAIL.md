Spawns sprites along a line or from a single point. Sprites collide with the world, fall to the ground, and eventually fadeout.

<img src="te_gifs/te_spritetrail.gif">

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

<td>Sprite to display</td>

</tr>

<tr>

<td>uint8_t</td>

<td>count</td>

<td>Number of sprites to spawn</td>

</tr>

<tr>

<td>uint8_t</td>

<td>life</td>

<td>Time to wait before fading out (seconds * 0.1)</td>

</tr>

<tr>

<td>uint8_t</td>

<td>scale</td>

<td>Sprite scale * 0.1</td>

</tr>

<tr>

<td>uint8_t</td>

<td>speed</td>

<td>Initial speed (direction = start -> end). Has no effect if the start and end points are the same.</td>

</tr>

<tr>

<td>uint8_t</td>

<td>speedNoise</td>

<td>Amount to randomize speed and direction</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_spritetrail(Vector start, Vector end, 
        const char* sprite="sprites/hotglow.spr", uint8_t count=2, uint8_t life=0, 
        uint8_t scale=1, uint8_t speed=16, uint8_t speedNoise=8,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_SPRITETRAIL);
        WRITE_COORD(start.x);
        WRITE_COORD(start.y);
        WRITE_COORD(start.z);
        WRITE_COORD(end.x);
        WRITE_COORD(end.y);
        WRITE_COORD(end.z);
        WRITE_SHORT(MODEL_INDEX(sprite));
        WRITE_BYTE(count);
        WRITE_BYTE(life);
        WRITE_BYTE(scale);
        WRITE_BYTE(speedNoise);
        WRITE_BYTE(speed);
        MESSAGE_END();
    }