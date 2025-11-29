A spherical dynamic light that fades over time and only affects point entities. This appears to be the same effect used with the EF_MUZZLEFLASH effect (seen with the gauss gun primary fire).

I can't figure out how to set up the light properly. It just looks like crap no matter what I try.

<img src="te_gifs/te_elight.gif">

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

<td>float</td>

<td>radius</td>

<td>Radius of the light sphere</td>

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

<td>float</td>

<td>decayRate</td>

<td>Light fade speed</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_elight(CBaseEntity* target, Vector pos, float radius=1024.0f, 
        RGBA c=PURPLE, uint8_t life=16, float decayRate=2000.0f, 
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_ELIGHT);
        WRITE_SHORT(target->entindex());
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_COORD(radius);
        WRITE_BYTE(c.r);
        WRITE_BYTE(c.g);
        WRITE_BYTE(c.b);
        WRITE_BYTE(life);
        WRITE_COORD(decayRate);
        MESSAGE_END();
    }