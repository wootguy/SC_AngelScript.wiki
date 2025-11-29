Spawns multiple rotating models with gravity, collisions, particle trails, and flashing orange lights.

<img src="te_gifs/te_explodemodel.gif">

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

<td>velocity</td>

<td>Ejection speed for all models</td>

</tr>

<tr>

<td>const char*</td>

<td>model</td>

<td>Model to display</td>

</tr>

<tr>

<td>uint16_t</td>

<td>count</td>

<td>Number of models to spawn</td>

</tr>

<tr>

<td>uint8_t</td>

<td>life</td>

<td>Time to display all models (seconds * 0.1)</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_explodemodel(Vector pos, float velocity, 
        const char* model="models/hgibs.mdl", uint16_t count=8, uint8_t life=32,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_EXPLODEMODEL);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_COORD(velocity);
        WRITE_SHORT(MODEL_INDEX(model));
        WRITE_SHORT(count);
        WRITE_BYTE(life);
        MESSAGE_END();
    }