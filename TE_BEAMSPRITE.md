A beam with a sprite at the end.

It appears to be completely useless since it's only visible for a single frame and there is no way to increase its life time. Please, someone correct me if I'm wrong.

<img src="te_gifs/te_beamsprite.gif">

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

<td>start</td>

<td>Starting position of the beam</td>

</tr>

<tr>

<td>Vector</td>

<td>end</td>

<td>End position of the beam</td>

</tr>

<tr>

<td>const char*</td>

<td>beamSprite</td>

<td>Sprite used to display the beam</td>

</tr>

<tr>

<td>const char*</td>

<td>endSprite</td>

<td>Additive sprite drawn at the end of the beam</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_beamsprite(Vector start, Vector end,
        const char* beamSprite="sprites/laserbeam.spr", 
        const char* endSprite="sprites/glow01.spr",
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_BEAMSPRITE);
        WRITE_COORD(start.x);
        WRITE_COORD(start.y);
        WRITE_COORD(start.z);
        WRITE_COORD(end.x);
        WRITE_COORD(end.y);
        WRITE_COORD(end.z);
        WRITE_SHORT(MODEL_INDEX(beamSprite));
        WRITE_SHORT(MODEL_INDEX(endSprite));
        MESSAGE_END();
    }