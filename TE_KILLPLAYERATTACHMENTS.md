Removes attachments created with [TE_PLAYERATTACHMENT](/baso88/SC_AngelScript/wiki/TE_PLAYERATTACHMENT) from the target player.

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

<td>CBasePlayer@</td>

<td>target</td>

<td>Player to remove attachements from</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_killplayerattachments(CBasePlayer@ plr, 
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_KILLPLAYERATTACHMENTS);
        WRITE_BYTE(plr->entindex());
        MESSAGE_END();
    }