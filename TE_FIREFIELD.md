Spawns randomly positioned sprites in a cube or on a square plane.

<img src="te_gifs/te_firefield.gif">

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

<td>pos</td>

<td>Center point of the effect</td>

</tr>

<tr>

<td>uint16_t</td>

<td>radius</td>

<td>Size of the cube or square (distance from center point to a side)</td>

</tr>

<tr>

<td>const char*</td>

<td>sprite</td>

<td>Sprite to display (alpha transparency)</td>

</tr>

<tr>

<td>uint8_t</td>

<td>count</td>

<td>Number of sprites to spawn</td>

</tr>

<tr>

<td>uint8_t</td>

<td>flags</td>

<td>Combinable options:  
1 : All sprites will drift upwards  
2 : 50% of the sprites will drift upwards  
4 : Loop sprites at 15fps instead of playing one cycle stretched to fit the "life" time  
8 : Display sprites at 50% opacity  
16 : Spawn sprites on a flat plane instead of in cube</td>

</tr>

<tr>

<td>uint8_t</td>

<td>life</td>

<td>Time to display sprites (seconds * 0.1 +/- some random amount)</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_firefield(Vector pos, uint16_t radius=128, 
        const char* sprite="sprites/grenade.spr", uint8_t count=128, 
        uint8_t flags=30, uint8_t life=5,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL) 
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_FIREFIELD);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_SHORT(radius);
        WRITE_SHORT(MODEL_INDEX(sprite));
        WRITE_BYTE(count);
        WRITE_BYTE(flags);
        WRITE_BYTE(life);
        MESSAGE_END();
    }