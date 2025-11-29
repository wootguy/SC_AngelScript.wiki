Expanding cube of RGBAed particles.

<img src="te_gifs/te_particleburst.gif">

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

<td>uint16_t</td>

<td>radius</td>

<td>Radius of the particle cube when fully expanded</td>

</tr>

<tr>

<td>uint8_t</td>

<td>RGBA</td>

<td>Particle RGBA (index in [Engine Pallete #1](Temporary-Entities#engine-pallete-1))</td>

</tr>

<tr>

<td>uint8_t</td>

<td>life</td>

<td>Duration of the effect (seconds * 0.1)</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_particlebust(Vector pos, uint16_t radius=128, 
        uint8_t RGBA=250, uint8_t life=5,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_PARTICLEBURST);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_SHORT(radius);
        WRITE_BYTE(RGBA);
        WRITE_BYTE(life);
        MESSAGE_END();
    }