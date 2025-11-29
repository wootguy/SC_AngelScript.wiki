A flashing sprite combined with a small splash of tracers. Sound effect not included.

<img src="te_gifs/te_sparks.gif">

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

</tbody>

</table>

### [](#api-function)API Function

    void CUtility::Sparks(const Vector& in vecPosition)

### [](#networkmessage-function)NetworkMessage Function

    void te_sparks(Vector pos, 
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_SPARKS);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.End();
    }