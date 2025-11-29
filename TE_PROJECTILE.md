Shoots a model in some direction. The model has no gravity and kills itself after colliding with an entity or the world.

<img src="te_gifs/te_projectile.gif">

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

<td>velocity</td>

<td>Speed and direction of the model</td>

</tr>

<tr>

<td>CBaseEntity@</td>

<td>owner</td>

<td>If set, the projectile will not collide with this entity.</td>

</tr>

<tr>

<td>string</td>

<td>model</td>

<td>Model to display</td>

</tr>

<tr>

<td>uint8</td>

<td>life</td>

<td>Time to display model (seconds * 0.1)</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_projectile(Vector pos, Vector velocity, CBaseEntity@ owner=null, 
        string model="models/grenade.mdl", uint8 life=1, 
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        int ownerId = owner is null ? 0 : owner.entindex();
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_PROJECTILE);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteCoord(velocity.x);
        m.WriteCoord(velocity.y);
        m.WriteCoord(velocity.z);
        m.WriteShort(g_EngineFuncs.ModelIndex(model));
        m.WriteByte(life);
        m.WriteByte(ownerId);
        m.End();
    }