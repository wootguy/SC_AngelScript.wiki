Draws a dotted line between two points. RGBAs with green in them don't seem to work very well.

<img src="te_gifs/te_line.gif">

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

<tr>

<td>uint16_t</td>

<td>life</td>

<td>Time to display the line (seconds * 0.1)</td>

</tr>

<tr>

<td>RGBA</td>

<td>c</td>

<td>Line RGBA</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_line(Vector start, Vector end, uint16_t life=32, RGBA c=PURPLE,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_LINE);
        WRITE_COORD(start.x);
        WRITE_COORD(start.y);
        WRITE_COORD(start.z);
        WRITE_COORD(end.x);
        WRITE_COORD(end.y);
        WRITE_COORD(end.z);
        WRITE_SHORT(life);
        WRITE_BYTE(c.r);
        WRITE_BYTE(c.g);
        WRITE_BYTE(c.b);
        MESSAGE_END();
    }