Spawns multiple rotating models with gravity, collisions, fadeout, particle trails, and sound effects. Models are spawned from random locations inside a box.

This is the effect used when you destroy a func_breakable.

<img src="te_gifs/te_breakmodel.gif">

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

<td>Vector</td>

<td>size</td>

<td>Radius of the box where the models spawn randomly inside</td>

</tr>

<tr>

<td>Vector</td>

<td>velocity</td>

<td>Speed and direction of the models</td>

</tr>

<tr>

<td>uint8_t</td>

<td>speedNoise</td>

<td>Amount to randomize speed and direction</td>

</tr>

<tr>

<td>const char*</td>

<td>model</td>

<td>Model to display</td>

</tr>

<tr>

<td>uint8_t</td>

<td>count</td>

<td>Number of models to spawn</td>

</tr>

<tr>

<td>uint8_t</td>

<td>life</td>

<td>Time to display all models (seconds * 0.1)</td>

</tr>

<tr>

<td>uint8_t</td>

<td>flags</td>

<td>Choose only one of the following flags:  
1 : Glass sounds and models draw at 50% opacity  
2 : Metal sounds  
4 : Flesh sounds  
8 : Wood sounds  
64 : Rock sounds  

The following flags can be enabled in addition to the flag selected above:  
16 : Particle trails  
32 : 50% opacity</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_breakmodel(Vector pos, Vector size, Vector velocity, 
        uint8_t speedNoise=16, const char* model="models/hgibs.mdl", 
        uint8_t count=8, uint8_t life=0, uint8_t flags=20,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_BREAKMODEL);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_COORD(size.x);
        WRITE_COORD(size.y);
        WRITE_COORD(size.z);
        WRITE_COORD(velocity.x);
        WRITE_COORD(velocity.y);
        WRITE_COORD(velocity.z);
        WRITE_BYTE(speedNoise);
        WRITE_SHORT(MODEL_INDEX(model));
        WRITE_BYTE(count);
        WRITE_BYTE(life);
        WRITE_BYTE(flags);
        MESSAGE_END();
    }