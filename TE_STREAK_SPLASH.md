Shoots multiple tracers in some direction, affected by gravity.

<img src="te_gifs/te_streak_splash.gif">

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

<td>dir</td>

<td>Direction of the tracers</td>

</tr>

<tr>

<td>uint8_t</td>

<td>RGBA</td>

<td>Tracer RGBA (index in [Engine Pallete #2](Temporary-Entities#engine-pallete-2))</td>

</tr>

<tr>

<td>uint16_t</td>

<td>count</td>

<td>Number of tracers to spawn</td>

</tr>

<tr>

<td>uint16_t</td>

<td>speed</td>

<td>Initial tracer speed</td>

</tr>

<tr>

<td>uint16_t</td>

<td>speedNoise</td>

<td>Amount to randomize speed and direction</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_streaksplash(Vector start, Vector dir, uint8_t RGBA=250, 
        uint16_t count=256, uint16_t speed=2048, uint16_t speedNoise=128, 
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_STREAK_SPLASH);
        WRITE_COORD(start.x);
        WRITE_COORD(start.y);
        WRITE_COORD(start.z);
        WRITE_COORD(dir.x);
        WRITE_COORD(dir.y);
        WRITE_COORD(dir.z);
        WRITE_BYTE(RGBA);
        WRITE_SHORT(count);
        WRITE_SHORT(speed);
        WRITE_SHORT(speedNoise);
        MESSAGE_END();
    }