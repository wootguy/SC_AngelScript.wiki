Draws an axis-aligned box made up of dotted lines.

<img src="te_gifs/te_box.gif">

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

<td>mins</td>

<td>Bottom-left-back corner of the box</td>

</tr>

<tr>

<td>Vector</td>

<td>maxs</td>

<td>Top-right-front corner of the box</td>

</tr>

<tr>

<td>uint16_t</td>

<td>life</td>

<td>Time to display the box (seconds * 0.1)</td>

</tr>

<tr>

<td>RGBA</td>

<td>c</td>

<td>Line RGBA</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_box(Vector mins, Vector maxs, uint16_t life=16, RGBA c=PURPLE,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_BOX);
        WRITE_COORD(mins.x);
        WRITE_COORD(mins.y);
        WRITE_COORD(mins.z);
        WRITE_COORD(maxs.x);
        WRITE_COORD(maxs.y);
        WRITE_COORD(maxs.z);
        WRITE_SHORT(life);
        WRITE_BYTE(c.r);
        WRITE_BYTE(c.g);
        WRITE_BYTE(c.b);
        MESSAGE_END();
    }