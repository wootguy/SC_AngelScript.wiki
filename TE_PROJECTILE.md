Shoots a model in some direction. The model has no gravity and kills itself after colliding with an entity or the world.

<img src="te_gifs/te_projectile.gif">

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

<td>velocity</td>

<td>Speed and direction of the model</td>

</tr>

<tr>

<td>CBaseEntity*</td>

<td>owner</td>

<td>If set, the projectile will not collide with this entity.</td>

</tr>

<tr>

<td>const char*</td>

<td>model</td>

<td>Model to display</td>

</tr>

<tr>

<td>uint8_t</td>

<td>life</td>

<td>Time to display model (seconds * 0.1)</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_projectile(Vector pos, Vector velocity, CBaseEntity* owner=NULL, 
        const char* model="models/grenade.mdl", uint8_t life=1, 
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        int ownerId = owner == NULL ? 0 : owner->entindex();
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_PROJECTILE);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_COORD(velocity.x);
        WRITE_COORD(velocity.y);
        WRITE_COORD(velocity.z);
        WRITE_SHORT(MODEL_INDEX(model));
        WRITE_BYTE(life);
        WRITE_BYTE(ownerId);
        MESSAGE_END();
    }