Basically just a game_text. Don't bother using the NetworkMessage version as the API function has the same power and can center text properly.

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

<td>const char*</td>

<td>test</td>

<td>Text to display (max 512 characters)</td>

</tr>

<tr>

<td>uint8_t</td>

<td>channel</td>

<td>Text Channel (only 0-3 are valid?)</td>

</tr>

<tr>

<td>uint16_t</td>

<td>x</td>

<td>X position on screen. -1 should center but doesn't for some reason (yes, I've tried 65535 and int16)</td>

</tr>

<tr>

<td>uint16_t</td>

<td>y</td>

<td>Y position on screen. -1 should center but doesn't for some reason (yes, I've tried 65535 and int16)</td>

</tr>

<tr>

<td>uint8_t</td>

<td>effect</td>

<td>Possible effects:  
0 : fade in/out  
1 : flickery credits  
2 : Scan in (write char by char)</td>

</tr>

<tr>

<td>RGBA</td>

<td>textRGBA</td>

<td>RGBA of the text</td>

</tr>

<tr>

<td>RGBA</td>

<td>effectRGBA</td>

<td>Text RGBA during effect animation</td>

</tr>

<tr>

<td>uint16_t</td>

<td>fadeInTime</td>

<td>Time to fade in</td>

</tr>

<tr>

<td>uint16_t</td>

<td>fadeOutTime</td>

<td>Time to fade in</td>

</tr>

<tr>

<td>uint16_t</td>

<td>fadeInTime</td>

<td>Time to fade out</td>

</tr>

<tr>

<td>uint16_t</td>

<td>holdTime</td>

<td>Time to display text after the initial animation/fade in</td>

</tr>

<tr>

<td>uint16_t</td>

<td>scanTime</td>

<td>Time between character prints when effect is "2"</td>

</tr>

</tbody>

</table>

## Example Usage

    void te_textmessage(const char* text, uint8_t channel=1, uint16_t x=4000, uint16_t y=4000, uint8_t effect=2,
        RGBA textRGBA=WHITE, RGBA effectRGBA=PURPLE, uint16_t fadeInTime=16, 
        uint16_t fadeOutTime=16, uint16_t holdTime=300, uint16_t scanTime=20,
        int msgType=MSG_BROADCAST, edict_t* dest=NULL)
    {
        MESSAGE_BEGIN(msgType, SVC_TEMPENTITY, dest);
        WRITE_BYTE(TE_TEXTMESSAGE);
        WRITE_BYTE(channel);
        WRITE_SHORT(x);
        WRITE_SHORT(y);
        WRITE_BYTE(effect);
        WRITE_BYTE(textRGBA.r);
        WRITE_BYTE(textRGBA.g);
        WRITE_BYTE(textRGBA.b);
        WRITE_BYTE(textRGBA.a);
        WRITE_BYTE(effectRGBA.r);
        WRITE_BYTE(effectRGBA.g);
        WRITE_BYTE(effectRGBA.b);
        WRITE_BYTE(effectRGBA.a);
        WRITE_SHORT(fadeInTime);
        WRITE_SHORT(fadeOutTime);
        WRITE_SHORT(holdTime);
        if (effect == 2 and scanTime > 0) 
            WRITE_SHORT(scanTime);
        WRITE_STRING(text);
        MESSAGE_END();
    }