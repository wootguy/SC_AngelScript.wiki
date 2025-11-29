A downward spray of sprites with an animated sprite in the center.

<img src="te_gifs/te_bloodsprite.gif">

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

<td>const char*</td>

<td>sprite1</td>

<td>Animated sprite in the center (alpha transparency)</td>

</tr>

<tr>

<td>const char*</td>

<td>sprite2</td>

<td>Animated sprites sprayed down from the center point (alpha transparency)</td>

</tr>

<tr>

<td>uint8_t</td>

<td>RGBA</td>

<td>Sprite RGBA (index in [Engine Pallete #1](Temporary-Entities#engine-pallete-1))</td>

</tr>

<tr>

<td>uint8_t</td>

<td>scale</td>

<td>Sprite scale * 0.1</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_bloodsprite(Vector pos, const char* sprite1="sprites/bloodspray.spr",
        const char* sprite2="sprites/blood.spr", uint8_t RGBA=70, uint8_t scale=3,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_BLOODSPRITE);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_SHORT(MODEL_INDEX(sprite1));
        WRITE_SHORT(MODEL_INDEX(sprite2));
        WRITE_BYTE(RGBA);
        WRITE_BYTE(scale);
        MESSAGE_END();
    }