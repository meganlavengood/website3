# Analyzing Musical Instruments as Music Theory

Megan L. Lavengood<br/>
Associate Prof., George Mason University · Sept. 30, 2026

Note: Let's start with Lizzo.

--

<!-- .slide: data-background-video="media/lizzo.mp4" data-background-size="contain" data-background-color="black" -->

Note: Predictably, Lizzo's performances generated public discourse about genre, institutions, history, and propriety. What draws these threads together in the story is a musical instrument.

---

## The Study of Musical Instruments

**Organology**: traditionally, the study of instruments as objects classified by sound production and construction

![](img/organology.jpg)

Note: Organology traditionally refers to the study of instruments as objects to be classified. This work still goes on and is important. But in the past decade or two, musical instruments have been studied from many more angles, including social and cultural angles, as well as music-analytical ones.

--

## The Study of Musical Instruments

**Affordances**: "possibilities for action by a particular agent" (De Souza 2017, 12)

Useful for research questions like:

- What can you do with an instrument?
- What can't you do?
- How have musicians found creative ways to push the practical and conceptual boundaries of their instruments?
- How do musical instruments shape the development of new musical techniques?

Related concepts: actor-network theory, embodiment, performance analysis

Note: Affordances first introduced by James J. Gibson but popular now in musicology for studying instruments. Jonathan De Souza (2017) neatly summarizes affordances as "possibilities for action by a particular agent," underlining the reciprocity between instrument and player.

--

## The Study of Musical Instruments

> "Many, in fact most, physical possibilities are excluded [when playing the cello], such as standing up, leg motion of any kind, waving the arms in the air, vocalization, and so on. A certain basic position is mandated."

— Elisabeth Le Guin (2006, 17)

--

## The Study of Musical Instruments

Implications for music theory:

- Draws attention to the role of instruments in making and understanding music
- Music theory is usually keyboard-based; what does music theory look like from other instruments' perspectives—guitar, violin, voice, percussion?

Note: Music theorists have found affordances and embodiment attractive. As a field, music theory has long been dominated by the study of harmony and the keyboard. Jonathan de Souza's (2017) award-winning book _Music at Hand_ demonstrates a broader approach, analyzing music from the perspective of several instruments including piano, guitar, harmonica, valveless horns, and MIDI interfaces.

---

## Talk Outline

1. YM2612 (Sega Genesis)
2. Roland TR-909 drum machine
3. Angine de Poitrine

Note: Today, I want to show you how affordances can impact music analysis, using three case studies. The first two are drawn from some older work of mine, while the last one is new.

---

## Sega Genesis

Released in 1988

![Sega Genesis console](img/sega-genesis.png)

Note: Graphics and sound were superior; the 16-bit Genesis was a clear threat to competitors.

--

## Sega Genesis

**Sound chips:**

- 6 FM synthesis channels (Yamaha YM2612)
- 3 square wave channels (Texas Instruments SN76489 PSG)
- 1 noise channel

<div class="container">
<div class="col"><img src="img/ym2612-chip.png" alt="YM2612 chip"></div>
<div class="col"><img src="img/psg-chip.png" alt="PSG chip"></div>
</div>

Note: These are the "instruments" of the Sega Genesis.

--

## Sega Genesis

### Affordances

| **Opportunities**                                                        | **Limitations**                                   |
| ------------------------------------------------------------------------ | ------------------------------------------------- |
| Very precise timing and intonation                                       | 10 monophonic channels, shared with sound effects |
| Unlimited dexterity/stamina:<br/>can play very fast for a very long time | No digital signal processing<br>(reverb, etc.)    |
|                                                                          | Limited timbres, only very rudimentary sampling   |

--

<!-- .slide: data-background-video="media/icz-playthrough.mp4" data-background-size="contain" data-background-color="black" -->

### Ice Cap Zone <!-- .element: style="color:white;" -->

Note: Let's listen to how this all comes together in Ice Cap Zone.

--

## Sega Genesis

### Ice Cap Zone channel usage by section <!-- .element: class="r-fit-text" -->

<iframe src="tables/channel-usage.html" style="width:100%;height:340px;border:none;background:transparent;"></iframe>

--

## Sega Genesis

Synth lead (melody instrument) is composed of:

- YM2612 channel 2
- PSG channel 1
- PSG channel 2

--

### Combined leads

![Combined leads notation](img/combined-leads.png)

<audio src="media/combined-leads.wav" controls></audio>

Note: But what's this! It sounds like reverb—but without DSP!

--

### PSG channel 1

![PSG channel 1 notation](img/psg-1.png)

<audio src="media/psg-1.wav" controls></audio>

