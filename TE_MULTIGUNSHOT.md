Applies multiple decals on the targgeted surface (brush entity or world). A ricochet sound effect is played if count is >= 3\. No tracers are shown and monsters are ignored.

Unlike the other decal methods, the position of a decal is determined by the intersection of a shoot vector and a wall.

<img src="te_gifs/te_multigunshot.gif">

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

<td>Location to shoot from</td>

</tr>

<tr>

<td>Vector</td>

<td>dir</td>

<td>Shoot direction</td>

</tr>

<tr>

<td>float</td>

<td>spreadX</td>

<td>Amount to randomize direction for each trace/decal (horizontal)</td>

</tr>

<tr>

<td>float</td>

<td>spreadY</td>

<td>Amount to randomize direction for each trace/decal (vertical)</td>

</tr>

<tr>

<td>uint8_t</td>

<td>count</td>

<td>Number of bullets to shoot / decals to apply</td>

</tr>

<tr>

<td>const char*</td>

<td>decal</td>

<td>Texture name from decals.wad</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_multigunshot(Vector pos, Vector dir, float spreadX=512.0f, 
        float spreadY=512.0f, uint8_t count=8, const char* decal="{shot4",
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {   
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_MULTIGUNSHOT);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_COORD(dir.x);
        WRITE_COORD(dir.y);
        WRITE_COORD(dir.z);
        WRITE_COORD(spreadX);
        WRITE_COORD(spreadY);
        WRITE_BYTE(count);
        WRITE_BYTE(g_EngineFuncs.DecalIndex(decal));
        MESSAGE_END();
    }