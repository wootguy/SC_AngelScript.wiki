An animated sprite that moves upward at 30 units per second. Plays once.

<img src="te_gifs/te_smoke.gif">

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

<td>Animated smoke sprite (alpha transparency)</td>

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

</tbody>

</table>

## Example Usage

    void te_smoke(Vector pos, const char* sprite="sprites/steam1.spr", 
        int scale=10, int frameRate=15,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_SMOKE);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_SHORT(MODEL_INDEX(sprite));
        WRITE_BYTE(scale);
        WRITE_BYTE(frameRate);
        MESSAGE_END();
    }