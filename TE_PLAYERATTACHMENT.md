Attaches a sprite or model to the target player.

<img src="te_gifs/te_playerattachment.gif">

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

<td>Player to attach the sprite/model to</td>

</tr>

<tr>

<td>float</td>

<td>vOffset</td>

<td>Vertical sprite offset relative to the player's origin</td>

</tr>

<tr>

<td>const char*</td>

<td>sprite</td>

<td>Sprite to display (alpha transparency)</td>

</tr>

<tr>

<td>uint16_t</td>

<td>life</td>

<td>Time to display the attachement (seconds * 0.1)</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_playerattachment(CBasePlayer@ target, float vOffset=51.0f, 
        const char* sprite="sprites/bubble.spr", uint16_t life=16, 
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_PLAYERATTACHMENT);
        WRITE_BYTE(target->entindex());
        WRITE_COORD(vOffset);
        WRITE_SHORT(MODEL_INDEX(sprite));
        WRITE_SHORT(life);
        MESSAGE_END();
    }