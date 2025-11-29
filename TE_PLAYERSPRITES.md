Fills the player's collision box with sprites. A single sprite floats up and away from the player, disappearing shortly after.

<img src="te_gifs/te_playersprites.gif">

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

<td>CBasePlayer@</td>

<td>target</td>

<td>Player to surround with sprites</td>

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

</tbody>

</table>

## Example Usage

    void te_playersprites(CBasePlayer@ target, 
        const char* sprite="sprites/bubble.spr", uint8_t count=16,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_PLAYERSPRITES);
        WRITE_SHORT(target->entindex());
        WRITE_SHORT(MODEL_INDEX(sprite));
        WRITE_BYTE(count);
        WRITE_BYTE(0); // "size variation" - has no effect
        MESSAGE_END();
    }