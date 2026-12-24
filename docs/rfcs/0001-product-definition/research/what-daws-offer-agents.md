# What current DAWs offer agents

Checked on 23 December 2026 for [issue 6](https://github.com/joaoprocopio/clave/issues/6).

## Conclusion

An agent can already build and mix a session in every main DAW, but none of the five vendors documents a way for an outside agent to do the whole job. REAPER comes closest, because its scripting API covers editing, rendering, loudness, and undo. Logic Pro and FL Studio now ship their own assistants, and neither documents access for other agents.

The five share gaps in checking the sound, attributing changes, and handling simultaneous edits. Open-source DAWs already close part of them: Ardour, AI DAW, and MAGDA each documents a built-in Model Context Protocol (MCP) server.

In this file, "documented" means that the vendor's own pages or API source say it, and "claimed" means that a README, forum post, or press report does. "Not found" means that the sources read here do not mention it, which does not prove that it is absent. This research ran none of the software.

## Comparison

| DAW | Vendor's own agent | Interface for outside agents | Render and measure | Undo |
| --- | --- | --- | --- | --- |
| Ableton Live 12.4 | Not found | Max for Live, plus Extensions in beta | Pre-effects track audio in beta | Yes |
| REAPER 7.86 | Not found | ReaScript | Yes | Yes, in named blocks |
| Bitwig Studio 6.1 | Not found | Controller API | Not found in the API | Yes |
| Logic Pro 13 | Assistant, beta | Not found | Not found | Not found for the assistant |
| FL Studio 2026 | Gopher, experimental | MIDI and piano roll scripts | Not found in the API | Yes, without documented grouping |

## Each DAW

### Ableton Live

- **Read and change**: the Live Object Model reads and edits [notes](https://docs.cycling74.com/apiref/lom/clip/), creates [Arrangement clips](https://docs.cycling74.com/apiref/lom/track/), and calls [undo](https://docs.cycling74.com/apiref/lom/song/) (documented). Extensions, a JavaScript API, can [read an entire Set and rewrite it](https://www.ableton.com/en/live/extensions/) (documented).
- **Blocks**: Extensions need [Live 12 Suite Beta, and each run starts on a trigger, does one task, and stops](https://www.ableton.com/en/blog/introducing-extensions-sdk). Their one render call found, [`renderPreFxAudio`](https://www.ableton.com/en/release-notes/live-12-beta/), leaves out the effects.
- **Bridges**: Producer Pal edits clips, devices, and automation, but [cannot listen to or analyze audio, or read back Arrangement automation points](https://producer-pal.org/features/limitations) (claimed).
- **Next version**: Live 13 is in beta and [due in early 2027](https://www.ableton.com/en/live/). Its product page lists no agent.

### REAPER

- **Read and change**: ReaScript calls [any REAPER action and most of the extension API](https://www.reaper.fm/sdk/reascript/reascript.php). It reads and writes track state as text, groups edits in undo blocks, configures renders, and returns [loudness statistics](https://www.reaper.fm/sdk/reascript/reascripthelp.html) (documented).
- **Blocks**: a script runs inside REAPER, so each outside agent needs a bridge. Direct sample access is [pre-effects](https://www.reaper.fm/sdk/reascript/reascripthelp.html), so checking the final sound takes a render (documented).
- **Bridges**: Reaper Daemon wraps each change in an undo block and [compares a track's audio before and after it](https://github.com/wretcher207/reaper-daemon), once the user allows audio capture (claimed).

### Bitwig Studio

- **Read and change**: the controller API covers tracks, devices, mixing, launcher clips, notes, and undo, and can trigger the application's own actions. This comes from the [version 26 source](https://maven.bitwig.com/com/bitwig/extension-api/26/extension-api-26-sources.jar), which matches the [6.2 beta](https://downloads.bitwig.com/6.2%20Beta%201/Release-Notes-6.2-Beta-1.html) (documented).
- **Blocks**: in that source, the arranger clip object follows the person's selection. No method that creates an arranger clip at a position, and no render or export method, was found there.
- **Bridges**: daw-mcp leaves out [the arrangement, audio clips, automation, and mixing](https://github.com/ptaczek/daw-mcp) (claimed). bitwig-mcp claims [arranger edits and offline renders](https://glama.ai/mcp/servers/cret8t2n74) by also using Bitwig's internal model. Its notes warn that [internal names change between versions and that some calls crash Bitwig](https://raw.githubusercontent.com/LogicCuteGuy/bitwig-mcp/main/docs/internals.md).

### Logic Pro

- **Read and change**: Apple's examples for the assistant include [adding tracks and plug-ins, moving regions, adding drum steps, and setting pan](https://support.apple.com/en-us/109503) (documented). A reviewer found it [slow, generic, and prone to redirecting requests to Help](https://cdm.link/logic-pro-13-touch-and-intelligence/).
- **Blocks**: the assistant requires [a Creator Studio subscription, Apple silicon, macOS 27, and English, and usage limits may apply](https://support.apple.com/en-us/109503) (documented). No document found says that it hears the mix, exports audio, or undoes its own steps.
- **Bridges**: one README says that Logic [exposes no programmatic API](https://github.com/koltyj/logic-pro-mcp), so bridges operate the interface through macOS accessibility and control-surface protocols. Another tested [17 of its 151 operations on Logic 13](https://github.com/MongLong0214/logic-pro-mcp) and does not support bouncing (claimed).

### FL Studio

- **Read and change**: Gopher can inspect the project, set mixer and plugin parameters, add plugins, fill the step sequencer, and [write and run piano roll scripts](https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/gopher/gopher_control.htm). It asks for approval first (documented).
- **Blocks**: the manual calls its list the [complete control Gopher currently has](https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/gopher/gopher_control.htm). Clip arrangement, rendering, listening, and undo are not on it. The [MIDI scripting reference](https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/midi_scripting.htm) has undo functions, but a developer reports [no way to group a batch into one step](https://forum.image-line.com/viewtopic.php?p=2075100) (claimed).
- **Bridges**: one README says the API [cannot load a plugin or an audio file, or render](https://github.com/rosasynthesiz/flstudio-mcp) (claimed). Another says Gopher uses a [built-in MCP server](https://github.com/sadoway7/flaik). That claim comes from reverse engineering, and Image-Line's documents do not confirm it.

## Project files

An open file format would let an agent edit a project without the DAW. Bitwig's DAWproject is a [stable, open exchange format](https://github.com/bitwig/dawproject), but its authors exclude use as a native format, and Live, REAPER, Logic Pro, and FL Studio are not on its support list. FL Studio's `.flp` is a binary format that a community project [had to reverse-engineer](https://pyflp.readthedocs.io/en/latest/guides/reversing.html). REAPER's `.rpp` is widely reported to be plain text, and Live's `.als` to be compressed XML. This research confirmed neither with the vendor, and found no specification for Logic projects.

## DAWs with an agent built in

- **MAGDA** (GPL v3, first released in 2026, now [1.0.0-beta.4](https://github.com/Conceptual-Machines/magda-core/releases)) has a built-in chat and an [MCP server that starts each client read-only](https://raw.githubusercontent.com/Conceptual-Machines/magda-core/main/docs/remote-api-mcp.md). Its [API contract](https://raw.githubusercontent.com/Conceptual-Machines/magda-core/main/docs/architecture/remote-api-contract.md) records who made each undo step, refuses writes to a control that the person is holding, renders and measures audio, and lets an agent propose a change for approval. The contract is on the main branch, and this research did not check which parts are in the beta.
- **AI DAW** (Apache-2.0) is the closest match to clave's own description. Its [README](https://github.com/heshengtao/ai-daw) calls it an AI-native desktop music studio that any AI harness can drive through a bundled skill. It claims a built-in MCP server, a command-line client, edits that appear live, undo steps attributed to the agent, WAV export, and loudness and spectrum analysis. It also claims VST3, CLAP, and Audio Units hosting. On the date of this check, the README offered no pre-built binaries, so people build it from source.
- **Ardour** (open source, not marketed as AI-native) ships an [opt-in, experimental MCP server](https://ardour.org/news/9.5.html). It covers [tracks, plugins, regions, MIDI, and undo](https://manual.ardour.org/using-control-surfaces/mcp-http/). Its listed tool areas do not include audio export, loudness, or automation (documented).
- **Suno Studio 2.0** (commercial) has a chat that [generates and edits clips](https://help.suno.com/en/articles/13670529) and can [undo prompt edits](https://suno.com/release-notes/studio-updates-sept26). It does not host VST or Audio Units plugins (documented).
- **Splice Create** (commercial, Mac beta) has an agent that [arranges and analyzes audio but cannot use third-party plugins](https://www.musicradar.com/music-tech/splices-new-ai-daw-feels-like-a-cheat-code-for-music-production-but-it-left-us-with-one-big-question) (claimed).

## Gaps that the five DAWs share

1. **No vendor-supported entry point for any agent.** Scripting APIs exist, but outside agents depend on community bridges. The two vendor assistants document no outside access.
2. **Checking the finished sound is rarely possible.** Only REAPER documents a scripted render with measurements.
3. **Partial reach.** Each DAW leaves out something, such as arranger clips, automation, or a plugin's private state.
4. **Undo without an author.** Four DAWs document scripted undo, but no source found shows a history that separates the agent's steps from the person's.
5. **No stated rule for simultaneous edits.** No source found says what happens when a person and an agent change the same thing.

Gaps 4 and 5 are absences in the sources, not tested behaviour. MAGDA's documents address every gap except the third, because its API excludes native plugin state.
