The standard Half-Life explosion. The sprite moves upward at 8 units per second.

<img src="te_gifs/te_explosion.gif">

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

<td>Center point for the effect</td>

</tr>

<tr>

<td>const char*</td>

<td>sprite</td>

<td>Animated explosion sprite (additive or alpha transparency)</td>

</tr>

<tr>

<td>uint8_t</td>

<td>scale</td>

<td>Sprite scale * 0.1</td>

</tr>

<tr>

<td>uint8_t</td>

<td>frameRate</td>

<td>Frame rate of the sprite (FPS * 0.1)</td>

</tr>

<tr>

<td>uint8_t</td>

<td>flags</td>

<td>Combinable options:  
1 : Sprite will be drawn opaque  
2 : Do not render the dynamic lights  
4 : Do not play the explosion sound  
8 : Do not draw the particles</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_explosion(Vector pos, const char* sprite="sprites/zerogxplode.spr", 
        int scale=10, int frameRate=15, int flags=0,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_EXPLOSION);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_SHORT(MODEL_INDEX(sprite));
        WRITE_BYTE(scale);
        WRITE_BYTE(frameRate);
        WRITE_BYTE(flags);
        MESSAGE_END();
    }