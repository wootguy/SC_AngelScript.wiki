A large funnel of sprites and green dots getting sucked into (or pushed out of) a point.

<img src="te_gifs/te_largefunnel.gif">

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

<td>sprite</td>

<td>Sprite to display (additive)</td>

</tr>

<tr>

<td>uint16_t</td>

<td>flags</td>

<td>If set to 1, the effect plays in reverse</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_largefunnel(Vector pos, const char* sprite="sprites/glow01.spr", 
        uint16_t flags=0,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_LARGEFUNNEL);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_SHORT(MODEL_INDEX(sprite));
        WRITE_SHORT(flags);
        MESSAGE_END();
    }