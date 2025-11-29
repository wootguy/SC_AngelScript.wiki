# Introduction
Temporary entities are like normal entities except that they automatically kill themselves, use less bandwidth, and don't crash the server if there are too many of them. All effects are visual only and don't deal any damage or interact with other entities. The effects are created using network messages (`MESSAGE_BEGIN()`), which lets you control who can see the effect.

Everything I know is from [this post](https://forums.alliedmods.net/showpost.php?p=1480471&postcount=2) and my own testing. I probably made some mistakes, and I couldn't get all effects to work. Let me know of any inaccuracies or if you were able to get [TE_LIGHTNING](/wootguy/SC_AngelScript/wiki/TE_LIGHTNING) or [TE_BSPDECAL](/wootguy/SC_AngelScript/wiki/TE_BSPDECAL) to work. -w00tguy (circa 2016)

# [](#contents)Contents
*   [Beam Effects](#beam-effects)  
*   [Explosions & Simple Sprite Effects](#explosions--simple-sprite-effects)  
*   [Sprite-based Particle Effects](#sprite-based-particle-effects)  
*   [Quake-style Effects](#quake-style-effects)  
*   [Gibs & Other Model Effects](#gibs--other-model-effects)  
*   [Tracer Effects](#tracer-effects)  
*   [Decals](#decals)  
*   [Miscellaneous](#miscellaneous)  

# [](#beam-effects)Beam Effects

| | |
|---|---|
| <div align="center">[TE_BEAMPOINTS](/wootguy/SC_AngelScript/wiki/TE_BEAMPOINTS)<br><img src="te_gifs/te_beampoints.gif"></div> | <div align="center">[TE_BEAMENTPOINT](/wootguy/SC_AngelScript/wiki/TE_BEAMENTPOINT)<br><img src="te_gifs/te_beamentpoint.gif"></div> |
| <div align="center">[TE_BEAMENTS](/wootguy/SC_AngelScript/wiki/TE_BEAMENTS)<br><img src="te_gifs/te_beaments.gif"></div> | <div align="center">[TE_BEAMDISK](/wootguy/SC_AngelScript/wiki/TE_BEAMDISK)<br><img src="te_gifs/te_beamdisk.gif"></div> |
| <div align="center">[TE_BEAMCYLINDER](/wootguy/SC_AngelScript/wiki/TE_BEAMCYLINDER)<br><img src="te_gifs/te_beamcylinder.gif"></div> | <div align="center">[TE_BEAMTORUS](/wootguy/SC_AngelScript/wiki/TE_BEAMTORUS)<br><img src="te_gifs/te_beamtorus.gif"></div> |
| <div align="center">[TE_BEAMRING](/wootguy/SC_AngelScript/wiki/TE_BEAMRING)<br><img src="te_gifs/te_beamring.gif"></div> | <div align="center">[TE_LIGHTNING](/wootguy/SC_AngelScript/wiki/TE_LIGHTNING)<br><img src="te_gifs/te_lightning.gif"></div> |
| <div align="center">[TE_BEAMSPRITE](/wootguy/SC_AngelScript/wiki/TE_BEAMSPRITE)<br><img src="te_gifs/te_beamsprite.gif"></div> | <div align="center">[TE_BEAMFOLLOW](/wootguy/SC_AngelScript/wiki/TE_BEAMFOLLOW)<br><img src="te_gifs/te_beamfollow.gif"></div> |
| <div align="center">[TE_KILLBEAM](/wootguy/SC_AngelScript/wiki/TE_KILLBEAM)</div> | <div align="center"></div> |

# [](#explosions--simple-sprite-effects)Explosions & Simple Sprite Effects

| | |
|---|---|
| <div align="center">[TE_EXPLOSION](/wootguy/SC_AngelScript/wiki/TE_EXPLOSION)<br><img src="te_gifs/te_explosion.gif"></div> | <div align="center">[TE_SMOKE](/wootguy/SC_AngelScript/wiki/TE_SMOKE)<br><img src="te_gifs/te_smoke.gif"></div> |
| <div align="center">[TE_SPARKS](/wootguy/SC_AngelScript/wiki/TE_SPARKS)<br><img src="te_gifs/te_sparks.gif"></div> | <div align="center">[TE_SPRITE](/wootguy/SC_AngelScript/wiki/TE_SPRITE)<br><img src="te_gifs/te_sprite.gif"></div> |
| <div align="center">[TE_GLOWSPRITE](/wootguy/SC_AngelScript/wiki/TE_GLOWSPRITE)<br><img src="te_gifs/te_glowsprite.gif"></div> | <div align="center">[TE_ARMOR_RICOCHET](/wootguy/SC_AngelScript/wiki/TE_ARMOR_RICOCHET)<br><img src="te_gifs/te_armor_ricochet.gif"></div> |
| <div align="center">[TE_DLIGHT](/wootguy/SC_AngelScript/wiki/TE_DLIGHT)<br><img src="te_gifs/te_dlight.gif"></div> | <div align="center">[TE_ELIGHT](/wootguy/SC_AngelScript/wiki/TE_ELIGHT)<br><img src="te_gifs/te_elight.gif"></div> |
| <div align="center">[TE_PLAYERATTACHMENT](/wootguy/SC_AngelScript/wiki/TE_PLAYERATTACHMENT)<br><img src="te_gifs/te_playerattachment.gif"></div> | <div align="center">[TE_KILLPLAYERATTACHMENTS](/wootguy/SC_AngelScript/wiki/TE_KILLPLAYERATTACHMENTS)</div> |

# [](#sprite-based-particle-effects)Sprite-based Particle Effects

| | |
|---|---|
| <div align="center">[TE_SPRITETRAIL](/wootguy/SC_AngelScript/wiki/TE_SPRITETRAIL)<br><img src="te_gifs/te_spritetrail.gif"></div> | <div align="center">[TE_BUBBLETRAIL](/wootguy/SC_AngelScript/wiki/TE_BUBBLETRAIL)<br><img src="te_gifs/te_bubbletrail.gif"></div> |
| <div align="center">[TE_LARGEFUNNEL](/wootguy/SC_AngelScript/wiki/TE_LARGEFUNNEL)<br><img src="te_gifs/te_largefunnel.gif"></div> | <div align="center">[TE_FIZZ](/wootguy/SC_AngelScript/wiki/TE_FIZZ)<br><img src="te_gifs/te_fizz.gif"></div> |
| <div align="center">[TE_BUBBLES](/wootguy/SC_AngelScript/wiki/TE_BUBBLES)<br><img src="te_gifs/te_bubbles.gif"></div> | <div align="center">[TE_SPRITE_SPRAY](/wootguy/SC_AngelScript/wiki/TE_SPRITE_SPRAY)<br><img src="te_gifs/te_sprite_spray.gif"></div> |
| <div align="center">[TE_SPRAY](/wootguy/SC_AngelScript/wiki/TE_SPRAY)<br><img src="te_gifs/te_spray.gif"></div> | <div align="center">[TE_BLOODSPRITE](/wootguy/SC_AngelScript/wiki/TE_BLOODSPRITE)<br><img src="te_gifs/te_bloodsprite.gif"></div> |
| <div align="center">[TE_FIREFIELD](/wootguy/SC_AngelScript/wiki/TE_FIREFIELD)<br><img src="te_gifs/te_firefield.gif"></div> | <div align="center">[TE_PLAYERSPRITES](/wootguy/SC_AngelScript/wiki/TE_PLAYERSPRITES)<br><img src="te_gifs/te_playersprites.gif"></div> |

# [](#quake-style-effects)Quake-style Effects

| | |
|---|---|
| <div align="center">[TE_GUNSHOT](/wootguy/SC_AngelScript/wiki/TE_GUNSHOT)<br><img src="te_gifs/te_gunshot.gif"></div> | <div align="center">[TE_TAREXPLOSION](/wootguy/SC_AngelScript/wiki/TE_TAREXPLOSION)<br><img src="te_gifs/te_tarexplosion.gif"></div> |
| <div align="center">[TE_EXPLOSION2](/wootguy/SC_AngelScript/wiki/TE_EXPLOSION2)<br><img src="te_gifs/te_explosion2.gif"></div> | <div align="center">[TE_PARTICLEBURST](/wootguy/SC_AngelScript/wiki/TE_PARTICLEBURST)<br><img src="te_gifs/te_particleburst.gif"></div> |
| <div align="center">[TE_LAVASPLASH](/wootguy/SC_AngelScript/wiki/TE_LAVASPLASH)<br><img src="te_gifs/te_lavasplash.gif"></div> | <div align="center">[TE_TELEPORT](/wootguy/SC_AngelScript/wiki/TE_TELEPORT)<br><img src="te_gifs/te_teleport.gif"></div> |
| <div align="center">[TE_LINE](/wootguy/SC_AngelScript/wiki/TE_LINE)<br><img src="te_gifs/te_line.gif"></div> | <div align="center">[TE_SHOWLINE](/wootguy/SC_AngelScript/wiki/TE_SHOWLINE)<br><img src="te_gifs/te_showline.gif"></div> |
| <div align="center">[TE_BOX](/wootguy/SC_AngelScript/wiki/TE_BOX)<br><img src="te_gifs/te_box.gif"></div> | <div align="center">[TE_BLOODSTREAM](/wootguy/SC_AngelScript/wiki/TE_BLOODSTREAM)<br><img src="te_gifs/te_bloodstream.gif"></div> |
| <div align="center">[TE_BLOOD](/wootguy/SC_AngelScript/wiki/TE_BLOOD)<br><img src="te_gifs/te_blood.gif"></div> | |

# [](#gibs--other-model-effects)Gibs & Other Model Effects

| | |
|---|---|
| <div align="center">[TE_MODEL](/wootguy/SC_AngelScript/wiki/TE_MODEL)<br><img src="te_gifs/te_model.gif"></div> | <div align="center">[TE_EXPLODEMODEL](/wootguy/SC_AngelScript/wiki/TE_EXPLODEMODEL)<br><img src="te_gifs/te_explodemodel.gif"></div> |
| <div align="center">[TE_BREAKMODEL](/wootguy/SC_AngelScript/wiki/TE_BREAKMODEL)<br><img src="te_gifs/te_breakmodel.gif"></div> | <div align="center">[TE_PROJECTILE](/wootguy/SC_AngelScript/wiki/TE_PROJECTILE)<br><img src="te_gifs/te_projectile.gif"></div> |

# [](#tracer-effects)Tracer Effects

| | |
|---|---|
| <div align="center">[TE_TRACER](/wootguy/SC_AngelScript/wiki/TE_TRACER)<br><img src="te_gifs/te_tracer.gif"></div> | <div align="center">[TE_IMPLOSION](/wootguy/SC_AngelScript/wiki/TE_IMPLOSION)<br><img src="te_gifs/te_implosion.gif"></div> |
| <div align="center">[TE_STREAK_SPLASH](/wootguy/SC_AngelScript/wiki/TE_STREAK_SPLASH)<br><img src="te_gifs/te_streak_splash.gif"></div> | <div align="center">[TE_USERTRACER](/wootguy/SC_AngelScript/wiki/TE_USERTRACER)<br><img src="te_gifs/te_usertracer.gif"></div> |

# [](#decals)Decals

| | |
|---|---|
| <div align="center">[TE_DECAL](/wootguy/SC_AngelScript/wiki/TE_DECAL)<br><img src="te_gifs/te_decal.gif"></div> | <div align="center">[TE_PLAYERDECAL](/wootguy/SC_AngelScript/wiki/TE_PLAYERDECAL)<br><img src="te_gifs/te_playerdecal.gif"></div> |
| <div align="center">[TE_GUNSHOTDECAL](/wootguy/SC_AngelScript/wiki/TE_GUNSHOTDECAL)<br><img src="te_gifs/te_gunshotdecal.gif"></div> | <div align="center">[TE_MULTIGUNSHOT](/wootguy/SC_AngelScript/wiki/TE_MULTIGUNSHOT)<br><img src="te_gifs/te_multigunshot.gif"></div> |
| <div align="center">[TE_DECALHIGH](/wootguy/SC_AngelScript/wiki/TE_DECALHIGH)</div> | <div align="center">[TE_WORLDDECAL](/wootguy/SC_AngelScript/wiki/TE_WORLDDECAL)</div> |
| <div align="center">[TE_WORLDDECALHIGH](/wootguy/SC_AngelScript/wiki/TE_WORLDDECALHIGH)</div> | <div align="center">[TE_BSPDECAL](/wootguy/SC_AngelScript/wiki/TE_BSPDECAL)</div> |

# [](#miscellaneous)Miscellaneous:

[TE_TEXTMESSAGE](/wootguy/SC_AngelScript/wiki/TE_TEXTMESSAGE)

# [](#engine-pallete-1)Engine pallete #1

*   used with [TE_PARTICLEBURST](/wootguy/SC_AngelScript/wiki/TE_PARTICLEBURST), [TE_BLOOD](/wootguy/SC_AngelScript/wiki/TE_BLOOD), [TE_BLOODSTREAM](/wootguy/SC_AngelScript/wiki/TE_BLOODSTREAM), and [TE_BLOODSPRITE](/wootguy/SC_AngelScript/wiki/TE_BLOODSPRITE)

![](image/engine_palette_1.png)

# [](#engine-pallete-2)Engine pallete #2

*   used with [TE_STREAK_SPLASH](/wootguy/SC_AngelScript/wiki/TE_STREAK_SPLASH) and [TE_USERTRACER](/wootguy/SC_AngelScript/wiki/TE_USERTRACER)
*   **Note: Indexes greater than 11 are undefined, so will get a random-ish color (unique per game version)**

![](image/engine_palette_2.png)