Armor ricochet sprite and sound effect.

<img src="te_gifs/te_armor_ricochet.gif">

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

<td>uint8_t</td>

<td>scale</td>

<td>Sprite scale * 0.1</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_ricochet(Vector pos, uint8_t scale=10, 
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_ARMOR_RICOCHET);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_BYTE(scale);
        MESSAGE_END();
    }