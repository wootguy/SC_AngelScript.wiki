Applies a player's custom spray to a world or entity surface.

<img src="te_gifs/te_playerdecal.gif">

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

<td>Center location of the decal. It needs to be witnin a few units of a surface.</td>

</tr>

<tr>

<td>CBasePlayer@</td>

<td>plr</td>

<td>Player to load spray from</td>

</tr>

<tr>

<td>CBaseEntity*</td>

<td>brushEnt</td>

<td>Brush entity to apply the decal to. If null, the decal is applied to the world instead.</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_playerdecal(Vector pos, CBasePlayer@ plr, CBaseEntity* brushEnt=NULL,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_DECAL);
        WRITE_BYTE(plr->entindex());
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_SHORT(brushEnt == NULL ? 0 : brushEnt->entindex());
        WRITE_BYTE(0); // decal index does not apply here but it's still required
        MESSAGE_END();
    }