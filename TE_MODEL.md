Throws a rotating model with gravity, collisions, and sound effects. Models don't fade out.

<img src="te_gifs/te_model.gif">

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

<td>Sarting position for the effect</td>

</tr>

<tr>

<td>Vector</td>

<td>velocity</td>

<td>Speed and direction of the model</td>

</tr>

<tr>

<td>float</td>

<td>yaw</td>

<td>Initial yaw rotation of the model</td>

</tr>

<tr>

<td>const char*</td>

<td>model</td>

<td>Model to display</td>

</tr>

<tr>

<td>uint8_t</td>

<td>bounceSound</td>

<td>Possible values:  
0 : No Sound  
1 : Bullet casing  
2 : Shotgun shell</td>

</tr>

<tr>

<td>uint8_t</td>

<td>life</td>

<td>Time to display model (seconds * 0.1)</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_model(Vector pos, Vector velocity, float yaw=0, 
        const char* model="models/agibs.mdl", uint8_t bounceSound=2, uint8_t life=32,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {

        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_MODEL);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_COORD(velocity.x);
        WRITE_COORD(velocity.y);
        WRITE_COORD(velocity.z);
        WRITE_ANGLE(yaw);
        WRITE_SHORT(MODEL_INDEX(model));
        WRITE_BYTE(bounceSound);
        WRITE_BYTE(life);
        MESSAGE_END();
    }