Spawns multiple rotating models with gravity, collisions, fadeout, particle trails, and sound effects. Models are spawned from random locations inside a box.

This is the effect used when you destroy a func_breakable.

<img src="te_gifs/te_breakmodel.gif">

### [](#parameters)Parameters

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

<td>uint8</td>

<td>speedNoise</td>

<td>Amount to randomize speed and direction</td>

</tr>

<tr>

<td>string</td>

<td>model</td>

<td>Model to display</td>

</tr>

<tr>

<td>uint8</td>

<td>count</td>

<td>Number of models to spawn</td>

</tr>

<tr>

<td>uint8</td>

<td>life</td>

<td>Time to display all models (seconds * 0.1)</td>

</tr>

<tr>

<td>uint8</td>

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

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_breakmodel(Vector pos, Vector size, Vector velocity, 
        uint8 speedNoise=16, string model="models/hgibs.mdl", 
        uint8 count=8, uint8 life=0, uint8 flags=20,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_BREAKMODEL);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteCoord(size.x);
        m.WriteCoord(size.y);
        m.WriteCoord(size.z);
        m.WriteCoord(velocity.x);
        m.WriteCoord(velocity.y);
        m.WriteCoord(velocity.z);
        m.WriteByte(speedNoise);
        m.WriteShort(g_EngineFuncs.ModelIndex(model));
        m.WriteByte(count);
        m.WriteByte(life);
        m.WriteByte(flags);
        m.End();
    }