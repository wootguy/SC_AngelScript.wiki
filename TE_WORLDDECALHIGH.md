Applies a decal to a world surface. Uses texture indexes 256 to 511.

<img src="te_gifs/te_worlddecalhigh.gif">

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

<td>const char*</td>

<td>decal</td>

<td>Texture name from decals.wad</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_worlddecalhigh(Vector pos, const char* decal="{handi",
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_WORLDDECALHIGH);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_BYTE(g_EngineFuncs.DecalIndex(decal));
        MESSAGE_END();
    }