Note: The PSG chip generates square waves, which feature only odd-numbered harmonics. The lack of even-numbered harmonics means the timbre is somewhat hollow—slightly clarinet-like.

--

### PSG channel 2

![PSG channel 2 notation](img/psg-2.png)

<audio src="media/psg-2.wav" controls></audio>

Note: PSG channel 2 exactly duplicates PSG channel 1, except channel 2 is one beat behind channel 1, and also about 8 to 10 cents flatter.

--

### YM2612 channel 2

![YM2612 channel 2 notation](img/ym2612-2.png)

<audio src="media/ym2612-2.wav" controls></audio>

--

### Combined leads

![Combined leads notation](img/combined-leads.png)

<audio src="media/combined-leads.wav" controls></audio>

--

## Sega Genesis

### Affordances at work

Creative use of combined channels overcomes timbre limitations…

<table>
<thead>
<tr>
<th><strong>Opportunities</strong></th>
<th><strong>Limitations</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td class="highlight-cell">Very precise timing and intonation</td>
<td>10 monophonic channels, shared with sound effects</td>
</tr>
<tr>
<td>Unlimited dexterity/stamina:<br/>can play very fast for a very long time</td>
<td class="highlight-cell">No digital signal processing<br>(reverb, etc.)</td>
</tr>
<tr>
<td></td>
<td>Limited timbres, only very rudimentary sampling</td>
</tr>
</tbody>
</table>

…though at the cost of losing some polyphony options.

--

## Sega Genesis

### Affordances at work

Composers' negotiation of affordances could indicate priorities or values, e.g.:

- YM channels 3–5 are sometimes used for sound effects that replace the musical content
- Even though YM channel 2 is essentially duplicated by PSG channels, this channel is never sacrificed

--

## Affordances in Video Game Music

Early video game consoles have concrete technological limitations that composers had to work within.

Examining the compositions through this lens reveals something about compositional process and creativity.

---

## Roland TR-909

**About:**

- Released in 1983 as a successor to the TR-808
- Combination of analog and digital synthesis
- Allows step programming (out-of-time) and tap programming (live)
- Each instrument has its own audio out (multi out)

--

![Roland TR-909](img/tr909-photo.png)

--

## Roland TR-909: Affordances

--

## Roland TR-909

### Jeff Mills

- Born 1963
- Detroit techno DJ/producer
- TR-909 is one of his main pieces of equipment
- Extremely accomplished and well-known techno artist

--

## Roland TR-909

### Jeff Mills, _Exhibitionist 2_, Mix 3: TR-909 Workout

![Jeff Mills performing](img/mills-screenshot.png)

Note: Jeff Mills released videos of himself at work, a documentary-type video. Part of Exhibitionist 2 were improvised "workouts" where Mills created songs on the fly. The workout really defies conventional expectations for performance on a drum machine.

--

## Roland TR-909

> "[With the TR-909, you can] really play the machine, not just program it. … You can manipulate it as if you're playing a sample, and if you're really good, almost as if you're a live drummer playing a drum kit. … If you know this machine well enough, you could really create that feel or effect that you are playing a real drum set."

— Jeff Mills, interview with Roland

--

<!-- .slide: data-background-video="media/mills-exhibitionist.mp4" data-background-size="contain" data-background-color="black" -->

Note: What is interesting here is: how can Jeff Mills create a full-textured, engaging musical performance using nothing but a drum machine? Three things are being exploited: (1) independent volume control per track, (2) tap mode rhythm entry, (3) timbral dynamism via the snare knobs.

--

## Roland TR-909: Affordances

- **Tap mode** rhythm entry
- **Individual volume controls** per track: Mills enters rhythms silently, then reveals them by turning up the volume—creating audience anticipation
- **Timbral dynamism via snare knobs**: the snare has "tone" and "snappy" knobs that give it a wide variety of timbral profiles, enabling a kind of melody through timbre

--

### Snare: "snappy" knob

![Snappy knob progression](img/snappy-progression.png)

<audio src="media/snare-snappy.wav" controls></audio>

Note: On the left is the snappy knob turned all the way down—a pure sound with a distinct tone. As the knob is turned up, we get more and more noise, representing the buzzing of snares.

--

### Snare: "tone" knob

![Tone knob progression](img/tone-progression.png)

<audio src="media/snare-snappy.wav" controls></audio>

Note: The tone knob controls how long the snare-buzzing effect lasts. At 135 bpm, a sixteenth note lasts 111ms. Via the tone knob, the snare can last 113–304ms, bleeding over into subsequent sixteenth notes—transforming crisp rapid-fire into a wet wash of noise.

--

## Affordances in Drum Machines

Drum machines force users into certain divisions of time and certain timbres.

