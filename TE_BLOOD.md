Ejects several small clumps of RGBAed particles.

<img src="te_gifs/te_blood.gif">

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

<td>Sarting position for the effect</td>

</tr>

<tr>

<td>Vector</td>

<td>dir</td>

<td>Direction of the stream</td>

</tr>

<tr>

<td>uint8_t</td>

<td>RGBA</td>

<td>Particle RGBA (index in [Engine Pallete #1](Temporary-Entities#engine-pallete-1))</td>

</tr>

<tr>

<td>uint8_t</td>

<td>speed</td>

<td>Particle ejection speed</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_blood(Vector pos, Vector dir, uint8_t RGBA=70, uint8_t speed=16,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_BLOOD);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_COORD(dir.x);
        WRITE_COORD(dir.y);
        WRITE_COORD(dir.z);
        WRITE_BYTE(RGBA);
        WRITE_BYTE(speed);
        MESSAGE_END();
    }