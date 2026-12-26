# clave

The words that clave uses for its product, for the people who use it, and for the agents that play it.

## Language

**Agent**:
A program outside clave that a person chooses and connects, and that works on projects for that person. clave has no agent of its own.
_Avoid_: Assistant, copilot, bot

**Agent-native**:
Built so that any agent can work on a project the way a coding agent works on a codebase: read all of it, change any part of it, and check the result. Everything a person can do in the window is open to the agent, and clave itself contains no AI.
_Avoid_: AI-native, AI-powered

**Project**:
Where a person keeps all the material of a song, from the first idea to the finished song. A project is made for one song, and clave lets a person keep several songs in it.
_Avoid_: Song, session, set, production, work

**Arrangement**:
One layout of a song in time, exported on its own, such as a long beat for a singer or the finished song. All the arrangements of a project share its sounds and its mix, so a better kick is better in every arrangement.
_Avoid_: Version, timeline, cut, sequence, edit

**Track**:
Everything about one sound of a song in one place, such as the kick or the vocals: the sound itself, its clips, its volume, and its effects. MIDI clips and audio clips can sit on the same track. The whole piece of music is a song, never a track.
_Avoid_: Channel, instrument, part, lane, voice

**Clip**:
A stretch of MIDI or of audio on a track, such as a four-bar kick beat or a recorded verse. A clip belongs to the project, and an arrangement says where it plays. A change to a clip is heard everywhere it plays, and a person who wants one place to differ separates that place into a new clip.
_Avoid_: Pattern, loop, phrase, region, take

**Section**:
A named stretch of an arrangement with a start and an end, such as an intro, a verse, or a chorus. It covers every track, so moving, repeating, or cutting a section does the same to everything that plays in it. An arrangement can have no sections.
_Avoid_: Part, marker, region, block, scene

**Group**:
Several tracks kept together, with a volume and effects of their own, such as the kick, the snare, and the hat that make up the drums. A track is in one group at most, and all of its sound passes through that group.
_Avoid_: Stack, folder, submix, kit

**Bus**:
A place that several tracks or groups send some of their sound to, each in its own amount, to share effects such as one reverb. The track still plays as before, and it can send to many buses.
_Avoid_: Return, aux, send, shared effect, channel

**Main**:
The last place that all the sound of a project passes through before export, with a volume and effects for the whole song.
_Avoid_: Master, output, stereo out, mix bus, final

**Instrument**:
What turns the notes of a MIDI clip into sound, such as a piano or a recorded kick. An audio clip is already sound, so it plays without an instrument.
_Avoid_: Generator, sound, synth, sampler, plugin

**Effect**:
What changes a sound that already exists, such as a reverb, a compressor, or an equalizer. An effect sits on a track, a group, a bus, or the main.
_Avoid_: FX, processor, insert, device, filter

**Automation**:
A setting that changes along an arrangement, such as a piano that gets quieter in the verse and returns in the chorus. It belongs to the arrangement, so it moves with the section it is in.
_Avoid_: Envelope, curve, modulation, ramp, movement

**Reference**:
A finished song, usually by someone else, that a person keeps in a project to compare their own song with. It is never part of an export.
_Avoid_: Reference track, target, guide, benchmark, model, example

**Change**:
One thing that a person or an agent did to a project, such as a new clip or a lower volume. clave records every change as it happens, with who made it and an identifier of its own. The record only grows, so taking back a change adds another change.
_Avoid_: Commit, edit, entry, operation, event, step
