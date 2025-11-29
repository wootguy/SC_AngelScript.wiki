A ring-shaped beam that expands over time. The edges of the ring rotate so that they always faces you. The orientation of the torus can't be changed.

<img src="te_gifs/te_beamtorus.gif">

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

<td>Center point of the torus</td>

</tr>

<tr>

<td>float</td>

<td>radius</td>

<td>Max radius of the torus</td>

</tr>

<tr>

<td>const char*</td>

<td>sprite</td>

<td>Sprite used to draw the beam</td>

</tr>

<tr>

<td>uint8_t</td>

<td>startFrame</td>

<td>Starting frame for the beam sprite</td>

</tr>

<tr>

<td>uint8_t</td>

<td>frameRate</td>

<td>Frame rate of the beam sprite (FPS * 0.1) **(has no effect)**</td>

</tr>

<tr>

<td>uint8_t</td>

<td>life</td>

<td>Time to display the beam (seconds * 0.1)</td>

</tr>

<tr>

<td>uint8_t</td>

<td>width</td>

<td>Width of the beam / height of the torus</td>

</tr>

<tr>

<td>uint8_t</td>

<td>noise</td>

<td>Noise amplitude of the beam (units * 0.1)</td>

</tr>

<tr>

<td>RGBA</td>

<td>c</td>

<td>RGBA of the beam sprite</td>

</tr>

<tr>

<td>uint8_t</td>

<td>scrollSpeed</td>

<td>Scroll speed of the beam sprite **(has no effect)**</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_beamtorus(Vector pos, float radius, 
        const char* sprite="sprites/laserbeam.spr", uint8_t startFrame=0, 
        uint8_t frameRate=16, uint8_t life=8, uint8_t width=8, uint8_t noise=0, 
        RGBA c=PURPLE, uint8_t scrollSpeed=0, 
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_BEAMTORUS);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z);
        WRITE_COORD(pos.x);
        WRITE_COORD(pos.y);
        WRITE_COORD(pos.z + radius);
        WRITE_SHORT(MODEL_INDEX(sprite));
        WRITE_BYTE(startFrame);
        WRITE_BYTE(frameRate);
        WRITE_BYTE(life);
        WRITE_BYTE(width);
        WRITE_BYTE(noise);
        WRITE_BYTE(c.r);
        WRITE_BYTE(c.g);
        WRITE_BYTE(c.b);
        WRITE_BYTE(c.a);
        WRITE_BYTE(scrollSpeed);
        MESSAGE_END();
    }