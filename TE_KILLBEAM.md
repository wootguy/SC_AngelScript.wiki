Kills all beams attached to the target entity.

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

<td>Entity to remove beams from</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_killbeam(CBaseEntity* target, 
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_KILLBEAM);
        WRITE_SHORT(target->entindex());
        MESSAGE_END();
    }