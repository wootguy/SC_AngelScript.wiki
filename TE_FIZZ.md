Spawns randomly positioned sprites inside of a brush entity. The sprites float from bottom to top inside of the brush.

<img src="te_gifs/te_fizz.gif">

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

<td>brushEnt</td>

<td>Brush entity to spawn sprites inside of</td>

</tr>

<tr>

<td>const char*</td>

<td>sprite</td>

<td>Sprite to display (alpha transparency)</td>

</tr>

<tr>

<td>uint8_t</td>

<td>density</td>

<td>Number of sprites to spawn</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_fizz(CBaseEntity* brushEnt, 
        const char* sprite="sprites/bubble.spr", uint8_t density=100,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_FIZZ);
        WRITE_SHORT(brushEnt->entindex());
        WRITE_SHORT(MODEL_INDEX(sprite));
        WRITE_BYTE(density);
        MESSAGE_END();
    }