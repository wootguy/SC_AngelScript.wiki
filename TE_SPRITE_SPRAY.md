Throws sprites in some direction. Sprites have gravity, fade out, and pass through the world.

<img src="te_gifs/te_sprite_spray.gif">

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

<td>Point to spray sprites from</td>

</tr>

<tr>

<td>Vector</td>

<td>dir</td>

<td>Direction of the spray</td>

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

<td>speed</td>

<td>Initial sprite speed</td>

</tr>

<tr>

<td>uint8_t</td>

<td>noise</td>

<td>Amount to randomize speed and direction</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_spritespray(Vector pos, Vector dir, 
        const char* sprite="sprites/bubble.spr", uint8_t count=8, 
        uint8_t speed=16, uint8_t noise=255,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_SPRITE_SPRAY);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_COORD(dir.x);
        WRITE_COORD(dir.y);
        WRITE_COORD(dir.z);
        WRITE_SHORT(MODEL_INDEX(sprite));
        WRITE_BYTE(count);
        WRITE_BYTE(speed);
        WRITE_BYTE(noise);
        MESSAGE_END();
    }