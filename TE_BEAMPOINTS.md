An additive sprite beam between two static points.

<img src="te_gifs/te_beampoints.gif">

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

<td>sprite</td>

<td>Sprite used to display the beam</td>

</tr>

<tr>

<td>uint8_t</td>

<td>frameStart</td>

<td>Starting frame for the beam sprite</td>

</tr>

<tr>

<td>uint8_t</td>

<td>frameRate</td>

<td>Frame rate of the beam sprite (FPS * 0.1)</td>

</tr>

<tr>

<td>uint8_t</td>

<td>life</td>

<td>How long to display the beam (seconds * 0.1)</td>

</tr>

<tr>

<td>uint8_t</td>

<td>width</td>

<td>Width of the beam (units * 0.1)</td>

</tr>

<tr>

<td>uint8_t</td>

<td>noise</td>

<td>Noise amplitude (units * 0.1)</td>

</tr>

<tr>

<td>RGBA</td>

<td>c</td>

<td>Beam RGBA and brightness</td>

</tr>

<tr>

<td>uint8_t</td>

<td>scroll</td>

<td>Scroll rate of the beam sprite</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_beampoints(Vector start, Vector end, 
        const char* sprite="sprites/laserbeam.spr", uint8_t frameStart=0, 
        uint8_t frameRate=100, uint8_t life=10, uint8_t width=32, uint8_t noise=1, 
        RGBA c=PURPLE, uint8_t scroll=32,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_BEAMPOINTS);
        WRITE_COORD(start.x);
        WRITE_COORD(start.y);
        WRITE_COORD(start.z);
        WRITE_COORD(end.x);
        WRITE_COORD(end.y);
        WRITE_COORD(end.z);
        WRITE_SHORT(MODEL_INDEX(sprite));
        WRITE_BYTE(frameStart);
        WRITE_BYTE(frameRate);
        WRITE_BYTE(life);
        WRITE_BYTE(width);
        WRITE_BYTE(noise);
        WRITE_BYTE(c.r);
        WRITE_BYTE(c.g);
        WRITE_BYTE(c.b);
        WRITE_BYTE(c.a); // actually brightness
        WRITE_BYTE(scroll);
        MESSAGE_END();
    }