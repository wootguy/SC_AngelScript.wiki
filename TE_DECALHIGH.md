Applies a decal to a world or entity surface. Uses texture indexes 256 to 511.

<img src="te_gifs/te_decalhigh.gif">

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

<td>CBaseEntity*</td>

<td>brushEnt</td>

<td>Brush entity to apply the decal to. If null, the decal is applied to the world instead.</td>

</tr>

<tr>

<td>const char*</td>

<td>decal</td>

<td>Texture name from decals.wad</td>

</tr>

</tbody>

</table>

## Example Usage

     void te_decalhigh(Vector pos, CBaseEntity* brushEnt=NULL, const char* decal="{handi",
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_DECALHIGH);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_BYTE(g_EngineFuncs.DecalIndex(decal));
        WRITE_SHORT(brushEnt == NULL ? 0 : brushEnt->entindex());
        MESSAGE_END();
    }