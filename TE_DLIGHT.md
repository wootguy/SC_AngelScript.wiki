A spherical dynamic light that fades over time.

<img src="te_gifs/te_dlight.gif">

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

<td>Radius of the light sphere (units * 10)</td>

</tr>

<tr>

<td>RGBA</td>

<td>c</td>

<td>Light RGBA</td>

</tr>

<tr>

<td>uint8_t</td>

<td>life</td>

<td>Time to display the light (seconds * 0.1)</td>

</tr>

<tr>

<td>uint8_t</td>

<td>decayRate</td>

<td>Light fade speed</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_dlight(Vector pos, uint8_t radius=32, RGBA c=PURPLE, 
        uint8_t life=255, uint8_t decayRate=50,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_DLIGHT);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_BYTE(radius);
        WRITE_BYTE(c.r);
        WRITE_BYTE(c.g);
        WRITE_BYTE(c.b);
        WRITE_BYTE(life);
        WRITE_BYTE(decayRate);
        MESSAGE_END();
    }