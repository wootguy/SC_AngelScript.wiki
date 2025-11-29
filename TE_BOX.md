Draws an axis-aligned box made up of dotted lines.

<img src="te_gifs/te_box.gif">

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

<td>mins</td>

<td>Bottom-left-back corner of the box</td>

</tr>

<tr>

<td>Vector</td>

<td>maxs</td>

<td>Top-right-front corner of the box</td>

</tr>

<tr>

<td>uint16</td>

<td>life</td>

<td>Time to display the box (seconds * 0.1)</td>

</tr>

<tr>

<td>Color</td>

<td>c</td>

<td>Line color</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_box(Vector mins, Vector maxs, uint16 life=16, Color c=PURPLE,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_BOX);
        m.WriteCoord(mins.x);
        m.WriteCoord(mins.y);
        m.WriteCoord(mins.z);
        m.WriteCoord(maxs.x);
        m.WriteCoord(maxs.y);
        m.WriteCoord(maxs.z);
        m.WriteShort(life);
        m.WriteByte(c.r);
        m.WriteByte(c.g);
        m.WriteByte(c.b);
        m.End();
    }