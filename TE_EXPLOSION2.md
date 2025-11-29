Quake-style explosion. A shorter version of [TE_TAREXPLOSION](https://github.com/baso88/SC_AngelScript/wiki/TE_TAREXPLOSION) that also creates a white dynamic light.

<img src="te_gifs/te_explosion2.gif">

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

</tbody>

</table>

## Example Usage

    void te_explosion(Vector pos, int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_EXPLOSION);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        MESSAGE_END();
    }