But a skilled user–composer can achieve a surprising amount of variety and drama even with this relatively limited palette.

---

## Angine de Poitrine

**About:**

- Quebecois musical duo
- YouTube video went viral in early 2026

Note: In many ways, their sound is familiar, even traditional: guitar distortion, comfortable backbeat-based grooves. What took the band viral was not a hit single, but a YouTube video—a format in which their peculiar affordances are on full display.

--

<!-- .slide: data-background-video="media/fabienk.mp4" data-background-size="contain" data-background-color="black" -->

--

![Angine de Poitrine performing](img/adp-full.png)

Note: Angine de Poitrine is a case study in affordances, both musical and non-musical. Visuals: everything covered in polka-dots, even the drum set draped in a sheet. Anonymity, difficulty seeing.

--

![Khn's double-neck guitar](img/khn-guitar.png)

Note: Guitar: double-necked, allows guitarist to quickly swap instruments during the songs. Microtonal! 24tet. More pitches, though not limitless. Extra frets and weight also make the instrument more difficult to play.

--

![Looping setup](img/adp-looping.png)

Note: Similar to the 909 workout, full texture is enabled through looping, which the guitarist controls with his feet. The bare feet probably help compensate for reduced vision from the mask.

--

## Angine de Poitrine

### Performance-based affordances

--

## Angine de Poitrine

### Rig-based affordances

--

### Khn de Poitrine's "rig"

![Khn de Poitrine's rig](img/khn-rig.jpg)

Source: Ottavioli (2026)

--

## Angine de Poitrine

### Loop-based affordances

Loop pedals allow performers to record and loop clips of their playing; multiple loops get layered to assemble complex textures.

But compositions are then tethered to the looping patterns.

Angine de Poitrine creates interesting songs within the loops through **metric recontextualization**, enabled through their use of odd/mixed meters and their live drumming.

--

## Loop-based affordances in "Fabienk"

<audio src="media/fabienk-intro.wav" controls></audio>

Note: This is in 7. Listen and find what you think is the downbeat. When I signal, start clapping on the downbeat.

--

## Loop-based affordances in "Fabienk"

![Fabienk opening section notation](img/fabienk-notation-1.png)

<audio src="media/fabienk-intro.wav" controls></audio>

Note: MuseScore 4 doesn't have a nice graphic-export tool the way 3 did, so I've been reduced to taking screenshots.

--

## Loop-based affordances in "Fabienk"

![Fabienk second section notation](img/fabienk-notation-2.png)

<audio src="media/fabienk-2.wav" controls></audio>

Note: Ok but what happens next? High B now on beat 2 (upbeat in 7/4); backbeat pattern shifts.

--

## Loop-based affordances in "Fabienk"

![Fabienk transition section notation](img/fabienk-notation-3.png)

<audio src="media/fabienk-to-4.wav" controls></audio>

--

## Loop-based affordances in "Fabienk"

![Fabienk ending notation](img/fabienk-notation-4.png)

<audio src="media/fabienk-end.wav" controls></audio>

Note: The riff from earlier in the song gets reused at the end in a totally new tonal context: instead of doing this E-major-ish microtonal thing, we get a mostly E-minor-ish harmonization at the end. Studying affordances highlights how the constraints matter just as much as the opportunities in shaping the song.

--

<!-- .slide: data-background-video="media/mata.mp4" data-background-size="contain" data-background-color="black" -->

--

## Loop-based affordances in "Mata Zyklek"

Opening sounds like 4

<audio src="media/mata-intro.wav" controls></audio>

--

## Loop-based affordances in "Mata Zyklek"

![Mata Zyklek notation 1](img/mata-notation-1.png)

<audio src="media/mata-intro-2.wav" controls></audio>

--

## Loop-based affordances in "Mata Zyklek"

![Mata Zyklek notation 2](img/mata-notation-2.png)

<audio src="media/mata-intro-3.wav" controls></audio>

---

## The Study of Musical Instruments

Implications for music theory:

- Draws attention to the role of instruments in making and understanding music
- Music theory is usually keyboard-based; what does music theory look like from other instruments' perspectives—guitar, violin, voice, percussion?

Note: Returning to a slide from the beginning, I hope to have demonstrated the value of considering musical instruments as a central part of the analytical process. Instruments crystallize all these issues into a tantalizing point of focus for scholarship. Focusing on musical instruments complicates genius narratives by drawing attention to the role our instruments play in the creative process.

--

## Thanks

[megan@meganlavengood.com](mailto:megan@meganlavengood.com)

![Family seeing ADP in Montreal](img/family-photo.jpg)

![Bibliography](img/bibliography.png)
