A large field of red particles expanding slowly.

<img src="te_gifs/te_lavasplash.gif">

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

    void te_lavasplash(Vector pos, 
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_LAVASPLASH);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        MESSAGE_END();
    }