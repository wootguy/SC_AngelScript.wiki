Group of tracers moving towards a point.

<img src="te_gifs/te_implosion.gif">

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

<td>radius</td>

<td>Starting distance for the tracers</td>

</tr>

<tr>

<td>uint8_t</td>

<td>count</td>

<td>Number of tracers to spawn</td>

</tr>

<tr>

<td>uint8_t</td>

<td>life</td>

<td>Duration of the effect (seconds * 0.1). Longer duration = slower and shorter tracers</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_implosion(Vector pos, uint8_t radius=255, uint8_t count=32, uint8_t life=5,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_IMPLOSION);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_BYTE(radius);
        WRITE_BYTE(count);
        WRITE_BYTE(life);
        MESSAGE_END();
    }