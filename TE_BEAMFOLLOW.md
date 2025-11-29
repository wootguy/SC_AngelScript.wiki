A beam trail that follows a moving entity. The trail will kill itself if the entity is stopped and doesn't start moving within 1 second, **or** if the beam catches up with itself after the entity has stopped moving.

<img src="te_gifs/te_beamfollow.gif">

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

<td>CBaseEntity*</td>

<td>target</td>

<td>Entity target for the beam to follow</td>

</tr>

<tr>

<td>const char*</td>

<td>sprite</td>

<td>Sprite used to display the beam</td>

</tr>

<tr>

<td>uint8_t</td>

<td>life</td>

<td>Time before the trail fades out (seconds * 0.1)</td>

</tr>

<tr>

<td>uint8_t</td>

<td>width</td>

<td>Width of the beam (units * 0.1)</td>

</tr>

<tr>

<td>RGBA</td>

<td>c</td>

<td>RGBA and brightness of the beam</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_trail(CBaseEntity* target, const char* sprite="sprites/laserbeam.spr", 
        uint8_t life=100, uint8_t width=2, RGBA c=PURPLE,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_BEAMFOLLOW);
        WRITE_SHORT(target->entindex());
        WRITE_SHORT(MODEL_INDEX(sprite));
        WRITE_BYTE(life);
        WRITE_BYTE(width);
        WRITE_BYTE(c.r);
        WRITE_BYTE(c.g);
        WRITE_BYTE(c.b);
        WRITE_BYTE(c.a);
        MESSAGE_END();
    }