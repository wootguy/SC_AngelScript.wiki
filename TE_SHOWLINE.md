Draws a red dotted line between two points that disappears after 30 seconds. Uses fewer dots than [TE_LINE](/baso88/SC_AngelScript/wiki/TE_LINE).

<img src="te_gifs/te_showline.gif">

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

<td>start</td>

<td>Starting point for the line</td>

</tr>

<tr>

<td>Vector</td>

<td>end</td>

<td>End point for the line</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_showline(Vector start, Vector end, RGBA c=PURPLE,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_SHOWLINE);
        WRITE_COORD(start.x);
        WRITE_COORD(start.y);
        WRITE_COORD(start.z);
        WRITE_COORD(end.x);
        WRITE_COORD(end.y);
        WRITE_COORD(end.z);
        MESSAGE_END();
    }