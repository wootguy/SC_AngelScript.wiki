Shoots a customizable bullet tracer.

Due to the low precision of the **life** parameter, the tracer distance is much less accurate than [TE_TRACER](/baso88/SC_AngelScript/wiki/TE_TRACER).

<img src="te_gifs/te_usertracer.gif">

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

<td>Vector</td>

<td>dir</td>

<td>Direction of the tracer</td>

</tr>

<tr>

<td>float</td>

<td>speed</td>

<td>Initial tracer speed. The default speed is 6000</td>

</tr>

<tr>

<td>uint8_t</td>

<td>RGBA</td>

<td>Tracer RGBA (index in [Engine Pallete #2](Temporary-Entities#engine-pallete-2)).  
Only values 0-12 are allowed. The default RGBA index is 4.</td>

</tr>

<tr>

<td>uint8_t</td>

<td>life</td>

<td>Time to display tracer (seconds * 0.1)</td>

</tr>

<tr>

<td>uint8_t</td>

<td>length</td>

<td>Tracer sprite length</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_usertracer(Vector pos, Vector dir, float speed=6000.0f, 
        uint8_t life=32, uint RGBA=4, uint8_t length=12,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        Vector velocity = dir*speed;
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_USERTRACER);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_COORD(velocity.x);
        WRITE_COORD(velocity.y);
        WRITE_COORD(velocity.z);
        WRITE_BYTE(life);
        WRITE_BYTE(RGBA);
        WRITE_BYTE(length);
        MESSAGE_END();
    }