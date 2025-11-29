A sprite that slowly fades out after its life expires. Not animated.

<img src="te_gifs/te_glowsprite.gif">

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

<td>Non-animated Sprite (additive)</td>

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

<td>alpha</td>

<td>Sprite opacity</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_glowsprite(Vector pos, const char* sprite="sprites/glow01.spr", 
        uint8_t life=1, uint8_t scale=10, uint8_t alpha=255, 
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_GLOWSPRITE);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_SHORT(MODEL_INDEX(sprite));
        WRITE_BYTE(life);
        WRITE_BYTE(scale);
        WRITE_BYTE(alpha);
        MESSAGE_END();
    }