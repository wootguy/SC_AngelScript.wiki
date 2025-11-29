Ejects two streams of colored particles that fall to the ground. One stream is more condensed than the other.

<img src="te_gifs/te_bloodstream.gif">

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

<td>Sarting position for the effect</td>

</tr>

<tr>

<td>Vector</td>

<td>dir</td>

<td>Direction of the stream</td>

</tr>

<tr>

<td>uint8</td>

<td>color</td>

<td>Sprite color (index in [Engine Pallete #1](Temporary-Entities#engine-pallete-1))</td>

</tr>

<tr>

<td>uint8</td>

<td>speed</td>

<td>Particle ejection speed</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    void CUtility::BloodStream(const Vector& in vecOrigin, const Vector& in vecDirection, int iColor, int iAmount)

### [](#networkmessage-function)NetworkMessage Function

    void te_bloodstream(Vector pos, Vector dir, uint8 color=70, uint8 speed=64,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_BLOODSTREAM);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteCoord(dir.x);
        m.WriteCoord(dir.y);
        m.WriteCoord(dir.z);
        m.WriteByte(color);
        m.WriteByte(speed);
        m.End();
    }