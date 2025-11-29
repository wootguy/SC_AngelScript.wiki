Standard bullet tracer effect.

<img src="te_gifs/te_tracer.gif">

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

<td>Starting point for the tracer</td>

</tr>

<tr>

<td>Vector</td>

<td>end</td>

<td>End point for the tracer</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_tracer(Vector start, Vector end, 
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_TRACER);
        WRITE_COORD(start.x);
        WRITE_COORD(start.y);
        WRITE_COORD(start.z);
        WRITE_COORD(end.x);
        WRITE_COORD(end.y);
        WRITE_COORD(end.z);
        MESSAGE_END();
    }