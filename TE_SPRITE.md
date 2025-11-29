An animated sprite. Plays once.

<img src="te_gifs/te_sprite.gif">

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

<td>Animated sprite (additive)</td>

</tr>

<tr>

<td>uint8_t</td>

<td>scale</td>

<td>Sprite scale * 0.1</td>

</tr>

<tr>

<td>uint8_t</td>

<td>alpha</td>

<td>Sprite opacity</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_sprite(Vector pos, const char* sprite="sprites/zerogxplode.spr", 
        uint8_t scale=10, uint8_t alpha=200, 
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_SPRITE);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_SHORT(MODEL_INDEX(sprite));
        WRITE_BYTE(scale);
        WRITE_BYTE(alpha);
        MESSAGE_END();
    }