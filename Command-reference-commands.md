## Commands

### Area `agent`

#### `agent.approve_client`

**Allow Agent**. Permission: `external`. Contexts: `settings`.

Allows the agent called `client` to connect to the agent server, as answering Allow when it first connects does, and makes it its own token. Its approval and its autonomous mode belong to that token, not to its name: a client that connects with the agent's token isn't asked about again, and one that connects with the server's token is asked each time and is never autonomous, whatever name it gives. The approval is kept for the next start. It changes what agents may do, so only a person can run it, in the Settings window: the agent API refuses it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `client` | string | yes | The agent's name, as it gives it when it connects. |

Result: [`AgentServerState`](Command-reference-types#agentserverstate).

#### `agent.forget_client`

**Forget Agent**. Permission: `edit`. Contexts: `settings`.

Withdraws the approval of the agent called `client`, so the person is asked again the next time it connects. Its sessions end. It changes what agents may do, so only a person can run it, in the Settings window: the agent API refuses it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `client` | string | yes | The agent's name, as it gives it when it connects. |

Result: [`AgentServerState`](Command-reference-types#agentserverstate).

#### `agent.new_client_token`

**New Agent Token**. Permission: `external`. Contexts: `settings`.

Replaces the own token of the allowed agent called `client` with a new random one, so a client configured with the old one can no longer speak for that agent until it's given the new one: requests carrying the old one are refused. Use it if the agent's token may have leaked. It changes what agents may do, so only a person can run it, in the Settings window: the agent API refuses it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `client` | string | yes | The agent's name, as it gives it when it connects. |

Result: [`AgentServerState`](Command-reference-types#agentserverstate).

#### `agent.new_token`

**New Token**. Permission: `external`. Contexts: `settings`.

Replaces the agent server's token with a new random one, so agents configured with the old token can no longer connect until they're given the new one, which the Settings window shows. Use it if the token may have leaked. It changes what agents may do, so only a person can run it, in the Settings window: the agent API refuses it.

Default keys: none.

Arguments: none (send `{}`).

Result: [`AgentServerState`](Command-reference-types#agentserverstate).

#### `agent.set_autonomous`

**Autonomous**. Permission: `external`. Contexts: `settings`.

Switches autonomous mode for the allowed agent called `client`. With it on, the agent runs destructive commands (deleting, discarding, overwriting, or placing clips over others) and external ones (files outside the project, devices, other applications) without asking the person first; with it off, as it starts, each one waits for the person's confirmation. It applies only to requests that carry the agent's own token. It changes what agents may do, so only a person can run it, in the Settings window: the agent API refuses it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `client` | string | yes | The agent's name, as it gives it when it connects. |
| `on` | boolean | yes | Whether it runs destructive and external commands without asking. |

Result: [`AgentServerState`](Command-reference-types#agentserverstate).

#### `agent.set_server`

**Agent Server**. Permission: `external`. Contexts: `settings`.

Switches the agent server on or off, or moves it to another port. While it's on, agent clients on this computer reach the agent API over Streamable HTTP at `http://127.0.0.1:<port>/mcp`, each request carrying a token as a bearer token: an allowed agent's own token, or the server's token, with which a client is asked about each time it connects. Requests from web pages are refused. Switching it on the first time makes the server's token. The setting is kept for the next start. It changes what agents may do, so only a person can run it, in the Settings window: the agent API refuses it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | Whether the server runs. |
| `port` | integer or null | no | The port to listen on, from 1024 to 65535. |

Result: [`AgentServerState`](Command-reference-types#agentserverstate).

### Area `app`

#### `app.about`

**About Beatlayer**. Permission: `read`. Contexts: `global`.

Shows Beatlayer's version, licence, and credits in a window. Changes nothing.

Default keys: none.

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `app.hide`

**Hide Beatlayer**. Permission: `read`. Contexts: `global`.

Hides Beatlayer's windows on macOS, as the application menu's Hide item does. Nothing else changes, and audio keeps running.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-FILE-006 | `Cmd+H` | none | `global` | Hide the application | runs it |

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `app.quit`

**Quit Beatlayer**. Permission: `destructive`. Contexts: `global`.

Quits Beatlayer. Unsaved changes are lost unless the person saves them when asked.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-FILE-005 | `Cmd+Q` | `Ctrl+Q` | `global` | Quit the application | runs it |

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `app.settings`

**Settings...**. Permission: `read`. Contexts: `global`.

Opens the Settings window on `page`, or on the page shown last. Changes no setting.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-VIEW-019 | `Cmd+Comma` | `Ctrl+Comma` | `global` | Open the Settings window | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | [`SettingsPage`](Command-reference-types#settingspage) or null | no | The page to show, or nothing for the page shown last. |

Result: nothing (`null`).

### Area `arrangement`

#### `arrangement.automation_arm`

**Automation Arm**. Permission: `read`. Contexts: `global`, `arrangement`.

Switches Automation Arm, the Control Bar's button beside Arrangement Record: while it's on and the transport records, moving a control (a track's volume, pan, mute, or send, or a device's parameter) writes its values into that parameter's envelope at the playback position, replacing what was there over the range written, and the envelope resumes where the control is released. The whole recording is one undo step, made when recording stops. Changes only the view until then.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | On or off. Left out, the switch toggles. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.automation_mode`

**Automation Mode**. Permission: `read`. Contexts: `global`, `arrangement`.

Switches Automation Mode: while it's on, every track shows an automation lane under its lane, with the device and parameter choosers that pick the parameter it shows, and its envelope is drawn and edited there. A (the View menu item and the button above the track headers) does the same. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ENV-001 | `A` | `A` | `arrangement` | Show or hide automation lanes (Automation Mode) | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | On or off. Left out, the switch toggles. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.consolidate`

**Consolidate**. Permission: `destructive`. Contexts: `arrangement`.

Joins the material in a range on each selected track into one new clip per track, replacing the clips it covers: the time selection, or the span of the selected clips (`clips`, or `tracks` with `start` and `end`). Clips the range's edges cross are split there first and the parts inside replaced; a track with no clip in the range gets nothing, and the new clips are selected. On an audio track the new clip plays a file rendered offline from what the clips played over the range, before the track's devices and mixer, normalised with the clip gain making up for it, mono when its channels are equal; on a MIDI track it holds every note the range played, with each repetition of a looped clip written out, and the source clips' clip envelopes. Cmd-J (Ctrl-J) and Edit ▸ Consolidate run it on the selection. It's destructive, since it deletes the clips it replaces, so an agent asks first.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-002 | `Cmd+J` | `Ctrl+J` | `arrangement` | Consolidate the selection into one clip | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clips` | array or null | no | Whole clips to act on. Give either `clips` or a span of time, not both. |
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends, after `start`. Left out, the time selection's end. |
| `lanes` | array or null | no | The lanes a span of time covers, each a track's own lane or one of its take lanes (the comping spec, R27). Left out, the lanes of the time selection, or `tracks`' own lanes. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start. |
| `tracks` | array or null | no | The tracks a span of time covers. Left out, the selected tracks. |

Result: [`ConsolidateResult`](Command-reference-types#consolidateresult).

#### `arrangement.consolidate_to_scene`

**Consolidate Time to New Scene**. Permission: `edit`. Contexts: `arrangement`.

Consolidates a span of the Arrangement into a new Session scene, leaving the Arrangement as it was: a new scene is inserted directly after `scene` (left out, the scene the Session View has selected, or the last one), and each track the span covers that holds a clip in it gets one new clip in that track's slot of the new scene, made as Consolidate makes it. `tracks`, `start`, and `end` give the span (left out, the time selection). The result's `scene` is the new scene.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends, after `start`. Left out, the time selection's end. |
| `scene` | [`SceneId`](Command-reference-types#sceneid) or null | no | The scene to insert the new one after. Left out, the scene the Session View has selected, or the last scene. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start. |
| `tracks` | array or null | no | The tracks a span of time covers. Left out, the selected tracks. |

Result: [`ConsolidateSceneResult`](Command-reference-types#consolidatesceneresult).

#### `arrangement.copy`

**Copy**. Permission: `read`. Contexts: `arrangement`.

Copies clips (`clips`, or the selected clips), or the material in a span of time on tracks, to the Arrangement's clipboard with the tracks they're on, for `arrangement.paste`. Cmd-C (Ctrl-C) runs this on the selection. The clipboard isn't part of the set, and copying changes nothing in it.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-002 | `Cmd+C` | `Ctrl+C` | `global` | Copy | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clips` | array or null | no | Whole clips to act on. Give either `clips` or a span of time, not both. |
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends, after `start`. Left out, the time selection's end. |
| `lanes` | array or null | no | The lanes a span of time covers, each a track's own lane or one of its take lanes (the comping spec, R27). Left out, the lanes of the time selection, or `tracks`' own lanes. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start. |
| `tracks` | array or null | no | The tracks a span of time covers. Left out, the selected tracks. |

Result: [`ClipboardState`](Command-reference-types#clipboardstate).

#### `arrangement.copy_time`

**Copy Time**. Permission: `read`. Contexts: `arrangement`.

Copies the time selection (or `start` to `end`) from every track, whichever tracks are selected, to the clipboard in place of what it held: each track's clips and parts of clips on its main lane and take lanes, each track's envelopes over the span, the tempo over it, the time-signature markers and locators inside it, and its length. Cmd-Shift-C (Ctrl-Shift-C) runs this, and so does Shift with Copy. The clipboard isn't part of the set, and copying changes nothing in it. The result says what the clipboard holds.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-016 | `Cmd+Shift+C` | `Ctrl+Shift+C` | `arrangement` | Copy time across all tracks | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends, after `start`. Left out, the time selection's end. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start. |

Result: [`TimeClipboardState`](Command-reference-types#timeclipboardstate).

#### `arrangement.create_fade`

**Create Fade**. Permission: `edit`. Contexts: `arrangement`.

Makes fades and crossfades from the Arrangement's selection, as Create Fade (Cmd-Option-F) does, on the selected audio clips (`clips`) or the time selection on its audio tracks (`tracks`, `start`, `end`). With a span of time: a clip whose start the span holds, and not its end, gets a fade-in from its start to the span's end; a clip whose end it holds, and not its start, gets a fade-out from the span's start to its end; two audio clips that meet inside the span get a crossfade over it; a clip the span holds whole, or holds neither edge of, is left as it is. With clips, each boundary where two of them meet gets a 4 ms crossfade, 2 ms each side, whatever the Create Fades on Clip Edges setting. Each fade is kept within its clip's limits, so a span longer than a clip allows makes the longest fade there is. One undo step, named Create Fade or Create Crossfade. Refused where the selection gives no fade. Read the result back from the clips' `data` with the query tool: `fade_in`, `fade_out`, their curves, `fade_in_before` and `fade_out_after`.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-008 | `Cmd+Option+F` | `Ctrl+Alt+F` | `arrangement` | Create a fade or crossfade from the selection | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clips` | array or null | no | Whole clips to act on. Give either `clips` or a span of time, not both. |
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends, after `start`. Left out, the time selection's end. |
| `lanes` | array or null | no | The lanes a span of time covers, each a track's own lane or one of its take lanes (the comping spec, R27). Left out, the lanes of the time selection, or `tracks`' own lanes. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start. |
| `tracks` | array or null | no | The tracks a span of time covers. Left out, the selected tracks. |

Result: [`EditResult`](Command-reference-types#editresult).

#### `arrangement.cut`

**Cut**. Permission: `destructive`. Contexts: `arrangement`.

Copies clips or the material in a span of time to the clipboard, as `arrangement.copy` does, then deletes it, as `arrangement.delete` does. Cmd-X (Ctrl-X) runs this on the selection. Because it removes the person's work, an agent asks first.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-001 | `Cmd+X` | `Ctrl+X` | `global` | Cut | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clips` | array or null | no | Whole clips to act on. Give either `clips` or a span of time, not both. |
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends, after `start`. Left out, the time selection's end. |
| `lanes` | array or null | no | The lanes a span of time covers, each a track's own lane or one of its take lanes (the comping spec, R27). Left out, the lanes of the time selection, or `tracks`' own lanes. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start. |
| `tracks` | array or null | no | The tracks a span of time covers. Left out, the selected tracks. |

Result: [`EditResult`](Command-reference-types#editresult).

#### `arrangement.cut_time`

**Cut Time**. Permission: `destructive`. Contexts: `arrangement`.

Copies the time selection (or `start` to `end`) from every track to the clipboard, as `arrangement.copy_time` does, then deletes it, as `arrangement.delete_time` does. One undo step, `Cut Time`. Cmd-Shift-X (Ctrl-Shift-X) runs this, and so does Shift with Cut. Because it removes the person's work, an agent asks first.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-015 | `Cmd+Shift+X` | `Ctrl+Shift+X` | `arrangement` | Cut time across all tracks | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends, after `start`. Left out, the time selection's end. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start. |

Result: [`EditResult`](Command-reference-types#editresult).

#### `arrangement.delete`

**Delete**. Permission: `destructive`. Contexts: `arrangement`.

Deletes clips (`clips`, or the selected clips), or the material in a span of time on tracks (`tracks`, `start`, `end`, or the time selection on the selected tracks): clips inside the span are deleted and clips that cross its edges are shortened or split, leaving the time empty. Nothing after the span moves. Delete runs this on the Arrangement's selection. Undo restores what it deleted, but because it removes the person's work an agent asks first.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-005 | `Delete` | `Delete` | `global` | Delete | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clips` | array or null | no | Whole clips to act on. Give either `clips` or a span of time, not both. |
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends, after `start`. Left out, the time selection's end. |
| `lanes` | array or null | no | The lanes a span of time covers, each a track's own lane or one of its take lanes (the comping spec, R27). Left out, the lanes of the time selection, or `tracks`' own lanes. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start. |
| `tracks` | array or null | no | The tracks a span of time covers. Left out, the selected tracks. |

Result: [`EditResult`](Command-reference-types#editresult).

#### `arrangement.delete_crossfade`

**Delete Crossfade**. Permission: `edit`. Contexts: `arrangement`.

Ends the crossfade between the two audio clips on a track that meet at `boundary`, leaving neither a fade there. Refused where they have no crossfade. The shell's `arrangement.delete_fades` does what Delete does on a selected fade handle, which with Create Fades on Clip Edges on gives the clips a 4 ms crossfade instead.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |
| `boundary` | [`Ticks`](Command-reference-types#ticks) | yes | Where the earlier clip ends and the later one starts. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `arrangement.delete_fades`

**Delete Fades**. Permission: `edit`. Contexts: `arrangement`.

Deletes the fades and crossfades of audio clips (`clips`, or the selected clips), or only those at one `edge` of each, as Delete does with a fade handle selected. With Create Fades on Clip Edges on, a fade goes back to 4 ms and a crossfade to the 4 ms crossfade of two clips that meet; with it off, fades go, and a crossfade with them, leaving the clips meeting with no fade. One undo step, named Delete Fade or Delete Fades. Cmd-Option-Delete (Ctrl-Alt-Backspace) runs this.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-009 | `Cmd+Option+Delete` | `Ctrl+Alt+Backspace` | `arrangement` | Delete the fades in the selected clips | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clips` | array or null | no | The audio clips. Left out, the selected clips. |
| `edge` | [`Edge`](Command-reference-types#edge) or null | no | Only the fade at this edge of each clip, as Delete does with one fade handle selected. Left out, both edges. |

Result: [`EditResult`](Command-reference-types#editresult).

#### `arrangement.delete_time`

**Delete Time**. Permission: `destructive`. Contexts: `arrangement`.

Removes the time selection (or `start` to `end`) from every track, whichever tracks are selected, so what follows closes up: clips inside it are deleted, a clip across an edge is cut or split there, and everything after it moves earlier. An envelope keeps its shape up to the span's start and from there takes the shape it had from the span's end, stepping between the two values over one tick where they differ; the tempo steps at the span's start. Time-signature markers and locators inside the span are deleted. The insert marker goes to the span's start with no time selected. One undo step, `Delete Time`. Cmd-Shift-Delete (Ctrl-Shift-Delete) runs this, and so does Shift with Delete. Undo restores it, but because it removes the person's work an agent asks first.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-019 | `Cmd+Shift+Delete` | `Ctrl+Shift+Delete` | `arrangement` | Delete time across all tracks | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends, after `start`. Left out, the time selection's end. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start. |

Result: [`EditResult`](Command-reference-types#editresult).

#### `arrangement.duplicate`

**Duplicate**. Permission: `edit`. Contexts: `arrangement`, `take-lanes`.

Places a copy of clips (`clips`, or the selected clips) right after the span they cover, on the same tracks, or a copy of the material in a span of time on tracks right after the span, and selects the copy, so running it again repeats the material. The copy replaces whatever it covers; when that's part of another clip, it's destructive, so an agent asks first. Cmd-D (Ctrl-D) runs this on the Arrangement's selection.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-004 | `Cmd+D` | `Ctrl+D` | `global` | Duplicate | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clips` | array or null | no | Whole clips to act on. Give either `clips` or a span of time, not both. |
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends, after `start`. Left out, the time selection's end. |
| `lanes` | array or null | no | The lanes a span of time covers, each a track's own lane or one of its take lanes (the comping spec, R27). Left out, the lanes of the time selection, or `tracks`' own lanes. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start. |
| `tracks` | array or null | no | The tracks a span of time covers. Left out, the selected tracks. |

Result: [`EditResult`](Command-reference-types#editresult).

#### `arrangement.duplicate_time`

**Duplicate Time**. Permission: `edit`. Contexts: `arrangement`.

Puts a copy of the time selection (or `start` to `end`) from every track straight after it, as `arrangement.copy_time` and `arrangement.paste_time` at its end would, leaving the clipboard as it was. The copy becomes the time selection, so running it again lays down another. One undo step, `Duplicate Time`. Cmd-Shift-D (Ctrl-Shift-D) runs this, and so does Shift with Duplicate.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-018 | `Cmd+Shift+D` | `Ctrl+Shift+D` | `arrangement` | Duplicate time across all tracks | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends, after `start`. Left out, the time selection's end. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start. |

Result: [`EditResult`](Command-reference-types#editresult).

#### `arrangement.fixed_grid`

**Fixed Grid**. Permission: `read`. Contexts: `arrangement`.

Switches the Arrangement's editing grid between fixed, which keeps its spacing (such as 1/16) at any zoom, and zoom-adaptive, which keeps its lines a set distance apart on screen as the view zooms. Each keeps its own setting. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-GRID-006 | `Cmd+5` | `Ctrl+5` | `global` | Switch between a fixed and a zoom-adaptive grid | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | On or off. Left out, the switch toggles. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.focus_title_bar`

**Go to Track Title Bar**. Permission: `read`. Contexts: `arrangement`.

Selects the title bar of the highlighted track (the first selected track, or the top track), as Esc does from a track's controls, so the track-header keys apply. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-034 | `Esc` | `Esc` | `arrangement` | Jump to the highlighted track's title bar | runs it |

Arguments: none (send `{}`).

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.fold_groups`

**Show Grouped Tracks**. Permission: `read`. Contexts: `track-headers`.

Shows (`fold` false) or hides (`fold` true) the tracks inside the selected group tracks, as + and - do with a group's title bar selected. Can't run unless a group track is selected. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-TRACK-008 | `Plus` | `Plus` | `track-headers` | Show the tracks inside a group | fixes `fold` = `false` |
| S-TRACK-009 | `Minus` | `Minus` | `track-headers` | Hide the tracks inside a group | fixes `fold` = `true` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `fold` | boolean | yes | Hide the grouped tracks (true) or show them (false). |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.fold_tracks`

**Fold Track**. Permission: `read`. Contexts: `arrangement`, `track-headers`.

Folds tracks, so each shows only its title row, or unfolds them to their own height; a folded group track also hides the tracks inside it. Acts on `tracks` or the selected tracks; left without `fold`, it toggles. The fold button beside a track's name does the same, and U toggles the selected tracks. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-TRACK-010 | `U` | `U` | `track-headers` | Collapse or expand a group track | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `fold` | boolean or null | no | Fold (true) or unfold (false). Left out, each track toggles, taking the first track's new state. |
| `tracks` | array or null | no | The tracks. Left out, the selected tracks. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.follow`

**Follow**. Permission: `read`. Contexts: `global`, `arrangement`, `sample-editor`.

Switches Follow, the Control Bar's switch: while it's on and the song plays, the Arrangement View turns the page whenever the playhead leaves the view, so the playhead stays in sight. Scrolling sideways by hand, or clicking the beat-time ruler, pauses it until playback starts or stops, or a click lands in the track lanes or the scrub area; `paused` does the same directly. The Sample Editor follows playback on the same switch (Option-Shift-F there too). With no arguments it toggles Follow, which also resumes it. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ZOOM-005 | `Option+Shift+F` | `Alt+Shift+F` | `global` | Scroll the display to follow playback | runs it |
| S-ARR-023 | `Option+Shift+F` | `Ctrl+Shift+F` | `arrangement` | Scroll the display to follow playback | runs it |
| S-SAMPLE-005 | `Option+Shift+F` | `Ctrl+Shift+F` | `sample-editor` | Scroll the display to follow playback | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | Switch Follow on or off. |
| `paused` | boolean or null | no | Pause following (true), as clicking the beat-time ruler does while the song plays, or resume it (false), as clicking the scrub area does, without switching Follow. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.insert_silence`

**Insert Silence**. Permission: `edit`. Contexts: `arrangement`.

Opens as much empty time as the time selection (or `start` to `end`) is long, at its start, on every track, whichever tracks are selected: a clip across that point is split there, and every clip (main lane and take lanes), automation breakpoint, tempo breakpoint, time-signature marker and locator at or after it moves later. Each envelope, the tempo and the signature hold across the new time the value they had at the point. The Session View's slots and the loop brace are left as they are. The new time becomes the time selection. One undo step, `Insert Silence`. Cmd-I (Ctrl-I) runs this with the Arrangement focused. To give the position and length in ticks, use `song.insert_time`.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-014 | `Cmd+I` | `Ctrl+I` | `arrangement` | Insert silence at the insert marker | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends, after `start`. Left out, the time selection's end. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start. |

Result: [`EditResult`](Command-reference-types#editresult).

#### `arrangement.loop_selection`

**Loop Selection**. Permission: `edit`. Contexts: `arrangement`.

Sets the Arrangement's loop brace to span from `start` to `end`, or the time selection (or the selected clips) when they're left out, and switches the loop on, as one undo step, as Cmd-L (Ctrl-L) does. With nothing selected and no span given, it switches the loop on or off instead. Playback that reaches the brace's end then goes on from its start.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-011 | `Cmd+L` | `Ctrl+L` | `arrangement` | Loop the selection, or toggle the Arrangement loop | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `end` | [`Position`](Command-reference-types#position) or null | no | Where it ends, after `start`. Left out with `start`, the selection's end. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the loop brace starts. Left out with `end`, the selection's start. |

Result: [`EditResult`](Command-reference-types#editresult).

#### `arrangement.move_clips`

**Move Clips**. Permission: `edit`. Contexts: `arrangement`.

Moves clips (`clips`, or the selected clips) in time by `by` ticks, or so that `anchor` starts at `to`, and to other tracks: `anchor` goes to `track` and each other clip keeps its distance from it in the track list. With `copy`, copies go there and the originals stay. A clip placed over another clip on its new track replaces the part it covers: a clip covered entirely is deleted, one covered at an end is shortened, and one covered in the middle is split around it. Audio clips go only to audio tracks and MIDI clips to MIDI tracks, and no clip can start before 1.1.1; if any would, nothing moves. The moved clips (or the copies) are selected afterwards. Dragging a clip's title bar runs this, with Option (Ctrl on Windows) held to copy; the whole drag is one undo step. A move or copy that would replace part of another clip is destructive, so an agent asks first.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `anchor` | [`ClipId`](Command-reference-types#clipid) or null | no | The clip that `to` and `track` place. Left out, the earliest clip (the topmost of those that start together). |
| `by` | [`Ticks`](Command-reference-types#ticks) or null | no | How far to move them in time, in ticks; negative is earlier. Give `by` or `to`, or neither to move them only between tracks. |
| `clips` | array or null | no | The clips. Left out, the selected clips. |
| `copy` | boolean | no | Copy the clips instead, leaving the originals where they are. |
| `lane` | [`Lane`](Command-reference-types#lane) or null | no | The lane `anchor` moves to, a track's own lane or one of its take lanes (the comping spec, R27); the other clips keep their distance from it among the track's lanes. Give `track` or `lane`, not both. |
| `to` | [`Position`](Command-reference-types#position) or null | no | Where `anchor` starts after the move; the other clips keep their distance from it. |
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The track `anchor` moves to; the other clips keep their distance from it in the track list. Left out, every clip stays on its track. |

Result: [`EditResult`](Command-reference-types#editresult).

#### `arrangement.narrow_grid`

**Narrow Grid**. Permission: `read`. Contexts: `arrangement`.

Makes the Arrangement's editing grid twice as dense: the next narrower adaptive setting, or the next finer fixed spacing. Can't run at the narrowest. The grid decides where the insert marker and selections snap. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-GRID-002 | `Cmd+1` | `Ctrl+1` | `global` | Narrow the grid | runs it |

Arguments: none (send `{}`).

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.nudge`

**Nudge**. Permission: `edit`. Contexts: `arrangement`.

Moves clips (`clips`, or the selected clips) one step of the editing grid earlier (`left`) or later (`right`), as Left and Right do in the Arrangement; with no clips selected it moves the insert marker one grid step instead, which changes nothing in the set. A clip can't move before 1.1.1. A clip nudged over part of another replaces it, which is destructive, so an agent asks first.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `direction` | [`Direction`](Command-reference-types#direction) | yes | Which way. |
| `clips` | array or null | no | The clips. Left out, the selected clips; with none selected, the insert marker moves instead. |

Result: [`EditResult`](Command-reference-types#editresult).

#### `arrangement.optimize_height`

**Optimize Height**. Permission: `read`. Contexts: `arrangement`.

Switches Optimize Height: while it's on, every track shares the lanes' height so all of them are in view, and they keep fitting as tracks come and go. Turning it off gives the tracks back their own heights. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-025 | `H` | `H` | `arrangement` | Fit all tracks to the Arrangement's height | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | On or off. Left out, the switch toggles. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.optimize_width`

**Optimize Width**. Permission: `read`. Contexts: `arrangement`.

Switches Optimize Width: while it's on, the whole arrangement, from 1.1.1 to the end of its last clip, fits across the lanes. Turning it off returns to the view before; zooming or scrolling sideways turns it off where the view is. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-026 | `W` | `W` | `arrangement` | Fit the Arrangement to the window's width | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | On or off. Left out, the switch toggles. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.overview`

**Overview**. Permission: `read`. Contexts: `global`, `arrangement`.

Shows or hides the Arrangement View's Overview, the strip above the rulers that shows the whole arrangement with the part in view outlined. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-VIEW-011 | `Cmd+Option+O` | `Ctrl+Alt+O` | `global` | Show or hide the Arrangement Overview | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | On or off. Left out, the switch toggles. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.paste`

**Paste**. Permission: `edit`. Contexts: `arrangement`.

Places the clipboard's material starting at `at` (left out, the time selection's start or the insert marker), its first track's clips on `track` (left out, the first selected track) and its other tracks' clips on the tracks after it, keeping their spacing. The material replaces what it covers (destructive, so an agent asks first, when that's part of another clip) and is selected afterwards. It fails, changing nothing, if a clip would land on a track of another kind or there's nothing on the clipboard. Cmd-V (Ctrl-V) runs this.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-003 | `Cmd+V` | `Ctrl+V` | `global` | Paste | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `at` | [`Position`](Command-reference-types#position) or null | no | Where the material starts. Left out, the time selection's start, or the insert marker. |
| `lane` | [`Lane`](Command-reference-types#lane) or null | no | The lane the clipboard's first lane goes to, a track's own lane or one of its take lanes (the comping spec, R27); its other lanes keep their distance from it, among the tracks and among a track's lanes. Left out, the first lane selected, or the first selected track's main lane. |
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The track the clipboard's first track goes to; its other tracks go to the tracks after it, keeping their spacing. Left out, the first selected track, or the track the material was copied from. |

Result: [`EditResult`](Command-reference-types#editresult).

#### `arrangement.paste_time`

**Paste Time**. Permission: `edit`. Contexts: `arrangement`.

Opens as much time as the clipboard holds at `at` (left out, the time selection's start or the insert marker) on every track, as `arrangement.insert_silence` does, and puts the clipboard's material in it. Material copied with `arrangement.copy_time` or `arrangement.cut_time` goes back on the tracks it came from (a track deleted since gets nothing), with its envelopes, the tempo, the time-signature markers and the locators; clips copied with `arrangement.copy` or `arrangement.cut` go where `arrangement.paste` puts them. The pasted time becomes the time selection. Refused, changing nothing, with nothing on the clipboard. One undo step, `Paste Time`. Cmd-Shift-V (Ctrl-Shift-V) runs this, and so does Shift with Paste.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-017 | `Cmd+Shift+V` | `Ctrl+Shift+V` | `arrangement` | Paste time across all tracks | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `at` | [`Position`](Command-reference-types#position) or null | no | Where the time opens. Left out, the time selection's start, or the insert marker. |

Result: [`EditResult`](Command-reference-types#editresult).

#### `arrangement.resize_clips`

**Resize Clips**. Permission: `edit`. Contexts: `arrangement`.

Moves the `start` or `end` edge of clips (`clips`, or the selected clips) by `by` ticks, or so that `anchor`'s edge lands at `to`, every clip's edge moving as far. Moving the start edge keeps the clip's contents where they play, so the clip shows more or less of them; it can't go before where the contents begin or before 1.1.1, and a clip can't become shorter than a tick. Lengthening a clip over its neighbour replaces the part it covers. Dragging a clip's edge runs this, and so does Enter, then Left or Right, then Enter, from the keyboard; each is one undo step. Lengthening a clip over another is destructive, so an agent asks first.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-004 | `Enter then Left`, `Right` | `Enter then Left`, `Right` | `arrangement` | Resize a clip from its edge: Enter, then arrows, then Enter (Esc cancels) | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `edge` | [`Edge`](Command-reference-types#edge) | yes | Which edge moves. |
| `anchor` | [`ClipId`](Command-reference-types#clipid) or null | no | The clip whose edge `to` places. Left out, the earliest clip. |
| `by` | [`Ticks`](Command-reference-types#ticks) or null | no | How far each clip's edge moves, in ticks; negative is earlier. Give `by` or `to`. |
| `clips` | array or null | no | The clips. Left out, the selected clips. |
| `to` | [`Position`](Command-reference-types#position) or null | no | Where `anchor`'s edge goes; the other clips' edges move as far. |

Result: [`EditResult`](Command-reference-types#editresult).

#### `arrangement.reverse`

**Reverse Clip(s)**. Permission: `edit`. Contexts: `arrangement`.

Reverses the audio in a span of the Arrangement, across several clips: the time selection, or the span of the selected clips (`tracks`, with `start` and `end`). The clips the span's edges cross are split there first, each part inside is reversed, and the parts are mirrored within the span on their tracks, so the span plays backwards as a whole. A span holding a MIDI clip isn't reversed, and nothing changes. R (Ctrl-R) runs it on the selection.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-029 | `R` | `R` | `arrangement` | Reverse the selected clips | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends, after `start`. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start. |
| `tracks` | array or null | no | The tracks a span of time covers. Left out, the selected tracks. |

Result: [`ReverseRangeResult`](Command-reference-types#reverserangeresult).

#### `arrangement.scroll`

**Scroll Arrangement**. Permission: `read`. Contexts: `arrangement`.

Scrolls the Arrangement View by `x` points sideways (positive goes later in the song) and `y` points down the track list, as the scroll wheel, Shift with the wheel, and dragging with Cmd-Option (Ctrl-Alt) held do. It can't scroll before 1.1.1 or past the last track. Scrolling sideways while the song plays pauses Follow. Changes only the view; turns Optimize Width off when it scrolls sideways.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ZOOM-006 | `Shift+scroll` | `Shift+scroll` | `global` | Scroll left or right | runs it |
| S-ZOOM-007 | `Cmd+Option+drag` | `Ctrl+Alt+drag` | `global` | Pan the display around the selection | runs it |
| S-ARR-024 | `Cmd+Option+drag` | `Ctrl+Alt+drag` | `arrangement` | Pan the display around the selection | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `x` | number | no | How far to scroll sideways, in points: positive moves later in the song. |
| `y` | number | no | How far to scroll the tracks, in points: positive moves down the track list. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.select_all`

**Select All**. Permission: `read`. Contexts: `arrangement`.

Selects every clip in the Arrangement, and the time from 1.1.1 to the end of the last clip on every track that holds clips, as Cmd-A (Ctrl-A) does. Changes nothing in the set.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-009 | `Cmd+A` | `Ctrl+A` | `global` | Select everything in the focused view | runs it |

Arguments: none (send `{}`).

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.select_clips`

**Select Clips**. Permission: `read`. Contexts: `arrangement`.

Selects clips in the Arrangement, as clicking a clip's title bar does: `replace` selects only these, `toggle` adds or removes each (Cmd-click, Ctrl-click on Windows), `add` adds them, and `extend` adds them and every clip between them and the first selected clip (Shift-click). Their tracks become the selected tracks and the time they span the time selection, which Z zooms to. Selecting is never an undo step and changes nothing in the set.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-010 | `Cmd+click` | `Ctrl+click` | `global` | Add or remove one item from the selection | fixes `mode` = `"toggle"` |
| S-ZOOM-010 | `Cmd+click` | `Ctrl+click` | `global` | Add non-adjacent clips, tracks or scenes to the selection | fixes `mode` = `"toggle"` |
| S-EDIT-011 | `Shift+click` | `Shift+click` | `global` | Select a range from the first to the last clicked item | fixes `mode` = `"extend"` |
| S-ZOOM-009 | `Shift+click` | `Shift+click` | `global` | Add adjacent clips, tracks or scenes to the selection | fixes `mode` = `"extend"` |
| S-ZOOM-008 | `Shift+click`, `Shift+drag` | `Shift+click`, `Shift+drag` | `global` | Add items to the selection | fixes `mode` = `"add"` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clips` | array of [`ClipId`](Command-reference-types#clipid) | yes | The clips. Empty with `replace` clears the clip selection. |
| `mode` | [`SelectMode`](Command-reference-types#selectmode) | no | How to change the selection; `replace` if left out. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.select_fade_handle`

**Select Fade Handle**. Permission: `read`. Contexts: `arrangement`.

Selects one of an audio clip's fade handles, as clicking it does: the `peak` handle where the fade reaches full level, the `outer` handle where it reaches silence, or the `curve` handle, of the fade-in at the clip's `start` or the fade-out at its `end`. A selected handle shows how far it can go, and Delete deletes its fade (`arrangement.delete_fades`). Left without `clip`, it clears the selection. Changes only the view.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The audio clip. Left out, no handle is selected. |
| `edge` | [`Edge`](Command-reference-types#edge) or null | no | Which edge's fade: the fade-in at `start`, the fade-out at `end`. |
| `handle` | [`FadeHandle`](Command-reference-types#fadehandle) or null | no | Which of the fade's handles; `peak` if left out. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.select_loop`

**Select Loop**. Permission: `read`. Contexts: `arrangement`, `loop-brace`.

Selects the time inside the Arrangement's loop brace on every track, as Cmd-Shift-L (Ctrl-Shift-L) and clicking the brace do, so the editing commands act on the looped material. Changes nothing in the set.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-013 | `Cmd+Shift+L` | `Ctrl+Shift+L` | `arrangement` | Select the loop brace's contents | runs it |
| S-LOOP-011 | `Cmd+Shift+L` | `Ctrl+Shift+L` | `loop-brace` | Select the material inside the loop | runs it |

Arguments: none (send `{}`).

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.select_take_lanes`

**Select Take Lanes**. Permission: `read`. Contexts: `arrangement`.

Selects take lanes by their headers, as clicking a take lane's header does, replacing the lane headers selected or, with `add`, adding to them; with `toggle`, Cmd-clicking: each lane selected is taken away and the others added. Their tracks become the selected tracks, and the clips and time selected are let go, so Enter, T, Cmd+D, Delete and Cmd+Up and Cmd+Down act on the lanes. An empty list clears the selection of lane headers. Changes only the view.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `lanes` | array of [`TakeLaneId`](Command-reference-types#takelaneid) | yes | The take lanes whose headers to select. Empty clears the selection of lane headers. |
| `add` | boolean | no | Add them to the lanes already selected instead of replacing them. |
| `toggle` | boolean | no | Take away from the selection each of them that is selected, as Cmd-clicking a header does, and add the others. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.select_time`

**Select Time**. Permission: `read`. Contexts: `arrangement`.

Selects the span from `start` to `end` on `tracks` (or the selected tracks), as dragging across track lanes does. `lanes` names the lanes the selection covers, each a track's own lane, one of its take lanes or its automation lane; left out, the tracks' own lanes. `arrangement.zoom_to_selection` zooms to it. Changes only the view.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `start` | [`Ticks`](Command-reference-types#ticks) | yes | Where the selection starts. |
| `end` | [`Ticks`](Command-reference-types#ticks) | yes | Where it ends. Before `start` is fine: the two are swapped. |
| `lanes` | array or null | no | The lanes it covers: each a track's own lane, a take lane under it, or its automation lane (the automation editing spec, R1; the comping spec, R26). Left out, the tracks' own lanes. |
| `tracks` | array or null | no | The tracks it covers. Left out, the selected tracks. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.select_tracks`

**Select Tracks**. Permission: `read`. Contexts: `arrangement`.

Selects tracks in the Arrangement, replacing the selection or, with `add`, adding to it; with `title_bars`, their title bars, as clicking a title bar does, so the fold and grouped-track keys apply; with `automation_lane` and one track, its automation lane, as Up and Down select it while Automation Mode is on, and the lane gets the keyboard. Changes only the view.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `tracks` | array of [`TrackId`](Command-reference-types#trackid) | yes | The tracks to select. Empty clears the track selection. |
| `add` | boolean | no | Add them to the tracks already selected instead of replacing them. |
| `automation_lane` | boolean | no | Select the track's automation lane, as Up and Down do through the lanes while Automation Mode is on (the automation editing spec, R20): the lane gets the keyboard. One track only. |
| `title_bars` | boolean | no | Select their title bars, so the track-header shortcuts (fold, show and hide grouped tracks) apply, as clicking a title bar does. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.set_crossfade`

**Set Crossfade**. Permission: `edit`. Contexts: `arrangement`.

Makes or changes the crossfade between two audio clips on a track that meet, the earlier one ending exactly where the later one starts: `boundary` is that position. The crossfade runs from `before` seconds before the boundary to `after` seconds past it, at least one of them above 0; over it the earlier clip fades out and the later one fades in, each playing what it would play there if its edge were moved to the span's far end, as resizing it would. `curve`, from -1 to 1, shapes both fades; 0, the default, is a straight line, so the two gains add to 1. Refused where no two audio clips meet at the boundary, or past a clip's fade limits: a crossfade reaches no further into a clip than the clip's other fade allows, takes in no point where a clip goes round its loop brace, and reads nothing before the start of a file. Read it back with the query tool's `clip` field `data`: the earlier clip's `fade_out` and `fade_out_after` and the later clip's `fade_in` and `fade_in_before`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |
| `boundary` | [`Ticks`](Command-reference-types#ticks) | yes | Where the earlier clip ends and the later one starts. |
| `before` | number, at least 0 | yes | How many seconds before the boundary the crossfade starts. |
| `after` | number, at least 0 | yes | How many seconds after the boundary the crossfade ends. |
| `curve` | number from -1 to 1 | no | The curve of both fades, from −1 to 1: 0 is a straight line, so the two gains add to 1. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `arrangement.set_grid`

**Grid**. Permission: `read`. Contexts: `arrangement`.

Chooses the Arrangement's editing grid directly, as its context menu does: an adaptive setting (`widest` to `narrowest`) or a fixed spacing (`eight_bars` to `thirty_second`), and the triplet and snap switches. Fields left out keep their values. Changes only the view.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `adaptive` | [`AdaptiveGrid`](Command-reference-types#adaptivegrid) or null | no | Choose this zoom-adaptive setting and make the grid adaptive. |
| `fixed` | [`FixedGrid`](Command-reference-types#fixedgrid) or null | no | Choose this fixed spacing and make the grid fixed. Give `adaptive` or `fixed`, not both. |
| `snap` | boolean or null | no | Whether to snap to the grid. |
| `triplet` | boolean or null | no | Whether note values divide into triplets. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.set_insert_marker`

**Set Insert Marker**. Permission: `read`. Contexts: `arrangement`.

Places the Arrangement's insert marker at `at` and, with `track`, selects that track, as clicking in a track's lane does; a click also snaps to the grid when Snap to Grid is on, and resumes Follow. Clears the time selection. With `automation_lane`, the track's automation lane is selected too, as clicking its background does, and gets the keyboard. Not an undo step; changes only the view.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `at` | [`Ticks`](Command-reference-types#ticks) | yes | Where to put it. It isn't snapped: snap first if you want the grid. |
| `automation_lane` | boolean | no | Select the track's automation lane too, as clicking the lane's background does (the automation editing spec, R1): the lane gets the keyboard. |
| `lane` | [`TakeLaneId`](Command-reference-types#takelaneid) or null | no | The take lane the click was on, as clicking a take lane's lane does: the lane is selected with the marker, and its track with it (the comping spec, R26). |
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The track to select with it, as clicking a track's lane does. Left out, the selected tracks stay selected. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.set_track_height`

**Set Track Height**. Permission: `read`. Contexts: `arrangement`.

Sets the height of unfolded tracks (`tracks`, or the selected ones) and take lanes (`take_lanes`, or the selected ones when they are) to `height` points, or changes it by `delta`, from 18 to 800, as dragging a track's lower edge and Option with + or - (Alt on Windows) do. Turns Optimize Height off. Changes only the view.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `delta` | number or null | no | Points to add to each track's height (negative makes it shorter). |
| `height` | number or null | no | The new height of each unfolded track or take lane, in points, from 18 to 800. |
| `take_lanes` | array or null | no | Take lanes to resize as well (the comping spec, R28). |
| `tracks` | array or null | no | The tracks. Left out, the selected take lanes if any are, otherwise the selected tracks. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.show_automation`

**Show Automation**. Permission: `read`. Contexts: `global`, `arrangement`.

Picks the parameter `track`'s automation lane shows, as its device chooser (the track mixer, one of its devices, or `null` for None) and parameter chooser do. A track's lane shows its volume until the choosers pick another parameter; with `target` `null` it draws no envelope, while the lane and its choosers stay. Changes only the view.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track whose automation lane to show. |
| `target` | [`AutomationTarget`](Command-reference-types#automationtarget) or null | no | The parameter the lane shows: a mixer control, a send, or a device parameter. `null` (or nothing) hides the track's automation lane. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.show_in_out`

**Arrangement Track Controls In/Out**. Permission: `read`. Contexts: `global`, `arrangement`.

Shows or hides the Arrangement's track headers' In/Out column (the input and output routing and monitoring), as View > Arrangement Track Controls > In/Out does. Switches unless `on` says which. Changes only the view; the mixers' own In/Out section is a switch of its own.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | On or off. Left out, the switch toggles. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.show_range`

**Show Time Range**. Permission: `read`. Contexts: `global`, `arrangement`.

Zooms and scrolls the Arrangement View so the track lanes show exactly the span from `start` to `end`, and remembers the previous view for `arrangement.zoom_back`. Use it to look at a section of the song. Changes only the view; pauses Follow while the song plays.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `start` | [`Ticks`](Command-reference-types#ticks) | yes | The position at the lanes' left edge. |
| `end` | [`Ticks`](Command-reference-types#ticks) | yes | The position at the lanes' right edge, after `start`. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.show_return_tracks`

**Arrangement Track Controls Return Tracks**. Permission: `read`. Contexts: `global`, `arrangement`.

Shows or hides the return tracks' rows in the Arrangement's lanes, as View > Arrangement Track Controls > Return Tracks does. Switches unless `on` says which. Changes only the view; the returns play as before, and the mixers' own Return Tracks section is a switch of its own.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | On or off. Left out, the switch toggles. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.show_take_lanes`

**Show Take Lanes**. Permission: `read`. Contexts: `arrangement`, `take-lanes`.

Shows or hides the take lanes of `tracks` (or the selected tracks) under their main lanes, as the track header's Show Take Lanes item and the Show/Hide Take Lanes toggle do; left without `on`, they toggle. Showing take lanes switches Automation Mode off, which hides them. With `title_bars`, the tracks' title bars are selected too and the take lane headers are let go, as Left does from a take lane's header. Never an undo step; changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-COMP-001 | `Cmd+Option+U` | `Ctrl+Alt+U` | `arrangement` | Show the take lanes | runs it |
| S-COMP-007 | `Left` | `Left` | `take-lanes` | Go from a take lane to its track's main lane and fold the take lanes | fixes `on` = `false`; fixes `title_bars` = `true` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | Show (true) or hide (false) their take lanes. Left out, they toggle, taking the first track's new state. |
| `title_bars` | boolean | no | Also select the tracks' title bars and leave the take lanes' headers, as Left does from a take lane's header. |
| `tracks` | array or null | no | The tracks. Left out, the selected tracks. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.show_track`

**Show Track**. Permission: `read`. Contexts: `global`, `arrangement`.

Scrolls the track lanes the least distance that brings `track` fully into view. The return tracks and Main are always in view. Changes only the view.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track to bring into view. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.show_volume`

**Arrangement Track Controls Volume**. Permission: `read`. Contexts: `global`, `arrangement`.

Shows or hides the Arrangement's track headers' volume, pan, and sends, as View > Arrangement Track Controls > Volume does. Switches unless `on` says which. Changes only the view; the mixers' own sections are switches of their own.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | On or off. Left out, the switch toggles. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.snap_to_grid`

**Snap to Grid**. Permission: `read`. Contexts: `arrangement`.

Switches snapping to the Arrangement's editing grid: while it's on, clicks place the insert marker and selections on the nearest grid line. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-GRID-005 | `Cmd+4` | `Ctrl+4` | `global` | Toggle snapping to the grid | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | On or off. Left out, the switch toggles. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.split`

**Split**. Permission: `edit`. Contexts: `arrangement`.

Splits clips at positions: `clips`, or every clip on `tracks`, at each of `at` that falls inside them. Left out, it splits at the time selection's start and end, or at the insert marker, the selected clips or the clips on the selected tracks, as Cmd-E (Ctrl-E) does. Each part plays exactly what it played before, so the song sounds the same; the parts can then be moved, deleted, or copied on their own. The parts split off are listed in `created`.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-001 | `Cmd+E` | `Ctrl+E` | `arrangement` | Split the clip at the selection or insert marker | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `at` | array or null | no | Where to split. Left out, the time selection's start and end, or the insert marker. |
| `clips` | array or null | no | The clips to split. Left out, the clips on `tracks`. |
| `lanes` | array or null | no | The lanes whose clips are split, each a track's own lane or one of its take lanes (the comping spec, R27). Left out, `tracks`' own lanes, or the lanes the time selection covers. |
| `tracks` | array or null | no | The tracks whose clips are split. Left out, the selected clips, or the clips on the selected tracks. |

Result: [`EditResult`](Command-reference-types#editresult).

#### `arrangement.state`

**Arrangement View State**. Permission: `read`. Contexts: `global`, `arrangement`.

Reports what the Arrangement View shows: the span of time across the track lanes, the tracks in view, the zoom, Follow, the editing grid, the insert marker, and the selection. Changes nothing.

Default keys: none.

Arguments: none (send `{}`).

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.triplet_grid`

**Triplet Grid**. Permission: `read`. Contexts: `arrangement`.

Switches the Arrangement's triplet grid, which divides note values in three instead of two (1/8T instead of 1/8). Can't switch on while the grid is a bar or more apart. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-GRID-004 | `Cmd+3` | `Ctrl+3` | `global` | Toggle a triplet grid | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | On or off. Left out, the switch toggles. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.unfold_all`

**Unfold All Tracks**. Permission: `read`. Contexts: `arrangement`.

Unfolds every track in the Arrangement, showing every grouped track too. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-021 | `Option+U` | `Alt+U` | `arrangement` | Unfold every track | runs it |

Arguments: none (send `{}`).

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.widen_grid`

**Widen Grid**. Permission: `read`. Contexts: `arrangement`.

Makes the Arrangement's editing grid half as dense: the next wider adaptive setting, or the next coarser fixed spacing. Can't run at the widest. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-GRID-003 | `Cmd+2` | `Ctrl+2` | `global` | Widen the grid | runs it |

Arguments: none (send `{}`).

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.zoom`

**Zoom Arrangement**. Permission: `read`. Contexts: `arrangement`.

Zooms the Arrangement View's time axis by `factor` around `anchor`: 2 shows half as much time, 0.5 twice as much. The + and - keys zoom by 2 around the selection, the insert marker, or the middle of the view. Changes only the view, never the set; turns Optimize Width off.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ZOOM-003 | `Plus` | `Plus` | `arrangement` | Zoom the time ruler in | fixes `factor` = `2.0` |
| S-ZOOM-004 | `Minus` | `Minus` | `arrangement` | Zoom the time ruler out | fixes `factor` = `0.5` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `factor` | number | yes | How much closer to look: 2 shows half as much time, 0.5 twice as much. From 1/64 to 64. |
| `anchor` | [`Ticks`](Command-reference-types#ticks) or null | no | The position that stays put on screen. Left out, it's the middle of the time selection if it's in view, otherwise the insert marker if that's in view, otherwise the middle of the view. |

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.zoom_back`

**Zoom Back from Time Selection**. Permission: `read`. Contexts: `arrangement`.

Returns the Arrangement View to the view before the last zoom to a selection, range, or the whole arrangement, stepping further back each time. Can't run when there's nothing to go back to. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-031 | `X` | `X` | `arrangement` | Zoom back from the time selection | runs it |

Arguments: none (send `{}`).

Result: [`ArrangementState`](#arrangementstate).

#### `arrangement.zoom_to_selection`

**Zoom to Time Selection**. Permission: `read`. Contexts: `arrangement`.

Zooms the Arrangement View so the time selection fills the lanes, or to the whole arrangement if nothing is selected, and remembers the previous view; `arrangement.zoom_back` returns to it. Run again straight after, it goes back, so holding Z zooms only while it's held. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-030 | `Z` | `Z` | `arrangement` | Zoom to the time selection | runs it |

Arguments: none (send `{}`).

Result: [`ArrangementState`](#arrangementstate).

### Area `articulation`

#### `articulation.add`

**Add Articulation**. Permission: `edit`. Contexts: `device-view`.

Adds an articulation to an Articulation Map's list, at `index` (or at the end when it isn't given), with the name `name`. The list holds up to 32 articulations and keeps one at least. One undo step (Add Articulation).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `name` | string | yes | Its name. An empty name is the numbered one a new articulation gets. |
| `index` | integer or null | no | Where in the list it goes, or `null` for the end. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `articulation.delete`

**Delete Articulation**. Permission: `edit`. Contexts: `device-view`.

Removes the articulation at `index` (counted from 0) from an Articulation Map's list. The list keeps one articulation at least. One undo step (Delete Articulation).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `index` | integer from 0 to 255 | yes | Its place in the list, from 0. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `articulation.learn`

**Learn Articulation**. Permission: `read`. Contexts: `device-view`.

Lights a row's Learn button, as clicking it does, so the next note-on or control change the device hears becomes that articulation's trigger: a key, or the controller with that one value as its range. Learning it is one undo step (Change Articulation); the button goes out afterwards. Clicking a lit button again, or leaving `index` out, puts it out without a change. It changes only the panel: it isn't an undo step, and it isn't saved with the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |
| `index` | integer or null | no | The articulation's place in the list, from 0; without it, the row that is learning stops. |

Result: [`ArticulationLearn`](#articulationlearn).

#### `articulation.list`

**List Articulations**. Permission: `read`. Contexts: `device-view`.

Reports the articulations an Articulation Map holds, in order: each with its name, its trigger (`{"kind":"none"}`, `{"kind":"key","key":36}` or `{"kind":"controller","controller":1,"lowest":0,"highest":63}`), its outputs (a key with a velocity, or a controller with a value) and its channel (a number from 1 to 16, or null for none). Changes nothing.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |

Result: [`ArticulationList`](#articulationlist).

#### `articulation.move`

**Move Articulation**. Permission: `edit`. Contexts: `device-view`.

Moves the articulation at `index` (counted from 0) in an Articulation Map's list to `to`, or to the end of the list when `to` isn't given. One undo step (Move Articulation).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `index` | integer from 0 to 255 | yes | Its place in the list, from 0. |
| `to` | integer or null | no | Where it goes: the articulation there takes its place, or it goes last when `null`. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `articulation.set`

**Change Articulation**. Permission: `edit`. Contexts: `device-view`.

Changes the articulation at `index` (counted from 0) in an Articulation Map's list: its `name`, its `trigger`, its `outputs` or its `channel`. What isn't given stays as it is. A trigger is `{"kind":"none"}`, `{"kind":"key", "key":36}` or `{"kind":"controller","controller":1,"lowest":0,"highest":63}`; an output is `{"kind":"key","key":36,"velocity":100}` or `{"kind":"controller","controller":1,"value":64}`; a channel is a number from 1 to 16, or null for none, so the articulation's notes keep the channel they come in on. Two articulations of a device never trigger on the same key or on overlapping ranges of the same controller. One undo step (Change Articulation).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `index` | integer from 0 to 255 | yes | Its place in the list, from 0. |
| `channel` | integer or null | no | Its new channel: a channel from 1 to 16, or `null` for none, so its notes keep the channel they come in on. |
| `name` | string or null | no | Its new name. |
| `outputs` | array or null | no | Its new outputs, in order. |
| `trigger` | [`ArticulationTrigger`](Command-reference-types#articulationtrigger) or null | no | Its new trigger. |

Result: [`ChangeSet`](Command-reference-types#changeset).

### Area `assistant`

#### `assistant.forget_key`

**Forget Assistant API Key**. Permission: `external`. Contexts: `settings`.

Removes the built-in assistant's API key for its current provider from the OS keychain, so turns are refused until a key is stored again. It changes how the assistant works, so only a person can run it, in the Settings window's Agents page: the agent API refuses it.

Default keys: none.

Arguments: none (send `{}`).

Result: [`AssistantState`](Command-reference-types#assistantstate).

#### `assistant.send`

**Send to Assistant**. Permission: `read`. Contexts: `global`.

Sends the person's message to the built-in assistant: it joins the conversation in the panel, and the assistant answers it as one turn, whose changes to the set are one undo step. Refused while a turn is running or when the message is empty. It belongs to the person using the app, so the agent API refuses it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `text` | string | yes | The message. |

Result: [`AssistantPanelState`](Command-reference-types#assistantpanelstate).

#### `assistant.set_base_url`

**Assistant Base URL**. Permission: `edit`. Contexts: `settings`.

Sets the base URL the assistant's OpenAI-compatible provider is reached at, such as `http://localhost:11434/v1` for a local Ollama server, or `https://openrouter.ai/api/v1` for OpenRouter. Empty uses the provider's own address. The setting is kept for the next start. It changes how the assistant works, so only a person can run it, in the Settings window's Agents page: the agent API refuses it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `base_url` | string | yes | The base URL, or empty for the provider's own. |

Result: [`AssistantState`](Command-reference-types#assistantstate).

#### `assistant.set_key`

**Assistant API Key**. Permission: `external`. Contexts: `settings`.

Stores the built-in assistant's API key for its current provider in the OS keychain (macOS Keychain, Windows Credential Manager, the Secret Service on Linux), replacing any key already there. The key is never written to the preferences or a set, never returned in a result, and never shown again: the Settings window only reports whether one is stored. It changes how the assistant works, so only a person can run it, in the Settings window's Agents page: the agent API refuses it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `key` | string | yes | The API key. |

Result: [`AssistantState`](Command-reference-types#assistantstate).

#### `assistant.set_model`

**Assistant Model**. Permission: `edit`. Contexts: `settings`.

Sets the model the assistant asks its provider for, such as `gpt-4o-mini` for an OpenAI-compatible API or `claude-sonnet-4-5` for Anthropic. The setting is kept for the next start. It changes how the assistant works, so only a person can run it, in the Settings window's Agents page: the agent API refuses it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `model` | string | yes | The model. |

Result: [`AssistantState`](Command-reference-types#assistantstate).

#### `assistant.set_panel_width`

**Assistant Panel Width**. Permission: `read`. Contexts: `global`.

Sets the width in points of the assistant's panel while it is docked, as dragging its left edge does. A width outside 240 to 640 points is brought within them. The width is kept for the next start. Changes nothing in the set and isn't an undo step. It belongs to the person using the app, so the agent API refuses it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `width` | number | yes | The width in points. A width outside the limits is brought within them. |

Result: [`AssistantPanelState`](Command-reference-types#assistantpanelstate).

#### `assistant.set_provider`

**Assistant Provider**. Permission: `edit`. Contexts: `settings`.

Chooses the model provider the built-in assistant talks to: an OpenAI-compatible API (OpenAI itself, OpenRouter, or a local server such as Ollama, LM Studio, llama.cpp, or vLLM), Anthropic's Messages API, or Google's Gemini API. The setting is kept for the next start. Its API key is stored separately, in the OS keychain. It changes how the assistant works, so only a person can run it, in the Settings window's Agents page: the agent API refuses it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `provider` | [`AssistantProvider`](Command-reference-types#assistantprovider) | yes | The provider. |

Result: [`AssistantState`](Command-reference-types#assistantstate).

#### `assistant.stop`

**Stop Assistant**. Permission: `read`. Contexts: `global`.

Stops the assistant's turn that is running, between two of its commands. What it already did stays done, and is the turn's one undo step. Does nothing while no turn is running. It belongs to the person using the app, so the agent API refuses it.

Default keys: none.

Arguments: none (send `{}`).

Result: [`AssistantPanelState`](Command-reference-types#assistantpanelstate).

#### `assistant.toggle_activity_log`

**Assistant Activity Log**. Permission: `read`. Contexts: `settings`.

Opens or closes the built-in assistant's activity log, which lists every command the assistant ran with the time and the result. It changes how the assistant works, so only a person can run it, in the Settings window's Agents page: the agent API refuses it.

Default keys: none.

Arguments: none (send `{}`).

Result: [`AssistantState`](Command-reference-types#assistantstate).

#### `assistant.toggle_floating`

**Float Assistant**. Permission: `read`. Contexts: `global`.

Floats the assistant's panel into a window of its own, or docks it back at the main window's right edge. The choice is kept for the next start. Changes nothing in the set and isn't an undo step. It belongs to the person using the app, so the agent API refuses it.

Default keys: none.

Arguments: none (send `{}`).

Result: [`AssistantPanelState`](Command-reference-types#assistantpanelstate).

### Area `audio`

#### `audio.configure`

**Configure Audio Device**. Permission: `external`. Contexts: `settings`.

Changes any of the audio driver type, input and output devices, sample rate, buffer size, and output channels, and applies them straight away without a restart. Fields left out keep their values. If the device refuses the new settings, the previous ones are restored and the error is returned. Changing the sample rate can change the device's own setting for other apps too. The settings are kept for the next start.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `buffer_size` | integer or null | no | The buffer size in frames, or 0 for the device's default. |
| `driver` | string or null | no | The driver type: an ID from `audio.devices`, such as `coreaudio`, `wasapi`, `asio`, `jack`, `alsa`, or `null`. Changing it resets the devices to the driver's defaults unless they're given too. |
| `driver_error_compensation_ms` | number or null | no | Driver Error Compensation in milliseconds: kept to two decimals and within -1000 to 1000. A positive value moves new recordings earlier. Changing it doesn't restart the audio stream. |
| `input_device` | string or null | no | The input device: an ID from `audio.devices`, or `none` for no input. |
| `output_channels` | integer or null | no | Output channels to open, or 0 for all the device has. |
| `output_device` | string or null | no | The output device: an ID from `audio.devices`, or `default` for the system's default output device. |
| `sample_rate` | integer or null | no | The sample rate in hertz, or 0 for the device's current rate. |

Result: [`AudioStatus`](#audiostatus).

#### `audio.devices`

**List Audio Devices**. Permission: `read`. Contexts: `settings`.

Lists the driver types this computer offers and, for the chosen one, its input and output devices with the sample rates, buffer sizes, and channels each accepts. Changes nothing.

Default keys: none.

Arguments: none (send `{}`).

Result: [`AudioDevices`](#audiodevices).

#### `audio.set_test_tone`

**Test Tone**. Permission: `external`. Contexts: `settings`.

Plays or stops the Audio settings' test tone, a sine wave on every output channel for checking that the device works, and sets its level (Tone Volume, -60 to 0 dBFS; -36 on a new install) and frequency (Tone Frequency, 20 Hz to 20 kHz; 440 Hz on a new install). Fields left out keep their values; the level and frequency are kept for the next start. The tone stops when the Settings window closes. Set a low level before switching it on: a loud tone can hurt ears and speakers.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `frequency_hz` | number or null | no | The tone's frequency in hertz, from 20 to 20,000 (Tone Frequency). Values outside the range are brought within it. |
| `on` | boolean or null | no | Whether the test tone plays. |
| `volume_db` | number or null | no | The tone's level in dBFS, from -60 to 0 (Tone Volume). Values outside the range are brought within it. |

Result: [`TestToneState`](Command-reference-types#testtonestate).

#### `audio.status`

**Audio Status**. Permission: `read`. Contexts: `global`.

Reports whether the audio engine is on, the driver and devices in use, the sample rate and buffer size the device actually runs at, the CPU load of audio processing, and any device error. Changes nothing.

Default keys: none.

Arguments: none (send `{}`).

Result: [`AudioStatus`](#audiostatus).

#### `audio.toggle_engine`

**Audio Engine On**. Permission: `external`. Contexts: `global`.

Switches the audio engine off, closing the audio device, or on again, reopening it with the current settings. While it's off, nothing plays and the CPU meter reads OFF.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ENGINE-001 | `Cmd+Option+Shift+E` | `Ctrl+Alt+Shift+E` | `global` | Turn the audio engine on or off | runs it |

Arguments: none (send `{}`).

Result: [`SwitchResult`](Command-reference-types#switchresult).

### Area `automation`

#### `automation.copy`

**Copy Automation**. Permission: `read`. Contexts: `arrangement`, `envelope`.

Copies the shape of the envelopes the time selection covers to the Arrangement's clipboard, for `automation.paste`: the shape over the span, with its positions from the span's start, its values as positions on each parameter's travel, and its bends. The clipboard isn't part of the set, and copying changes nothing in it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends, after `start`. Left out, the time selection's end. |
| `lanes` | array or null | no | The lanes the shape is in: each a track and the parameter its automation lane shows. Left out, the automation lanes the time selection covers. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start. |

Result: [`EnvelopeClipboardState`](Command-reference-types#envelopeclipboardstate).

#### `automation.cut`

**Cut Automation**. Permission: `destructive`. Contexts: `arrangement`, `envelope`.

Copies the shape of the envelopes the time selection covers, as `automation.copy` does, then deletes it, as `automation.delete_range` does: the breakpoints inside the span go, and the envelope's values at the span's edges are kept, so it runs straight across the span. Because it removes the person's work, an agent asks first.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends, after `start`. Left out, the time selection's end. |
| `lanes` | array or null | no | The lanes the shape is in: each a track and the parameter its automation lane shows. Left out, the automation lanes the time selection covers. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start. |

Result: [`AutomationResult`](Command-reference-types#automationresult).

#### `automation.delete`

**Delete Automation**. Permission: `destructive`. Contexts: `global`.

Deletes all of one of a track's parameters' automation: its envelope and every breakpoint on it, as Delete Automation in the control's context menu does. The control's value stays where it is and the parameter follows it again. Nothing changes if the parameter has no automation.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track the parameter belongs to. |
| `target` | [`AutomationTarget`](Command-reference-types#automationtarget) | yes | The parameter. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `automation.delete_breakpoint`

**Delete Automation Breakpoint**. Permission: `edit`. Contexts: `global`.

Deletes one of a track's automation breakpoints, so the segments either side of it become the one starting at the breakpoint before it, as clicking a breakpoint on an automation lane does. Deleting the last one takes the parameter's envelope with it, so the parameter follows its control again. A position with no breakpoint is refused.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track the parameter belongs to. |
| `target` | [`AutomationTarget`](Command-reference-types#automationtarget) | yes | The parameter. |
| `at` | [`Ticks`](Command-reference-types#ticks) | yes | Where the breakpoint is. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `automation.delete_range`

**Delete Automation Range**. Permission: `destructive`. Contexts: `arrangement`, `envelope`.

Deletes the shape of the envelopes the time selection covers over the span: the breakpoints inside it go, and the envelope's values at the span's edges are kept with a breakpoint at each, so the envelope runs straight across the span and is unchanged outside it. The clips and the other envelopes stay as they are. Because it removes the person's work, an agent asks first.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends, after `start`. Left out, the time selection's end. |
| `lanes` | array or null | no | The lanes the shape is in: each a track and the parameter its automation lane shows. Left out, the automation lanes the time selection covers. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start. |

Result: [`AutomationResult`](Command-reference-types#automationresult).

#### `automation.duplicate`

**Duplicate Automation**. Permission: `edit`. Contexts: `arrangement`, `envelope`.

Writes a copy of the shape the time selection covers straight after the span, and makes the copy the time selection, so running it again repeats the shape. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends, after `start`. Left out, the time selection's end. |
| `lanes` | array or null | no | The lanes the shape is in: each a track and the parameter its automation lane shows. Left out, the automation lanes the time selection covers. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start. |

Result: [`AutomationResult`](Command-reference-types#automationresult).

#### `automation.insert_shape`

**Insert Shape**. Permission: `edit`. Contexts: `arrangement`, `envelope`.

Writes a ready-made shape into the envelopes of the lanes the time selection covers, over the span, replacing each envelope there: `sine`, `triangle`, `sawtooth`, `inverse_sawtooth` or `square` run one cycle between the bottom and top of the parameter's range, and `rise`, `fall`, `rise_to`, `fall_to` and `adsr` join the envelope's value before or after the span. With no time selection, the span is one grid step from the insert marker. The breakpoints follow the shape within 1% of the parameter's travel, and the envelope outside the span stays as it was. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `shape` | [`Shape`](Command-reference-types#shape) | yes | The shape to write. |
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends, after `start`. Left out, the time selection's end, or one grid step after the insert marker. |
| `lanes` | array or null | no | The lanes to write it in: each a track and the parameter its automation lane shows. Left out, the automation lanes the time selection covers, or those the selected tracks show. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start, or the insert marker. |

Result: [`AutomationResult`](Command-reference-types#automationresult).

#### `automation.move_breakpoint`

**Move Automation Breakpoint**. Permission: `edit`. Contexts: `global`.

Moves one of a track's automation breakpoints from `at` to `to` and, with `value`, to that value, as dragging it on an automation lane does. `to` is 0 (1.1.1) or later and mustn't land on another breakpoint of the same envelope, and `value` is in the parameter's own units. Without `value` the breakpoint keeps its value. A position with no breakpoint is refused.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track the parameter belongs to. |
| `target` | [`AutomationTarget`](Command-reference-types#automationtarget) | yes | The parameter. |
| `at` | [`Ticks`](Command-reference-types#ticks) | yes | Where the breakpoint is now. |
| `to` | [`Ticks`](Command-reference-types#ticks) | yes | Where it goes: 0 (1.1.1) or later, and not where another breakpoint of the same envelope already is. |
| `value` | number or null | no | The value it takes there, in the parameter's own units, or `null` (or nothing) to keep the value it has. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `automation.move_breakpoints`

**Move Automation Breakpoints**. Permission: `edit`. Contexts: `arrangement`, `envelope`.

Moves several breakpoints of one track's parameter at once, as dragging a selected breakpoint on an automation lane does: each moves `by` ticks in time and `share` of the parameter's travel in value, staying within the parameter's range, and a breakpoint the moved ones pass over is removed. `at` names the breakpoints to move, where they are now. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track the parameter belongs to. |
| `target` | [`AutomationTarget`](Command-reference-types#automationtarget) | yes | The parameter: a mixer control, a send, or a device parameter. |
| `at` | array of [`Ticks`](Command-reference-types#ticks) | yes | The breakpoints to move, where they are now. |
| `by` | [`Ticks`](Command-reference-types#ticks) | yes | How far to move them in time, in ticks; negative is earlier. |
| `share` | number | yes | How far to move their values, as a share of the parameter's travel: 0.1 is a tenth of the way up the control, and −0.1 a tenth down. |

Result: [`AutomationResult`](Command-reference-types#automationresult).

#### `automation.paste`

**Paste Automation**. Permission: `edit`. Contexts: `arrangement`, `envelope`.

Pastes the clipboard's shape into the envelopes the time selection covers, starting at `at` (left out, the time selection's start or the insert marker) and replacing each envelope over the shape's length. Each value lands at the same position on the target parameter's travel, so a shape pastes onto another parameter. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `at` | [`Position`](Command-reference-types#position) or null | no | Where the shape starts. Left out, the time selection's start, or the insert marker. |
| `lanes` | array or null | no | The lanes the shape is pasted into: each a track and the parameter its automation lane shows. Left out, the automation lanes the time selection covers. |

Result: [`AutomationResult`](Command-reference-types#automationresult).

#### `automation.re_enable`

**Re-Enable Automation**. Permission: `edit`. Contexts: `global`.

Turns every overridden envelope in the song back on, as the Control Bar's Re-Enable Automation button does: every automated control that a hand move turned off follows its envelope again. It's one undo step, and nothing changes when no envelope is overridden. Use `automation.re_enable_for` for one parameter.

Default keys: none.

Arguments: none (send `{}`).

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `automation.re_enable_for`

**Re-Enable Automation for a Parameter**. Permission: `edit`. Contexts: `global`.

Turns one parameter's overridden envelope back on, as Re-Enable Automation in that control's context menu does. `track` and `target` name the parameter the same way `automation.set_breakpoint` does. Nothing changes if the parameter's envelope isn't overridden.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track the parameter belongs to. |
| `target` | [`AutomationTarget`](Command-reference-types#automationtarget) | yes | The parameter. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `automation.select_breakpoint`

**Select Automation Breakpoint**. Permission: `read`. Contexts: `arrangement`, `envelope`.

Selects a breakpoint in a track's automation lane, as Enter or Option-click does: the lane gets the keyboard, the insert marker moves to the breakpoint, and an edit begins that ends when the selection is cleared with `at` `null` (keeping the changes) or the focus leaves; every change in between is one undo step. `at` may be a position where no breakpoint is yet, for `automation.set_breakpoint` to make one there as part of the same edit. `arrangement.state` reports the selection. Changes nothing in the set itself.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track whose automation lane holds the breakpoint. |
| `target` | [`AutomationTarget`](Command-reference-types#automationtarget) | yes | The parameter the lane shows. |
| `at` | [`Ticks`](Command-reference-types#ticks) or null | no | The position of the breakpoint to select, or `null` to keep the edit and select none. |

Result: [`EnvelopeKeyState`](Command-reference-types#envelopekeystate).

#### `automation.select_segment`

**Select Automation Segment**. Permission: `read`. Contexts: `arrangement`, `envelope`.

Selects a segment in a track's automation lane, as clicking near it does: its two breakpoints are drawn in the selection colour and move together when it is dragged. `at` is the breakpoint the segment starts at, or `null` to select no segment. Changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track whose automation lane holds the segment. |
| `target` | [`AutomationTarget`](Command-reference-types#automationtarget) | yes | The parameter the lane shows. |
| `at` | [`Ticks`](Command-reference-types#ticks) or null | no | The breakpoint the segment starts at, or `null` to select no segment. |

Result: [`AutomationResult`](Command-reference-types#automationresult).

#### `automation.set_breakpoint`

**Set Automation Breakpoint**. Permission: `edit`. Contexts: `global`.

Sets one of a track's automatable parameters at `at` on its envelope, adding a breakpoint there or replacing the value of the one that's there, as clicking or dragging a breakpoint on an automation lane does. `target` names the parameter: `{"type": "mixer", "param": "volume"}`, `{"type": "send", "to": <return track>}`, or `{"type": "device", "device": <device>, "param": <parameter>}`, or, on an audio track, a sound setting of its audio clips: `{"type": "clip", "param": "formants"}` (`gain` as linear gain, `transpose` in semitones, `detune` in cents, `high_quality`, `sample_offset` in sixteenths, and the warp modes' controls), which drives that setting of every audio clip on the track as it plays. A parameter with no envelope yet gets its first breakpoint and its envelope drives it from then on. Values are in the parameter's own units: volume as linear gain, pan from -1 to 1, the Track Activator 1 for muted, and a device parameter as the device's own value. `at` is 0 (1.1.1) or later. The value between two breakpoints follows the segment's shape: the straight line unless `automation.set_curve` bent it; before the first and after the last the nearest one's value holds.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track the parameter belongs to. |
| `target` | [`AutomationTarget`](Command-reference-types#automationtarget) | yes | The parameter: a mixer control, a send, or a device parameter. |
| `at` | [`Ticks`](Command-reference-types#ticks) | yes | Where the breakpoint sits: 0 (1.1.1) or later. |
| `value` | number | yes | The value there, in the parameter's own units. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `automation.set_curve`

**Curve Automation Segment**. Permission: `edit`. Contexts: `global`.

Curves one of a track's automation segments, as holding Alt (Windows) or Option (macOS) while dragging a line segment on an automation lane does. `track` and `target` name the parameter as `automation.set_breakpoint` does, and `at` is the position of the breakpoint the segment starts at. `bend` is a signed number from -1 to 1: 0 is the straight line, the sign chooses which side the segment bows to, and its size how far. Between the two breakpoints the value is `from + (to - from) * t^(2^bend)`, `t` running from 0 at the segment's start to 1 at its end, so the value stays between the two breakpoints' values. A bend of 0 straightens the segment again, as the same drag with a double-click does. Refused when no breakpoint is at `at`, or when `at` is the last breakpoint, with no segment after it. Beatlayer's own law: Live's curved shape isn't measured yet.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track the parameter belongs to. |
| `target` | [`AutomationTarget`](Command-reference-types#automationtarget) | yes | The parameter. |
| `at` | [`Ticks`](Command-reference-types#ticks) | yes | Where the segment starts: the breakpoint there. |
| `bend` | number | yes | The bend, from −1 to 1: 0 is the straight line, and the sign chooses which side the segment bows to. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `automation.set_envelope`

**Set Automation Envelope**. Permission: `edit`. Contexts: `global`.

Replaces one of a track's parameter's envelope with the breakpoints given, as the automation editing commands do when they write a shape over a span of time. `track` and `target` name the parameter as `automation.set_breakpoint` does, and `points` are the envelope's breakpoints in position order, each with its position in ticks, its value in the parameter's own units, and the bend of the segment starting at it. The breakpoints must be in order, no two at one position, and no position before 1.1.1; an empty list takes the parameter's automation with it. The envelope keeps driving the parameter.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track the parameter belongs to. |
| `target` | [`AutomationTarget`](Command-reference-types#automationtarget) | yes | The parameter. |
| `points` | array of [`Breakpoint`](Command-reference-types#breakpoint) | yes | The envelope's breakpoints, in position order. Empty takes the parameter's automation with it. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `automation.simplify`

**Simplify Envelope**. Permission: `edit`. Contexts: `arrangement`, `envelope`.

Replaces the breakpoints of the lanes the time selection covers, inside the span, with as few as keep each envelope within 0.5% of the parameter's travel of what it was, using curved segments where one follows the shape. The values at the span's edges and the envelope outside the span are kept, and no breakpoint is added. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends, after `start`. Left out, the time selection's end. |
| `lanes` | array or null | no | The lanes the shape is in: each a track and the parameter its automation lane shows. Left out, the automation lanes the time selection covers. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start. |

Result: [`AutomationResult`](Command-reference-types#automationresult).

#### `automation.skew`

**Skew Automation**. Permission: `edit`. Contexts: `arrangement`, `envelope`.

Tilts the top or bottom edge of the box round a span's values, as dragging a corner handle of a time selection in an automation lane does: `at_start` and `at_end` are where the `edge` runs at the span's start and end, as shares of the parameter's travel, and each breakpoint in the span moves to the same position between the bottom and top edges at its own time. The top edge can't pass the bottom. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `edge` | [`SkewEdge`](Command-reference-types#skewedge) | yes | The edge to tilt. |
| `at_start` | number | yes | Where the edge goes at the span's start, as a share of the parameter's travel. |
| `at_end` | number | yes | Where it goes at the span's end. |
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends. Left out, the time selection's end. |
| `lanes` | array or null | no | The lanes, as for `automation.copy`. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start. |

Result: [`AutomationResult`](Command-reference-types#automationresult).

#### `automation.stretch_time`

**Stretch Automation in Time**. Permission: `edit`. Contexts: `arrangement`, `envelope`.

Stretches the breakpoints in the span into a new span, as dragging the left or right handle of a time selection in an automation lane does: each moves to the same place in the new span, and the time selection follows. A breakpoint outside the span that a moving end passes over is removed; with `carry`, the breakpoints beyond that end move with it instead. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `carry` | boolean | no | Move the breakpoints beyond a moving end with it, instead of removing the ones it passes over. |
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends now. Left out, the time selection's end. |
| `lanes` | array or null | no | The lanes, as for `automation.copy`. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts now. Left out, the time selection's start. |
| `to_end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends afterwards. Left out, where it ends now. |
| `to_start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts afterwards. Left out, where it starts now. |

Result: [`AutomationResult`](Command-reference-types#automationresult).

#### `automation.stretch_values`

**Stretch Automation Values**. Permission: `edit`. Contexts: `arrangement`, `envelope`.

Stretches the values of the breakpoints in the span between a new bottom and top edge, as dragging the top or bottom handle of a time selection in an automation lane does: each moves to the same position between the new edges as it had between the old, which are the whole travel, and a value past the parameter's range is clipped to it. `bottom` and `top` are shares of the travel, and the bottom can't pass the top. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `bottom` | number | no | Where the box's bottom edge goes, as a share of the parameter's travel: 0 is the bottom of the control, which is where it starts. It can't pass `top`. |
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the span ends. Left out, the time selection's end. |
| `lanes` | array or null | no | The lanes, as for `automation.copy`. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the span starts. Left out, the time selection's start. |
| `top` | number | no | Where the box's top edge goes: 1 is the top of the control, which is where it starts. Past 1 or below 0, values are clipped to the travel. |

Result: [`AutomationResult`](Command-reference-types#automationresult).

### Area `browser`

#### `browser.add_folder`

**Add Folder to Browser...**. Permission: `external`. Contexts: `global`, `browser-sidebar`.

Adds the folder at `path` to the browser's Places, after Current Project, without moving or changing it, and indexes its files in the background so search finds them. Added folders are kept between launches; adding one twice changes nothing. A person choosing the menu item or the sidebar's Add Folder... picks the folder in a dialog.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | The folder's path. |

Result: [`BrowserState`](#browserstate).

#### `browser.add_label`

**Add Label**. Permission: `edit`. Contexts: `global`, `browser`.

Keeps what the browser shows as a saved label, as the Results bar's Add Label button does: the label it was made under, the search words and the selected tags. It goes at the end of the Library section, named after its words and tags, with its name open for editing (`browser.state`'s `renaming_label`); `browser.rename_label` finishes it. Choosing it lists what those words and tags find under that label now. Refused when there are no search words and no selected tags. Kept in the browser's database.

Default keys: none.

Arguments: none (send `{}`).

Result: [`BrowserState`](#browserstate).

#### `browser.add_tag`

**Add Browser Tag**. Permission: `edit`. Contexts: `global`, `browser`.

Makes a tag in the browser: in the group `group`, or under the tag `parent`, which makes it a subtag. A subtag can't hold another subtag. Changes the browser's database.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | The tag's name. |
| `group` | string or null | no | The group to make it in, by its name. Left out with `parent` left out too, the first group. |
| `parent` | string or null | no | The tag to make it under, by its full name or its own name. It becomes a subtag. |

Result: [`TagsState`](Command-reference-types#tagsstate).

#### `browser.add_tag_group`

**Add Browser Tag Group**. Permission: `edit`. Contexts: `global`, `browser`.

Makes a tag group in the browser, named `name`, at the end of the list. Changes the browser's database.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | The group's name. |

Result: [`TagsState`](Command-reference-types#tagsstate).

#### `browser.add_to_arrangement`

**Add Files to Arrangement**. Permission: `external`. Contexts: `arrangement`, `browser`.

Puts audio files into the Arrangement as clips, as dragging them from the browser does: onto the audio track `track` starting at `at` (or the insert marker), one after another; or, with no `track`, onto a new audio track below the last track (the drop area), named after the first file. With `spread`, each file goes on a track of its own, new tracks below the target. Each clip is named after its file and lasts as long as the file plays at the song's tempo. A clip placed over part of another replaces that part: the other is shortened, split around it, or removed, so a track never plays two clips at once; when a clip on `track` ends after `at`, it's destructive as well as external. One undo step. Reads the files, outside the project, and registers them so the set keeps them.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `paths` | array of string | yes | The audio files, in the order they go down. |
| `at` | [`Ticks`](Command-reference-types#ticks) or null | no | Where the first clip starts. Left out, the insert marker. It isn't snapped: snap first if you want the grid. |
| `spread` | boolean | no | Put each file on a track of its own (as dropping with Cmd or Ctrl held does), new tracks going below the target, instead of one after another on one track. |
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The audio track to put them on. Left out (or `null`), a new audio track below the last track, as dropping in the drop area does. |

Result: [`AddResult`](Command-reference-types#addresult).

#### `browser.back`

**Browser History Back**. Permission: `external`. Contexts: `global`, `browser`.

Goes back one step in the browser's history, as Browse Back and Cmd-[ (Ctrl-[) do, showing that step's label, search words, selected tags, open folders and selection. A step is taken when the label changes, when the selected tags change, and when a search starts or its words change (changes in a row make one step); the history holds 100 steps and isn't kept between launches. Refused at the first step (`browser.state`'s `can_back`).

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-BRW-011 | `Cmd+LeftBracket` | `Ctrl+LeftBracket` | `browser` | Go back in the browser's history | runs it |

Arguments: none (send `{}`).

Result: [`BrowserState`](#browserstate).

#### `browser.clear_filters`

**Clear Browser Filters**. Permission: `external`. Contexts: `global`, `browser`, `browser-search`.

Clears the selected filter tags and the search words (`words` and `tags`, both true if left out), as the Results bar's Clear button and Esc in the search field do. Changes nothing, but lists files outside the project.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `tags` | boolean or null | no | Clear the selected tags. Left out, true. |
| `words` | boolean or null | no | Clear the search words. Left out, true. |

Result: [`BrowserState`](#browserstate).

#### `browser.delete_tag`

**Delete Browser Tag**. Permission: `destructive`. Contexts: `global`, `browser`.

Deletes a tag or a group in the browser: `tag` for a tag, by its full name (`Format|CLAP`) or its own name, `group` for a group, by its name. Deleting a group deletes its tags. Beatlayer's own tags and groups can't be deleted. A deleted tag is gone from every item that carried it, and undo can't bring it back. When saved labels use the tag (or the group's tags) the command is refused, naming them, unless `confirm` is true; the labels then leave it out.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `confirm` | boolean | no | Delete although saved labels use the tag or the group's tags: they then leave it out. Otherwise the command is refused, naming them (spec: browser-tags R8). |
| `group` | string or null | no | The group to delete, by its name. |
| `tag` | string or null | no | The tag to delete, by its full name or its own name. |

Result: [`TagsState`](Command-reference-types#tagsstate).

#### `browser.filter`

**Filter Browser**. Permission: `external`. Contexts: `global`, `browser`.

Selects filter tags, as clicking tag buttons in the Filter View does. Without `add`, each tag in `tags` becomes the only one selected in its group (a tag that is already the only one is cleared). With `add`, each tag is added to its group's selection, or taken out if it is in it already. The list then holds the items under the label that carry, for each group with a selection, at least one of its selected tags, and match every search word. Selected tags stay when another Library label is chosen. Changes nothing, but lists files outside the project.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `tags` | array of string | yes | The tags, by their full names or their own names. |
| `add` | boolean | no | Add the tags to their groups' selections, or take a selected one out, as Cmd-click (Ctrl-click) does. Otherwise each tag is the only one selected in its group, and a tag that is already the only one is cleared. |

Result: [`BrowserState`](#browserstate).

#### `browser.focus_search`

**Search in Browser**. Permission: `read`. Contexts: `global`.

Shows the browser, chooses the All label, and puts the keyboard focus in the search field, as Cmd-F (Ctrl-F) does, so typing searches. Changes nothing.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-BRW-006 | `Cmd+F` | `Ctrl+F` | `global` | Search the browser | runs it |

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `browser.forward`

**Browser History Forward**. Permission: `external`. Contexts: `global`, `browser`.

Goes forward one step in the browser's history, as Browse Forward and Cmd-] (Ctrl-]) do. Refused at the last step (`browser.state`'s `can_forward`).

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-BRW-012 | `Cmd+RightBracket` | `Ctrl+RightBracket` | `browser` | Go forward in the browser's history | runs it |

Arguments: none (send `{}`).

Result: [`BrowserState`](#browserstate).

#### `browser.load_selected`

**Load Selected Item**. Permission: `external`. Contexts: `browser`.

Loads the browser's selected audio files into the Arrangement, as Enter or a double-click does: onto the selected track at the insert marker if it's an audio track, otherwise onto a new audio track below the last one, one after another, as one undo step. A clip placed over part of another replaces that part, so when a clip on that track ends after the insert marker it's destructive as well as external. A selected preset file, or a device or rack listed under a label (Drums, Instruments, Audio Effects, MIDI Effects or Modulators), is added to the shown track as `device.add_preset` and `device.add` add it, and a chain preset to the chain list's rack (`chain.load_preset`). While a device is being hot-swapped (`device.hot_swap`), a selected preset or device replaces it instead (`device.replace`), as does a chain preset the chain armed by its Hot-Swap button (`chain.load_preset`); a selected audio file loads into it if the device plays samples (the sampler, or the eight-slot drum sampler, into its selected slot: `device.load_sample`). With one plug-in selected it loads that plug-in instead, as `plugin.load` does: onto the selected track (a new track when none is), an instrument onto a new MIDI track when the selected track holds audio, or in place of the device being hot-swapped. Reads the files, outside the project.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-BRW-004 | `Enter` | `Enter` | `browser` | Load the selected item | runs it |

Arguments: none (send `{}`).

Result: [`AddResult`](Command-reference-types#addresult).

#### `browser.move_label`

**Move Label**. Permission: `edit`. Contexts: `global`, `browser`, `browser-sidebar`.

Moves a Library label or a saved label to `position` within the Library section, as dragging it does; All stays first, so 1 is the earliest place another label can take. Kept for the next start.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `label` | [`Label`](Command-reference-types#label) | yes | The Library label or saved label to move. |
| `position` | integer, at least 0 | yes | Where it goes in the Library section: 0 is the first place, which All keeps, so 1 is the first place anything else can take. |

Result: [`BrowserState`](#browserstate).

#### `browser.move_tag`

**Move Browser Tag**. Permission: `edit`. Contexts: `global`, `browser`.

Moves a tag or a group in the browser to `position`: 0 is the first place in its group, or the first in the list for a group. Beatlayer's own tags and groups can't be moved. Changes the browser's database.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `position` | integer | yes | Where it goes: 0 is the first place in its group or the list. |
| `group` | string or null | no | The group to move, by its name. |
| `tag` | string or null | no | The tag to move, by its full name or its own name. |

Result: [`TagsState`](Command-reference-types#tagsstate).

#### `browser.open_folder`

**Open Folder**. Permission: `external`. Contexts: `browser`.

Opens or closes a folder in the browser's content pane, listing its folders and audio files indented under it (in the Plug-Ins label, a vendor's folder and its plug-ins). Opening a folder closes the other open folders it isn't inside, unless `keep_others` (Cmd or Ctrl held). Right and Left do this on the selected folder. Changes nothing, but reads folders outside the project.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | The folder, as a row of the content pane gives it. |
| `keep_others` | boolean | no | Keep the other open folders open, as holding Cmd (Ctrl) does. Otherwise opening a folder closes every open folder it isn't inside. |
| `open` | boolean or null | no | Open (true) or close (false). Left out, it toggles. |

Result: [`BrowserState`](#browserstate).

#### `browser.open_place`

**Open Browser Label**. Permission: `external`. Contexts: `browser`, `browser-sidebar`.

Chooses a label in the browser's sidebar and shows its contents: a place's folders and audio files, the places themselves under `all`, every audio file under `samples`. Ends any search. Up and Down in the sidebar do this. Changes nothing, but reads folders outside the project.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `label` | [`Label`](Command-reference-types#label) | yes | The label to choose. |

Result: [`BrowserState`](#browserstate).

#### `browser.preview`

**Preview**. Permission: `external`. Contexts: `browser`.

Previews an audio file (`path`, or the selected file): plays it once from its start through the main output, at the preview volume, on a voice of its own, replacing any preview, whether or not the Preview switch is on, as Shift-Enter and Right do. The file is decoded in the background, so it starts a moment later; `browser.state` reports it loading, then playing. Never changes the set. Plays through the audio device.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string or null | no | The audio file to preview. Left out, the selected file. |

Result: [`PreviewState`](Command-reference-types#previewstate).

#### `browser.remove_folder`

**Remove from Sidebar**. Permission: `edit`. Contexts: `browser-sidebar`.

Takes a folder the person added out of the browser's Places, as its context menu's Remove from Sidebar does. The folder and its files stay on disk. The User Library and Current Project can't be removed.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | The folder's path. |

Result: [`BrowserState`](#browserstate).

#### `browser.remove_label`

**Remove Label**. Permission: `destructive`. Contexts: `global`, `browser`, `browser-sidebar`.

Deletes a saved label, as Remove in its context menu does. Nothing else is deleted: not the files, the tags or the search words it kept. It can't be brought back.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `label` | [`Label`](Command-reference-types#label) | yes | The saved label to delete. |

Result: [`BrowserState`](#browserstate).

#### `browser.rename_file`

**Rename Browser File**. Permission: `external`. Contexts: `browser`.

Renames the file whose name is open for editing in the browser (or the file at `path`) to `name`, keeping its extension, as typing a name and pressing Enter does after a clip is saved. A name another file in the folder has is refused. Without a `name` the name is kept and editing ends, as Esc does. Renames a file outside the project.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string or null | no | The new name, without the extension. Left out (or `null`), the name is kept and editing ends, as Esc does. |
| `path` | string or null | no | The file to rename. Left out, the file whose name is open for editing. |

Result: [`BrowserState`](#browserstate).

#### `browser.rename_label`

**Rename Label**. Permission: `edit`. Contexts: `browser-sidebar`.

Renames a saved label or a Library label, as Rename (Cmd-R) in its context menu does (`label`, or the chosen label). With `name`, the label has that name (empty gives a Library label its own name back). Without it, the name opens for editing, or, if it is open already, editing ends and the name is kept. A place's label (the User Library, Current Project, an added folder) takes its folder's name and isn't renamed. Kept for the next start.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-008 | `Cmd+R` | `Ctrl+R` | `global` | Rename the selection | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `label` | [`Label`](Command-reference-types#label) or null | no | The label to rename. Left out, the chosen label. |
| `name` | string or null | no | The new name; empty gives a Library label its own name back. Left out, the label's name opens for editing, or, if it's open already, editing ends and the name is kept. |

Result: [`BrowserState`](#browserstate).

#### `browser.rename_tag`

**Rename Browser Tag**. Permission: `edit`. Contexts: `global`, `browser`.

Renames a tag or a group in the browser: `tag` for a tag, by its full name (`Format|CLAP`) or its own name, `group` for a group, by its name; `name` is the new name. Beatlayer's own tags and groups can't be renamed. Renaming a tag keeps it on every item that carries it. Changes the browser's database.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | The new name. |
| `group` | string or null | no | The group to rename, by its name. |
| `tag` | string or null | no | The tag to rename, by its full name or its own name. |

Result: [`TagsState`](Command-reference-types#tagsstate).

#### `browser.reset_label_order`

**Reset Label Order**. Permission: `edit`. Contexts: `global`, `browser`, `browser-sidebar`.

Puts the Library labels back in their first order, the saved labels after them, as Reset Label Order in the Library heading's context menu does. Hidden labels stay hidden.

Default keys: none.

Arguments: none (send `{}`).

Result: [`BrowserState`](#browserstate).

#### `browser.reset_tag_order`

**Reset Browser Tag Order**. Permission: `edit`. Contexts: `global`, `browser`.

Puts every tag group and tag in the browser back in the order it was made in, as Reset Order in the Tag Editor's context menu does. Changes the browser's database.

Default keys: none.

Arguments: none (send `{}`).

Result: [`TagsState`](Command-reference-types#tagsstate).

#### `browser.scrub_preview`

**Scrub Preview**. Permission: `external`. Contexts: `browser`.

Moves a playing warped preview to `position` (in seconds) or `fraction` (0 to 1). While the transport runs it moves on the next step of the global launch quantisation; while stopped it moves at once. With Raw on or on an unwarped preview, does nothing.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `fraction` | number or null | no | Where in the preview to scrub to, as a fraction from 0 (the start) to 1 (the end). Give this or `position`. |
| `position` | number or null | no | Where in the preview to scrub to, in seconds from its start. Give this or `fraction`. |

Result: [`PreviewState`](Command-reference-types#previewstate).

#### `browser.search`

**Browser Search**. Permission: `external`. Contexts: `global`, `browser`, `browser-search`.

Searches the browser by file name, as typing in its search field does: an item matches when every word in `query` appears in its name, ignoring case. Under `all` and `samples` it searches every place (User Library, Current Project, added folders; `samples` only audio files), under a place that place. Returns the browser's state with the results as its rows, in name order; an empty query ends the search. Changes nothing, but lists files outside the project.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | The words to find. Empty ends the search. |
| `label` | [`Label`](Command-reference-types#label) or null | no | Search under this label instead of the chosen one: `all` searches every place. |

Result: [`BrowserState`](#browserstate).

#### `browser.select`

**Select in Browser**. Permission: `external`. Contexts: `browser`.

Selects items in the browser's content pane by path (or, in the Plug-Ins label, by the row's key), replacing the selection or, with `add`, adding to it, as clicking, Shift-clicking, and Up and Down do. While the Preview switch is on, selecting one audio file previews it through the audio device; selecting anything else stops the preview. Changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `paths` | array of string | yes | The items to select, by path, as rows of the content pane give them. Empty clears the selection. |
| `add` | boolean | no | Add them to the selection instead of replacing it. |

Result: [`BrowserState`](#browserstate).

#### `browser.set_columns`

**Set Browser Columns**. Permission: `edit`. Contexts: `global`, `browser`.

Sets the content pane's columns: `shown`, the optional columns after Name (date_modified, size, kind, length, sample_rate, channels) in their order; `sort`, the column the list is sorted by, with `descending` to reverse it (folders stay first; ties go by name); and `file_extensions`, whether names show their extensions. Fields left out keep their values. Kept for the next start.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `descending` | boolean or null | no | Reverse the order. |
| `file_extensions` | boolean or null | no | Show file extensions in names. |
| `shown` | array or null | no | The optional columns shown, in their order after Name. |
| `sort` | [`Column`](Command-reference-types#column) or null | no | The column to sort by. |

Result: [`BrowserState`](#browserstate).

#### `browser.set_filter_groups`

**Set Filter Groups**. Permission: `edit`. Contexts: `global`, `browser`.

Chooses which filter groups a label shows in the Filter View (`label`, or the chosen one): `group` with `shown` true (the default) or false shows or hides that group; `show_all` shows every group; `reset` puts the label's groups back to the default ones. Give one of `group`, `show_all` and `reset`. Kept for the next start.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `group` | string or null | no | The group to show or hide, by its name. |
| `label` | [`Label`](Command-reference-types#label) or null | no | The label whose groups change. Left out, the chosen label. |
| `reset` | boolean | no | Put the label's groups back to its default ones. |
| `show_all` | boolean | no | Show every group. |
| `shown` | boolean or null | no | Show (true) or hide (false) `group`. Left out, true. |

Result: [`FilterViewState`](Command-reference-types#filterviewstate).

#### `browser.set_filter_view`

**Show Filter View**. Permission: `edit`. Contexts: `global`, `browser`.

Shows or hides the Filter View, the tag groups at the top of the browser's content pane, as Cmd-Option-G (Ctrl-Alt-G) and View > Show Filter View do. It shows in a new install. Left out, `show` toggles. Kept for the next start. Read the Filter View in `browser.state`'s `filter_view`.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-BRW-013 | `Cmd+Option+G` | `Ctrl+Alt+G` | `browser` | Show or hide the filter view | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `show` | boolean or null | no | Whether the Filter View shows. Left out, it toggles. |

Result: [`FilterViewState`](Command-reference-types#filterviewstate).

#### `browser.set_label_icon`

**Choose Label Icon**. Permission: `edit`. Contexts: `global`, `browser`, `browser-sidebar`.

Gives a label one of Beatlayer's icons (`icon`: star, heart, circle, square, triangle, diamond, bolt, note, wave or cross), or takes it away (Reset Icon) when `icon` is left out. All, User Library and Current Project keep theirs. Kept for the next start.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `label` | [`Label`](Command-reference-types#label) | yes | The label to give an icon. |
| `icon` | string or null | no | One of [`LABEL_ICONS`]. Left out (or `null`), Reset Icon. |

Result: [`BrowserState`](#browserstate).

#### `browser.set_label_shown`

**Show Label in Sidebar**. Permission: `edit`. Contexts: `global`, `browser`, `browser-sidebar`.

Shows or hides a Library label or a saved label in the sidebar, as the check boxes in the Library section's Edit mode do. All can't be hidden. Hiding the chosen label chooses All. Kept for the next start.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `label` | [`Label`](Command-reference-types#label) | yes | The Library label or saved label. |
| `shown` | boolean | yes | Whether the sidebar shows it. |

Result: [`BrowserState`](#browserstate).

#### `browser.set_preview`

**Browser File Preview**. Permission: `edit`. Contexts: `global`, `browser`.

Sets the browser's Preview switch (`on`): while it's on, selecting an audio file previews it. Also sets the preview volume (`volume`, a linear gain from 0, silence, to 2, about +6 dB; 1 is unity), which is the Main track's Preview/Cue volume. With no arguments it toggles the switch. Switching it off stops a preview. Both are kept for the next start.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | The Preview switch. Left out with `volume` left out too, it toggles. |
| `volume` | number or null | no | The preview volume as a linear gain, from 0 (silence) to 2 (about +6 dB); values outside are brought within it. |

Result: [`PreviewState`](Command-reference-types#previewstate).

#### `browser.set_raw`

**Raw Preview**. Permission: `edit`. Contexts: `global`, `browser`.

Sets the browser's Raw switch (`raw`): with Raw on, previews play once from the start at the file's original tempo; with Raw off, audio files preview at the set's tempo and loop. With no arguments it toggles the switch. Kept for the next start.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `raw` | boolean or null | no | The Raw switch. Left out, it toggles. |

Result: [`PreviewState`](Command-reference-types#previewstate).

#### `browser.show_file`

**Show in Browser**. Permission: `external`. Contexts: `browser`, `clip-view`, `sample-editor`.

Shows an audio file in the browser, as Show in Browser does in the Sample Editor: shows the browser, chooses the place the file lies in, opens the folders down to it and selects it. Name the file by `path`, or by the `clip` that plays it. Refused if the file lies in none of the browser's places; `browser.add_folder` adds one. Changes nothing in the set, but reads folders outside the project.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | An audio clip whose file to show. Give this or `path`. |
| `path` | string or null | no | The file to show, by path. Give this or `clip`. |

Result: [`BrowserState`](#browserstate).

#### `browser.show_quick_tags`

**Show Quick Tags**. Permission: `edit`. Contexts: `global`, `browser`.

Shows Quick Tags at the browser's content pane's bottom, or hides it, as the Filter View Menu's Show Quick Tags item does. Quick Tags shows the selected items' tags and adds one by typing its name. Whether it shows is kept for the next start.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `show` | boolean or null | no | Whether it shows. Left out, it toggles. |

Result: nothing (`null`).

#### `browser.show_tag_editor`

**Show Tag Editor**. Permission: `read`. Contexts: `global`, `browser`.

Shows the Tag Editor beside the browser's content pane, or hides it, as Cmd-Shift-E (Ctrl-Shift-E) and the Filter View Menu's Tag Editor item do. Whether it shows is kept for the next start.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-BRW-014 | `Cmd+Shift+E` | `Ctrl+Shift+E` | `browser` | Show or hide the tag editor | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `show` | boolean or null | no | Whether it shows. Left out, it toggles. |

Result: nothing (`null`).

#### `browser.state`

**Browser State**. Permission: `external`. Contexts: `global`, `browser`, `browser-sidebar`.

Reports what the browser shows: the sidebar's labels and places, the chosen label, the search text, the content pane's rows (folders and audio files, with open folders' contents under them, or the search results; `offset` and `limit` page through them, 100 at a time by default), the selection, the preview, and how far indexing has got. Changes nothing, but lists files outside the project.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | integer or null | no | How many rows to return, at most. Left out, 100. |
| `offset` | integer or null | no | The first row to return. Left out, 0. |

Result: [`BrowserState`](#browserstate).

#### `browser.stop_preview`

**Stop Preview**. Permission: `read`. Contexts: `global`, `browser`.

Stops the browser's preview, fading it out. Changes nothing else.

Default keys: none.

Arguments: none (send `{}`).

Result: [`PreviewState`](Command-reference-types#previewstate).

#### `browser.tag_items`

**Tag Items**. Permission: `edit`. Contexts: `global`, `browser`.

Puts tags on items in the browser, or takes them off (`attach` false puts them on). The items are named by their keys: a file or folder by its path, a plug-in by its format and identifier (`clap/org.example.synth`), a device or rack by its row's ID. The tags are named by their full names (`Format|CLAP`) or their own names. Beatlayer's own tags and a tag that comes from a folder can't be taken off. Changes the browser's database, not the files.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `items` | array of string | yes | The items to tag, by their keys. |
| `tags` | array of string | yes | The tags, by their full names or their own names. |
| `attach` | boolean or null | no | Put the tags on the items (true) or take them off (false). Left out, they're put on. |

Result: [`TagsState`](Command-reference-types#tagsstate).

#### `browser.tags`

**Browser Tags**. Permission: `external`. Contexts: `global`, `browser`.

Reports the browser's tag groups and their tags, in order: Beatlayer's own groups (Content, Format, Creator and Devices) and the person's. With `items`, the keys of the items to report on, it also says which tags each carries and where each comes from: its own, a folder's, or Beatlayer's. Changes nothing, but lists files outside the project.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `items` | array or null | no | The items to report on, by their keys. Left out, none are. |

Result: [`TagsState`](Command-reference-types#tagsstate).

### Area `chain`

#### `chain.add`

**Add Chain**. Permission: `edit`. Contexts: `device-view`.

Adds a chain to a rack at `index` in the rack's list of chains, where 0 is first. The chain has a new ID from the project, a `name` (left empty, a chain made with a device in it is named after the device's title and an empty one `Chain`), an optional `colour` (0 to 69), `info` text, a `mixer` (leave it out for a new chain's: `volume` 1, `pan` 0, `enabled` true, `solo` false) and its `devices`, each with a new ID, in the order for the kind of rack. A drum rack's chain also takes `receive`, `play`, `choke` and `sends`, and `is_return` makes it one of the rack's return chains (up to six, after the drum chains, audio effects only; a new one has `audio_to` null, which is the rack's own output); any other rack's chain keeps none of these. An empty chain passes its input straight to its mixer, which makes a dry path. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack. |
| `index` | integer, at least 0 | yes | Where the chain goes in the rack's list, from 0 to its length. |
| `chain` | [`Chain`](Command-reference-types#chain) | yes | The chain, with a new ID, and new IDs for its devices. An empty `name` becomes its first device's title, or `Chain` with none. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `chain.copy`

**Copy Chain**. Permission: `read`. Contexts: `rack-chains`.

Copies a rack's chain, or the chains selected in the chain list if `chain` is left out, with their devices, names, colours, info texts and mixers, to the chain clipboard for `chain.paste`. Changes nothing in the set.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-002 | `Cmd+C` | `Ctrl+C` | `global` | Copy | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) or null | no | The chain; the selected chains if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `chain.create`

**Create Chain**. Permission: `edit`. Contexts: `device-view`.

Makes a chain in a rack at `index` (the end if left out), as the chain list's drop area does, named after what it holds, and selects it: holding a new `device`, a device made from a `preset` file, or the existing device `move_device` moved out of where it is; with none of them it is empty. A `preset` that holds a rack makes a chain holding the rack, and one that holds a chain is loaded as `chain.load_preset` loads it. The chain must fit the rack's kind. In a drum rack a chain made without `index` receives the first pad from the view's first that holds no chain, and with `returns` it is a return chain, after the others. One undo step (Insert Chain).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack. |
| `device` | [`NewDevice`](Command-reference-types#newdevice) or null | no | A new device to put in it, as `device.add` describes one. |
| `index` | integer or null | no | Where the chain goes in the rack's list; the end if left out. |
| `move_device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | A device to move into it from where it is. |
| `preset` | string or null | no | A preset file: the chain holds a new device with its values. |
| `returns` | boolean | no | Make a return chain of a drum rack (the drop area of its return section): it goes after the drum chains and the rack's other return chains, holds audio effects only, and sends to the rack's own output. A drum rack holds six at most. |

Result: [`ChainAdded`](Command-reference-types#chainadded).

#### `chain.cut`

**Cut Chain**. Permission: `destructive`. Contexts: `rack-chains`.

Copies a rack's chain, or the selected chains if `chain` is left out, to the chain clipboard and deletes them: one undo step (Delete Chain). Because it removes the person's work an agent asks first.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-001 | `Cmd+X` | `Ctrl+X` | `global` | Cut | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) or null | no | The chain; the selected chains if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `chain.delete`

**Delete Chain**. Permission: `destructive`. Contexts: `rack-chains`.

Deletes the chains selected in the chain list, or `chains`, with their devices and automation: one undo step (Delete Chain). Undo restores them, but because it removes the person's work an agent asks first. `chain.remove` deletes one chain by its ID.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-005 | `Delete` | `Delete` | `global` | Delete | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chains` | array or null | no | The chains; the selected ones if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `chain.drop_on_track`

**Drop Chain on Track**. Permission: `edit`. Contexts: `device-view`.

Moves a chain's devices, in order and keeping their settings and running state, into a track's own chain at `index`, and deletes the chain, as dropping a chain on a track's Device View outside any rack does: the chain's mixer and zones stay behind. The devices must fit the track and Live's order. One undo step (Move Chain).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The chain whose devices move. |
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track whose own chain takes them. |
| `index` | integer or null | no | Where the first goes in the track's chain; after the track's chain's devices of the same place in Live's order if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `chain.duplicate`

**Duplicate Chain**. Permission: `edit`. Contexts: `rack-chains`.

Puts a copy of a rack's chain, or of each selected chain if `chain` is left out, with new IDs, straight after it: one undo step (Insert Chain).

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-004 | `Cmd+D` | `Ctrl+D` | `global` | Duplicate | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) or null | no | The chain; the selected chains if left out. |

Result: [`ChainAdded`](Command-reference-types#chainadded).

#### `chain.extract`

**Extract Chain**. Permission: `edit`. Contexts: `device-view`.

Pulls a drum chain out of its rack onto a new MIDI track, as dragging it from the Session mixer onto the drop area right of the tracks does: the track holds the chain's devices, and the notes the chain received leave the clips of the rack's track (Arrangement and Session) for clips on the new track at the same places and in the same slots, moved to the chain's Play note so its devices hear what they heard in the rack. The chain leaves the rack. One undo step (Move Chain). Dragged from the chain list onto another track or rack it takes only its devices: `chain.drop_on_track`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The drum chain. |

Result: [`Extracted`](Command-reference-types#extracted).

#### `chain.extract_return`

**Extract Return Chain**. Permission: `edit`. Contexts: `device-view`.

Pulls a return chain out of its drum rack onto a new return track after the last one, as dragging it onto the Session mixer's returns does: the track holds the chain's audio effects, and the drum chains' sends to it leave the rack with it. One undo step (Move Chain).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The drum chain. |

Result: [`Extracted`](Command-reference-types#extracted).

#### `chain.hot_swap`

**Hot-Swap Chain**. Permission: `read`. Contexts: `device-view`.

Arms a chain for hot-swap, as its Hot-Swap button does, or disarms it; arming it ends the hot-swap of a device, and the other way round. It shows on the chain's row in `device_view.state`. While it is armed, loading a chain preset from the browser replaces the chain (`chain.load_preset`), and loading a device or a preset gives the chain that device as its only one (`device.replace`). It changes only the view.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The chain. |
| `on` | boolean or null | no | Arm (true) or disarm (false); switches if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `chain.load_preset`

**Load Chain Preset**. Permission: `external`. Contexts: `device-view`.

Loads a chain preset file (.blpreset) into a rack as a new chain at `index` (the end if left out), as dropping it on the rack's chain list does, with new IDs for it and its devices, and selects it. With `chain` (or, with no `rack`, the chain armed by its Hot-Swap button) it replaces that chain in its place instead, and the new chain stays armed. The chain must fit the rack's kind. One undo step, named Insert Chain, or Load Preset when it replaces a chain. Reads a file outside the project; the samples the preset carries are written to the User Library's Samples/Preset Samples folder if the set's media store lacks them.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | The chain preset file. |
| `chain` | [`ChainId`](Command-reference-types#chainid) or null | no | A chain to replace in its place, instead of adding one; the chain armed by its Hot-Swap button, if there is one and no `rack` is given. |
| `index` | integer or null | no | Where the new chain goes in the rack's list; the end if left out. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The rack that takes it as a new chain; the chain list's rack, or the rack being hot-swapped, if left out. |

Result: [`ChainAdded`](Command-reference-types#chainadded).

#### `chain.move`

**Move Chain**. Permission: `edit`. Contexts: `device-view`.

Moves a chain to `index` in a rack's list of chains, within its rack or into another rack, on the same track or another, keeping its devices' settings and running state. The index counts positions after the chain is taken out of its current place. The chain must fit the other rack's kind, and a chain can't go into a rack it holds.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The chain. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack it moves to. |
| `index` | integer, at least 0 | yes | Where it goes in the rack's list of chains. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `chain.paste`

**Paste Chain**. Permission: `edit`. Contexts: `rack-chains`.

Pastes the chain clipboard's chains into a rack at `index` (the end if left out), as new chains with new IDs and everything else copied: one undo step (Insert Chain). A chain must fit the rack's kind.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-003 | `Cmd+V` | `Ctrl+V` | `global` | Paste | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `index` | integer or null | no | Where it goes in the rack's list of chains; the end if left out. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The rack to paste into; the rack in focus if left out. |

Result: [`ChainAdded`](Command-reference-types#chainadded).

#### `chain.preview`

**Preview Chain**. Permission: `edit`. Contexts: `device-view`.

Holds a drum chain's Preview button, or lets it go: while it is held the chain plays its Receive note into itself alone, as `pad.preview` does for a pad. It changes nothing in the set and isn't an undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The drum chain. |
| `on` | boolean | yes | Press (true) or release (false) the Preview button. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `chain.remove`

**Delete Chain**. Permission: `destructive`. Contexts: `device-view`.

Deletes a chain from its rack, with its devices and its automation. Undo restores it, but because it removes the person's work an agent asks first.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The chain. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `chain.rename`

**Rename Chain**. Permission: `edit`. Contexts: `rack-chains`.

Renames a rack's chain: the name the chain list shows. An empty name gives it the name a chain has without one: its first device's title, or `Chain` while it holds none.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-008 | `Cmd+R` | `Ctrl+R` | `global` | Rename the selection | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The chain. |
| `name` | string | yes | The new name. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `chain.save_preset`

**Save Chain Preset**. Permission: `external`. Contexts: `device-view`.

Saves a chain as a Beatlayer chain preset file (.blpreset), as dragging its row into the browser's User Library or a folder in Places does: to `path`, or to a new file named after the chain in `folder`, or, with neither, in the User Library, under Presets/<its rack's category>/<its rack's name>/, numbered if the name is taken. The preset holds the chain's name, colour, info text and mixer, every device in it with its state (nested racks whole, plug-ins' own state included) and the samples they play. The file is written whole or not at all. Writes a file outside the project.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) or null | no | The chain; the selected one if left out. |
| `folder` | string or null | no | Instead of `path`, a folder to put a new file named after the chain in, numbered if the name is taken: where dragging the row onto a folder in the browser drops it. |
| `path` | string or null | no | The file to write, ending `.blpreset`; a new file named after the chain in the User Library's folder for its rack's presets if left out. |

Result: [`ChainPresetResult`](Command-reference-types#chainpresetresult).

#### `chain.select`

**Select Chain**. Permission: `read`. Contexts: `device-view`.

Selects chains in a rack's chain list, as clicking a row does, and gives the chain list the keyboard focus: `replace` selects only `chain`, `toggle` adds or removes it (Cmd-click, Ctrl-click), `range` selects every chain from the selected one to it (Shift-click), and `previous` and `next` step the selection up and down the list (Up and Down). The rack's devices view shows the selected chain's devices, or says how many chains are selected. It changes only the view: it isn't an undo step and isn't saved with the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) or null | no | The chain to click; left out for `previous` and `next`, which step from the chains selected now. |
| `mode` | [`ChainSelect`](#chainselect) | no | How the selection changes; a click if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `chain.set_audio_to`

**Change Audio To**. Permission: `edit`. Contexts: `device-view`.

Sets where a drum rack's return chain sends its output: `track` is one of the set's return tracks, whose input it then adds to as a send does (that return runs after the drum rack's track), or null for the rack's own output, which is a new return chain's. Deleting the return track sends the chain back to the rack's output. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The return chain. |
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The return track, or `null`. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `chain.set_choke`

**Change Choke**. Permission: `edit`. Contexts: `device-view`.

Puts a drum rack's chain in a choke group from 1 to 16, or in none with null: a note that reaches a chain in a group silences every other chain in that group by fading their output over 5 ms, and a chain doesn't choke itself. Unused while the chain's Receive is all notes. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The drum chain. |
| `choke` | integer or null | no | The group, or `null` for none. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `chain.set_colour`

**Set Chain Colour**. Permission: `edit`. Contexts: `device-view`.

Colours a chain with swatch `colour` of the palette of 5 rows of 14 (0 to 69), or clears its colour with null.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The chain. |
| `colour` | integer or null | no | The swatch, or `null` for none. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `chain.set_enabled`

**Chain Activator**. Permission: `edit`. Contexts: `device-view`.

Switches a chain's Chain Activator: a chain that's off adds nothing to its rack's output, and its level glides down over 20 ms. Its devices keep running, and its latency still counts.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The chain. |
| `enabled` | boolean | yes | Whether it's on. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `chain.set_gain`

**Set Chain Gain**. Permission: `edit`. Contexts: `device-view`.

Sets a chain's Volume as linear gain with the track fader's range: 1 is 0 dB (a new chain's), 2 about +6 dB, 0 silence. The chain's level glides to the new value over 20 ms with no new program. Chains of a MIDI effect rack have no volume. Moving it by hand turns off its automation envelope.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The chain. |
| `volume` | number | yes | The gain. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `chain.set_info`

**Edit Chain Info Text**. Permission: `edit`. Contexts: `device-view`.

Sets the info text of a chain, Edit Info Text in its context menu. Empty clears it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The chain. |
| `info` | string | yes | The text. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `chain.set_pan`

**Set Chain Pan**. Permission: `edit`. Contexts: `device-view`.

Sets a chain's Pan from -1 (left) to 1 (right), 0 centre (a new chain's), by the track mixer's constant-power law. Chains of a MIDI effect rack have no pan.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The chain. |
| `pan` | number | yes | The position. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `chain.set_play`

**Change Play**. Permission: `edit`. Contexts: `device-view`.

Sets the note a drum rack's chain passes on to its devices, from 0 to 127 (60 is C3, which plays a sampler's sample at its own pitch and is a new chain's), at the velocity it came with. Unused while the chain's Receive is all notes. Only a drum rack's drum chains have a Play. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The drum chain. |
| `play` | integer from 0 to 255 | yes | The note. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `chain.set_receive`

**Change Receive**. Permission: `edit`. Contexts: `device-view`.

Sets the note a drum rack's chain answers: `receive` is `{"note": n}` for one MIDI note from 0 to 127 (Live's octave numbering: C3 is 60, and a pad's chain answers its pad's note, 36 for C1 on the first pad) or `"all_notes"`, which passes every note as it came and leaves the chain's Play and Choke unused. A note-on reaches every chain that answers it; a note no chain answers sounds nothing, and a note-off follows its note-on to the chains it reached whatever Receive says by then. The chain moves to its new note's pad at once. Only a drum rack's drum chains have a Receive. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The drum chain. |
| `receive` | [`Receive`](Command-reference-types#receive) | yes | What it answers. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `chain.set_send`

**Set Chain Send**. Permission: `edit`. Contexts: `device-view`.

Sets a drum rack's drum chain's send to one of the rack's return chains (`to`) as linear gain: 0 is -inf dB and a new send's level, 1 is 0 dB. The send is taken after the chain's Volume, Pan and activator, and glides to a new value over 20 ms. Moving it by hand turns off its automation envelope. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The drum chain. |
| `to` | [`ChainId`](Command-reference-types#chainid) | yes | The return chain. |
| `level` | number | yes | The gain. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `chain.set_solo`

**Solo Chain**. Permission: `edit`. Contexts: `device-view`.

Solos or unsolos a chain: while any chain of a rack is soloed, the rack's unsoloed chains add nothing. It leaves every other rack and every track as it is.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The chain. |
| `solo` | boolean | yes | Whether it's soloed. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `chain.set_zone`

**Change Chain Zone**. Permission: `edit`. Contexts: `device-view`.

Sets one of a chain's zones: `kind` key (notes 0 to 127), velocity (1 to 127) or select (the chain select zone, 0 to 127), with `low`, `high` and the values each fade spans (`fade_low`, `fade_high`). A zone holds at least one value of its scale and its fades stay inside it. A note in a key or velocity fade reaches the chain with its velocity scaled linearly, silent at the zone's edge and full at the fade's inner edge, as a multisampler's linear fades are; a chain select fade scales the chain's output the same way. A new chain's zones pass everything: every note, every velocity, and chain select 0 alone. An audio effect rack's chains have only a chain select zone, and a drum rack's none. One undo step, as one drag in the zone editor is. What it sets reads back in the `zones` of the query tool's `device` object.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The chain. |
| `kind` | [`ZoneKind`](Command-reference-types#zonekind) | yes | Which zone. |
| `zone` | [`Zone`](Command-reference-types#zone) | yes | The new zone. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `chain.solo`

**Solo Chain**. Permission: `edit`. Contexts: `rack-chains`.

Solos the selected chains, or `chain`, as a chain's Solo button does: it is the rack's only soloed chain, and soloing it again unsolos it; with `add` it adds or removes the chain and leaves the others as they are (Cmd-click, Ctrl-click). Other racks and the tracks are not touched. One undo step. `chain.set_solo` sets one chain's solo by its ID.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SES-023 | `S` | `S` | `rack-chains` | Solo the selected rack chain | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `add` | boolean | no | Add or remove the chain without touching the others' solo, as Cmd-click (Ctrl-click) does; otherwise it's the only one soloed. |
| `chain` | [`ChainId`](Command-reference-types#chainid) or null | no | The chain; the selected chains if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

### Area `clip`

#### `clip.close_slice_dialog`

**Close Slice to New MIDI Track**. Permission: `read`. Contexts: `global`.

Closes the Slice to New MIDI Track dialog. Changes nothing in the set.

Default keys: none.

Arguments: none (send `{}`).

Result: [`SliceDialogStatus`](Command-reference-types#slicedialogstatus).

#### `clip.create`

**Create Clip**. Permission: `edit`. Contexts: `arrangement`.

Puts a new clip on an audio or MIDI track's arrangement lane, at `clip.start` for `clip.length` ticks (705,600 to the quarter note). An audio clip names its audio file by content hash and plays it unwarped, at the file's own speed, from the moment the song reaches the clip; its optional settings (Start and End markers, loop, gain, fades) default to playing the whole file once at 0 dB with no fades. A MIDI clip carries its notes, placed from the clip's start. Audio clips go only on audio tracks and MIDI clips only on MIDI tracks. `clip.id` must be a new ID the project has issued for it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |
| `clip` | [`Clip`](Command-reference-types#clip) | yes | The clip, with a new ID. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.create_in_slot`

**Create Clip in Slot**. Permission: `edit`. Contexts: `session`.

Puts a clip in a track's Session slot at `scene`, as Insert Empty MIDI Clip (Cmd+Shift+M) and dropping a clip in a slot do. Only audio and MIDI tracks hold slot clips, the slot must be empty, and the clip's data must match the track. A slot clip is a clip like an Arrangement clip, but it has no position there, so its `start` must be 0. `clip.id` must be a new ID the project has issued for it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |
| `scene` | [`SceneId`](Command-reference-types#sceneid) | yes | The scene whose slot it goes in. |
| `clip` | [`Clip`](Command-reference-types#clip) | yes | The clip, with a new ID. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.crop`

**Crop Clip**. Permission: `edit`. Contexts: `arrangement`, `session`, `clip-view`.

Crops a clip to the part of it that plays, or to a span of song time: an audio clip's region is written as a new, shorter file and the clip plays it, with its Start and End markers, loop brace, and warp markers moved back so it plays exactly what it played before; a MIDI clip loses the notes that start outside the region, and writes no file. `clip` names the clip (left out, the selected one); `start` and `end` give the span to keep as song positions (left out, the region the clip's own markers hold). A span the clip goes round its loop over isn't one stretch of its file, and is refused, with a message naming Consolidate, which writes such a stretch out. An audio clip's new file goes through the processed-file writer, and the edit is one undo step when it is whole. It's an edit, and destructive as well when it removes anything: audio outside the region, or notes.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-003 | `Cmd+Shift+J` | `Ctrl+Shift+J` | `arrangement` | Crop the selected clips | runs it |
| S-SES-028 | `Cmd+Shift+J` | `Ctrl+Shift+J` | `session` | Crop the selected clip | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The clip to crop. Left out, the one clip the Arrangement or the Session View has selected. |
| `end` | [`Position`](Command-reference-types#position) or null | no | Where it ends, after `start`. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the part to keep starts in the song. Give `start` and `end` together, or neither to keep the region the clip's own Start and End markers or loop brace hold. |

Result: [`CropResult`](Command-reference-types#cropresult).

#### `clip.crop_region`

**Crop Clip to Region**. Permission: `edit`. Contexts: `clip-view`.

Crops a clip to a region of its contents: an audio clip plays the file `media` names, whose frames are the region of its old file's audio, and a MIDI clip loses the notes that start outside the region, writing no file. The clip's Start and End markers, loop brace, and warp markers move back by the region's start, so it plays exactly what it played, and the clip stays where it is in the Arrangement. `from` and `to` are in the form the clip shows: seconds into an unwarped audio clip's file, or whole ticks of a warped audio clip's or a MIDI clip's contents. `clip.crop` is the command a person and an agent run: it works the region out, writes the new file through the processed-file writer, and applies this one. Used directly, it changes the clip and names a file the caller has already written.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip. |
| `from` | number | yes | Where the region starts, in the form the clip shows: seconds into an unwarped audio clip's file, or whole ticks of a warped audio clip's or a MIDI clip's contents. |
| `to` | number | yes | Where it ends, after `from`, in the same form. |
| `media` | [`ContentHash`](Command-reference-types#contenthash) or null | no | The new file: the region's frames, written through the processed-file writer. `null` (or nothing) for a MIDI clip, which writes no file; an audio clip's crop must name one. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.crop_span`

**Crop Clip to Span**. Permission: `edit`. Contexts: `clip-view`.

Crops a clip to a span of song time: its edges move to the span, and it plays the part of itself the span covered, at the same moments. An audio clip plays the file `media` names, whose frames are the span's part of its old file's audio; a MIDI clip loses the notes the span didn't hold, writing no file. `clip.crop` is the command a person and an agent run: it works the span out, writes the new file through the processed-file writer, and applies this one.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip. |
| `start` | [`Ticks`](Command-reference-types#ticks) | yes | Where the span starts in the song. |
| `end` | [`Ticks`](Command-reference-types#ticks) | yes | Where it ends, after `start`. |
| `media` | [`ContentHash`](Command-reference-types#contenthash) or null | no | The new file: the span's frames. `null` (or nothing) for a MIDI clip, which writes no file. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.defaults`

**Clip Defaults**. Permission: `read`. Contexts: `clip-view`.

Reads the defaults saved for an audio clip's file by `clip.save_default`: its `file`, the `<sample file name>.beatlayer-clip` beside the sample, and the `defaults` in it, or `null` when none are saved or the file does not hold settings for this content. Changes nothing.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The audio clip. |

Result: [`SavedDefaults`](Command-reference-types#saveddefaults).

#### `clip.delete`

**Delete Clip**. Permission: `destructive`. Contexts: `arrangement`.

Deletes a clip, from the Arrangement or from a track's Session slot. Undo restores it, but because it removes the person's work an agent asks first. To keep a clip but stop it playing, use `clip.set_mute`. To delete the clips or the time selected in the Arrangement, use `arrangement.delete`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.delete_envelope`

**Clear Envelope**. Permission: `edit`. Contexts: `clip-view`.

Deletes a clip's envelope for a parameter, as Clear Envelope in the Envelopes tab does: the parameter goes back to what it does without the clip envelope. `clip` and `target` name the envelope as `clip.set_envelope_breakpoint` does. Nothing changes if the clip has no envelope for it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip. |
| `target` | [`AutomationTarget`](Command-reference-types#automationtarget) | yes | The parameter of the clip's track. |
| `kind` | [`EnvelopeKind`](Command-reference-types#envelopekind) | no | Which of the clip's envelopes for the parameter: `modulation` (the default) or a Session clip's `automation`. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.delete_envelope_breakpoint`

**Delete Envelope Breakpoint**. Permission: `edit`. Contexts: `clip-view`.

Deletes one of a clip envelope's breakpoints, so the segments either side of it become the one starting at the breakpoint before it, as clicking a breakpoint in the Envelopes tab does. `clip` and `target` name the envelope as `clip.set_envelope_breakpoint` does, and `at` is where the breakpoint is. Deleting the last one takes the envelope with it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip. |
| `target` | [`AutomationTarget`](Command-reference-types#automationtarget) | yes | The parameter of the clip's track. |
| `at` | [`Ticks`](Command-reference-types#ticks) | yes | Where the breakpoint is. |
| `kind` | [`EnvelopeKind`](Command-reference-types#envelopekind) | no | Which of the clip's envelopes for the parameter: `modulation` (the default) or a Session clip's `automation`. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.delete_transients`

**Delete Transients**. Permission: `edit`. Contexts: `clip-view`, `sample-editor`.

Takes transients out of an audio clip: `times` are their times in the file, in seconds, as `clip.transients` lists them. A transient put in by hand is forgotten; a detected one is noted as taken away and stays away until `clip.reset_transients`. Refused for a time that is none of the clip's transients, once the file's analysis is ready. One undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SAMPLE-012 | `Cmd+Shift+Delete` | `Ctrl+Shift+Delete` | `sample-editor` | Delete the selected transient | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The audio clip. |
| `times` | array of number | yes | The transients to take out, by their times in the file as `clip.transients` lists them. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.delete_warp_markers`

**Delete Warp Markers**. Permission: `edit`. Contexts: `clip-view`, `sample-editor`.

Deletes the warp markers named in `markers` (their place in the map, the first being 0) of each of the warped audio clips `clips`, which must hold files of the same length: the segments either side of each join into one straight segment. Deleting the last marker leaves the audio after the new last one at the clip's tempo. A warped clip keeps at least one marker: deleting them all is refused.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SAMPLE-010 | `Delete` | `Delete` | `sample-editor` | Delete the selected warp marker | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clips` | array of [`ClipId`](Command-reference-types#clipid) | yes | The warped audio clips: their files must be as long as each other's. |
| `markers` | array of integer, at least 0 | yes | The markers to delete, by their place in the map, the first being 0. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.duplicate_loop`

**Duplicate Loop**. Permission: `edit`. Contexts: `loop-brace`.

Doubles the loop brace of each MIDI clip (`clips`, or the clips of the selected loop bars, or the clip shown) and copies the notes inside it into the new half; notes after the loop's end move later with it, keeping their distance from the end. Cmd-D (Ctrl-D) with the loop brace or loop bars selected, and Duplicate in a loop bar's menu, run it. A clip whose loop would reach past the clip's end is refused. One undo step, named Duplicate Loop.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-LOOP-012 | `Cmd+D` | `Ctrl+D` | `loop-brace` | Duplicate Loop: double the loop and copy its notes into the new half | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clips` | array or null | no | The MIDI clips. Left out, the clips of the selected loop bars, or the clip shown. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `clip.edit_sample`

**Edit Sample**. Permission: `external`. Contexts: `clip-view`.

Opens an audio clip's file in the external sample editor, as the Edit button in the Clip View's Audio Utilities panel does: the editor the File & Folder page's Sample Editor row names, or that page itself when it names none. The file's content is checked when Beatlayer comes to the front again: if it has changed, every clip of the set that played the old file plays the new one, in one undo step, each keeping its warp markers only if the file kept its length. Opens a program outside the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The audio clip. Left out, the one the Clip View shows. |

Result: [`EditedSample`](Command-reference-types#editedsample).

#### `clip.insert_transient`

**Insert Transient**. Permission: `edit`. Contexts: `clip-view`, `sample-editor`.

Puts a transient into an audio clip at `time`, seconds in its file: Insert Transient, at the Sample Editor's insert marker when the app runs it. Putting one where a detected transient was taken away brings that one back. The edit belongs to the clip, is saved with the set, and shows in `clip.transients`. One undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SAMPLE-011 | `Cmd+Shift+I` | `Ctrl+Shift+I` | `sample-editor` | Insert a transient | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The audio clip. |
| `time` | number, at least 0 | yes | The time in the file, in seconds. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.insert_warp_marker`

**Insert Warp Marker**. Permission: `edit`. Contexts: `clip-view`, `sample-editor`.

Adds a warp marker to each of the warped audio clips `clips`, which must hold files of the same length: at a `beat` of the clip's contents (ticks from its 1.1.1, negative before it), at the time in the file the map already places there, or at a `time` in the file (seconds), on the beat the map already places it. Give one of the two. Nothing moves; the audio either side stays where it is. Inserting where a marker is already changes nothing. Markers are named by their place in the map (`data.audio.warp_markers`), the first being 0. The edit is made to every clip in one undo step, or to none if it's refused for one. With `pin_neighbours` (Cmd or Ctrl held on a pseudo-warp marker) it also puts markers at the transients just before and just after the new one, read from the clip's transients (`clip.transients`) unless `transients` lists them; it works on one clip.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SAMPLE-009 | `Cmd+I` | `Ctrl+I` | `sample-editor` | Insert a warp marker | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clips` | array of [`ClipId`](Command-reference-types#clipid) | yes | The warped audio clips: their files must be as long as each other's. |
| `beat` | [`Ticks`](Command-reference-types#ticks) or null | no | The beat, in ticks from the clip's 1.1.1, to put the marker on, at the time in the file the map already places there. Give this or `time`. |
| `pin_neighbours` | boolean | no | Also put markers at the transients either side of the new one (WP-4.3): Cmd (Ctrl) held on a pseudo-warp marker. Needs one clip. |
| `time` | number or null | no | The time in the file, in seconds, to put the marker at, on the beat the map already places it. Give this or `beat`. |
| `transients` | array or null | no | The clip's transients, as times in the file, that `pin_neighbours` looks among. Left out, the app uses the clip's current ones. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.insert_warp_markers`

**Insert Warp Markers**. Permission: `edit`. Contexts: `clip-view`, `sample-editor`.

Puts warp markers in a range of a warped audio clip's contents, `from` to `to` (ticks from the clip's 1.1.1): at every transient of the clip in the range, or, when it holds none, at its start and its end. The transients are the clip's own (`clip.transients`) unless `transients` lists times in the file. Each marker sits on the beat the map already places its time, so nothing moves; a marker already there is left. Refused for a clip that isn't warped, or while the file's analysis is not ready and `transients` is left out. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The warped audio clip. |
| `from` | [`Ticks`](Command-reference-types#ticks) | yes | The start of the range, in ticks from the clip's 1.1.1. |
| `to` | [`Ticks`](Command-reference-types#ticks) | yes | The end of the range, in ticks, after `from`. |
| `transients` | array or null | no | The clip's transients, as times in the file, that the range is searched for. Left out, the app uses the clip's current ones. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.move`

**Move Clip**. Permission: `edit`. Contexts: `arrangement`.

Moves a clip so it starts at `start`, on the same track or another track of the same kind (audio or MIDI). Its length and contents don't change. To move several clips together, use `clip.move_by`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip. |
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track it moves to. |
| `start` | [`Ticks`](Command-reference-types#ticks) | yes | Its new start. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.move_by`

**Move Clips**. Permission: `edit`. Contexts: `arrangement`.

Moves several clips earlier or later by the same number of ticks, keeping them on their tracks and keeping their spacing; a negative `by` moves them earlier. Either every clip moves or, if any would start before 0, none does. List each clip once.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clips` | array of [`ClipId`](Command-reference-types#clipid) | yes | The clips, each listed once. |
| `by` | [`Ticks`](Command-reference-types#ticks) | yes | How far to move them; negative moves them earlier. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.move_envelope_breakpoint`

**Move Envelope Breakpoint**. Permission: `edit`. Contexts: `clip-view`.

Moves one of a clip envelope's breakpoints from `at` to `to`, as dragging it in the Envelopes tab does. `clip` and `target` name the envelope as `clip.set_envelope_breakpoint` does. `to` is 0 or later, and not where another breakpoint of the same envelope already is. `value` gives the breakpoint a new value in the parameter's own units; left out, it keeps the one it has.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip. |
| `target` | [`AutomationTarget`](Command-reference-types#automationtarget) | yes | The parameter of the clip's track. |
| `at` | [`Ticks`](Command-reference-types#ticks) | yes | Where the breakpoint is now. |
| `to` | [`Ticks`](Command-reference-types#ticks) | yes | Where it goes: 0 or later, and not where another breakpoint of the same envelope already is. |
| `kind` | [`EnvelopeKind`](Command-reference-types#envelopekind) | no | Which of the clip's envelopes for the parameter: `modulation` (the default) or a Session clip's `automation`. |
| `value` | number or null | no | The value it takes there, in the parameter's own units, or `null` (or nothing) to keep the value it has. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.move_to_lane`

**Move Clip to Lane**. Permission: `edit`. Contexts: `arrangement`.

Moves a clip so it starts at `start` on the main lane of `track`, or, with `lane`, on that take lane of the track, out of the lane or Session slot it sat in. The track must be an audio or MIDI track of the clip's kind. It does not clear what the destination holds there; to move clips as the Arrangement does, replacing what they land on, use `arrangement.move_clips`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip. |
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track it moves to. |
| `start` | [`Ticks`](Command-reference-types#ticks) | yes | Its new start. |
| `lane` | [`TakeLaneId`](Command-reference-types#takelaneid) or null | no | The take lane it moves to; the track's main lane when left out. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.move_to_slot`

**Move Clip to Slot**. Permission: `edit`. Contexts: `session`.

Moves a clip into a track's Session slot at `scene`, out of the slot or the Arrangement lane it sits in, as dragging a clip between slots does. The target slot must be empty, unless it's the clip's own slot, and the clip's data must match the track. A slot clip has no position in the Arrangement: it arrives with its start at 0.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip. |
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track whose slot it goes in. |
| `scene` | [`SceneId`](Command-reference-types#sceneid) | yes | The scene whose slot it goes in. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.move_transient`

**Move Transient**. Permission: `edit`. Contexts: `clip-view`, `sample-editor`.

Moves the transient at `from` (seconds in the file, as `clip.transients` lists it) to `to`, as Shift-dragging a pseudo-warp marker does. It changes no audio and no warp marker. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The audio clip. |
| `from` | number, at least 0 | yes | The transient's time in the file, in seconds, as `clip.transients` lists it. |
| `to` | number, at least 0 | yes | Where it goes, in seconds. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.move_warp_markers`

**Move Warp Markers**. Permission: `edit`. Contexts: `clip-view`, `sample-editor`.

Moves the warp markers named in `markers` (their place in the map, the first being 0) of each of the warped audio clips `clips`, which must hold files of the same length, by the same number of ticks `by` (negative moves them earlier). Each keeps its time in the file, so the audio either side of it stretches or squeezes to fit. Refused, changing nothing, if a marker would pass or reach a neighbour that isn't moving with it. Moving the last marker sets the clip's tempo to the new last segment's, so the audio after it carries on at that speed.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clips` | array of [`ClipId`](Command-reference-types#clipid) | yes | The warped audio clips: their files must be as long as each other's. |
| `markers` | array of integer, at least 0 | yes | The markers to move, by their place in the map, the first being 0. |
| `by` | [`Ticks`](Command-reference-types#ticks) | yes | How far to move them, in ticks: negative moves them earlier. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.open_slice_dialog`

**Slice to New MIDI Track**. Permission: `read`. Contexts: `global`, `arrangement`, `session`, `clip-view`.

Opens the Slice to New MIDI Track dialog for an audio clip (`clip`, or the one audio clip selected in either view). The dialog holds the Slice By chooser (the beat divisions, Transients, and Warp Markers), the Slicing Preset chooser, and Preserve warped timing, and its OK runs `clip.slice_to_midi_track`. Changes nothing in the set: an agent calls `clip.slice_to_midi_track` instead.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The audio clip to slice. Left out, the one audio clip selected in either view. |

Result: [`SliceDialogStatus`](Command-reference-types#slicedialogstatus).

#### `clip.quantize_audio`

**Quantize**. Permission: `edit`. Contexts: `clip-view`, `sample-editor`.

Quantises a warped audio clip: for each line of the quantise grid inside the time selection (`from` to `to` in ticks from 1.1.1, or the whole clip with none), the clip's transient nearest that line, if one lies within half a grid step of it, gets a warp marker at its time in the file (made if there is none) and moves `amount` percent of the way to the line, keeping its time in the file. Transients nearest no line get no marker. `grid` is the spacing between grid lines in ticks; left out, it uses the Clip View's Quantize settings (`clip_view.quantize_settings`), which follow the editing grid until a grid is set. `amount` is from 0 to 100 percent (left out, the settings' amount). 100 percent lands each on its line; 0 changes nothing and is no undo step; otherwise it is one undo step. Refuses an unwarped clip.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SAMPLE-001 | `Cmd+U` | `Ctrl+U` | `sample-editor` | Quantise the selection | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `amount` | integer or null | no | How far each warp marker moves toward its grid line, from 0 to 100 percent. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The audio clip. Left out, the one the Clip View shows. |
| `from` | [`Ticks`](Command-reference-types#ticks) or null | no | The start of the time selection, in ticks from the clip's 1.1.1. Left out, the clip's start. |
| `grid` | [`Ticks`](Command-reference-types#ticks) or null | no | The grid line spacing in ticks, over the Quantize settings. |
| `to` | [`Ticks`](Command-reference-types#ticks) or null | no | The end of the time selection, in ticks from the clip's 1.1.1. Left out, the clip's end. |
| `transients` | array or null | no | The transient times in the file in seconds to use over the clip's analysis. |

Result: nothing (`null`).

#### `clip.rename`

**Rename Clip**. Permission: `edit`. Contexts: `arrangement`.

Renames a clip. A name may be empty. It changes only the name shown on the clip.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-008 | `Cmd+R` | `Ctrl+R` | `global` | Rename the selection | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | The new name. |
| `clip` | [`ClipId`](Command-reference-types#clipid) | no | The clip. |
| `clips` | array of integer, at least 1 or object | no | Clips to make the same change to, as one undo step, in place of `clip`. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.replace_sample`

**Replace Sample**. Permission: `edit`. Contexts: `clip-view`.

Replaces an audio clip's file with the file at `path`, as dropping a file from the browser on the Clip View does: the clip keeps its gain and pitch, and its warp markers only if the new file is exactly as long as the old one. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | The file the clip plays instead. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The audio clip. Left out, the one the Clip View shows. |

Result: [`ReplacedSample`](Command-reference-types#replacedsample).

#### `clip.reset_transients`

**Reset Transients**. Permission: `edit`. Contexts: `clip-view`, `sample-editor`.

Takes away all of an audio clip's transient edits: the transients put in by hand go, and the detected ones that were taken away come back. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The audio clip. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.reverse`

**Reverse Clip**. Permission: `edit`. Contexts: `arrangement`, `session`, `clip-view`.

Gives an audio clip a backwards copy of its file: the copy is written through the processed-file writer, and the clip plays it, with its Start and End markers, loop brace and warp markers mirrored about the file, so it plays the same stretch of sound backwards. The clip's envelopes stay where they are, and its loop switch, gain, transpose, detune, warp mode and fades don't change. Reversing a clip whose file is already a reversed copy gives it back the file it was made from, writing nothing. `clip` names the clip (left out, the selected one). A MIDI clip isn't reversed, and nothing changes.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The clip to reverse. Left out, the one clip the Arrangement or the Session View has selected. |

Result: [`ReverseResult`](Command-reference-types#reverseresult).

#### `clip.reverse_file`

**Reverse Clip**. Permission: `edit`. Contexts: `clip-view`.

Reverses an audio clip's file: the clip plays `media`, a reversed copy of its file, with its Start and End markers, loop brace and warp markers mirrored about the file, so it plays the same stretch of sound backwards. Its clip envelopes stay where they are, and its loop switch, gain, transpose, detune, warp mode and fades don't change. `seconds` is the length of the file the markers are mirrored about. `clip.reverse` is the command a person and an agent run: it writes the new file through the processed-file writer and applies this one.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip. |
| `seconds` | number | yes | The length of the file in seconds, which the markers are mirrored about. |
| `media` | [`ContentHash`](Command-reference-types#contenthash) or null | no | The file it plays now: the reversed copy. `null` (or nothing) leaves the file as it is, for a clip whose file is already a reversed copy and goes back to the one it was made from. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.save_default`

**Save Default Clip**. Permission: `external`. Contexts: `clip-view`.

Saves an audio clip's Warp switch, warp markers and tempo, warp mode and mode controls (which hold its Transpose and Detune), and gain as its file's defaults, as the Save button in the clip's title bar does: into a small file of Beatlayer's own, `<sample file name>.beatlayer-clip`, beside the sample, so the defaults travel with it, replacing any saved before. A clip made from the file afterwards (dropped from the browser, loaded with Enter or imported) starts with them and is not auto-warped; clips already in the set don't change. Fails with the reason, and writes nothing, if the folder can't be written or the clip's file isn't known. Changes nothing in the set and is no undo step; writes a file outside the project.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The audio clip. |

Result: [`SavedDefaults`](Command-reference-types#saveddefaults).

#### `clip.save_file`

**Save Clip as File**. Permission: `external`. Contexts: `arrangement`, `browser`, `session`.

Saves a clip from the Arrangement or a Session slot as a clip file (`.blclip`) in `folder` (the User Library's `Clips` folder if left out), as dragging the clip onto a folder in the browser does. The file keeps the clip as the set saves it (its notes or its warp markers, envelopes and launch settings) and the devices of its track with their state. It is named `name`, the clip's name, or its track's when the clip has none, with " 2", " 3" added for a name already taken, and written whole or not at all. The audio the clip and the devices play is copied into the `Samples/Imported` folder of the project the file lands in or left where it is, as Collect Files on Export says (`settings.state`'s `library.collect_files_on_export`); under Ask, `copy` answers for the person and leaving it out refuses the command. The new row is selected with its name open for editing (`browser.state`'s `renaming`; `browser.rename_file` finishes it). Changes nothing in the set. Writes files outside the project.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip to save: one in the Arrangement or in a Session slot. |
| `copy` | boolean or null | no | Answers Collect Files on Export when it is set to Ask: `true` copies the audio files the clip and its track's devices play, `false` leaves the clip file naming them where they are. Under Always and Never it is ignored; under Ask, leaving it out refuses the command. |
| `folder` | string or null | no | The folder to save it in. Left out, the User Library's `Clips` folder. |
| `name` | string or null | no | The file's name, without the extension. Left out, the clip's name, or its track's when the clip has none. A name already taken in the folder gets " 2", " 3" and so on. |

Result: [`SaveClipFileResult`](Command-reference-types#saveclipfileresult).

#### `clip.scale_tempo`

**Scale Clip Tempo**. Permission: `edit`. Contexts: `clip-view`, `sample-editor`.

Multiplies every segment's tempo and the clip's own tempo of a warped audio clip by `factor`: 2 is Live's ×2 and 0.5 its ÷2, which correct a tempo found at half or double. Each marker's distance in ticks from the first marker is multiplied by it, and the Start and End markers and loop brace move with them about the first marker, so each keeps its place in the audio. The clip's place and length in the arrangement don't change. Refused if the clip's tempo would leave 1 to 1,000 BPM.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The warped audio clip. |
| `factor` | number | yes | What to multiply by: 2 for ×2, 0.5 for ÷2. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.select_envelope_breakpoint`

**Select Envelope Breakpoint**. Permission: `read`. Contexts: `clip-view`, `envelope`.

Selects a breakpoint of a clip's envelope in the Clip View's Envelope Editor, as `automation.select_breakpoint` does in an automation lane: the insert marker moves to it, and an edit begins that ends when the selection is cleared with `at` `null` or the focus leaves; every change in between is one undo step. `clip_view.state` reports the selection. Changes nothing in the set itself.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip whose envelope holds the breakpoint. |
| `target` | [`AutomationTarget`](Command-reference-types#automationtarget) | yes | The parameter of the clip's track the envelope modulates. |
| `at` | [`Ticks`](Command-reference-types#ticks) or null | no | The position of the breakpoint to select, in ticks from the beginning of the clip's contents, or `null` to keep the edit and select none. |

Result: [`EnvelopeKeyState`](Command-reference-types#envelopekeystate).

#### `clip.set_1_1_1_here`

**Set 1.1.1 Here**. Permission: `edit`. Contexts: `clip-view`.

Makes a point of a warped audio clip's file its 1.1.1, the downbeat of its first bar: at the selected warp marker (`marker`, its place in the map, the first being 0) or at the Sample Editor's insert marker (`beat`, ticks from the clip's current 1.1.1, or `time`, seconds in the file); give one of the three. A warp marker is made there if there was none. Every marker, the End marker and the loop brace then move by the same ticks, so no segment changes tempo and each keeps its place in the audio, and the Start marker goes to 1.1.1. Refused for a clip that isn't warped, or if the End marker or the loop brace would end up before 1.1.1. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The warped audio clip. |
| `beat` | [`Ticks`](Command-reference-types#ticks) or null | no | The Sample Editor's insert marker as a beat, in ticks from the clip's 1.1.1: a warp marker is made there, at the time the map already places it. |
| `marker` | integer or null | no | The selected warp marker, by its place in the map, the first being 0. |
| `time` | number or null | no | The insert marker as a time in the file, in seconds: a warp marker is made there, on the beat the map already places it. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_data`

**Replace Clip Contents**. Permission: `edit`. Contexts: `clip-view`.

Replaces what a clip plays: for an audio clip, the audio file it names by content hash with all its settings at once; for a MIDI clip, its whole list of notes. Use it to write or change a MIDI clip's notes, sending every note the clip should hold; for one setting of an audio clip, the `clip.set_region`, `clip.set_loop`, `clip.set_gain`, and `clip.set_fades` commands are simpler. The data must match the clip's track: audio on audio tracks, MIDI on MIDI tracks. Sending fewer notes than a MIDI clip has deletes notes, which is destructive, so an agent asks first; adding notes or keeping their count isn't.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip. |
| `data` | [`ClipData`](Command-reference-types#clipdata) | yes | The new data. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_envelope_breakpoint`

**Add Envelope Breakpoint**. Permission: `edit`. Contexts: `clip-view`.

Sets the value of one of a clip's envelopes at a position, adding a breakpoint there or replacing the one that's there, as clicking or dragging a breakpoint in the Envelopes tab does. `clip` is the clip, `target` the parameter of the clip's track the envelope modulates (a control of its mixer, one of its sends, or a parameter of a device in its chain; an audio clip's can instead be one of its sound settings, `{"type": "clip", "param": "transpose"}`, whose value is a share from 0 to 100 for `gain` and otherwise an amount added to the setting, in its own units), `at` the position in ticks from the beginning of the clip's contents, and `value` the value there, in the parameter's own units. A MIDI clip's `target` can instead be a MIDI controller (MIDI Ctrl in the Envelopes tab): `{"type": "midi.cc", "number": 1}` (a controller from 1 to 31 or 33 to 119, value 0 to 127), `{"type": "midi.pitch_bend"}` (-8192 to 8191, 0 at rest) or `{"type": "midi.channel_pressure"}` (0 to 127); the value is the message the clip sends to its track's devices while it plays, on any channel. A parameter with no clip envelope gets one, linked to the clip, with this breakpoint as its first.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip. |
| `target` | [`AutomationTarget`](Command-reference-types#automationtarget) | yes | The parameter of the clip's track the envelope modulates: a control of its mixer, one of its sends, or a parameter of a device in its chain; or, in a MIDI clip, a MIDI controller (`midi.cc`, `midi.pitch_bend` or `midi.channel_pressure`). |
| `at` | [`Ticks`](Command-reference-types#ticks) | yes | Where the breakpoint sits, in ticks from the beginning of the clip's contents, as a note's start is: 0 or later. |
| `value` | number | yes | The value there, in the parameter's own units; a MIDI controller's own range (0 to 127, pitch bend -8192 to 8191). |
| `kind` | [`EnvelopeKind`](Command-reference-types#envelopekind) | no | Which of the clip's envelopes for the parameter: `modulation` (the default) or a Session clip's `automation`. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_envelope_curve`

**Curve Envelope Segment**. Permission: `edit`. Contexts: `clip-view`.

Curves the segment starting at one of a clip envelope's breakpoints, as holding Alt (Windows) or Option (macOS) while dragging a segment in the Envelopes tab does. `clip` and `target` name the envelope as `clip.set_envelope_breakpoint` does, `at` is the breakpoint the segment starts at, and `bend` is from -1 to 1: 0 makes the segment a straight line again, and the sign chooses which side it bows to.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip. |
| `target` | [`AutomationTarget`](Command-reference-types#automationtarget) | yes | The parameter of the clip's track. |
| `at` | [`Ticks`](Command-reference-types#ticks) | yes | Where the segment starts: the breakpoint there. |
| `bend` | number | yes | The bend, from −1 to 1: 0 is the straight line, and the sign chooses which side the segment bows to. |
| `kind` | [`EnvelopeKind`](Command-reference-types#envelopekind) | no | Which of the clip's envelopes for the parameter: `modulation` (the default) or a Session clip's `automation`. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_envelope_linked`

**Link Envelope**. Permission: `edit`. Contexts: `clip-view`.

Switches a clip envelope's Linked switch: linked (`true`, the default), it follows the clip's region and loop, playing what the clip's contents play; unlinked, it plays once from the clip's start, one tick per tick, for as long as the clip lasts. `clip` and `target` name the envelope as `clip.set_envelope_breakpoint` does; a target with no envelope gets an empty linked one, so a switch thrown before anything is drawn sets what drawing will use.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip. |
| `target` | [`AutomationTarget`](Command-reference-types#automationtarget) | yes | The parameter of the clip's track. |
| `linked` | boolean | yes | Whether the envelope follows the clip's timeline. |
| `kind` | [`EnvelopeKind`](Command-reference-types#envelopekind) | no | Which of the clip's envelopes for the parameter: `modulation` (the default) or a Session clip's `automation`. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_fades`

**Set Clip Fades**. Permission: `edit`. Contexts: `arrangement`.

Sets the lengths, in seconds, of an audio clip's fade-in, from silence at the clip's start in the arrangement, and its fade-out, to silence at its end; 0 is no fade. `fade_in_curve` and `fade_out_curve`, from -1 to 1, shape each: 0, the default, is a straight line in amplitude, a positive curve bows the fade towards full level and a negative one towards silence; left out, a curve stays as it is. Short fades stop a clip that starts or ends mid-waveform from clicking: 0.004 (4 ms) is the length that Create Fades on Clip Edges gives new clips. Lengths must be finite, at least 0 and within the clip's limits: a fade-in ends no later than the fade-out begins, and a fade takes in no point where the clip goes round its loop brace. Where a crossfade begins or ends at the clip, this sets the crossfade's part inside the clip and its curve, and the clip it meets follows; if it can't (its file doesn't reach back that far), the crossfade ends and each clip keeps its own fade. Read the result back with the query tool's `clip` field `data` and the clip's `fade_in_before` and `fade_out_after`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The audio clip. |
| `fade_in` | number, at least 0 | yes | The fade-in's length in seconds from the clip's start: 0 for none. Where a crossfade begins at the clip's start, this is how far past the start it runs. |
| `fade_out` | number, at least 0 | yes | The fade-out's length in seconds up to the clip's end: 0 for none. Where a crossfade ends at the clip's end, this is how far before the end it begins. |
| `fade_in_curve` | number or null | no | The fade-in's curve, from −1 to 1: 0 is a straight line, a positive curve bows towards full level and a negative one towards silence. Left out, the curve stays as it is. |
| `fade_out_curve` | number or null | no | The fade-out's curve, from −1 to 1. Left out, the curve stays as it is. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_follow_actions`

**Set Clip Follow Actions**. Permission: `edit`. Contexts: `clip-view`.

Changes a Session clip's follow actions, as the Launch Properties panel does (`clip` is the ID of a clip that sits in a slot). `enabled` is the Follow Action switch; `action_a` and `action_b` are one of `no_action`, `stop`, `play_again`, `previous`, `next`, `first`, `last`, `any`, `other` and `jump`; `chance_a` is action A's chance in whole percent, 0 to 100, and action B has the rest; `jump_a` and `jump_b` are the slot (scene) numbers Jump goes to, 1 up to the number of scenes, and 0 for none, where Jump stops the clip; `linked` is Linked: the follow time is the multiplier times the clip's loop, or the clip's end when its Loop switch is off; Unlinked: `time`; `multiplier` is the Linked multiplier, a whole number from 1; and `time` is the Unlinked follow time in ticks, from a sixteenth (a bar is 2822400 ticks in 4/4). Fields left out stay as they are, and a number past its limit is held at the limit. One undo step. The defaults are off, A Next, B No Action, 100 %, Linked, 1x, one bar. While the song plays the action runs when the follow time has passed after the clip started, and the global switch (`session.set_follow_actions_enabled`) must be on.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip, which sits in a Session slot. |
| `action_a` | [`FollowAction`](Command-reference-types#followaction) or null | no | Action A. |
| `action_b` | [`FollowAction`](Command-reference-types#followaction) or null | no | Action B. |
| `chance_a` | integer or null | no | The chance of action A in whole percent, 0 to 100; B has the rest. |
| `enabled` | boolean or null | no | The Follow Action switch. |
| `jump_a` | integer or null | no | The slot (scene) number action A's Jump goes to: 1 up to the number of scenes, and 0 for none. |
| `jump_b` | integer or null | no | The slot (scene) number action B's Jump goes to. |
| `linked` | boolean or null | no | Linked (on a scene, Longest) or Unlinked. |
| `multiplier` | integer or null | no | The Linked multiplier, a whole number from 1. |
| `time` | [`Ticks`](Command-reference-types#ticks) or null | no | The Unlinked follow time in ticks, from a sixteenth. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_gain`

**Set Clip Gain**. Permission: `edit`. Contexts: `clip-view`.

Sets an audio clip's gain as a linear gain: 1 is 0 dB (where every clip starts), 0.5 is about -6 dB (10^(dB/20) converts decibels), 2 is about +6 dB, and 0 is silence (-inf dB). Use it to balance one clip against others on its track; to change the whole track, use `mixer.set_volume`. The value must be finite and at least 0.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The audio clip. |
| `gain` | number, at least 0 | yes | The gain: 1 is 0 dB, 0.5 about −6 dB, and 0 silence. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_groove`

**Set Clip Groove**. Permission: `edit`. Contexts: `global`, `clip-view`.

Sets the Clip Groove of MIDI or audio clips to a groove of the Groove Pool (`groove`), or to none when `groove` is left out. `clips` names the clips; left out, the selected ones are set. The groove changes when a clip's notes play and how loud, or where its audio plays, and changes nothing in the clip until `groove.commit`; an audio clip plays its groove only while it is warped. One undo step, `Change Clip Groove`, however many clips it sets.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clips` | array of [`ClipId`](Command-reference-types#clipid) | no | The clips; left out, the ones selected. |
| `groove` | [`GrooveId`](Command-reference-types#grooveid) or null | no | The groove; left out, none. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_high_quality`

**Set Clip High Quality**. Permission: `edit`. Contexts: `clip-view`.

Switches an audio clip's high-quality interpolation (`data.audio.high_quality`, on for a new clip). On, the clip is resampled by a band-limited interpolator wherever it is read at a rate other than 1, as Re-Pitch does at any speed but 1, at more CPU and with less distortion; off, by a cheaper one. Where no resampling happens it changes nothing.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The audio clip. |
| `high_quality` | boolean | yes | Whether the clip is resampled by the band-limited interpolator. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_launch_mode`

**Set Clip Launch Mode**. Permission: `edit`. Contexts: `clip-view`.

Sets what a press and a release of a Session clip's launch button do (a clip that sits in a slot; `clip` is its ID): `trigger` (the default) starts the clip on the launch grid and it plays on, a second press restarts it; `gate` starts it on a press and stops it on the grid after the release; `toggle` starts it on a press and the next press stops it on the grid; `repeat` starts it on a press and restarts it every launch quantisation step while the press lasts, then stops it on the grid after the release. A new clip starts with the Default Launch Mode setting. The mode is read at each press and release, so changing it doesn't touch a clip that is playing.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip. |
| `mode` | [`LaunchMode`](Command-reference-types#launchmode) | yes | What a press and a release of its launch button do. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_launch_quantization`

**Set Clip Launch Quantization**. Permission: `edit`. Contexts: `clip-view`.

Sets a Session clip's own launch quantisation, the grid its launches wait for: one of the global quantisation's steps (`none`, `8_bars`, `4_bars`, `2_bars`, `1_bar`, `half`, `half_triplet`, `quarter`, `quarter_triplet`, `eighth`, `eighth_triplet`, `sixteenth`, `sixteenth_triplet`, `thirty_second`), or `null` (the default, Live's "Global") to follow the global quantisation. `clip` is the ID of a clip that sits in a slot. The setting is saved with the clip and is one undo step; launching doesn't read it yet.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip, which sits in a Session slot. |
| `quantization` | [`LaunchQuantization`](Command-reference-types#launchquantization) or null | no | The step the clip's launches wait for; `null` (or nothing) follows the global quantisation, Live's "Global". |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_legato`

**Set Clip Legato**. Permission: `edit`. Contexts: `clip-view`.

Switches Legato on or off for a Session clip, one that sits in a slot (`clip` is its ID). A Legato clip takes over the play position of the clip playing on its track when it launches, so the two stay in sync. Off is the default. The setting is saved with the clip and is one undo step; launching doesn't read it yet.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip, which sits in a Session slot. |
| `legato` | boolean | yes | Whether Legato is on. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_length`

**Resize Clip**. Permission: `edit`. Contexts: `arrangement`.

Changes how long a clip is, in ticks, keeping its start and its contents. The length must be positive.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip. |
| `length` | [`Ticks`](Command-reference-types#ticks) | yes | The new length. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_loop`

**Set Clip Loop**. Permission: `edit`. Contexts: `clip-view`, `sample-editor`.

Moves an audio clip's loop brace, in seconds into its audio file for an unwarped clip or in ticks of its contents (`ticks` true) for a warped one (a command in the other form is refused; `end` `null` for the end of the file), as the Clip View's loop Position and Length fields do. It doesn't switch the loop on or off: use `clip.set_loop_enabled`. While the loop is on, the clip plays from its Start marker into the brace, then repeats the brace until the clip ends in the arrangement; make the clip longer with `clip.set_length` to hear more repeats. A new clip's brace is the whole file.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The audio clip. |
| `start` | number | yes | Where the brace starts, in seconds into the file: 0 or more. A warped clip's is whole ticks of its contents (`ticks` true). |
| `end` | number or null | no | Where it ends, in seconds into the file, after `start`; `null` (or nothing) for the end of the file. |
| `ticks` | boolean | no | Whether `start` and `end` are ticks of a warped clip's contents instead of seconds in the file of an unwarped one: they must be the form the clip shows. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_loop_enabled`

**Clip Loop On/Off**. Permission: `edit`. Contexts: `clip-view`, `sample-editor`.

Switches an audio or MIDI clip's Loop switch on or off, leaving its loop brace where it is. On, the clip repeats its brace (`clip.set_loop` or `clip.set_midi_loop`) for as long as it lasts in the arrangement; off, it plays from its Start marker to its End marker once. The Start marker must be before the brace's end to switch it on. An audio clip can only loop while Warp is on (`clip.set_warp`): switching the loop on for an unwarped audio clip is refused.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean | yes | Whether the clip repeats its loop brace. |
| `clip` | [`ClipId`](Command-reference-types#clipid) | no | The clip. |
| `clips` | array of integer, at least 1 or object | no | Clips to make the same change to, as one undo step, in place of `clip`. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_midi_loop`

**Set MIDI Clip Loop**. Permission: `edit`. Contexts: `clip-view`.

Moves a MIDI clip's loop brace, in ticks from the clip's beginning (`end` `null` for the end of the clip), as the Clip View's loop Position and Length fields do. It doesn't switch the loop on or off: use `clip.set_loop_enabled`. While the loop is on, the clip plays from its Start marker into the brace, then repeats the brace until the clip ends in the arrangement; make the clip longer with `clip.set_length` to hear more repeats.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `start` | [`Ticks`](Command-reference-types#ticks) | yes | Where the brace starts, in ticks from the clip's beginning. |
| `clip` | [`ClipId`](Command-reference-types#clipid) | no | The MIDI clip. |
| `clips` | array of integer, at least 1 or object | no | Clips to make the same change to, as one undo step, in place of `clip`. |
| `end` | [`Ticks`](Command-reference-types#ticks) or null | no | Where it ends, in ticks, after `start`; `null` (or nothing) for the end of the clip. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_midi_region`

**Set MIDI Clip Start and End**. Permission: `edit`. Contexts: `clip-view`.

Moves a MIDI clip's Start and End markers, in ticks from the clip's beginning: the clip starts playing at `start` when the song reaches the clip, and, while its loop is off, plays until `end` (`null` for the end of the clip) or the clip's own end in the arrangement, whichever comes first, then is silent. While the loop is on, `start` must be before the loop's end. Use `clip.set_length` to change how long the clip lasts in the arrangement.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The MIDI clip. |
| `start` | [`Ticks`](Command-reference-types#ticks) | yes | The Start marker, in ticks from the clip's beginning. |
| `end` | [`Ticks`](Command-reference-types#ticks) or null | no | The End marker, in ticks from the clip's beginning, after `start`; `null` (or nothing) for the end of the clip. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_mute`

**Activate/Deactivate Clip**. Permission: `edit`. Contexts: `arrangement`.

Switches a clip's activator: `mute` true deactivates the clip, so it stays in place but doesn't play, and false activates it again.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-027 | `0` | `0` | `arrangement` | Deactivate the selection | toggles `mute` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `mute` | boolean | yes | Whether it's muted. |
| `clip` | [`ClipId`](Command-reference-types#clipid) | no | The clip. |
| `clips` | array of integer, at least 1 or object | no | Clips to make the same change to, as one undo step, in place of `clip`. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_pitch`

**Set Clip Pitch**. Permission: `edit`. Contexts: `clip-view`.

Sets an audio clip's pitch: `transpose`, in whole semitones from -48 to 48, and `detune`, in cents from -50 to 50 (`data.audio.transpose` and `data.audio.detune`; a new clip has neither). Give either of them, or both, in one undo step; a value out of range refuses the whole command. The clip's pitch moves by the sum, and its timing stays with its warp map. In Re-Pitch the two are drawn switched off and don't act, and their values stay with the clip. With Warp off the clip's speed changes with its pitch, as a tape running faster does.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The audio clip. |
| `detune` | number or null | no | The Detune, in cents, from −50 to 50. |
| `transpose` | integer or null | no | The Transpose, in whole semitones, from −48 to 48. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_ram_mode`

**Set Clip RAM Mode**. Permission: `edit`. Contexts: `clip-view`.

Switches an audio clip's RAM mode (`data.audio.ram`, off for a new clip). On, the clip's whole file is held in memory instead of streamed from disk, so it never underruns; the audio it plays is the same. Switching it while the clip plays leaves no gap.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The audio clip. |
| `ram` | boolean | yes | Whether the clip's whole file is held in memory. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_region`

**Set Clip Start and End**. Permission: `edit`. Contexts: `clip-view`, `sample-editor`.

Moves an audio clip's Start and End markers: the clip starts playing at `start` when the song reaches the clip, and, while its loop is off, plays until `end` (`null` for the end of the file) or the clip's own end in the arrangement, whichever comes first, then is silent. An unwarped clip plays at its file's own speed and its positions are seconds into the file (`ticks` false, the default). A warped clip (`clip.set_warp`) follows the set's tempo and its positions are ticks of its contents, from the clip's 1.1.1, with `ticks` true; a command in the other form is refused. While the loop is on, `start` must be before the loop's end. Use `clip.set_length` to change how long the clip lasts in the arrangement.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The audio clip. |
| `start` | number | yes | The Start marker, in seconds into the file: 0 or more. While the loop is on, it must be before the loop brace's end. A warped clip's is whole ticks of its contents (`ticks` true). |
| `end` | number or null | no | The End marker, in seconds into the file, after `start`; `null` (or nothing) for the end of the file. |
| `ticks` | boolean | no | Whether `start` and `end` are ticks of a warped clip's contents instead of seconds in the file of an unwarped one: they must be the form the clip shows. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_scale`

**Set Clip Scale**. Permission: `edit`. Contexts: `global`, `clip-view`.

Sets a clip's scale: whether its Scale Mode is on (`enabled`), its root note (`root`, 0 is C and 11 is B) and its scale (`name`, one of the names `song.scales` reads). `clips` names the clips to set; left out, the selected ones are set. It leaves the values it isn't given as they were, and it is one undo step, named "Change Clip Scale", however many clips it sets. A scale the list doesn't hold, or a root outside C to B, is refused and nothing changes. A clip's scale never changes what it plays: it tells the rest of the set which keys belong.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clips` | array of [`ClipId`](Command-reference-types#clipid) | yes | The clips. |
| `enabled` | boolean or null | no | Whether the clips' Scale Mode is on. |
| `name` | string or null | no | The scale's name, from the scale list. |
| `root` | integer or null | no | The root note: 0 (C) to 11 (B). |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_segment_bpm`

**Set Warp Segment BPM**. Permission: `edit`. Contexts: `clip-view`, `sample-editor`.

Sets a warped audio clip's BPM field. With `marker` (its place in the map, the first being 0), `bpm` is the tempo of the segment that starts at that marker: every later marker moves by the same number of ticks, so that segment alone changes and each later one keeps its tempo; for the last marker it is the clip's own tempo, from 1 to 1,000. Without `marker`, `bpm` is the first segment's tempo (the clip's when there's one marker) and every tempo of the clip scales by the same factor, as `clip.scale_tempo` does.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The warped audio clip. |
| `bpm` | number | yes | The tempo in BPM: positive, and from 1 to 1,000 for the clip's. |
| `marker` | integer or null | no | The marker whose segment to set, by its place in the map, the first being 0: `null` (or nothing) for the first segment's tempo, which scales every segment. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_signature`

**Set MIDI Clip Signature**. Permission: `edit`. Contexts: `clip-view`.

Sets a MIDI clip's time signature, as the Clip View's Signature fields do; `signature` `null` makes the clip follow the song's signature at its position.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | no | The MIDI clip. |
| `clips` | array of integer, at least 1 or object | no | Clips to make the same change to, as one undo step, in place of `clip`. |
| `signature` | [`TimeSignature`](Command-reference-types#timesignature) or null | no | The clip's signature; `null` (or nothing) follows the song's at the clip's position. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_tempo_leader`

**Switch Lead/Follow**. Permission: `edit`. Contexts: `arrangement`.

Switches a warped Arrangement clip's Lead/Follow switch (`data.audio.tempo_leader`, off for a new clip). Set to Lead, the set takes its tempo from the clip's warp markers over the clip's span and the clip plays as if unwarped, while the Control Bar's tempo field is off and the tempo commands are refused there; every other clip follows that tempo. Any number of clips may lead, and where leaders overlap the one on the track lowest in the track list sets the tempo. Refused for a Session clip and for an unwarped clip; switching a leader's Warp off makes it a follower in the same undo step. `song.unfollow_tempo_automation` makes every leader a follower.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The warped Arrangement audio clip. |
| `leader` | boolean | yes | Whether the clip leads, or follows, the set's tempo. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_velocity_amount`

**Set Clip Velocity Amount**. Permission: `edit`. Contexts: `clip-view`.

Sets how much the velocity of the MIDI note that launches a Session clip changes the clip's volume: `amount` is from 0 (no influence, the default) to 1 (100 %, where the softest note plays the clip silently). `clip` is the ID of a clip that sits in a slot. The setting is saved with the clip and is one undo step; launching doesn't read it yet.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip, which sits in a Session slot. |
| `amount` | number from 0 to 1 | yes | 0 for no influence, up to 1 for 100 %. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_warp`

**Clip Warp On/Off**. Permission: `edit`. Contexts: `clip-view`, `sample-editor`.

Switches an audio clip's Warp on or off. Off, the clip plays at its file's own speed whatever the set's tempo, and its Start and End markers and loop brace are seconds into the file. On, it follows the set's tempo through its warp map (`data.audio.warp_markers`: each pairs a time in the file with a beat, in ticks from the clip's 1.1.1, and `data.audio.tempo` is the speed of the file after the last marker), and its markers and brace are ticks of its contents. Switching on a clip that has no map gives it one marker at its Start marker on 1.1.1, at the set's tempo there, so it goes on playing at the speed it did; switching off keeps the map. Either way the markers and brace convert, so each keeps its place in the audio, and the clip keeps its place and length in the arrangement. A warped clip plays through its warp map at the set's tempo, in its warp mode (`clip.set_warp_mode`); only a warped clip can loop, so switching Warp off also switches the clip's loop off in the same undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The audio clip. |
| `warp` | boolean | yes | Whether the clip follows the set's tempo through its warp map. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_warp_mode`

**Set Warp Mode**. Permission: `edit`. Contexts: `clip-view`.

Sets how a warped audio clip's audio is fitted to the speed its warp map sets: `beats`, `tones`, `texture`, `re_pitch`, `complex` or `complex_pro` (`data.audio.warp_mode`; a new clip is `beats`). `re_pitch` plays the file faster or slower, so its pitch moves with the speed. An unwarped clip keeps its mode for when Warp goes back on, and every mode's controls stay with the clip. Until the other modes are built, they play as `re_pitch` does.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The audio clip. |
| `mode` | [`WarpMode`](Command-reference-types#warpmode) | yes | The mode: Beats, Tones, Texture, Re-Pitch, Complex or Complex Pro. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.set_warp_settings`

**Set Warp Settings**. Permission: `edit`. Contexts: `clip-view`.

Sets controls of an audio clip's warp modes, named by mode, any of them in one undo step (`data.audio.warp_settings`; a control at its default isn't listed there). `beats`: `preserve` (`transients`, `1_bar`, `half`, `quarter`, `eighth`, `sixteenth`, `thirty_second`), `transient_loop_mode` (`loop_off`, `loop_forward`, `loop_back_and_forth`), `transient_envelope` (0 to 100, default 100). `tones`: `grain_size` (10 to 100 ms, default 30). `texture`: `grain_size` (10 to 500 ms, default 65), `flux` (0 to 100 %, default 25). `complex_pro`: `formants` (0 to 100 %, default 100), `envelope` (8 to 512, default 128). Give at least one control; a value out of range refuses the whole command.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The audio clip. |
| `beats` | [`BeatsUpdate`](Command-reference-types#beatsupdate) or null | no | Beats' controls to change. |
| `complex_pro` | [`ComplexProUpdate`](Command-reference-types#complexproupdate) or null | no | Complex Pro's controls to change. |
| `texture` | [`TextureUpdate`](Command-reference-types#textureupdate) or null | no | Texture's controls to change. |
| `tones` | [`TonesUpdate`](Command-reference-types#tonesupdate) or null | no | Tones' controls to change. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.shift_warp_marker`

**Shift Warp Marker**. Permission: `edit`. Contexts: `clip-view`, `sample-editor`.

Moves the time in the file of warp marker `marker` (its place in the map, the first being 0) of each of the warped audio clips `clips`, which must hold files of the same length, by `by` seconds (negative moves it earlier), keeping its beat: the waveform moves under the marker. Refused, changing nothing, if the marker would pass a neighbour or leave the file.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clips` | array of [`ClipId`](Command-reference-types#clipid) | yes | The warped audio clips: their files must be as long as each other's. |
| `marker` | integer, at least 0 | yes | The marker, by its place in the map, the first being 0. |
| `by` | number | yes | How far to move its time in the file, in seconds: negative moves it earlier. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.slice_to_midi_track`

**Slice to New MIDI Track**. Permission: `edit`. Contexts: `global`, `arrangement`, `session`, `clip-view`.

Cuts an audio clip into slices on a new MIDI track. The clip is sliced over its region: from its Start marker to its End marker, or, with the loop on, from the earlier of its Start marker and its loop's start to the loop's end. `by` is a beat division (`eight_bars`, `four_bars`, `two_bars`, `one_bar`, `half`, `quarter`, `eighth`, `sixteenth` — the default — or `thirty_second`), `transients` (one slice at each of the clip's transients in the region), or `warp_markers` (one at each of its warp markers; refused for an unwarped clip). With `preserve_warped_timing` on (the default) the slices are cut from the clip's warped audio, so each sounds as it did and its note falls where it played; off, they are cut from the clip's own file, unwarped. `preset` names a slicing preset: Beatlayer's factory presets (the default makes a Drum Rack of one sampler per slice, each chain receiving a note from C1 up and playing C3; `One Sampler` makes one sampler in Slice mode) or a user preset in the User Library's Defaults/Slicing folder. The new MIDI track goes directly after the clip's track, takes the clip's name, and holds a MIDI clip with one note per slice, rising chromatically, each lasting to the next, at velocity 127. More than 128 slices are refused (64 for `One Sampler`). Slicing leaves the audio clip as it was and is one undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `by` | [`SliceBy`](Command-reference-types#sliceby) or null | no | How to cut it: a beat division, `transients`, or `warp_markers`. Left out, `sixteenth` (R2). |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The audio clip to slice. Left out, the one audio clip selected in either view. |
| `preserve_warped_timing` | boolean or null | no | Whether the slices are cut from the clip's warped audio, keeping the timing warping gave them. Left out, `true` (R2, R6). |
| `preset` | string or null | no | The slicing preset's name: one of Beatlayer's factory presets or a user preset in the User Library's `Defaults/Slicing/` folder (R11). Left out, the default preset. |

Result: [`SliceResult`](Command-reference-types#sliceresult).

#### `clip.slide_contents`

**Slide Clip Contents**. Permission: `edit`. Contexts: `arrangement`.

Slides a warped audio clip's contents inside the clip, which stays where it is and keeps its length: `by` is how far the contents move in ticks, positive later. Its Start marker, its End marker and its loop brace move the other way through its contents by that much, so the same audio - its warp markers included - plays `by` ticks later (or earlier). Shift+Option-dragging a clip's contents in the Arrangement runs it, snapping to the grid unless Cmd is held as well. Refused for a clip that isn't warped, and for a slide that would take a marker out of the file. One undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-005 | `Shift+Option+drag` | `Shift+Alt+drag` | `arrangement` | Slide a clip's contents inside the clip | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The audio or MIDI clip. |
| `by` | [`Ticks`](Command-reference-types#ticks) | yes | How far the contents move, in ticks: negative moves them earlier. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.stretch`

**Stretch Clip**. Permission: `edit`. Contexts: `arrangement`.

Stretches a warped audio clip so its dragged `edge` (left or right) lands on the tick `at`, the other edge staying put. Its length becomes the dragged one and every beat in its contents - its warp markers, its Start and End markers and its loop brace - scales by the new length over the old about the beat at the fixed edge, so the same audio fills the new length and its tempo changes with it. Shift-dragging a warped clip's title-bar edge in the Arrangement runs it; Shift-dragging an unwarped clip's edge resizes it as a plain drag does. One undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-006 | `Shift+drag the clip title bar` | `Shift+drag the clip title bar` | `arrangement` | Stretch a warped clip | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The warped audio clip. |
| `edge` | [`ClipEdge`](Command-reference-types#clipedge) | yes | The edge being dragged. |
| `at` | [`Ticks`](Command-reference-types#ticks) | yes | Where that edge goes, in ticks: 0 (1.1.1) or later, and past the other edge. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.transients`

**Clip Transients**. Permission: `read`. Contexts: `clip-view`.

Lists an audio clip's transients: where its file starts notes and hits, found once in the background and kept by the file's content hash, with the clip's own edits applied (`clip.insert_transient`, `clip.delete_transients`, `clip.move_transient`, `clip.reset_transients`). Each has its `time` in the file in seconds, its `beat` in ticks from the clip's 1.1.1 when the clip is warped, and whether it was put in `by_hand`. `analysis_ready` says whether the file's analysis is done; until it is, only the transients put in by hand are listed, and asking starts the analysis. Changes nothing.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The audio clip. |

Result: [`ClipTransients`](#cliptransients).

#### `clip.trim_start`

**Trim Clip Start**. Permission: `edit`. Contexts: `arrangement`.

Moves a clip's left edge to `start`, keeping its end and keeping its contents where they play, as dragging the clip's left edge does: a later `start` hides the beginning of the clip, an earlier one shows more of it. An audio clip's Start marker moves by the time the edge moved (seconds under the tempo map), as Live's does, so it can't go before the start of the file; a MIDI clip's offset moves by as many ticks and stays at 0 or more. The clip can't start before 0, or at or after its end. To move a clip with its contents, use `clip.move`; to change where it ends, use `clip.set_length`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip. |
| `start` | [`Ticks`](Command-reference-types#ticks) | yes | Where its left edge goes, before its end. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.warp_as_loop`

**Warp as Loop**. Permission: `edit`. Contexts: `clip-view`.

Warps a warped audio clip's whole file as a loop of 1, 2, 4, 8, 16 or 32 bars of 4/4, the number whose tempo is nearest the set's tempo at the clip's start: a warp marker at the start of the file on 1.1.1 and one at its end on the last bar's end, the Start and End markers and the loop brace on the whole file, the loop on, and that tempo as the clip's. The clip keeps its place and length in the arrangement. Refused for a clip that isn't warped, or while the file's analysis is not ready. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The warped audio clip. |
| `analysis` | [`FileBeats`](Command-reference-types#filebeats) or null | no | The file's length. Left out, the app reads it from the file, and refuses while the file's analysis is not ready. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.warp_from_here`

**Warp From Here**. Permission: `edit`. Contexts: `clip-view`.

Warps a warped audio clip from a point on: at the selected warp marker (`marker`) or at a new one at the insert marker (`beat` or `time`, as for `clip.set_1_1_1_here`). The markers before it stay and those after it are replaced. `method` is `auto`, a marker on the first beat of every bar after the point from the tempo found there; `start_at`, the same starting from the tempo `bpm`, the set's tempo at the point unless given, which settles whether a beat is counted at double or half the speed; `straight`, which deletes the markers after the point and sets the clip's tempo to the tempo found after it; or `bpm`, which deletes them and sets the clip's tempo to `bpm`, the set's tempo at the point unless given. The file's tempo and beats come from its analysis (`analysis` gives them), so every method but `bpm` is refused while it is not ready. Refused for a clip that isn't warped. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The warped audio clip. |
| `method` | [`WarpFrom`](Command-reference-types#warpfrom) | yes | How the audio after the point is warped. |
| `analysis` | [`FileBeats`](Command-reference-types#filebeats) or null | no | The file's tempo and beats. Left out, the app uses the file's analysis, and refuses while it is not ready. |
| `beat` | [`Ticks`](Command-reference-types#ticks) or null | no | The Sample Editor's insert marker as a beat, in ticks from the clip's 1.1.1: a warp marker is made there, at the time the map already places it. |
| `bpm` | number or null | no | The tempo for `start_at` and `bpm`: the set's tempo at the point unless given. |
| `marker` | integer or null | no | The selected warp marker, by its place in the map, the first being 0. |
| `time` | number or null | no | The insert marker as a time in the file, in seconds: a warp marker is made there, on the beat the map already places it. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `clip.warp_selection_as_loop`

**Warp Selection as Loop**. Permission: `edit`. Contexts: `clip-view`.

Warps the part of a warped audio clip's file from `from` to `to` (seconds in the file) as a loop of 1, 2, 4, 8, 16 or 32 bars of 4/4, the number whose tempo is nearest the set's tempo at the clip's start: a warp marker at each end of the part, the Start and End markers and the loop brace on it, the loop on. The clip keeps its place and length in the arrangement. Refused for a clip that isn't warped. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The warped audio clip. |
| `from` | number, at least 0 | yes | The start of the part, in seconds in the file. |
| `to` | number, at least 0 | yes | The end of the part, in seconds, after `from`. |

Result: [`ChangeSet`](Command-reference-types#changeset).

### Area `clip_view`

#### `clip_view.focus_mode`

**Focus Mode**. Permission: `read`. Contexts: `note-editor`, `note-selection`.

Switches Focus Mode (N, or the Focus button): a tap switches it, and holding N switches it while it's held. It acts while the note editor shows several clips: with it on, edits, drawing and the filters reach the foreground clip alone, and the others show grey. It is off when the app starts and isn't saved or an undo step. `on` says which way; left out, it switches. The result is the Clip View's state.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-NOTE-040 | `N` | `N` | `note-editor` | Toggle Focus Mode for multi-clip editing (momentary while held) | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | Whether Focus Mode ends up on; left out, it switches. |

Result: [`ClipViewState`](Command-reference-types#clipviewstate).

#### `clip_view.foreground`

**Foreground Clip**. Permission: `read`. Contexts: `note-editor`, `note-selection`.

Makes one of the clips the note editor shows the foreground clip, as clicking its note or its loop bar does: the expression lanes and the footer edit its notes alone, and with Focus Mode on it is the active clip. Changes only the view: it isn't saved with the set and isn't an undo step. The result is the Clip View's state.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The shown clip to make the foreground clip. |

Result: [`ClipViewState`](Command-reference-types#clipviewstate).

#### `clip_view.invert_selection`

**Invert Selection**. Permission: `read`. Contexts: `note-editor`, `note-selection`.

Selects every note in the clip's span that was not selected and deselects those that were, as Edit ▸ Invert Selection does (Cmd-Shift-A, Ctrl-Shift-A on Windows). The time selection follows the new selection. It needs a clip that holds notes, is never an undo step, and changes nothing in the set.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-NOTE-034 | `Cmd+Shift+A` | `Ctrl+Shift+A` | `note-editor` | Invert the note selection | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows. |

Result: [`ClipViewState`](Command-reference-types#clipviewstate).

#### `clip_view.note_filters`

**Note Filters**. Permission: `read`. Contexts: `note-editor`, `note-selection`.

Find and Select Notes. Shows or hides the filter bar (`visible`, or `toggle`, as Cmd-Shift-F does), chooses the filter whose controls it shows (`shown`), and sets the controls and Invert of any filter (`pitch`, `time`, `chance`, `condition`, `count`, `duration`, `scale`, `velocity`). Setting a control, or Invert, switches that filter on, and while any filter is on the selection is the notes in the clip's span that every filter that is on lets through, worked out again each time, with the time selection following it. `select` presses the Select button of each filter it lists: it is switched on and the notes are selected again. `off` switches filters off, keeping their settings; a click in the note area switches all eight off. Time's Start, Length and Repeat are in beats of the clip's time signature, to a hundredth, Start from 1; a Repeat of `null` is one bar. Duration's Min and Max are in beats too, a Max of `null` being the clip's span. Chance is in percent. Moving Min past Max takes Max with it, and the other way round. The settings belong to the editor: they are kept while the app runs, every filter is switched off when the editor shows another clip, and none of it is saved with the set or is an undo step. The result is every filter's settings and the selected notes.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-NOTE-037 | `Cmd+Shift+F` | `Ctrl+Shift+F` | `note-editor` | Show or hide the note filters | fixes `toggle` = `true` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chance` | [`ChanceArgs`](Command-reference-types#chanceargs) or null | no | Chance controls. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows. |
| `condition` | [`ConditionArgs`](Command-reference-types#conditionargs) or null | no | Condition controls. |
| `count` | [`CountArgs`](Command-reference-types#countargs) or null | no | Count controls. |
| `duration` | [`DurationArgs`](Command-reference-types#durationargs) or null | no | Duration controls. |
| `off` | array of [`NoteFilter`](Command-reference-types#notefilter) | no | Filters to switch off, keeping their settings. |
| `pitch` | [`PitchArgs`](Command-reference-types#pitchargs) or null | no | Pitch controls. |
| `scale` | [`ScaleArgs`](Command-reference-types#scaleargs) or null | no | Scale controls. |
| `select` | array of [`NoteFilter`](Command-reference-types#notefilter) | no | Filters whose Select button is pressed: each is switched on, and the notes are selected again. |
| `shown` | [`NoteFilter`](Command-reference-types#notefilter) or null | no | Chooses the filter whose controls the bar shows. |
| `time` | [`TimeArgs`](Command-reference-types#timeargs) or null | no | Time controls. |
| `toggle` | boolean | no | Switches the bar, as Cmd-Shift-F does; `visible` wins if both are given. |
| `velocity` | [`VelocityArgs`](Command-reference-types#velocityargs) or null | no | Velocity controls. |
| `visible` | boolean or null | no | Shows or hides the filter bar. |

Result: [`NoteFiltersResult`](Command-reference-types#notefiltersresult).

#### `clip_view.quantize_settings`

**Quantize Settings**. Permission: `read`. Contexts: `note-editor`, `note-selection`, `sample-editor`.

Reads or changes the Clip View's Quantize settings, the values `note.quantize`, `clip.quantize_audio` and Cmd-U use when their arguments leave them out: `grid`, the spacing between the quantise grid's lines in ticks (positive; left unset, it follows the note or sample editor's editing grid), `target`, whether quantise moves note starts or note ends, and `amount`, how far each note moves toward its grid line as a percentage from 0 to 100. Fields left out keep their values, and the result reports all of them. The settings belong to the view, like Draw Mode: changing them changes nothing in the set and is no undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SAMPLE-002 | `Cmd+Shift+U` | `Ctrl+Shift+U` | `sample-editor` | Open the quantise settings | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `amount` | integer or null | no | How far each note moves toward its grid line, from 0 to 100 percent. |
| `grid` | [`Ticks`](Command-reference-types#ticks) or null | no | The quantise grid's line spacing in ticks; must be positive. A new view follows the Clip View's editing grid until one is set. |
| `target` | [`QuantizeTarget`](Command-reference-types#quantizetarget) or null | no | What quantise moves toward the grid. |

Result: [`QuantizeSettings`](Command-reference-types#quantizesettings).

#### `clip_view.sample_editor`

**Sample Editor State**. Permission: `read`. Contexts: `clip-view`, `sample-editor`.

Reports what the Clip View's Sample Editor shows for the audio clip it shows: whether the clip is warped, the selected warp markers (by their place in the clip's warp map), whether the Start marker is selected, the selected transients (by their times in the file), the insert marker, the time selection, and the span shown. Changes nothing.

Default keys: none.

Arguments: none (send `{}`).

Result: [`SampleEditorState`](Command-reference-types#sampleeditorstate).

#### `clip_view.sample_view`

**Zoom Sample Editor**. Permission: `read`. Contexts: `clip-view`, `sample-editor`.

Changes the part of the file the Sample Editor shows: `selection` zooms to the time selection (Z, remembering the view before), `back` goes back to the view before the last zoom (X, a step at a time), `whole` fits the whole file across the editor (W), `height` switches fitting the waveform to the editor's height (H), and `span` shows `start` to `end`, in seconds in the file or, with `ticks`, in ticks of a warped clip's contents, and `scroll` does the same without remembering the view before, as dragging the ruler or the wheel does (scrolling pauses Follow until playback starts or stops); `page` is Follow turning the page, which doesn't pause it. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SAMPLE-007 | `Z` | `Z` | `sample-editor` | Zoom to the clip selection | fixes `show` = `"selection"` |
| S-SAMPLE-008 | `X` | `X` | `sample-editor` | Zoom back from the clip selection | fixes `show` = `"back"` |
| S-SAMPLE-013 | `W` | `W` | `sample-editor` | Fit the content to the editor's width | fixes `show` = `"whole"` |
| S-SAMPLE-014 | `H` | `H` | `sample-editor` | Fit the content to the editor's height | fixes `show` = `"height"` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The audio clip. Left out, the one the Sample Editor shows. |
| `end` | number or null | no | With `span`, where the view ends, after `start`. |
| `show` | [`SampleViewChange`](Command-reference-types#sampleviewchange) or null | no | What to change. |
| `start` | number or null | no | With `span`, where the view starts: seconds in the file, or ticks of a warped clip's contents with `ticks`. |
| `ticks` | boolean | no | Whether `start` and `end` are ticks of a warped clip's contents instead of seconds in the file. |

Result: [`SampleEditorState`](Command-reference-types#sampleeditorstate).

#### `clip_view.select_loop_bars`

**Select Loop Bars**. Permission: `read`. Contexts: `note-editor`, `note-selection`.

Selects the loop bars above the note editor of the given clips, in place of the selected ones, or with `toggle` adds each to the selection or takes it out, as Cmd-click does (Ctrl-click on Windows). The last clip given becomes the foreground clip. With Focus Mode on only one bar can be selected. Changes only the view: it isn't an undo step. The result is the Clip View's state.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clips` | array of [`ClipId`](Command-reference-types#clipid) | no | The clips whose loop bars to select; empty selects none. |
| `toggle` | boolean | no | Add them to the selected bars, or take out those already selected, as Cmd-click does, instead of replacing the selection. |

Result: [`ClipViewState`](Command-reference-types#clipviewstate).

#### `clip_view.select_notes`

**Select Notes**. Permission: `read`. Contexts: `note-editor`, `note-selection`.

Selects notes in the Clip View's MIDI Note Editor, as clicking a note or dragging a marquee over them does: `replace` selects only these, `toggle` adds or removes each (Cmd-click, Ctrl-click on Windows). Notes are named by their place in the clip's notes in order, by start and then pitch, so place 0 has the earliest start, and of notes that start together the lowest pitch. With no notes named, `select` chooses them instead: `nearest` (the note whose start is nearest the insert marker), `previous` and `next` (the previous or next note in the clip's order), `same_pitch_previous` and `same_pitch_next` (the previous or next note at the selected note's pitch), `all` (every note in the clip's span, as Cmd-A does), or `key` (every note at a pitch, as clicking a key in the piano ruler does). `add` adds to the selection instead of replacing it, as Shift with the note-jump keys does. Selecting is never an undo step and changes nothing in the set.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-NOTE-001 | `Cmd+A` | `Ctrl+A` | `note-editor` | Select all notes | fixes `select` = `"all"` |
| S-EDIT-009 | `Cmd+A` | `Ctrl+A` | `global` | Select everything in the focused view | fixes `select` = `"all"` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `add` | boolean | no | Add to the selection instead of replacing it, as Shift with the note-jump keys does. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `clips` | array or null | no | The clips, each with its notes, in place of `clip` and `notes` (Spec: multi-clip-editing R18). Left out with `clip` and `notes`, the selected notes of every clip shown, or of the active clip alone in Focus Mode. |
| `mode` | [`NoteSelectMode`](Command-reference-types#noteselectmode) | no | How to change the selection; `replace` if left out. |
| `notes` | array of integer, at least 0 | no | The notes, by their place in the clip's notes in order (by start, then pitch). Empty with `replace` clears the selection, and empty with `select` chooses the notes `select` names. |
| `select` | [`NoteSelection`](Command-reference-types#noteselection) or null | no | What to select when `notes` is empty: the notes the keyboard reaches (Option with the arrows), every note in the clip's span (Cmd-A), or the notes at a pitch (a key in the piano ruler). |

Result: [`ClipViewState`](Command-reference-types#clipviewstate).

#### `clip_view.select_time`

**Select Time**. Permission: `read`. Contexts: `clip-view`, `sample-editor`, `note-editor`, `note-selection`.

Makes a time selection in the editor from `start` to `end`, in seconds in the file or, with `ticks`, in ticks of a warped clip's contents; with neither the selection is cleared. Dragging across the waveform runs this. In the MIDI Note Editor `start` and `end` are ticks of the clip's contents, and the selection is drawn across the note area and the lanes. Never an undo step, and changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The audio clip. Left out, the one the Sample Editor shows. |
| `end` | number or null | no | Where the selection ends, after `start`. |
| `start` | number or null | no | Where the selection starts. Give neither `start` nor `end` to clear the selection. |
| `ticks` | boolean | no | Whether `start` and `end` are ticks of a warped clip's contents instead of seconds in the file. |

Result: [`SampleEditorState`](Command-reference-types#sampleeditorstate).

#### `clip_view.select_transients`

**Select Transients**. Permission: `read`. Contexts: `clip-view`, `sample-editor`.

Selects transients of an audio clip in the Sample Editor, as clicking a transient's pseudo-warp marker does: `replace` selects only these, `toggle` adds or removes each. A transient is named by its time in the file in seconds, as `clip.transients` lists it. Delete Transient acts on the selected transients. Selecting is never an undo step and changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `times` | array of number | yes | The transients, by their times in the file in seconds, as `clip.transients` lists them. Empty with `replace` clears the selection. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The audio clip. Left out, the one the Sample Editor shows. |
| `mode` | [`NoteSelectMode`](Command-reference-types#noteselectmode) | no | How to change the selection; `replace` if left out. |

Result: [`SampleEditorState`](Command-reference-types#sampleeditorstate).

#### `clip_view.select_warp_markers`

**Select Warp Markers**. Permission: `read`. Contexts: `clip-view`, `sample-editor`.

Selects warp markers of an audio clip in the Sample Editor, as clicking one does: `replace` selects only these, `toggle` adds or removes each (Cmd-click, Ctrl-click on Windows). A marker is named by its place in the clip's warp map (`data.audio.warp_markers`), the first being 0. With `start_marker` the clip's Start marker is selected too. The marker edits (`clip.move_warp_markers`, `clip.delete_warp_markers`) take their markers by place and act on these when the app runs them from a key. Selecting is never an undo step and changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `markers` | array of integer, at least 0 | yes | The markers, by their place in the clip's warp map, the first being 0. Empty with `replace` clears the selection. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The audio clip. Left out, the one the Sample Editor shows. |
| `mode` | [`NoteSelectMode`](Command-reference-types#noteselectmode) | no | How to change the selection; `replace` if left out. |
| `start_marker` | boolean | no | Whether the clip's Start marker is selected too, as clicking it in the marker strip does; Shift with the arrow keys then moves the clip's region with it. With `toggle` it switches the Start marker's selection. Not selected if left out. |

Result: [`SampleEditorState`](Command-reference-types#sampleeditorstate).

#### `clip_view.set_insert_marker`

**Set Insert Marker**. Permission: `read`. Contexts: `clip-view`, `sample-editor`, `note-editor`, `note-selection`.

Puts the editor's insert marker, the point the editor's commands act at, at a `time` in the file in seconds or at a `beat` of a warped clip's contents in ticks from its 1.1.1; with neither it is taken away. Clicking the waveform runs this, on the nearest grid line while snapping is on. In the MIDI Note Editor the marker is a `beat` of the clip's contents in ticks from their beginning, and it stays inside the clip's span. Never an undo step, and changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `beat` | [`Ticks`](Command-reference-types#ticks) or null | no | Where to put the marker, as a beat of a warped clip's contents in ticks from its 1.1.1. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The audio clip. Left out, the one the Sample Editor shows. |
| `time` | number or null | no | Where to put the marker, as a time in the file in seconds. Give this or `beat`; give neither to take the marker away. |

Result: [`SampleEditorState`](Command-reference-types#sampleeditorstate).

#### `clip_view.set_preview`

**MIDI Note Editor Preview**. Permission: `edit`. Contexts: `global`, `clip-view`, `note-editor`, `note-selection`.

Sets the MIDI Note Editor's Preview switch (`on`), the one above the piano ruler and Options ▸ MIDI Note Editor Preview: with it on, clicking a key, drawing, clicking and keyboard-selecting a note, and dragging notes to a new pitch play into the clip's track, and an armed track can be step-recorded. Left out, `on` flips the switch. It is one switch for every MIDI clip, off in a new install and kept between launches as a preference; it is never an undo step and changes nothing in the set. Switching it off ends the previews sounding.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | Whether Preview is on. Left out, the switch flips. |

Result: [`ClipViewState`](Command-reference-types#clipviewstate).

#### `clip_view.show_panel`

**Show Clip View Panel**. Permission: `read`. Contexts: `note-editor`, `clip-view`.

Shows a panel of the Clip View's right group: `utilities` (Pitch and Time Utilities, or Audio Utilities on an audio clip), `transform` or `generate`, as clicking its button in the panel selector row does. View state: it is no undo step and is not saved with the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `panel` | [`Panel`](Command-reference-types#panel) | yes | The panel to show. |

Result: [`MidiToolState`](Command-reference-types#miditoolstate).

#### `clip_view.step_input_mode`

**Step Input Mode**. Permission: `edit`. Contexts: `global`, `clip-view`, `note-editor`, `note-selection`.

Gets the editor ready for step recording: arms the track of the clip the Clip View shows (as the track's arm button does), moves the keyboard focus to the Clip View, and switches the computer MIDI keyboard to the other state. It is a command, not a switch, and is available while the editor shows a MIDI clip. Arming is an undo step, as arming is.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-NOTE-044 | `Cmd+Shift+B` | `Ctrl+Shift+B` | `note-editor` | Turn Step Input Mode on or off | runs it |

Arguments: none (send `{}`).

Result: [`ClipViewState`](Command-reference-types#clipviewstate).

### Area `device`

#### `device.add`

**Add Device**. Permission: `edit`. Contexts: `device-view`, `browser`.

Adds a device as a person does from the browser: to the selected track (or `track`), after the selected device or at the end of its role's place in the chain (or at `index`), switched on, with its type's default preset if one was saved, and selects it. The chain keeps Live's order: MIDI effects, the instrument, then audio effects. An instrument or MIDI effect added while an audio, group, or return track is selected goes on a new MIDI track at the end of the track list, which becomes the selected track, as one undo step (Insert Device and Track). With `chain` it goes into that rack chain instead. A chain holds one instrument; a rack holds more.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`NewDevice`](Command-reference-types#newdevice) | yes | The device to add. |
| `chain` | [`ChainId`](Command-reference-types#chainid) or null | no | A rack's chain to add it to, at any depth, in place of the track's own chain (WP-5.1). |
| `index` | integer or null | no | Where it goes in the chain; after the selected device, or at the end of its role's place in the chain, if left out. |
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The track; the selected track if left out. |

Result: [`DeviceAdded`](Command-reference-types#deviceadded).

#### `device.add_layers`

**Add Samples**. Permission: `external`. Contexts: `device-view`.

Adds audio files to a multisampler as layers, as dropping them on the zone editor's layer list does: each file is imported into the set's media, and gets one layer after the selected layers (or at the end), or at `index`, or straight after the layer `after`, with every zone whole and unfaded (or copied from the layer `like`, so the new layers sound together with it), its Root Key from the file's sampler metadata (C3 where it has none), Sample Start and End at the file's ends, and its loop points from the file's first loop with Sustain Mode left off. The new layers become the selected ones. A file that isn't audio is skipped and named in `skipped`. One undo step. It reads files outside the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `paths` | array of string | yes | The audio files, one layer each. |
| `after` | [`LayerId`](Command-reference-types#layerid) or null | no | Puts the first straight after this layer, instead of at `index` or after the selected ones (R61). |
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The multisampler; the selected device if left out. |
| `index` | integer or null | no | Where in the layer list the first goes; after the selected layers (or at the end with none selected) if left out. |
| `like` | [`LayerId`](Command-reference-types#layerid) or null | no | Gives each new layer this layer's key, velocity and sample select zones with their fades, so the two sound together (R61). |

Result: [`LayersAdded`](Command-reference-types#layersadded).

#### `device.add_preset`

**Add Preset**. Permission: `external`. Contexts: `device-view`.

Adds the device or rack a preset file (.blpreset) holds, as choosing it in the browser (Enter, a double-click or a drag) does: where `device.add` puts a device of its role, on `track` (the shown track if left out) or in the rack chain `chain`, after the selected device if that keeps the chain's order. A device takes the preset's values and name; a rack comes whole, with new IDs for its chains and devices. One undo step, named Insert Device (Insert Device and Track when it goes on a new MIDI track). The new device is selected. A chain preset is refused: `chain.load_preset` loads it. Reads a file outside the project; the samples a rack preset carries are written to the User Library's Samples/Preset Samples folder if the set's media store lacks them.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | The preset file: a device's or a rack's. |
| `chain` | [`ChainId`](Command-reference-types#chainid) or null | no | The rack chain that takes it, instead of a track's own chain. |
| `index` | integer or null | no | Where it goes in the chain; after the selected device, or at the end of its role's place, if left out. |
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The track, as `device.add` takes it; the shown track if left out. |

Result: [`DeviceAdded`](Command-reference-types#deviceadded).

#### `device.add_sample_edit`

**Edit Sample**. Permission: `edit`. Contexts: `device-view`.

Adds one edit to the end of a sample's edit list without looking at the audio: `edit.kind` is `trim`, `cut`, `reverse`, `fade_in`, `fade_out` or `normalize`, and `edit.range` (`from` to `to`, in frames of the sample as the earlier edits left it) is its selection, left out for the whole sample (Trim and Cut need one). With a `layer` the edit joins that layer's list and its length and markers follow the audio; with none it joins the sample of the device itself, which this command doesn't check against the sample's length. The source file is never written. One undo step named for the edit. `device.edit_sample` checks the selection against the sample.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `edit` | [`SampleEdit`](Command-reference-types#sampleedit) | yes | The edit. |
| `layer` | [`LayerId`](Command-reference-types#layerid) or null | no | The layer, or `null` for the device's own sample. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.add_slice`

**Add Slice**. Permission: `edit`. Contexts: `device-view`.

Adds a manual slice at a frame into the sample (WP-5.15b). In Slice mode, slices play chromatically from C3.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `frame` | integer, at least 0 | yes | Frame into the sample. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.audition_sample`

**Audition Sample**. Permission: `read`. Contexts: `device-view`.

Plays a sampler's sample from a point through the device, as a click in its display does: `from` is the start as a share of the sample from 0 to 1, `layer` a multisampler's layer (its first selected layer if left out). The voice plays at the sample's root pitch (C3 for Simpler, the layer's root key for the multisampler) through the device's settings, and goes on until the same command comes with `down: false`, as the button's release. It needs the audio engine on; `sent` says whether it was. It changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The sampler device; the selected device if left out. |
| `down` | boolean | no | Whether the button goes down (`true`, the default) or comes up. |
| `from` | number | no | Where in the sample to start, as a share of its length from 0 to 1. |
| `layer` | [`LayerId`](Command-reference-types#layerid) or null | no | A multisampler's layer; its first selected layer if left out. |

Result: [`Auditioned`](Command-reference-types#auditioned).

#### `device.autosample`

**Autosample**. Permission: `external`. Contexts: `device-view`.

Samples an instrument across a range of notes and velocities into a new multisampler on a new MIDI track: the native instrument, the plug-in instrument, or the external instrument, rendered alone with its current settings. The notes are the lowest one and every `step` above it up to the highest, which is always sampled; each is played at `velocity_layers` velocities, held for `note_length` seconds and followed by `release_tail` seconds of render, and sampled `round_robins` times for the round robins. The samples are 32-bit floating-point WAVs in the project's `Samples/Processed/Autosample` folder, named for the instrument, the note and the velocity, and they join the set's media. With `detect_loops` on, each sample gets a sustain loop so a sustained sound holds past the note. The result is a new MIDI track straight after the source's, holding a multisampler with one layer per sample, its zones spread between the sampled notes, Round Robin on in Forward mode where there are round robins, and the volume envelope's release as long as the release tail. One undo step; undoing it leaves the files on disk. It writes files, and plays hardware for the external instrument.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `detect_loops` | boolean or null | no | Whether a loop is found in each sample. Off by default. |
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The instrument to sample: a native instrument, a plug-in instrument, or the external instrument. The one selected in the Device View when it is left out. |
| `highest` | integer or null | no | The highest note sampled, from 0 to 127 (C-2 to G8). C6 by default. |
| `lowest` | integer or null | no | The lowest note sampled, from 0 to 127 (C-2 to G8). C1 by default. |
| `name` | string or null | no | The name of the instrument the samples are named for, and of the new track. The instrument's own name by default. |
| `note_length` | number or null | no | How long each note is held, in seconds, from 0.1 to 30. 2 by default. |
| `release_tail` | number or null | no | How long the render goes on after the note is released, in seconds, from 0 to 30. 1 by default. |
| `round_robins` | integer or null | no | How many times each note is sampled, from 1 to 8, for the round robins. 1 by default. |
| `step` | integer or null | no | How many semitones between the sampled notes, from 1 to 12. 3 by default. |
| `velocity_layers` | integer or null | no | How many velocity layers each note is sampled at, from 1 to 16. 1 by default. |
| `wait` | boolean or null | no | Whether to wait for the samples to be made before returning. True by default; with it off the command starts the samples and returns at once, and the progress is read from the dialog. |

Result: [`Autosampled`](Command-reference-types#autosampled).

#### `device.autosample_cancel`

**Stop Autosampling**. Permission: `edit`. Contexts: `device-view`.

Stops a running autosample: the files it wrote are deleted and the set is left as it was. It does nothing when no autosample is running.

Default keys: none.

Arguments: none (send `{}`).

Result: [`AutosampleCancelled`](Command-reference-types#autosamplecancelled).

#### `device.autosample_open`

**Autosample…**. Permission: `read`. Contexts: `device-view`.

Opens the autosampler's dialog for an instrument: the notes and velocities to sample, the note length and release tail, the round robins, whether a loop is found in each sample, and the name the samples are given. It changes nothing in the set; the dialog's Autosample button runs `device.autosample`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The instrument to sample. The one selected in the Device View when it is left out. |

Result: [`AutosamplerOpened`](Command-reference-types#autosampleropened).

#### `device.clear_sample_edits`

**Revert Edits**. Permission: `edit`. Contexts: `device-view`.

Empties a sample's edit list, a layer's (`layer`) or the device's own (none given). A layer's sample is `length` frames long again, the unedited sample's length at its own rate, and its markers keep their share of it. One undo step. `device.edit_sample` with `revert` reads the length itself.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `length` | integer, at least 0 | yes | The unedited sample's length in frames at its own rate. |
| `layer` | [`LayerId`](Command-reference-types#layerid) or null | no | The layer, or `null` for the device's own sample. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.compare_copy`

**Compare: Copy**. Permission: `edit`. Contexts: `device-view`.

Copies every value of a native device's active state, A or B, over the other, as the Edit menu's and the device menu's Compare: Copy A to B (Copy B to A while B is active) do. What the device plays doesn't change, and no envelope is overridden. One undo step, named as the item that ran it. Racks and plug-ins have no states, so a command for one is refused. From the menus it copies the selected device's state.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.compare_switch`

**Compare: Switch**. Permission: `edit`. Contexts: `device-view`.

Makes the other of a native device's two states, A and B, the active one, as the Edit menu's and the device menu's Compare: Switch to B/A and the P key do. Every parameter whose value differs between the states moves to the newly active state's value, a continuous one gliding as any change does, and every parameter of the device that has an envelope is overridden until Re-Enable Automation. One undo step, named as the item that ran it. A change to a parameter goes to the active state only. Racks and plug-ins have no states, so a command for one is refused. `device.parameters` says which state is active and each parameter's value in the other; the query tool's `device` has both in `compare`. From the keyboard and the menus it switches the selected device.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-DEV-011 | `P` | `P` | `device-view` | Switch the device between its A and B states | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.convert`

**Convert Sampler**. Permission: `edit`. Contexts: `device-view`.

Converts Simpler to a multisampler (`to: multisampler`) or a multisampler to Simpler (`to: snapshot`), keeping the device's place in its chain, its name, its on or off state and its sample, as one undo step. Simpler becomes one layer with every zone whole, its region as Sample Start and Sample End, its loop as a sustain loop and its edits, with its envelope, volume and pan as the multisampler's; a multisampler becomes Simpler in Classic mode playing its first layer. Slicing and One-Shot, and layers past the first, don't carry over, and the result's `dropped` names what didn't. The new device has a new ID, which the result gives.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `to` | [`ConvertTo`](Command-reference-types#convertto) | yes | What to convert it to. |
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The sampler device; the selected device if left out. |

Result: [`Converted`](Command-reference-types#converted).

#### `device.copy`

**Copy Device**. Permission: `read`. Contexts: `device-view`.

Copies a device to the clipboard, with its settings, for `device.paste`. Changes nothing in the set.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-002 | `Cmd+C` | `Ctrl+C` | `global` | Copy | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `device.crop_sample`

**Crop Sample**. Permission: `edit`. Contexts: `device-view`.

Removes the sample outside Simpler's region, or outside a multisampler layer's Sample Start and Sample End, by writing a processed copy: a WAV with the sample's edits applied, at its rate and channels, in the project's `Samples/Processed/Crop/` folder. The device or layer then plays the copy, with its edit list empty and the region the whole of it, as one undo step; the original file stays as it was. A set that has never been saved has no project folder, and the command is refused with a message in the Status Bar. The copy is the sample's new media, which reads back in the device's `media` or the layer's `media`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The sampler device; the selected device if left out. |
| `layer` | [`LayerId`](Command-reference-types#layerid) or null | no | A multisampler's layer; its first selected layer if left out. |

Result: [`SampleProcessed`](Command-reference-types#sampleprocessed).

#### `device.cut`

**Cut Device**. Permission: `destructive`. Contexts: `device-view`.

Copies a device to the clipboard, with its settings, and deletes it from its chain: one undo step, named Delete Device(s). Because it removes the person's work an agent asks first. `device.paste` puts it back, anywhere.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-001 | `Cmd+X` | `Ctrl+X` | `global` | Cut | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `device.delete_layers`

**Delete Samples**. Permission: `edit`. Contexts: `device-view`.

Removes the listed layers from a multisampler, as the layer list's Delete does. A layer that isn't there refuses the whole command. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `layers` | array of [`LayerId`](Command-reference-types#layerid) | yes | The layers to remove. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.delete_slice`

**Delete Slice**. Permission: `edit`. Contexts: `device-view`.

Deletes a manual slice at `frame` into the sample (WP-5.15b).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `frame` | integer, at least 0 | yes | Frame of the slice to delete. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.display`

**Device Display**. Permission: `read`. Contexts: `device-view`.

Reports what a device's display shows now, read from the display data its node publishes after each block and from its parameters: curves and spectra (an EQ's spectrum, its bands' responses and their sum per curve; a compressor's transfer curve), the markers on them (an EQ's band dots, a compressor's threshold and level), and single readings (a compressor's gain reduction and levels), each with its unit and how it reads; the view the display shows, if it has views; and whether an engine is publishing (`live`). Empty for a device whose type draws no display. Changes nothing.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |

Result: [`DeviceDisplay`](#devicedisplay).

#### `device.distribute_layers`

**Distribute Ranges**. Permission: `edit`. Contexts: `device-view`.

Spreads the listed layers' ranges, in list order and without fades: `equally` gives each an equal share of the range of the zone named by `kind` (keys from 0 to 127, velocities 1 to 127, select 0 to 127), and `around_root_key` splits the keyboard between the layers' root keys, layers that share a root dividing its zone. With one layer or none listed, every layer. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `layers` | array of [`LayerId`](Command-reference-types#layerid) | yes | The layers to spread. |
| `how` | [`Distribution`](Command-reference-types#distribution) | yes | How to spread them. |
| `kind` | [`ZoneKind`](Command-reference-types#zonekind) | yes | The zone editor in view: which zone `equally` spreads. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.duplicate`

**Duplicate Device**. Permission: `edit`. Contexts: `device-view`.

Puts a copy of a device, with its settings, straight after it, and selects the copy: one undo step, named Duplicate Device. A chain holds one instrument, so an instrument can't be duplicated; a rack is copied whole, with new IDs for its chains and devices.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-004 | `Cmd+D` | `Ctrl+D` | `global` | Duplicate | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |

Result: [`DeviceAdded`](Command-reference-types#deviceadded).

#### `device.duplicate_layers`

**Duplicate Samples**. Permission: `edit`. Contexts: `device-view`.

Copies the listed layers, each copy straight after its original with the next layer ID, as the layer list's Duplicate does. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `layers` | array of [`LayerId`](Command-reference-types#layerid) | yes | The layers to copy. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.edit_sample`

**Edit Sample**. Permission: `edit`. Contexts: `device-view`.

Edits a sampler's sample without writing a file, as the sample display's context menu does: `kind` is `trim` (keep the selection), `cut` (remove it and close the gap), `reverse`, `fade_in`, `fade_out` (a straight line in gain over the selection) or `normalize` (scale the selection so its largest magnitude reaches 0 dBFS). `range` is the selection, `from` to `to` in frames of the sample as the earlier edits left it, at its own rate; left out it is the whole sample, except for trim and cut, which need one. The edit joins the sample's list, kept with the set and applied to the file's audio in order; the file is never written. A multisampler's `layer` (its first selected layer if left out) keeps its markers on the audio they marked: those after a cut move earlier by its length, those inside it to its start, and those outside a trim to its nearer end; Simpler's Start, Length and Loop are shares of the sample and stay. `revert: true` clears the list instead. One undo step named for the edit. The list reads back as `sample_edits` in the query tool's `device` result for Simpler and as `edits` in each layer of `layers` for the multisampler.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The sampler device; the selected device if left out. |
| `kind` | [`SampleEditKind`](Command-reference-types#sampleeditkind) or null | no | What the edit does. Leave it out with `revert`. |
| `layer` | [`LayerId`](Command-reference-types#layerid) or null | no | A multisampler's layer; its first selected layer if left out. Simpler has one sample and no layers. |
| `range` | [`SampleRange`](Command-reference-types#samplerange) or null | no | The selection it acts on, in frames of the sample as the earlier edits left it, at its own rate. Left out it acts on the whole sample; Trim and Cut need one. |
| `revert` | boolean | no | Clears the sample's edit list instead of adding to it. |

Result: [`SampleEdited`](Command-reference-types#sampleedited).

#### `device.expand`

**Expand Device**. Permission: `read`. Contexts: `device-view`.

Shows or hides a device's expanded part, as the toggle in its title bar does: the extra controls (a modulation section, say) some devices keep out of sight until asked; switches unless `expanded` says which. Only devices with an expanded part (`expandable` in `device_view.state`) have one. Like folding, it changes only the view: it isn't an undo step, and isn't saved with the set. The device's width in the chain follows it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |
| `expanded` | boolean or null | no | Show (true) or hide (false) the expanded part; switches if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `device.fold`

**Fold Device**. Permission: `read`. Contexts: `device-view`.

Folds a device to a narrow strip showing only its title bar on its side, or unfolds it, as double-clicking its title bar or the context menu's Fold does; switches unless `folded` says which. It changes only the view: it isn't an undo step, and isn't saved with the set.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-DEV-014 | `Minus` | `Minus` | `device-view` | Fold or unfold the selected device | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |
| `folded` | boolean or null | no | Fold (true) or unfold (false); switches if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `device.group`

**Group**. Permission: `edit`. Contexts: `device-view`, `rack-chains`.

Wraps the selected devices (or `devices`, all in one chain) in a new rack, as Group does: the rack takes the first device's place and holds one chain, named after the first device, that holds the devices in their order, each keeping its settings and running state; the rack is selected. The rack is the kind that can hold them: an audio effect rack for audio effects alone, a MIDI effect rack for MIDI effects alone, and an instrument rack for any other mix. A selection that grouping would put out of the chain's order is refused. With `chains` (several chains of one rack) they become the chains of a new rack of the same kind, inside a new chain in the first one's place. One undo step (Group).

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-DEV-001 | `Cmd+G` | `Ctrl+G` | `device-view` | Group the selected devices into a rack | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chains` | array or null | no | Several chains of one rack to group instead: they become the chains of a new rack of the same kind, in a new chain in the first one's place. |
| `devices` | array or null | no | The devices to wrap in a new rack, all in one chain; the selected device if both lists are left out. |

Result: [`Grouped`](Command-reference-types#grouped).

#### `device.group_to_drum_rack`

**Group to Drum Rack**. Permission: `edit`. Contexts: `device-view`.

Wraps the selected devices (or `devices`, all in one chain of a MIDI track) in a new drum rack, which takes the first device's place: the rack holds one chain, named after the first device, that receives note 36 (C1, the first pad a new drum rack shows) and plays C3, and holds the devices in their order, each keeping its settings and running state. They must fit one chain of an instrument rack: MIDI effects, then at most one instrument, then audio effects. One undo step (Group).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `devices` | array or null | no | The devices, all in one chain of a track; the selected device if left out. |

Result: [`Grouped`](Command-reference-types#grouped).

#### `device.hot_swap`

**Hot-Swap Presets**. Permission: `read`. Contexts: `device-view`, `browser`.

Starts or ends hot-swapping a device's presets, as the title bar's Hot-Swap Presets button does; switches unless `on` says which. While it lasts, the browser shows a bar (Swapping Audio Effect) and opens the User Library's folder of the device's presets, and loading a preset from the browser (Enter or a double-click) loads it into the device. Any device, preset or rack preset of the same role replaces it (`device.replace`), and hot-swap stays on after each load. With no `device` and none selected, it arms the first audio effect of the shown track, or its instrument on a MIDI track. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-DEV-008 | `Q` | `Q` | `device-view` | Hot-swap the selected device | runs it |
| S-VIEW-006 | `Q` | `Q` | `global` | Toggle hot-swap mode for the selected device or item | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |
| `on` | boolean or null | no | Start (true) or end (false) hot-swapping; switches if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `device.hot_swap_layer`

**Hot-Swap Sample**. Permission: `read`. Contexts: `device-view`.

Starts hot-swapping a layer's sample (`layer`, or the first selected layer), as the zone editor's Hot-Swap Sample button does: the sample the browser then loads (Enter or a double-click on a file) replaces the layer's, keeping its zones and settings, as one undo step. `on: false` ends it. It changes nothing in the set by itself.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The multisampler; the selected device if left out. |
| `layer` | [`LayerId`](Command-reference-types#layerid) or null | no | The layer; the first selected layer if left out. |
| `on` | boolean or null | no | Start (true) or end (false) hot-swapping; starts if left out. |

Result: [`MultisamplerState`](Command-reference-types#multisamplerstate).

#### `device.import_sfz`

**Import SFZ**. Permission: `external`. Contexts: `device-view`.

Imports an SFZ multisample instrument, the open text format, as a multisampler: each region becomes a layer (its sample, key and velocity zones with their crossfades as fades, Root Key, tuning, Volume, Pan, start and end points, loop and loop mode), and the device-wide settings most regions agree on (the volume, filter, filter and pitch envelopes, Vel > Vol, Pitch Bend Range, reverse, the fade law) set the new device's controls. Sequences (`seq_length`) turn Round Robin on in Forward mode, random windows (`lorand`) in Random mode. With `device`, a multisampler, only the layers are added, at the end of its list; otherwise a multisampler is made on `track`, or on a new MIDI track below the last. The samples join the set's media where they lie. Regions whose sample is missing or isn't audio, or whose `trigger` isn't `attack`, are left out and named in `left_out`; opcodes the import doesn't read are listed in `unread`. A file with no region left changes nothing. One undo step. It reads files outside the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | The `.sfz` file. |
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | A multisampler to add the regions to as layers, at the end of its list. Left out, the import makes a multisampler: on `track`, or on a new MIDI track below the last track. |
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The MIDI track to put a new multisampler on, after its other devices. Ignored with `device`. |

Result: [`SfzImported`](Command-reference-types#sfzimported).

#### `device.insert`

**Insert Device**. Permission: `edit`. Contexts: `device-view`, `browser`.

Inserts a device into a track's device chain at `index`, where 0 is first in the signal flow. The device is a native Beatlayer device named by its type ID, or a plug-in named by its format and plug-in ID, with its `name` (the device's own, such as the title bar shows), its `role` (`midi_effect`, `instrument`, or `audio_effect`, the default), and any parameter values to set. A chain keeps Live's order: MIDI effects first, then at most one instrument, then audio effects, and only MIDI tracks hold MIDI effects and instruments; an index that breaks the order is refused. `device.id` must be a new ID the project has issued for it. To add a device as a person does, after the selected device and with its default preset, use `device.add`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |
| `index` | integer, at least 0 | yes | Where it goes in the chain, from 0 to the chain's length. |
| `device` | [`Device`](Command-reference-types#device) | yes | The device, with a new ID. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.insert_in_chain`

**Insert Device in Chain**. Permission: `edit`. Contexts: `device-view`.

Inserts a device into a rack's chain at `index`, where 0 is first in the chain's signal flow, as `device.insert` does for a track's chain. The chain may belong to a rack at any depth. The device is described as for `device.insert`, with a new ID. A chain keeps the order for its kind of rack: an audio effect rack's chains hold only audio effects, a MIDI effect rack's only MIDI effects, and an instrument or drum rack's chains hold MIDI effects, then at most one instrument, then audio effects; an index or device that breaks it is refused.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The chain. |
| `index` | integer, at least 0 | yes | Where it goes in the chain, from 0 to the chain's length. |
| `device` | [`Device`](Command-reference-types#device) | yes | The device, with a new ID. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.insert_layers`

**Add Samples**. Permission: `edit`. Contexts: `device-view`.

Adds layers to a multisampler at `index` (`null` for the end), each a sample named by content hash with its zones (every zone whole and unfaded in a new layer), Root Key, loop points and levels. The multisampler gives each layer the next of its own layer IDs, in order, ignoring the `id` you send; read them back from the device's `layers` in the query tool's `device` result. A sample must be in the media store to play; to add files from disk as a person does, use `device.add_layers`. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `layers` | array of [`Layer`](Command-reference-types#layer) | yes | The layers. |
| `index` | integer or null | no | Where in the layer list the first goes, or `null` for the end. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.load_preset`

**Load Preset**. Permission: `external`. Contexts: `device-view`.

Loads a Beatlayer preset file (.blpreset) into a device of the kind it was saved from, as choosing it while hot-swapping does: every parameter takes the preset's value (or its default, if the preset doesn't set it), and the device's title shows the preset's name. One undo step. A preset for another kind of device is refused. A rack preset loads into a rack of the kind it was saved from and replaces the rack with the preset's, as one undo step (the rack's ID changes; `device.replace` loads a preset into a device of another kind). A chain preset loads with `chain.load_preset`. Reads a file outside the project.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | The preset file. |
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |

Result: [`PresetResult`](Command-reference-types#presetresult).

#### `device.load_sample`

**Load Sample**. Permission: `external`. Contexts: `device-view`.

Loads an audio file into a device that plays samples (the sampler, or the eight-slot drum sampler), as dropping the file on the device does: the file goes into the set's media store, named by its content hash, and the device keeps that reference, so the set reopens playing it. `slot` says which of a device's sample slots takes it (counted from 0); left out, it is the slot selected in the panel, or the only one. One undo step, named Load Sample. Reads a file outside the project. A device whose type doesn't play a sample, or a slot it doesn't have, is refused. `device.set_sample` with a null `media` clears a slot.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | The audio file to load into the device. |
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |
| `slot` | integer or null | no | The sample slot to load it into, counted from 0; the slot the panel has selected for a device with several, and 0 for one with one. |

Result: [`LoadSampleResult`](Command-reference-types#loadsampleresult).

#### `device.move`

**Move Device**. Permission: `edit`. Contexts: `device-view`.

Moves a device to `index` in a track's chain, on the same track or another, with its settings. The index counts positions after the device is taken out of its current place. The chain must stay in Live's order (MIDI effects, the instrument, then audio effects), so an audio effect can't go before an instrument, and MIDI effects and instruments only go on MIDI tracks.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track it moves to. |
| `index` | integer, at least 0 | yes | Where it goes in that chain. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.move_layers`

**Move Samples**. Permission: `edit`. Contexts: `device-view`.

Moves the listed layers, keeping their order, so the first sits at `index` among the layers that stay; the list's order decides Round Robin's turns and which layer a sort leaves first.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `layers` | array of [`LayerId`](Command-reference-types#layerid) | yes | The layers to move. |
| `index` | integer, at least 0 | yes | Where the first goes among the layers left. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.move_slice`

**Move Slice**. Permission: `edit`. Contexts: `device-view`.

Moves a manual slice from `from` frame to `to` frame into the sample (WP-5.15b).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `from` | integer, at least 0 | yes | The existing slice's frame. |
| `to` | integer, at least 0 | yes | The new frame. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.move_to_chain`

**Move Device to Chain**. Permission: `edit`. Contexts: `device-view`.

Moves a device to `index` in a rack's chain, from a track's chain or another chain, on the same track or another, keeping its settings and running state. The index counts positions after the device is taken out of its current place. The chain must stay in order for its kind of rack. A rack can't be moved into one of its own chains. To move a device out of a rack, use `device.move`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `chain` | [`ChainId`](Command-reference-types#chainid) | yes | The chain it moves to. |
| `index` | integer, at least 0 | yes | Where it goes in that chain. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.normalize_layers`

**Normalize**. Permission: `edit`. Contexts: `device-view`.

Normalize Volume sets each layer's Volume (`layers`, or the selected ones) so its sample's largest magnitude between Sample Start and Sample End reaches 0 dBFS; Normalize Pan sets each layer's Pan so its left and right channels play at equal RMS level after the pan. A silent layer, and a mono one for Normalize Pan, keep their value. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `what` | [`Normalize`](Command-reference-types#normalize) | yes | What to normalise. |
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The multisampler; the selected device if left out. |
| `layers` | array or null | no | The layers; the selected layers if left out. |

Result: [`LayersChanged`](Command-reference-types#layerschanged).

#### `device.parameters`

**Device Parameters**. Permission: `read`. Contexts: `device-view`.

Reports a device's parameters, in the order its type lists them: each one's number (what `device.set_param` takes), name, what it does, its kind (a continuous value with its range, unit, and taper; a gain, whose value is a linear factor from 0, which is -inf dB, up to its top; a switch; a choice with its names; or a whole number), its default, whether it can be automated (every parameter can), its value now, and how that value reads. Empty for a device whose type doesn't describe its parameters, such as a plug-in that couldn't be loaded. Changes nothing.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |

Result: [`DeviceParameters`](#deviceparameters).

#### `device.paste`

**Paste Device**. Permission: `edit`. Contexts: `device-view`.

Pastes the clipboard's device, as a new device with its settings, before the selected device (or `before`), or at the end of the chain with none selected, on the selected track (or `track`), and selects it: one undo step, named Copy Device. The chain keeps Live's order, so an audio effect can't go before an instrument, and instruments and MIDI effects only go on MIDI tracks. With `chain` it pastes into that rack chain, or before a device that is in one.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-003 | `Cmd+V` | `Ctrl+V` | `global` | Paste | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `before` | [`DeviceId`](Command-reference-types#deviceid) or null | no | Paste before this device, which may be in a rack's chain; before the selected device, or at the end of the chain with none selected, if left out. |
| `chain` | [`ChainId`](Command-reference-types#chainid) or null | no | A rack's chain to paste into, at any depth, in place of the track's own chain (WP-5.1). |
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The track; the selected track if left out. |

Result: [`DeviceAdded`](Command-reference-types#deviceadded).

#### `device.remove`

**Delete Device**. Permission: `destructive`. Contexts: `device-view`.

Deletes a device from its track's chain, with its settings. Undo restores it, but because it removes the person's work an agent asks first. To bypass a device but keep it, use `device.set_enabled`. From the keyboard it deletes the device selected in the Device View.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-005 | `Delete` | `Delete` | `global` | Delete | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.rename`

**Rename Device**. Permission: `edit`. Contexts: `device-view`.

Renames a device: the name its title bar shows while Show Preset Name is on (`device.set_show_preset_name`). An empty name gives the device back its own name, such as `Auto Filter`. It changes nothing in the sound.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-008 | `Cmd+R` | `Ctrl+R` | `global` | Rename the selection | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `name` | string | yes | The new name. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.rename_layer`

**Rename Sample**. Permission: `edit`. Contexts: `device-view`.

Renames a layer, as the layer list's Rename does. The name is what the title bar shows for the first layer while Show Preset Name is on.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `layer` | [`LayerId`](Command-reference-types#layerid) | yes | The layer. |
| `name` | string | yes | Its new name. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.replace`

**Replace Device**. Permission: `external`. Contexts: `device-view`.

Replaces a device or rack with another of the same role, in its place, as loading from the browser does while the device is hot-swapped (an audio effect or audio effect rack for an audio effect; an instrument, an instrument rack or a drum rack for an instrument; a MIDI effect or MIDI effect rack for a MIDI effect). Give a `preset` file, or a `new_device` as `device.add` describes one. `device` is the one being hot-swapped, else the selected one, if left out. A device preset of the device's own kind loads into it as `device.load_preset` does, keeping its ID and automation; anything else replaces it with a new device with new IDs, without the automation of a device of another kind, and a rack's chains go with it. With `chain`, the new device becomes the only one in that chain, which keeps its name and mixer. One undo step, named Load Preset for a preset and Insert Device for a device. Hot-swap stays on for the replacement. Reads a file outside the project.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | [`ChainId`](Command-reference-types#chainid) or null | no | A chain to give the new device to as its only one, instead of replacing a device: the chain keeps its mixer and name. |
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device or rack to replace; the device being hot-swapped, or else the selected one, if left out. |
| `new_device` | [`NewDevice`](Command-reference-types#newdevice) or null | no | A new device, as `device.add` describes one. |
| `preset` | string or null | no | A preset file: a device's or a rack's. |

Result: [`DeviceAdded`](Command-reference-types#deviceadded).

#### `device.reverse_sample`

**Reverse Sample**. Permission: `edit`. Contexts: `device-view`.

Reverses the whole sample by writing a processed copy: a WAV with the sample's edits applied and then reversed, at its rate and channels, in the project's `Samples/Processed/Reverse/` folder. The device or layer then plays the copy with its edit list empty and its markers where they were, as one undo step; the original file stays as it was. A set that has never been saved is refused with a message in the Status Bar. The copy reads back as the device's or layer's `media`. `device.edit_sample` with `kind: reverse` reverses without a file.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The sampler device; the selected device if left out. |
| `layer` | [`LayerId`](Command-reference-types#layerid) or null | no | A multisampler's layer; its first selected layer if left out. |

Result: [`SampleProcessed`](Command-reference-types#sampleprocessed).

#### `device.save_default_preset`

**Save as Default Preset**. Permission: `external`. Contexts: `device-view`.

Saves a device's state as the default preset for its type, as the context menu's Save as Default Preset does: to the User Library's Defaults/<Audio Effects, Instruments, or MIDI Effects>/<the device's own name>.blpreset, replacing any default saved before. Every device of that type added from then on (`device.add`) starts with it; for a rack, every new rack of its kind starts as the saved one is, chains and all. Writes a file outside the project.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |

Result: [`PresetResult`](Command-reference-types#presetresult).

#### `device.save_preset`

**Save Preset**. Permission: `external`. Contexts: `device-view`.

Saves a device's state (its parameter values) as a Beatlayer preset file (.blpreset), as the title bar's Save Preset button does: to `path`, or to a new file named after the device's title in the User Library, under Presets/<Audio Effects, Instruments, or MIDI Effects>/<the device's own name>/, numbered if the name is taken. The device's title then shows the preset's name. A rack is saved whole, as a rack preset: its chains in order with their names, colours and mixers, every device in them (nested racks too) with its state, a plug-in's own state included, and the samples its devices play, so it loads in a set that lacks them. The file is written whole or not at all. Writes a file outside the project.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |
| `path` | string or null | no | The file to write, ending `.blpreset`; a new file in the User Library's folder for the device's presets, named after its title, if left out. |

Result: [`PresetResult`](Command-reference-types#presetresult).

#### `device.scale_tempo`

**Scale Device Sample Tempo**. Permission: `edit`. Contexts: `device-view`.

Multiplies a device's sample tempo by a factor, Live's ×2 and ÷2 (WP-5.15b): 2 doubles the tempo, 0.5 halves it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `factor` | number | yes | What to multiply by: 2 for ×2, 0.5 for ÷2. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.select`

**Select Device**. Permission: `read`. Contexts: `device-view`.

Selects a device, as clicking its title bar does, or none with `null`. The Device View's keys (Delete, Cmd-C, Cmd-D, Cmd-R) act on it. A device that floats in its own window also brings that window to the front. Selecting changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device, or `null` to select none. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `device.select_layers`

**Select Samples**. Permission: `read`. Contexts: `device-view`.

Selects layers in a multisampler's layer list, as clicking does: `replace` makes the listed layers the selection (every layer with none listed), `add` joins them to it, `toggle` flips each, and `same_range` selects every layer whose range in the editor in view equals the first listed layer's. The selection shows in the Sample tab and reads back in `device_view.state`. It changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The multisampler; the selected device if left out. |
| `layers` | array of [`LayerId`](Command-reference-types#layerid) | no | The layers; every layer if left out with `replace`. |
| `mode` | [`LayerSelectMode`](Command-reference-types#layerselectmode) | no | How they change the selection. |

Result: [`MultisamplerState`](Command-reference-types#multisamplerstate).

#### `device.select_slot`

**Select Sample Slot**. Permission: `read`. Contexts: `device-view`.

Selects one of a device's sample slots, as clicking its cell in the panel does: the panel then shows that slot's controls, and a sample loaded without naming a slot goes into it. Only a device with sample slots has any (the eight-slot drum sampler has eight, counted from 0). It changes only the view: it isn't an undo step, and isn't saved with the set. The selected slot is `selected_slot` in the device's panel (`device.state`).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `slot` | integer, at least 0 | yes | The slot, counted from 0. |
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `device.set_configured_params`

**Configure Plug-In**. Permission: `edit`. Contexts: `device-view`.

Replaces a plug-in device's list of configured parameters (clap-hosting R5, WP-5.40): the parameters its panel knobs and the automation and clip-envelope choosers show, in order. `params` holds them in their new order. One undo step. The list is saved with the set; `device.parameters` marks each parameter configured or not. The higher-level `plugin.configure_param`, `plugin.unconfigure_param` and `plugin.move_configured_param` edit one entry at a time and are what a person or an agent usually runs.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `params` | array of [`ParamId`](Command-reference-types#paramid) | yes | The parameters in their new order. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_display_view`

**Set Display View**. Permission: `read`. Contexts: `device-view`.

Chooses the view a device's display shows, as its view buttons do: a compressor's Transfer Curve, Activity, or Collapsed. Only a device whose display has views takes one, and only one of them. It changes only the view: it isn't an undo step, and `device_view.state` and `device.display` report the view chosen.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `view` | string | yes | The view, one of the device's description's `views`. |
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `device.set_enabled`

**Activate/Deactivate Device**. Permission: `edit`. Contexts: `device-view`.

Switches a device on or off, as its Device Activator in the title bar does. A device that's off passes its input through unchanged, so you can hear the track with and without it; it keeps its settings and its state.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `enabled` | boolean | yes | Whether it's on. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_enabled_all`

**Switch Device and Contents**. Permission: `edit`. Contexts: `device-view`.

Switches a device and every device inside it, at any depth, on or off with `enabled`: Option-click (Alt-click) on a rack's Device Activator. On a device that isn't a rack it is `device.set_enabled`. One undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-DEV-003 | `Option+click a device activator` | `Alt+click a device activator` | `device-view` | Turn every device in a rack on or off | toggles `enabled` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device, usually a rack. |
| `enabled` | boolean | yes | Whether they're on. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_external`

**Set External Device**. Permission: `edit`. Contexts: `device-view`.

Sets the routing of a device that works with hardware outside the computer (the External Instrument and the External Audio Effect), as the choosers in its title bar do; give only the settings to change. `midi_to` is `{ "type": "none" }` (No Output, a new device's) or `{ "type": "port", "name": ... }` with a MIDI output port's name as `midi.ports` lists it, with its Track switch on; `channel` is the MIDI channel to send on, 1 to 16 (1 on a new device); `audio_from` is the audio interface's inputs the hardware's sound comes back on, a channel or a pair (`{ "type": "pair", "channel": 1 }`, the first pair on a new device); `audio_to` is the audio interface's outputs an External Audio Effect sends its signal to, a channel or a pair (the first pair on a new device); `hardware_latency` is the delay the hardware adds that the computer can't detect, in the unit the unit switch is on: `{ "unit": "milliseconds", "value": 12.5 }` (0 to 1000, kept in milliseconds when the sample rate changes) or `{ "unit": "samples", "value": 600 }` (0 to 192000, kept in samples); to switch the unit, send the converted value. Each change recompiles the song's audio, so these are settings, not parameters. Read them back in the query tool's `device` result, under `external`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `audio_from` | [`Channel`](Command-reference-types#channel) or null | no | Audio From: the audio interface's inputs it comes back on. |
| `audio_to` | [`Channel`](Command-reference-types#channel) or null | no | Audio To: the audio interface's outputs an external effect sends its signal to. |
| `channel` | integer or null | no | The MIDI channel, 1 to 16. |
| `hardware_latency` | [`HardwareLatency`](Command-reference-types#hardwarelatency) or null | no | Hardware Latency with its unit: the unit switch is the unit given, so switching the unit sends the converted value. |
| `midi_to` | [`ExternalPort`](Command-reference-types#externalport) or null | no | MIDI To: `none` for No Output, or `port` with the MIDI output port's name. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_floating`

**Float**. Permission: `edit`. Contexts: `device-view`.

Floats a native device in a window of its own (`floating`: true), or docks it back in the Device View (false), as the device's context menu item Float, its window's Dock button, and closing its window do. While it floats, its place in the chain shows as a narrow strip, so the signal order stays readable, and its window can be made larger: only its displays grow, its controls keeping their size and place. Floating and docking are one undo step each (Float Device, Dock Device); whether a device floats is saved with the set. Moving or resizing the window is `device.set_window`, which isn't an undo step. Plug-ins open their own editor windows instead, so they can't float. It changes nothing in the sound. From the keyboard (Option-F on macOS, Ctrl-Alt-F on Windows and Linux, with the Device View or a floating device's window focused) and the menu it switches the selected device.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-DEV-015 | `Option+F` | `Ctrl+Alt+F` | `device-view` | Float the selected device in its own window, or dock it | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `floating` | boolean | yes | Float (true) or dock (false). |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_layer`

**Change Sample Settings**. Permission: `edit`. Contexts: `device-view`.

Changes settings of layers (`layers`, or the selected ones) as the Sample tab does: Root Key, Detune, Volume (a linear gain), Pan, Sample Start and End, Link, the sustain and release modes, Loop Start and End, the Release Loop point, the loop's Crossfade and Detune. While the multisampler's Snap is on, every marker set lands on the nearest zero crossing of the layer's left channel. Markers are in frames of the sample at its own rate. The markers must stay ordered; one setting out of range refuses the whole change. One undo step. `device.update_layers` sets them exactly, without snapping.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `settings` | [`LayerSettings`](Command-reference-types#layersettings) | yes | The settings to set; the ones left out stay as they were. |
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The multisampler; the selected device if left out. |
| `layers` | array or null | no | The layers; the selected layers if left out. |

Result: [`LayersChanged`](Command-reference-types#layerschanged).

#### `device.set_layer_media`

**Replace Sample**. Permission: `edit`. Contexts: `device-view`.

Replaces one layer's sample with another already in the media store, keeping the layer's zones and settings and its markers at the same share of the new length, as hot-swapping a sample does. `length`, `sample_rate` and `channels` describe the new sample. To pick a file from disk, use `device.set_layer_sample`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `layer` | [`LayerId`](Command-reference-types#layerid) | yes | The layer. |
| `media` | [`ContentHash`](Command-reference-types#contenthash) | yes | The new sample, by content hash. |
| `length` | integer, at least 0 | yes | Its length in frames at its own rate. |
| `sample_rate` | integer, at least 0 | yes | Its own rate in hertz. |
| `channels` | integer from 0 to 255 | yes | Its channels. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_layer_options`

**Change Sample Options**. Permission: `edit`. Contexts: `device-view`.

Sets the multisampler options that aren't parameters: `ram_mode` (decode every layer whole into memory; off, long layers stream from disk), `snap` (markers set afterwards land on zero crossings of the left channel) and `linear_loop_fades` (the title bar's Use Constant Power Fade for Loops, off when true). Options left out stay as they were.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `linear_loop_fades` | boolean or null | no | Whether loop crossfades are linear rather than constant-power. |
| `ram_mode` | boolean or null | no | RAM Mode: decode every layer whole into memory. |
| `snap` | boolean or null | no | Snap: markers land on zero crossings. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_layer_sample`

**Replace Sample**. Permission: `external`. Contexts: `device-view`.

Replaces a layer's sample (`layer`, or the first selected layer) with an audio file, keeping its zones and settings and its markers at the same share of the new length, as hot-swapping a sample does. The file is imported into the set's media. One undo step. It reads a file outside the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | The audio file. |
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The multisampler; the selected device if left out. |
| `layer` | [`LayerId`](Command-reference-types#layerid) or null | no | The layer; the first selected layer if left out. |

Result: [`LayersChanged`](Command-reference-types#layerschanged).

#### `device.set_layer_zone`

**Change Zones**. Permission: `edit`. Contexts: `device-view`.

Sets one kind of zone (`key` 0 to 127, `velocity` 1 to 127, or `select` 0 to 127) of the listed layers, each with its own `low`, `high` and fades (`fade_low` and `fade_high`, how many values each fade spans). A zone holds at least one value and its fades stay inside it. In a fade the layer is silent at the zone's edge and reaches full level at the fade's inner edge, linearly or constant-power as the device's Fade Mode says. One undo step, as one drag in the zone editor is.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `kind` | [`ZoneKind`](Command-reference-types#zonekind) | yes | Which zone. |
| `zones` | array of [`LayerZone`](Command-reference-types#layerzone) | yes | Each layer's new zone. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_midi_sidechain_source`

**Set MIDI Sidechain Source**. Permission: `edit`. Contexts: `device-view`.

Sets the MIDI track a device's MIDI sidechain listens to, as the MIDI source chooser in its sidechain parameters does: `track` is a MIDI track (the device's own track too), or left out for No Input, a new device's. The device hears the notes and channel messages that track's clips and input play, before its own devices change them; the track still plays as before. Only devices that declare a MIDI sidechain input have one. Deleting the track leaves No Input.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The MIDI track whose notes and channel messages the device hears (its own track too), or `None` for No Input. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_multisampler_view`

**Set Multisampler View**. Permission: `read`. Contexts: `device-view`.

Sets what a multisampler's views show, as its title bar's tabs and the zone editor's controls do: the `tab` in its body (`sample`, `pitch_osc`, `filter_global`, `modulation` or `midi`), whether the zone editor shows above the Device View (`zone_editor`, the Zone tab), which editor shows (`editor`: `key`, `velocity` or `select`), its row `size`, and Auto Select. The views are saved with the set but are no undo step, and change nothing in the sound. They read back in `device_view.state`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `auto_select` | boolean or null | no | Auto Select: notes select the layers they play. |
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The multisampler; the selected device if left out. |
| `editor` | [`ZoneKind`](Command-reference-types#zonekind) or null | no | Which zone editor shows: Key, Vel or Sel. |
| `size` | [`EditorSize`](Command-reference-types#editorsize) or null | no | The zone editor's row size. |
| `tab` | [`SamplerTab`](Command-reference-types#samplertab) or null | no | The tab shown in the body. |
| `zone_editor` | boolean or null | no | Whether the zone editor shows above the Device View (the Zone tab). |

Result: [`MultisamplerState`](Command-reference-types#multisamplerstate).

#### `device.set_param`

**Set Device Parameter**. Permission: `edit`. Contexts: `device-view`.

Sets one of a device's parameters to a value in the parameter's own units. The value must be finite. Parameters that haven't been set keep their defaults.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `param` | [`ParamId`](Command-reference-types#paramid) | yes | The parameter. |
| `value` | number | yes | The value, in the parameter's own units. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_processed_layer_sample`

**Replace With Processed Copy**. Permission: `edit`. Contexts: `device-view`.

Replaces a layer's sample with a processed copy of its edited sample that is already in the media store (`media`, `length` frames at its own rate): the copy holds the edits, so the layer's list empties. `crop` is the span of the edited sample the copy keeps, which moves the markers as a Trim does; with none the markers stay where they are. One undo step, named Crop with a `crop` and Reverse without. `device.crop_sample` and `device.reverse_sample` write the copy.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `layer` | [`LayerId`](Command-reference-types#layerid) | yes | The layer. |
| `media` | [`ContentHash`](Command-reference-types#contenthash) | yes | The copy, by content hash. |
| `length` | integer, at least 0 | yes | Its length in frames at its own rate. |
| `crop` | [`SampleRange`](Command-reference-types#samplerange) or null | no | The edited sample's span the copy keeps, or `null` for all of it. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_role`

**Use as MIDI Effect**. Permission: `edit`. Contexts: `device-view`.

Places a device in another position of its chain (IMP-24): a plug-in that sends notes on from a note output can sit in the MIDI-effect position, before the instrument; `role` is where it goes (`midi_effect`, `instrument` or `audio_effect`), or left out to take the other position. A plug-in without a note output is refused, as is a role that breaks the chain's order (MIDI effects, then the instrument, then audio effects). The device keeps where it was placed, saved with the set. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `role` | [`DeviceRole`](Command-reference-types#devicerole) or null | no | Where it goes in the chain; the other position if left out. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_sample`

**Set Sample**. Permission: `edit`. Contexts: `device-view`.

Sets the audio a device plays (`media`, a content hash, or null to play none), which the media store holds like a clip's audio, in sample slot `slot` (counted from 0, and 0 unless given: the sampler has the one, the eight-slot drum sampler eight). A device whose type plays samples plays that file; other devices ignore it. The set keeps the reference, so it reopens playing the same file. Null clears the slot, one undo step named Clear Sample. To load a file from disk as a person does, use `device.load_sample`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `media` | [`ContentHash`](Command-reference-types#contenthash) or null | no | The media, by content hash, or `null` to play none. The media store is where the audio comes from; a device given media the store doesn't hold is silent. |
| `slot` | integer from 0 to 255 | no | The sample slot to set: 0, the only one the sampler has, unless given; the eight-slot drum sampler's are 0 to 7 (WP-5.17). |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_sample_bpm`

**Set Device Sample BPM**. Permission: `edit`. Contexts: `device-view`.

Sets a device's sample tempo in BPM, from 1 to 1,000 (WP-5.15b).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `bpm` | number | yes | The tempo in BPM: positive, from 1 to 1,000. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_show_preset_name`

**Show Preset Name**. Permission: `edit`. Contexts: `device-view`.

Switches a device's Show Preset Name, the context menu item: on (as every new device is), the title bar shows the name of the preset last loaded or saved, or the name Rename gave it; off, the device's own name. It changes nothing in the sound.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `shown` | boolean | yes | Whether the preset's or given name shows. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_sidechain_enabled`

**External Sidechain On/Off**. Permission: `edit`. Contexts: `device-view`.

Switches a device's sidechain on or off, as the External switch in its sidechain section does. On, the device's detector (a compressor's level detector, say) listens to its sidechain input instead of the track's own signal; its output is still the track's signal, processed. Off, as on a new device, it listens to its own input.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `enabled` | boolean | yes | Whether the sidechain is on. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_sidechain_gain`

**Set SC Gain**. Permission: `edit`. Contexts: `device-view`.

Sets the gain a device's sidechain signal gets before its detector hears it, as linear gain: 1 is 0 dB (a new device's), 2 about +6 dB, 0 silence. Raise it when the sidechain source is too quiet to trigger the device.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `gain` | number | yes | The gain: 1 is 0 dB. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_sidechain_input`

**Set Sidechain Input**. Permission: `edit`. Contexts: `device-view`.

Sets where a device's sidechain listens, as the Source chooser in its sidechain section does: `none` (No Input, a new device's), or `track` with another audio, group, or return track, Main, or the device's own track, and a `tap`: `pre_fx`, `post_fx` (what choosing a track in the window picks), or `post_mixer`. Only devices that declare a sidechain input have one. The source track still plays as before; the device only listens to it. The detector hears it only while External is on (`device.set_sidechain_enabled`). To make a kick duck a bass, set the bass compressor's source to the kick's track and switch External on.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `input` | [`Input`](Command-reference-types#input) | yes | `none` (No Input), or `track` with an audio, group, or return track or Main (the device's own track too) and a `tap`. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_sidechain_listen`

**Sidechain Listen**. Permission: `edit`. Contexts: `device-view`.

Switches a device's Sidechain Listen: on, the device's output is what its detector hears (the sidechain, after its gain and mix) instead of the processed track, so you can check what triggers it. Switch it off to hear the track again.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `listen` | boolean | yes | Whether to listen. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_sidechain_mix`

**Set Sidechain Mix**. Permission: `edit`. Contexts: `device-view`.

Sets how much of what a device's detector hears is its sidechain, from 0 (only the track's own signal) to 1 (only the sidechain, a new device's). Values between blend the two.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `mix` | number | yes | The mix, from 0 to 1. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_state`

**Set Device State**. Permission: `edit`. Contexts: `device-view`.

Replaces a device's whole state at once, as loading a preset does: `params` lists every parameter value to set, as `[parameter, value]` pairs (any parameter not listed goes back to its default), and `name` is what its title bar shows while Show Preset Name is on (empty for the device's own name). One undo step. To load a preset file, use `device.load_preset`; to change one parameter, `device.set_param`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `params` | array of pair of [`ParamId`](Command-reference-types#paramid) and number | yes | The parameter values, as `[parameter, value]` pairs, each finite and each parameter once. |
| `name` | string | yes | The name the title bar shows while Show Preset Name is on, such as the preset's; empty for the device's own name. |
| `articulations` | array or null | no | An Articulation Map's articulations (the articulation map spec, R16), which a preset of one holds; `null` to keep the ones the device has. |
| `shape` | array or null | no | A Shaper's breakpoint shape (the modulation spec, R23), which a preset of one holds; `null` for the default shape. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_warp`

**Device Warp On/Off**. Permission: `edit`. Contexts: `device-view`.

Switches a device's Warp on or off (WP-5.15b). On, the sample plays through its warp map at the set's tempo; off, it plays at its own speed.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `warp` | boolean | yes | Whether Warp is on. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_warp_mode`

**Set Device Warp Mode**. Permission: `edit`. Contexts: `device-view`.

Sets how a warped device's audio is fitted to the speed its warp map sets: `beats`, `tones`, `texture`, `re_pitch`, `complex` or `complex_pro` (WP-5.15b). Until the other modes are built, they play as `re_pitch` does.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `mode` | [`WarpMode`](Command-reference-types#warpmode) | yes | The mode: Beats, Tones, Texture, Re-Pitch, Complex or Complex Pro. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_warp_settings`

**Set Device Warp Settings**. Permission: `edit`. Contexts: `device-view`.

Sets controls of a device's warp modes, named by mode, any of them in one undo step (WP-5.15b). `beats`: `preserve` (`transients`, `1_bar`, `half`, `quarter`, `eighth`, `sixteenth`, `thirty_second`), `transient_loop_mode` (`loop_off`, `loop_forward`, `loop_back_and_forth`), `transient_envelope` (0 to 100, default 100). `tones`: `grain_size` (10 to 100 ms, default 30). `texture`: `grain_size` (10 to 500 ms, default 65), `flux` (0 to 100 %, default 25). `complex_pro`: `formants` (0 to 100 %, default 100), `envelope` (8 to 512, default 128).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `beats` | [`BeatsUpdate`](Command-reference-types#beatsupdate) or null | no | Beats' controls to change. |
| `complex_pro` | [`ComplexProUpdate`](Command-reference-types#complexproupdate) or null | no | Complex Pro's controls to change. |
| `texture` | [`TextureUpdate`](Command-reference-types#textureupdate) or null | no | Texture's controls to change. |
| `tones` | [`TonesUpdate`](Command-reference-types#tonesupdate) or null | no | Tones' controls to change. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.set_window`

**Move Device Window**. Permission: `read`. Contexts: `global`.

Moves or resizes a floating device's window, as dragging it does: `frame` is its outer top-left corner and the size of its contents, in points. A size is kept within the window's smallest (the device's docked size) and, for a device that doesn't grow, held at it. The frame is saved with the set but isn't an undo step, so undo never moves a window instead of undoing an edit.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The floating device. |
| `frame` | [`WindowFrame`](Command-reference-types#windowframe) | yes | Where its window sits and how big its contents are, in points. |

Result: [`FloatingWindows`](Command-reference-types#floatingwindows).

#### `device.show_sidechain`

**Show Sidechain**. Permission: `read`. Contexts: `device-view`.

Shows or hides a device's sidechain section, as the toggle at the top of the device's left strip does; switches unless `shown` says which. Only devices with a sidechain input or a MIDI sidechain input have one. It changes only the view: it isn't an undo step. The section's settings are the set's: `device.set_sidechain_input`, `device.set_sidechain_enabled`, `device.set_sidechain_mix`, `device.set_sidechain_gain`, and `device.set_sidechain_listen`; the MIDI sidechain's, `device.set_midi_sidechain_source`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |
| `shown` | boolean or null | no | Show (true) or hide (false); switches if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `device.snap_layer_markers`

**Snap Markers**. Permission: `edit`. Contexts: `device-view`.

Snaps a loop's two markers (the sustain loop's Loop Start and Loop End, or the release loop's point) to the nearest zero crossings of the layers' left channel once, whatever Snap says, as the loop brace's context menu does. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The multisampler; the selected device if left out. |
| `layers` | array or null | no | The layers; the selected layers if left out. |
| `loop` | [`LoopKind`](Command-reference-types#loopkind) | no | Which loop's markers; the sustain loop's if left out. |

Result: [`LayersChanged`](Command-reference-types#layerschanged).

#### `device.sort_layers`

**Sort Samples**. Permission: `edit`. Contexts: `device-view`.

Sorts a multisampler's layers by name, key, velocity or selector (the lowest value of that zone), ascending or `descending`, as the layer list's sorting items do. Layers that tie keep their order.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `by` | [`LayerSort`](Command-reference-types#layersort) | yes | What to sort by. |
| `descending` | boolean | yes | Whether the largest comes first. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.swap_to_snapshot`

**Swap to Simpler**. Permission: `edit`. Contexts: `device-view`.

Replaces a Drum Sampler with Simpler in One-Shot mode, as Drum Sampler's context menu does: the new device takes the old one's place, sample, and on or off state, and keeps its sample's Start and Length; every other setting is Simpler's default. One undo step, named Swap to Simpler, and the new device is selected. A device that isn't a Drum Sampler is refused.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |

Result: [`DeviceAdded`](Command-reference-types#deviceadded).

#### `device.ungroup`

**Ungroup**. Permission: `edit`. Contexts: `device-view`.

Takes the selected rack (or `device`) apart, as Ungroup does: the devices of its one chain take the rack's place in order and the first is selected; the rack, its chain's mixer and its Macro Controls go. A rack with no chains is just removed; a rack of several chains can't be taken apart. One undo step (Ungroup).

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-DEV-002 | `Cmd+Shift+G` | `Ctrl+Shift+G` | `device-view` | Ungroup the selected rack | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |

Result: [`Ungrouped`](Command-reference-types#ungrouped).

#### `device.unwrap_rack`

**Take a Rack Apart**. Permission: `edit`. Contexts: `device-view`.

Takes a rack with one chain, or none, apart: the chain's devices take the rack's place in order, keeping their settings and running state; the rack, its chain and its mixer are gone. A rack of several chains can't be taken apart. One undo step. To ungroup the selected rack as a person does, use `device.ungroup`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.update_layers`

**Change Sample Settings**. Permission: `edit`. Contexts: `device-view`.

Changes settings of the listed layers exactly as given, without snapping markers to zero crossings (`device.set_layer` does that while Snap is on): `root_key`, `detune`, `volume` (a linear gain, up to +24 dB), `pan`, `start`, `end`, `link`, `sustain` and `release` modes, `loop_start`, `loop_end`, `release_loop` (frames of the sample at its own rate), `crossfade_ms`, `loop_detune` and `one_shot` (the layer's voices play on to Sample End whatever the note does, as an SFZ `one_shot` region's do). Settings left out stay as they were. The markers must stay ordered: Start, Loop Start, Loop End, Release Loop and End, inside the sample. One setting out of range refuses the whole command.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The device. |
| `layers` | array of [`LayerId`](Command-reference-types#layerid) | yes | The layers to change. |
| `settings` | [`LayerSettings`](Command-reference-types#layersettings) | yes | The settings to set. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `device.windows`

**Floating Device Windows**. Permission: `read`. Contexts: `global`.

Reports every floating device's window (IMP-14), on any track: the device and its track, the window's title, where it sits and how big it is (`frame`, in points, `null` until the app has placed it), its smallest size (the device's docked size under its title bar), whether it can grow (only a device with a display that grows can), and the device as its window draws it. `device.set_floating` floats and docks devices. Changes nothing.

Default keys: none.

Arguments: none (send `{}`).

Result: [`FloatingWindows`](Command-reference-types#floatingwindows).

#### `device.wrap_in_rack`

**Wrap Devices in a Rack**. Permission: `edit`. Contexts: `device-view`.

Wraps devices of one chain in a new rack, which takes the first device's place: the rack holds one chain that holds the devices in their order, each keeping its settings and running state. `devices` are in one chain of a track or a rack; `rack` is a new rack device (its kind `rack` of `instrument`, `audio_effect`, `midi_effect` or `drum`, and the role of its kind) with new IDs and exactly one empty chain. The rack's kind must be one that can hold them: an audio effect rack for audio effects alone, a MIDI effect rack for MIDI effects alone, an instrument rack for any other mix. A grouping that would break the chain's order is refused. One undo step. To group the selection as a person does, use `device.group`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `devices` | array of [`DeviceId`](Command-reference-types#deviceid) | yes | The devices, all in one chain of a track or a rack. Not empty. |
| `rack` | [`Device`](Command-reference-types#device) | yes | The new rack, with a new ID, of a kind that can hold the devices, with exactly one chain, with a new ID and no devices. |

Result: [`ChangeSet`](Command-reference-types#changeset).

### Area `device_view`

#### `device_view.state`

**Device View State**. Permission: `read`. Contexts: `global`.

Reports what the Device View shows: the selected track and its devices in signal order, each with its title, its own name, its kind and role, whether it's on, folded, selected, or being hot-swapped, and whether it has an expanded part (`expandable`) and shows it (`expanded`); the selected device; hot-swapping; and whether there's a device to paste. A native device also lists its parameters' descriptors, its layout, and its values (`panel`); `device.parameters` reports any device's. Changes nothing.

Default keys: none.

Arguments: none (send `{}`).

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

### Area `edit`

#### `edit.go_to_step`

**Go to Step**. Permission: `edit`. Contexts: `global`.

Returns the set to the state just after the step at `index`, counted up from the set's start: 0 is the set's start, before any step, and the newest step is the number of steps there are. The steps above that row are undone and stay listed, greyed, until a new change replaces them. The jump is no step of its own.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `index` | integer, at least 0 | yes | The row, counted up from the set's start: 0 is the set's start, before any step, and the newest step is the number of steps there are. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `edit.redo`

**Redo**. Permission: `edit`. Contexts: `global`.

Redoes the step most recently undone. It fails if nothing has been undone since the last new change, because a new change discards the steps that could have been redone.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-007 | `Cmd+Shift+Z` | `Ctrl+Y` | `global` | Redo | runs it |

Arguments: none (send `{}`).

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `edit.undo`

**Undo**. Permission: `edit`. Contexts: `global`.

Undoes the newest step in the undo history: the last command or gesture, however many changes it made. Use it to reverse a mistake; `edit.redo` puts the step back. It fails if there's nothing to undo.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-006 | `Cmd+Z` | `Ctrl+Z` | `global` | Undo | runs it |

Arguments: none (send `{}`).

Result: [`ChangeSet`](Command-reference-types#changeset).

### Area `envelope`

#### `envelope.cancel`

**Envelope Cancel**. Permission: `edit`. Contexts: `envelope`.

Drops the edit of the selected breakpoint of the envelope that has the keyboard: it goes back to how it was when it was selected, a breakpoint `envelope.enter` made is removed, and nothing is selected. No undo step is recorded.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-A11Y-024 | `Esc` | `Esc` | `envelope` | Cancel the breakpoint edit and deselect | runs it |

Arguments: none (send `{}`).

Result: [`EnvelopeKeyState`](Command-reference-types#envelopekeystate).

#### `envelope.delete`

**Delete Shown Envelope**. Permission: `destructive`. Contexts: `envelope`.

Deletes the automation of the parameter the selected automation lane shows, as `automation.delete` does, or clears the envelope the Envelope Editor shows, as `clip.delete_envelope` does. One undo step. Because it removes the person's work, an agent asks first.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ENV-005 | `Cmd+Delete` | `Ctrl+Delete` | `envelope` | Delete the selected envelope | runs it |

Arguments: none (send `{}`).

Result: [`EnvelopeKeyState`](Command-reference-types#envelopekeystate).

#### `envelope.delete_breakpoint`

**Delete Envelope Breakpoint**. Permission: `destructive`. Contexts: `envelope`.

Deletes the selected breakpoint of the envelope that has the keyboard, or with none selected the one at the insert marker, if there is one. One undo step. Because it removes the person's work, an agent asks first.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-A11Y-025 | `Delete` | `Delete` | `envelope` | Delete the selected breakpoint | runs it |

Arguments: none (send `{}`).

Result: [`EnvelopeKeyState`](Command-reference-types#envelopekeystate).

#### `envelope.enter`

**Envelope Enter**. Permission: `edit`. Contexts: `envelope`.

With no breakpoint selected, selects the breakpoint at the insert marker of the envelope that has the keyboard, or makes one there at the envelope's value at that point (the parameter's value when there is no envelope) and selects it. With one selected, keeps the changes made since it was selected and deselects it. All of it is one undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-A11Y-019 | `Enter` | `Enter` | `envelope` | Create or select a breakpoint at the insert marker, or confirm an edit | runs it |

Arguments: none (send `{}`).

Result: [`EnvelopeKeyState`](Command-reference-types#envelopekeystate).

#### `envelope.move_marker`

**Move Insert Marker Along Envelope**. Permission: `read`. Contexts: `arrangement`, `clip-view`, `envelope`.

Moves the insert marker along the envelope that has the keyboard, one grid step to the `left` or `right` with `by` `grid`, or to the previous or next breakpoint with `by` `breakpoint`; it stays at the end if there is none further. The result says the envelope's value at the marker. Does nothing while a breakpoint is selected: `envelope.move_selected` moves that. Changes only the view.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `direction` | [`ArrowKey`](Command-reference-types#arrowkey) | yes | `left` for earlier, `right` for later. |
| `by` | [`MarkerStep`](Command-reference-types#markerstep) | yes | `grid` for one grid step, or `breakpoint` for the previous or next breakpoint. |

Result: [`EnvelopeKeyState`](Command-reference-types#envelopekeystate).

#### `envelope.move_selected`

**Move Selected Breakpoint**. Permission: `edit`. Contexts: `arrangement`, `clip-view`, `envelope`.

Moves the selected breakpoint of the envelope that has the keyboard: `left` and `right` one grid step in time, not past its neighbours, and `up` and `down` by one step of the parameter's control (1% of its travel, or one step of a stepped value), within its range. The insert marker goes with it. It is part of the edit that began when the breakpoint was selected.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `direction` | [`ArrowKey`](Command-reference-types#arrowkey) | yes | `left` and `right` move it one grid step in time, `up` and `down` change its value by the step its parameter's control takes for an arrow key. |

Result: [`EnvelopeKeyState`](Command-reference-types#envelopekeystate).

#### `envelope.select_adjacent`

**Select Adjacent Breakpoint**. Permission: `read`. Contexts: `envelope`.

While a breakpoint of the envelope that has the keyboard is selected, selects the next one (the previous one with `reverse`) and moves the insert marker to it; it stays on the last or first. Part of the edit that began when the first breakpoint was selected. Does nothing with none selected.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-A11Y-022 | `Tab`, `Shift+Tab` | `Tab`, `Shift+Tab` | `envelope` | Select the next or previous breakpoint | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `reverse` | boolean | no | Select the previous breakpoint instead of the next. |

Result: [`EnvelopeKeyState`](Command-reference-types#envelopekeystate).

#### `envelope.set_value`

**Set Breakpoint Value**. Permission: `edit`. Contexts: `arrangement`, `clip-view`, `envelope`.

Types a value for the selected breakpoint of the envelope that has the keyboard, as its parameter's control reads it (`-6 dB`, `25L`, `50%`); the other selected breakpoints of a lane move by the same share of the travel. With `at`, makes a new breakpoint there with the value instead. A value the parameter doesn't read is refused. Part of the edit that began when the breakpoint was selected, or one undo step on its own.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `text` | string | yes | The value, as the parameter's control shows it: `-6` or `-6 dB` for a volume, `25L` for a pan, `50%` for a clip envelope. |
| `at` | [`Ticks`](Command-reference-types#ticks) or null | no | Where to make a new breakpoint with the value. Left out, the value goes to the selected breakpoint. |

Result: [`EnvelopeKeyState`](Command-reference-types#envelopekeystate).

### Area `export`

#### `export.audio`

**Export Audio**. Permission: `external`. Contexts: `global`.

Renders the set's Main output (what you hear) or individual tracks to audio files, offline and faster than real time, as the File menu's Export Audio/Video does. `path` is the file to write. `bit_depth` (16, 24, or 32) is 24 and `sample_rate` the engine's rate when left out. `rendered_track` chooses `main` (the default), `all_tracks`, `selected_tracks`, or a single track `{ "track": <id> }`. With an individual track, `include_return_and_main_effects` includes return tracks and Main devices (unavailable for `main`). Multi-track exports write one file per track beside `path`. The file type follows the extension (`.wav`, `.aif`/`.aiff`, `.flac`, `.mp3`; FLAC holds 16 or 24 bits only) or `file_type`. MP3 writes 320 kbps CBR at one of MP3's sample rates, and ignores `bit_depth` and `dither`; `encode_mp3` also writes an MP3 of the same render beside a PCM file. `convert_to_mono` makes each file one channel, the average of left and right, before `normalize` and dither. `create_analysis_file` builds each written file's peaks and analysis into the caches, by the file's content hash, so importing it needs no analysis. The call returns when the export ends; only one export runs at a time, and `export.status` and `export.cancel` read and stop it. `render_as_loop` adds the tail the song leaves after the range's end onto the file's start, so the file loops without a cut tail. The range is `start` and `length` if given, otherwise the Arrangement's time selection, otherwise the whole set from 1.1.1 to the end of the last clip; it plays straight through, without the Arrangement loop. Below 32 bits, `dither` adds `triangular` noise unless told `rectangular` or `none`. `normalize` brings the highest peak to 0 dBFS. A rate below the engine's is rendered at the engine's and converted down. Files are written under temporary names and appear only when complete. Existing files are refused unless `replace` is true. Playback stops first, and plug-in devices render through the plug-ins the engine plays, lent to the export and handed back afterwards. An export whose path runs through external hardware renders in real time, on the running engine, after waiting `wait_seconds` seconds (10 unless given) so the hardware's sound dies away; `auto_restart` (on unless told otherwise) starts it again when a dropout spoils it, up to `max_attempts` times, and with it off the dropouts are listed. Changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | The file to write, absolute or relative to the app's working directory, such as `/Music/Mix.wav`. Its folder must exist. |
| `auto_restart` | boolean or null | no | Whether the render starts again when a dropout spoils it: on unless told otherwise. With it off, the render carries on and the dropouts are listed. |
| `bit_depth` | one of `16`, `24`, `32` | no | Bits per sample: 16 or 24 (integers), or 32 (floating point; WAV and AIFF only). Left out, 24. MP3 has no bit depth, so it ignores this. |
| `convert_to_mono` | boolean | no | Convert to Mono: each file holds one channel, the average of the render's left and right, taken before Normalize and dither. An MP3 is written mono too. |
| `create_analysis_file` | boolean | no | Create Analysis File: once a file is written, build its peaks and its analysis (transients, tempo and beats) and keep them by the file's content hash, where an imported file's are kept, so the file brought into a set needs no analysis. Nothing is written beside the file. |
| `dither` | [`Dither`](Command-reference-types#dither) or null | no | The dither below 32 bits. Left out, `triangular`. MP3 ignores it. |
| `encode_mp3` | boolean | no | Encode MP3: also write an MP3 of the same render, 320 kbps, beside each PCM file with its name and `.mp3`. With `file_type` `mp3` the MP3 is the only file. |
| `file_type` | [`FileType`](Command-reference-types#filetype) or null | no | The file type. Left out, the path's extension decides: `.wav`; `.aif` or `.aiff`; `.flac`; `.mp3`. Given, it must agree with the extension. |
| `include_return_and_main_effects` | boolean | no | Include return and Main effects when rendering individual tracks. Unavailable (refused) when `rendered_track` is `main`. |
| `length` | [`Ticks`](Command-reference-types#ticks) or null | no | How long the range is, in ticks (705,600 to the quarter note). Left out, to the end of the time selection, or without one to the end of the set's last clip. |
| `max_attempts` | integer or null | no | The most times the render may start again after a dropout: no limit when left out. |
| `normalize` | boolean | no | Normalize: raise or lower the whole export so its highest peak is at full scale (0 dBFS). |
| `render_as_loop` | boolean | no | Render as Loop: the song goes on past the range's end as if Stop were pressed there, until the output has stayed below -120 dBFS for 100 ms or 60 s have passed, and that tail is added onto the file's start, wrapping round if it's longer than the range. The file is still exactly the range long. Off unless given. |
| `rendered_track` | [`RenderedTrack`](Command-reference-types#renderedtrack) or null | no | Which track(s) to render: `main` (the default), `all_tracks`, `selected_tracks`, or a single track `{ "track": <id> }`. |
| `replace` | boolean | no | Replace a file already at `path`. Without it, an existing file is left alone and the export refused. |
| `sample_rate` | integer or null | no | The file's sample rate in hertz, from 8,000 to 384,000, such as 44100 or 48000. Left out, the engine's rate. MP3 holds 8,000, 11,025, 12,000, 16,000, 22,050, 24,000, 32,000, 44,100, or 48,000 Hz. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the range starts. Left out, the start of the Arrangement's time selection, or 1.1.1 without one. |
| `wait_seconds` | integer or null | no | How long the render waits before it starts, in seconds, so the hardware's last sound dies away: 10 unless given, and longer if the seconds are given. |

Result: [`ExportResult`](Command-reference-types#exportresult).

#### `export.cancel`

**Cancel Export**. Permission: `read`. Contexts: `global`.

Stops the export under way, as the progress window's Cancel does. It leaves no file behind, and the destination is as it was. Changes nothing in the set.

Default keys: none.

Arguments: none (send `{}`).

Result: [`ExportStatus`](#exportstatus).

#### `export.close_dialog`

**Close Export Dialog**. Permission: `read`. Contexts: `global`.

Closes the Export Audio/Video dialog without exporting, as Cancel and Esc do. Changes nothing in the set.

Default keys: none.

Arguments: none (send `{}`).

Result: [`ExportStatus`](#exportstatus).

#### `export.open_dialog`

**Export Audio/Video...**. Permission: `read`. Contexts: `global`.

Opens the Export Audio/Video dialog, a modal window over the main window, with the choices it kept from the last export (a new install's defaults the first time), and Render Start and Render Length set to the Arrangement's time selection or else the whole set. Call it again with the dialog open after a cancelled save dialog to go on. Returns what `export.status` does. Changes nothing in the set.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-FILE-007 | `Cmd+Shift+R` | `Ctrl+Shift+R` | `global` | Open the audio and video export dialog | runs it |

Arguments: none (send `{}`).

Result: [`ExportStatus`](#exportstatus).

#### `export.realtime.auto_restart`

**Set Auto-Restart on Drop-Outs**. Permission: `edit`. Contexts: `global`.

Turns Auto-Restart on Drop-Outs on or off for the real-time render of an export with external hardware: on, the render starts again when a dropout spoils it; off, it carries on and the dropouts are listed. Changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `auto_restart` | boolean | yes | Whether the render starts again when a dropout spoils it. |

Result: [`RealtimeStatus`](Command-reference-types#realtimestatus).

#### `export.realtime.cancel`

**Cancel Real-time Rendering**. Permission: `edit`. Contexts: `global`.

Stops the real-time render of an export with external hardware and deletes its partial file. The export fails and the file it was writing is left as it was. Changes nothing in the set.

Default keys: none.

Arguments: none (send `{}`).

Result: [`RealtimeStatus`](Command-reference-types#realtimestatus).

#### `export.realtime.restart`

**Restart Real-time Rendering**. Permission: `edit`. Contexts: `global`.

Starts the waiting period of the real-time render of an export with external hardware again, so the hardware's sound has the whole period to die away. Changes nothing in the set.

Default keys: none.

Arguments: none (send `{}`).

Result: [`RealtimeStatus`](Command-reference-types#realtimestatus).

#### `export.realtime.skip`

**Skip Real-time Rendering Wait**. Permission: `edit`. Contexts: `global`.

Starts the real-time render of an export with external hardware at once, without waiting for the waiting period to run out. Changes nothing in the set.

Default keys: none.

Arguments: none (send `{}`).

Result: [`RealtimeStatus`](Command-reference-types#realtimestatus).

#### `export.realtime.status`

**Real-time Rendering Status**. Permission: `read`. Contexts: `global`.

What the real-time render of an export with external hardware is doing now: `idle` when nothing is rendering, `waiting` with the seconds left before the render starts, or `rendering`. It also says how much of the range is written, how many times the render has started, and whether Auto-Restart on Drop-Outs is on.

Default keys: none.

Arguments: none (send `{}`).

Result: [`RealtimeStatus`](Command-reference-types#realtimestatus).

#### `export.set_choices`

**Set Export Dialog Choices**. Permission: `read`. Contexts: `global`.

Changes the Export Audio/Video dialog's controls, the ones given and no others, with the dialog open: Rendered Track, Include Return and Main Effects, Render as Loop, Convert to Mono, Normalize, Create Analysis File, Sample Rate, Encode PCM, File Type, Bit Depth, Dither Options, Encode MP3, and Render Start and Render Length. Choosing FLAC with 32 bits chosen sets 24. The choices are the dialog's own until Export sends them: nothing in the set changes and there is no undo step. Returns what `export.status` does.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `bit_depth` | one of `16`, `24`, `32` | no | Bit Depth: 16, 24 or 32. |
| `convert_to_mono` | boolean or null | no | Convert to Mono. |
| `create_analysis_file` | boolean or null | no | Create Analysis File. |
| `dither` | [`Dither`](Command-reference-types#dither) or null | no | Dither Options. |
| `encode_mp3` | boolean or null | no | Encode MP3. |
| `encode_pcm` | boolean or null | no | Encode PCM. |
| `file_type` | [`FileType`](Command-reference-types#filetype) or null | no | File Type: `wav`, `aiff` or `flac`. |
| `include_return_and_main_effects` | boolean or null | no | Include Return and Main Effects. |
| `length` | [`Ticks`](Command-reference-types#ticks) or null | no | Render Length, in ticks. |
| `normalize` | boolean or null | no | Normalize. |
| `render_as_loop` | boolean or null | no | Render as Loop. |
| `rendered_track` | [`RenderedTrack`](Command-reference-types#renderedtrack) or null | no | Rendered Track. |
| `sample_rate` | integer or null | no | Sample Rate: one of 22050, 32000, 44100, 48000, 88200, 96000, 176400 and 192000. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Render Start. |

Result: [`ExportStatus`](#exportstatus).

#### `export.start`

**Export**. Permission: `external`. Contexts: `global`.

Exports with the open dialog's choices, as its Export button does. Without `path` the person is asked where to save the file, in a save dialog, and the export starts once they choose; with `path` it starts at once, writing the files `export.audio` would write with the same choices. It returns at once, and the export goes on in the background: read its share with `export.status` and stop it with `export.cancel`. One export runs at a time. The files are written outside the project. Changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string or null | no | The file to write. Left out, the person is asked where, in a save dialog, and the export starts once they choose. |
| `replace` | boolean | no | Replace the files already there. |

Result: [`ExportStatus`](#exportstatus).

#### `export.status`

**Export Status**. Permission: `read`. Contexts: `global`.

Whether the Export Audio/Video dialog is open and its choices (each control, Render Start and Render Length, the controls that are disabled and why, and whether Export is enabled), and the export under way if one is: its files and the share rendered, from 0 to 1, across them.

Default keys: none.

Arguments: none (send `{}`).

Result: [`ExportStatus`](#exportstatus).

### Area `file_manager`

#### `file_manager.delete_unused`

**Delete Unused Files**. Permission: `destructive`. Contexts: `global`.

Moves the files at `paths`, which the Unused Files section lists, to the system's trash. Nothing is erased outright, but a file another project uses breaks that project, so the files are collected first.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `paths` | array of string | yes | The files to move to the trash, by their paths. |

Result: [`DeletedFiles`](Command-reference-types#deletedfiles).

#### `file_manager.edit_file`

**Edit File**. Permission: `external`. Contexts: `global`.

Opens the file the row with `hash` names in the external sample editor, as the row's Edit button does: the editor the File & Folder page's Sample Editor row names, or that page itself when it names none. The file's content is checked when Beatlayer comes to the front again: if it has changed, every clip of the set that played the old file plays the new one, in one undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `hash` | string | yes | The file to edit, by its content hash, as the row shows it. |

Result: [`EditedFile`](Command-reference-types#editedfile).

#### `file_manager.hot_swap`

**Hot-Swap File**. Permission: `edit`. Contexts: `global`.

Arms the browser to replace the file the row with `hash` names, as the row's Hot-Swap button does: the browser opens at the file's folder, and choosing a file there replaces the armed one, as `file_manager.replace_file` does. The browser stays armed, so another file can be chosen.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `hash` | string | yes | The file to replace, by its content hash, as the row shows it. |

Result: [`ReplacedFile`](Command-reference-types#replacedfile).

#### `file_manager.replace_file`

**Replace File**. Permission: `edit`. Contexts: `global`.

Replaces the file the row with `hash` names with the file at `path`, as dropping a file from the browser on the row does: every clip and device that used the file uses the new one, in one undo step, each keeping its warp markers only if the new file is exactly as long as the old one. A missing file is relinked to the file given, whatever its content.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `hash` | string | yes | The file to replace, by its content hash, as the row shows it. |
| `path` | string | yes | The file to use instead. |

Result: [`ReplacedFile`](Command-reference-types#replacedfile).

#### `file_manager.set_search_folder`

**Search Folder**. Permission: `read`. Contexts: `global`.

The folder the Automatic Search's Search Folder names, as the Set Folder… button does: the search covers it and its subfolders. `folder` names the folder; left out, the app asks the person for one. The folder is view state: it isn't saved with the set and it isn't an undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `folder` | string or null | no | The folder the Automatic Search's Search Folder names. Left out, the app asks the person for one. |

Result: [`FileManagerState`](Command-reference-types#filemanagerstate).

#### `file_manager.state`

**File Manager State**. Permission: `external`. Contexts: `global`.

What the File Manager lists: the files the set uses with their locations and what uses them, the missing files, the files used from outside the project grouped by where they are, the files in the project that nothing uses, and the Automatic Search's switches with the candidates its last search found. It is `external` because it lists files outside the project.

Default keys: none.

Arguments: none (send `{}`).

Result: [`FileManagerState`](Command-reference-types#filemanagerstate).

### Area `focus`

#### `focus.arrangement`

**Arrangement View**. Permission: `read`. Contexts: `global`.

Shows the Arrangement View if the Session View is in front, and moves the keyboard focus to it, so its shortcuts apply. With the second window open, moves the focus to the window that shows the Arrangement View and brings it to the front, without changing either window's view. Changes nothing in the set.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-FOCUS-003 | `Option+2` | `Alt+2` | `global` | Move focus to the Arrangement View | runs it |

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `focus.browser`

**Browser**. Permission: `read`. Contexts: `global`.

Moves the keyboard focus to the browser (to `part`: the sidebar, the list, or the search field; the list if left out), showing the browser if it's hidden, so its keys apply: Up and Down move through the list, Left and Right open and close folders, Enter loads. Changes nothing in the set.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-FOCUS-006 | `Option+5` | `Alt+5` | `global` | Move focus to the browser | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `part` | [`Part`](Command-reference-types#part) or null | no | The part to focus: `sidebar`, `content` (the list), or `search`. Left out, the list. |

Result: nothing (`null`).

#### `focus.clip_view`

**Clip View**. Permission: `read`. Contexts: `global`.

Moves the keyboard focus to the Clip View's editor, so the Clip View's shortcuts apply, showing the Clip View first if it is hidden. Changes nothing in the set and isn't an undo step. The result is the detail area's state. With the second window open it acts on the window `window` names, `main` or `second`, and on the window with the focus without it.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-FOCUS-004 | `Option+3` | `Alt+3` | `global` | Move focus to the Clip View's editor | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `window` | [`WindowName`](Command-reference-types#windowname) or null | no | The window to act on, `main` or `second`. Left out, the window with the focus. |

Result: [`DetailState`](Command-reference-types#detailstate).

#### `focus.control_bar`

**Control Bar**. Permission: `read`. Contexts: `global`.

Moves the keyboard focus to the Control Bar at the top of the main window, onto the control focused there last. Changes nothing in the set.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-FOCUS-001 | `Option+0` | `Alt+0` | `global` | Move focus to the Control Bar | runs it |

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `focus.device_view`

**Device View**. Permission: `read`. Contexts: `global`.

Moves the keyboard focus to the Device View, so its shortcuts apply, showing the Device View first if it is hidden. Changes nothing in the set and isn't an undo step. The result is the detail area's state. With the second window open it acts on the window `window` names, `main` or `second`, and on the window with the focus without it.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-FOCUS-005 | `Option+4` | `Alt+4` | `global` | Move focus to the Device View | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `window` | [`WindowName`](Command-reference-types#windowname) or null | no | The window to act on, `main` or `second`. Left out, the window with the focus. |

Result: [`DetailState`](Command-reference-types#detailstate).

#### `focus.next`

**Next**. Permission: `read`. Contexts: `tab-focus`, `settings`.

Moves the keyboard focus to the next control in the focused area or window. Tab does this in the Settings window, and in the main window while Use Tab Key to Move Focus is on.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-FOCUS-011 | `Tab` | `Tab` | `tab-focus` | Move to the next focusable control | runs it |
| S-SET-001 | `Tab` | `Tab` | `settings` | Move to the next option | runs it |

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `focus.next_neighbor`

**Next Neighbor**. Permission: `read`. Contexts: `global`, `tab-focus`.

Moves the keyboard focus from a track's control to the same control on the next track, such as from one track's volume to the next track's volume, in the mixers and the Arrangement's track headers, without changing the selected track. Navigate > Next Neighbor runs it whenever there's a next track; Option-Tab (Ctrl-Tab) does while Use Tab Key to Move Focus is on. Changes nothing in the set.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-FOCUS-013 | `Option+Tab` | `Ctrl+Tab` | `tab-focus` | Move to the same control on the next track (next neighbour) | runs it |

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `focus.previous`

**Previous**. Permission: `read`. Contexts: `tab-focus`, `settings`.

Moves the keyboard focus to the previous control in the focused area or window, the reverse of `focus.next`.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-FOCUS-012 | `Shift+Tab` | `Shift+Tab` | `tab-focus` | Move to the previous focusable control | runs it |
| S-SET-002 | `Shift+Tab` | `Shift+Tab` | `settings` | Move to the previous option, or back to the page list from the first option | runs it |

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `focus.previous_neighbor`

**Previous Neighbor**. Permission: `read`. Contexts: `global`, `tab-focus`.

Moves the keyboard focus from a track's control to the same control on the previous track, the reverse of `focus.next_neighbor`. Changes nothing in the set.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-FOCUS-014 | `Option+Shift+Tab` | `Ctrl+Shift+Tab` | `tab-focus` | Move to the same control on the previous track (previous neighbour) | runs it |

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `focus.toggle_tab_navigation`

**Use Tab Key to Move Focus**. Permission: `read`. Contexts: `global`.

Switches whether Tab and Shift-Tab move the keyboard focus between controls in the main window. While it's off, as it is by default, Tab switches between the Session and Arrangement Views. Changes nothing in the set.

Default keys: none.

Arguments: none (send `{}`).

Result: [`SwitchResult`](Command-reference-types#switchresult).

#### `focus.toggle_wrap_navigation`

**Wrap Keyboard Navigation**. Permission: `read`. Contexts: `global`.

Switches whether Tab and Shift-Tab wrap round at the ends of the focused area or track: from its last control to its first, and from its first to its last. It's on in a new install, as Live's is; while it's off, they stop at the ends. The Settings window calls it Wrap Tab Navigation. Changes nothing in the set.

Default keys: none.

Arguments: none (send `{}`).

Result: [`SwitchResult`](Command-reference-types#switchresult).

### Area `groove`

#### `groove.add`

**Add Groove**. Permission: `edit`. Contexts: `global`.

Adds a groove to the end of the set's Groove Pool: a `groove` with a new ID, a name, a `length` in ticks, its `notes` (each a `position` from 0 to before the length and a `velocity` from 1 to 127, none two at one position) and its parameters, which are Base `1/16`, Quantize 0, Timing 100, Random 0 and Velocity 0 where left out. It changes no clip: use `clip.set_groove` to give a clip the groove. A groove that breaks those limits is refused. One undo step, `Add Groove`. To make a groove from a clip, use `groove.extract`; from a file, `groove.load`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `groove` | [`Groove`](Command-reference-types#groove) | yes | The groove, with a new ID. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `groove.commit`

**Commit Groove**. Permission: `edit`. Contexts: `global`, `clip-view`.

Writes a clip's groove into the clip and sets its groove to none. A MIDI clip's notes move to where they play with the groove and take the velocities they play at, Random drawn once from `seed` (a new seed if left out). A warped audio clip gets a warp marker at each grid line and moved transient where the groove puts it, over the part of its contents that plays, and, while the groove's Velocity is above 0, a Volume clip envelope stepping through the gains it gives, replacing any Volume envelope the clip had (a Volume envelope only lowers a level, so the steps are shares of the loudest and the clip's gain rises by that gain). `clips` names the clips; left out, the selected ones; with `groove` and no clips, every clip that uses the groove. A clip with no groove is left as it is. One undo step, `Commit Groove`, however many clips it commits. An audio clip needs its file's analysis to be ready. Returns the clips committed.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clips` | array or null | no | The clips to commit. Left out, the selected ones. |
| `groove` | [`GrooveId`](Command-reference-types#grooveid) or null | no | A groove: with it and no `clips`, every clip that uses the groove is committed. |
| `seed` | integer or null | no | The seed Random's one draw comes from. Left out, a new one. |

Result: [`GrooveCommitted`](Command-reference-types#groovecommitted).

#### `groove.delete`

**Delete Groove**. Permission: `destructive`. Contexts: `global`.

Takes a groove out of the Groove Pool, as the Delete key does in the pool: every clip that used it is set to no groove, and if it was the auto-load groove nothing is auto-loaded any more. One undo step, `Delete Groove`. Because it removes the person's work, an agent asks first.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `groove` | [`GrooveId`](Command-reference-types#grooveid) | yes | The groove. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `groove.extract`

**Extract Groove**. Permission: `edit`. Contexts: `global`, `clip-view`.

Makes a groove of each clip it names (`clips`, or the selected clips) at the end of the Groove Pool, from the part of the clip that plays: its loop brace while its loop is on, otherwise its Start to its End marker, the groove as long as that part. From a MIDI clip, a groove note at each note's start with its velocity, the loudest where notes start together. From an audio clip, a groove note at each of its transients, in its beats through its warp map (an unwarped clip's at the set's tempo where it starts), with a velocity from the audio's peak level in the 20 ms after it: the loudest peak 127, and 48 dB below it 1. The groove is named after the clip (`Groove` if it has no name) and has Base 1/16, Quantize 0, Timing 100, Random 0 and Velocity 0. An audio clip needs its file's analysis to be ready. One undo step, `Extract Groove`. Returns the grooves' IDs.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clips` | array or null | no | The clips to make grooves of. Left out, the selected ones. |

Result: [`GrooveExtracted`](Command-reference-types#grooveextracted).

#### `groove.load`

**Load Groove**. Permission: `external`. Contexts: `global`.

Reads a groove file (`.blgroove`, Beatlayer's own JSON format) and adds the groove it holds to the end of the Groove Pool, with the parameters it holds, as double-clicking a groove in the browser does. With `clips`, those clips are given the groove too. One undo step, `Load Groove`. A file that is damaged, was saved by a newer Beatlayer or breaks a groove's limits is refused and changes nothing; loading the same file twice adds two grooves. Reads a file outside the project. Returns the groove's ID and name.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | The groove file, a `.blgroove`, absolute or relative to the app's working directory. |
| `clips` | array of [`ClipId`](Command-reference-types#clipid) | no | Clips to give the groove to as well, in the same undo step. |

Result: [`GrooveLoaded`](Command-reference-types#grooveloaded).

#### `groove.pool`

**Groove Pool**. Permission: `read`. Contexts: `global`.

Reports the set's grooves: each with its ID, name, length, notes and its Base, Quantize, Timing, Random and Velocity, whether it is active (some clip uses it) and which clips use it; the Global Amount; and Auto Load Groove with its groove. Changes nothing.

Default keys: none.

Arguments: none (send `{}`).

Result: [`GroovePoolState`](Command-reference-types#groovepoolstate).

#### `groove.rename`

**Rename Groove**. Permission: `edit`. Contexts: `global`.

Renames a groove in the Groove Pool. One undo step, `Rename Groove`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `groove` | [`GrooveId`](Command-reference-types#grooveid) | yes | The groove. |
| `name` | string | yes | The new name. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `groove.save`

**Save Groove**. Permission: `external`. Contexts: `global`.

Writes a groove of the pool, with its current parameters, to a groove file: at `path`, or as `<name>.blgroove` in the User Library's Grooves folder, where the browser's Grooves label finds it. The file is written whole or not at all, and a file already there is left alone and the save refused unless `replace` is true. Changes nothing in the set and is no undo step; writes a file outside the project. Returns the path written.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `groove` | [`GrooveId`](Command-reference-types#grooveid) | yes | The groove, one of the pool's. |
| `path` | string or null | no | The file to write. Left out, `<name>.blgroove` in the User Library's Grooves folder. |
| `replace` | boolean | no | Replace a file already there. Without it, an existing file is left alone and the save refused. |

Result: [`GrooveSaved`](Command-reference-types#groovesaved).

#### `groove.set`

**Set Groove**. Permission: `edit`. Contexts: `global`.

Sets any of a groove's parameters, as its row in the Groove Pool does, and keeps those left out: `base` (`1/4`, `1/8`, `1/8T`, `1/16`, `1/16T` or `1/32`), `quantize` (0 to 100 percent), `timing` (0 to 100), `random` (0 to 100) and `velocity` (-100 to +100). A value out of range refuses them all. A change reaches every clip playing the groove from the next block. One undo step, named for the parameter when one is set: `Change Base`, `Change Quantize`, `Change Timing`, `Change Random` or `Change Velocity`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `groove` | [`GrooveId`](Command-reference-types#grooveid) | yes | The groove. |
| `base` | [`GrooveBase`](Command-reference-types#groovebase) or null | no | The grid its notes are measured against. |
| `quantize` | number or null | no | Quantize, from 0 to 100 percent. |
| `random` | number or null | no | Random, from 0 to 100 percent. |
| `timing` | number or null | no | Timing, from 0 to 100 percent. |
| `velocity` | number or null | no | Velocity, from -100 to +100 percent. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `groove.set_auto_load`

**Set Auto Load Groove**. Permission: `edit`. Contexts: `global`.

Sets the Auto Load Groove switch (`enabled`) and the groove a new MIDI clip takes while it is on (`groove`, one of the pool's), and keeps what is left out. A MIDI clip made new, empty or by recording takes that groove; a clip made by copying, pasting or importing keeps its own. One undo step, `Change Auto Load Groove`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean or null | no | Whether a new MIDI clip takes the auto-load groove. |
| `groove` | [`GrooveId`](Command-reference-types#grooveid) or null | no | The auto-load groove, one of the pool's. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `groove.set_global_amount`

**Set Global Groove Amount**. Permission: `edit`. Contexts: `global`.

Sets the Global Amount, from 0 to 130 percent: it scales Timing, Random and Velocity for every groove in the set at once, and not Quantize; 100 plays each groove as set. The set holds one. It reaches every clip playing a groove from the next block. One undo step, `Change Global Amount`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `amount` | number | yes | The amount, in percent. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `groove.to_clip`

**Groove to Clip**. Permission: `edit`. Contexts: `global`.

Makes a MIDI clip of a groove of the pool on a MIDI track at a position, as dragging the groove onto the track does: a note on C3 (key 60) at each groove note with its velocity, each a sixteenth long or as long as the gap to the next note, whichever is shorter; the clip one groove long, looping, and named after the groove. A clip made so takes no auto-load groove. A clip already there is replaced where the new one covers it. One undo step, `Groove to Clip`. Returns the clip's ID.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `groove` | [`GrooveId`](Command-reference-types#grooveid) | yes | The groove, one of the pool's. |
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The MIDI track to put the clip on. |
| `at` | [`Ticks`](Command-reference-types#ticks) | yes | Where the clip starts, in ticks. |

Result: [`GrooveClip`](Command-reference-types#grooveclip).

### Area `keymap`

#### `keymap.bind`

**Bind Keys**. Permission: `edit`. Contexts: `global`.

Gives a command the keys, which run it in the context (the command's default shortcut's, or `global` when it has none). The keys are written as the shortcut reference writes them, such as `Cmd+Option+D`. The keys are taken at once, and the file is written at once; nothing is part of the set and nothing is an undo step. Refuses the contexts that take no user shortcut, and the keys that run another command where the Shortcuts page would ask, unless `replace` is true.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `command` | string | yes | The command to bind, by its ID. |
| `keys` | array of string | yes | The keys, as the shortcut reference writes them. |
| `platform` | [`Platform`](Command-reference-types#platform) | yes | The platform the keys are for. |
| `args` | object | no | The arguments the binding fixes, as the default keymap's entries fix them. |
| `context` | string or null | no | The context the keys run in; without one, the command's default shortcut's, or `global` when the command has none. |
| `replace` | boolean | no | Whether to take the keys from the command they already run, which the page asks about (R9). |

Result: [`KeymapResult`](Command-reference-types#keymapresult).

#### `keymap.reset`

**Reset Keys**. Permission: `edit`. Contexts: `global`.

Gives a command Live 12's own keys back, or every command's when no command is named, emptying the person's keymap file. The file is written at once; nothing is part of the set and nothing is an undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `command` | string or null | no | The command to give Live's keys back; without one, every command. |

Result: [`KeymapResult`](Command-reference-types#keymapresult).

#### `keymap.state`

**Keymap State**. Permission: `read`. Contexts: `global`.

Reports the keymap in use on each platform: every shortcut with its keys, context, trigger and commands, and whether its keys are Live's, the person's own, or a default their keymap file unbinds; and every entry the file holds that can't be used, with why. The person's own shortcuts are in `keymap.toml`, beside the preferences, layered over Live 12's. Changes nothing.

Default keys: none.

Arguments: none (send `{}`).

Result: [`KeymapState`](#keymapstate).

#### `keymap.unbind`

**Unbind Keys**. Permission: `edit`. Contexts: `global`.

Takes a shortcut's keys away: the default shortcut by its ID, such as `S-EDIT-004`, or a command with the keys themselves. The keys go on one platform, or on both without a platform. The file is written at once; nothing is part of the set and nothing is an undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `command` | string or null | no | The command whose keys go, with the keys themselves. |
| `keys` | array of string | no | The keys, as the shortcut reference writes them. |
| `platform` | [`Platform`](Command-reference-types#platform) or null | no | The platform whose keys go; without one, both. |
| `shortcut` | string or null | no | The default shortcut's ID, such as `S-EDIT-004`. |

Result: [`KeymapResult`](Command-reference-types#keymapresult).

### Area `locator`

#### `locator.add`

**Add Locator**. Permission: `edit`. Contexts: `arrangement`.

Adds a locator at `at`, as the Set Locator button and Add Locator do. Left out, it goes where the button puts one: on the line of the global launch quantisation nearest the playhead while the song plays, and at the time selection's start, or the insert marker, while it is stopped. A locator is named with the next whole number, one more than the highest any locator is named with, and becomes the only selected locator. Two locators never share a position: adding one where another is leaves that one as it is. The locators are saved with the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `at` | [`Position`](Command-reference-types#position) or null | no | Where the locator goes. Left out, it goes where the Set Locator button puts one: on the line of the global launch quantisation nearest the playhead while the song plays, and at the time selection's start, or the insert marker, while it is stopped. |

Result: [`LocatorResult`](Command-reference-types#locatorresult).

#### `locator.delete`

**Delete Locator**. Permission: `destructive`. Contexts: `arrangement`.

Deletes the locators (`locators`, or the selected ones), as the Delete Locator button and the Delete key do. A song start time on one of them goes with it. Because it removes the person's work, an agent asks first.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `locators` | array or null | no | The locators to delete. Left out, the selected ones. |

Result: [`LocatorResult`](Command-reference-types#locatorresult).

#### `locator.jump`

**Jump to Locator**. Permission: `read`. Contexts: `arrangement`.

Jumps to a locator (`locator`, or the selected one), as clicking it does: while the song plays, playback jumps there on the next line of the global launch quantisation; while it is stopped, the insert marker moves there. It changes nothing in the set, and it is refused while the audio engine is off.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `locator` | [`LocatorId`](Command-reference-types#locatorid) or null | no | The locator. Left out, the selected one. |

Result: [`ArrangementState`](#arrangementstate).

#### `locator.jump_next`

**Jump to Next Locator**. Permission: `read`. Contexts: `arrangement`.

Jumps to the locator after the current position: the playhead while the song plays, the insert marker while it is stopped. With no locator after it, it jumps to the end of the arrangement. It selects no locator, changes nothing in the set, and is refused while the audio engine is off.

Default keys: none.

Arguments: none (send `{}`).

Result: [`ArrangementState`](#arrangementstate).

#### `locator.jump_previous`

**Jump to Previous Locator**. Permission: `read`. Contexts: `arrangement`.

Jumps to the locator before the current position: the playhead while the song plays, the insert marker while it is stopped. With no locator before it, it jumps to 1.1.1. It selects no locator, changes nothing in the set, and is refused while the audio engine is off.

Default keys: none.

Arguments: none (send `{}`).

Result: [`ArrangementState`](#arrangementstate).

#### `locator.loop_to_next`

**Loop to Next Locator**. Permission: `edit`. Contexts: `arrangement`.

Sets the Arrangement's loop brace from a locator (`locator`, or the selected one) to the next one and switches the loop on, as the locator's context menu does. The last locator has none after it, and is refused.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `locator` | [`LocatorId`](Command-reference-types#locatorid) or null | no | The locator. Left out, the selected one. |

Result: [`LocatorResult`](Command-reference-types#locatorresult).

#### `locator.move`

**Move Locator**. Permission: `edit`. Contexts: `arrangement`.

Moves a locator (`locator`, or the selected ones) to `to`, the position it goes to, and moves every other selected locator by the same distance. The keys pass the grid step Left and Right move, and a drag passes the position the pointer is at, snapped to the editing grid as a clip's start does. A locator can't go before 1.1.1, and a move that would put two locators at one position changes nothing. Dragging a locator runs this, and the whole drag is one undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `to` | [`Position`](Command-reference-types#position) | yes | Where it goes: the position the locator moves to. The keys pass the grid step Left and Right move. |
| `locator` | [`LocatorId`](Command-reference-types#locatorid) or null | no | The locator to move. Left out, the selected ones. |

Result: [`LocatorResult`](Command-reference-types#locatorresult).

#### `locator.rename`

**Rename Locator**. Permission: `edit`. Contexts: `arrangement`.

Renames the locators (`locators`, or the selected ones), as Cmd-R (Ctrl-R) and Edit > Rename do. The new name is `name`; an empty name keeps the old one. Left out, the name is typed in place, as Cmd-R does.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `locators` | array or null | no | The locators to rename. Left out, the selected ones. |
| `name` | string or null | no | The new name. An empty name keeps the old one. Left out, the name is typed in place, as Cmd-R does. |

Result: [`LocatorResult`](Command-reference-types#locatorresult).

#### `locator.select`

**Select Locators**. Permission: `read`. Contexts: `arrangement`.

Selects locators in the Arrangement, as clicking one does: `replace` selects only these, `toggle` adds or removes each, `add` adds them, and `extend` adds them and every locator between them and the first selected locator. Selecting is never an undo step and changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `locators` | array of [`LocatorId`](Command-reference-types#locatorid) | yes | The locators. |
| `mode` | [`SelectMode`](Command-reference-types#selectmode) | no | How to change the selection; `replace` if left out. |

Result: [`ArrangementState`](#arrangementstate).

#### `locator.set_info_text`

**Set Locator Info Text**. Permission: `edit`. Contexts: `arrangement`.

Sets the info text of a locator (`locator`, or the selected one), which the Info View shows while the pointer is over it. The person's own way of typing it comes later.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `info_text` | string | yes | The info text, which the Info View shows while the pointer is over the locator. |
| `locator` | [`LocatorId`](Command-reference-types#locatorid) or null | no | The locator. Left out, the selected one. |

Result: [`LocatorResult`](Command-reference-types#locatorresult).

### Area `midi`

#### `midi.capture`

**Capture MIDI**. Permission: `edit`. Contexts: `global`.

Capture MIDI (Create ▸ Capture MIDI; the Control Bar's button). Brings back the notes played on the MIDI tracks that monitor their input, since the last capture or recording, as one clip on each track that was played, with their velocities and timing. A track with a clip playing while the transport runs gets the notes added to that clip: it grows to the loop pass the last note falls in and its loop moves there, keeping its length. Any other track gets a new clip in the selected scene's slot if it is empty, else the next empty slot below, else a scene added at the end; the clip's loop is the whole bars that cover its last phrase, from the first note-on to the last. With the transport stopped the first note is on 1.1.1 and the song's tempo may change to the played tempo; with it running the tempo stays. Control changes, pitch bend and pressure are not captured yet. Refused when no note was played; `transport.state` shows `capture_midi_ready`. One undo step.

Default keys: none.

Arguments: none (send `{}`).

Result: [`Captured`](Command-reference-types#captured).

#### `midi.computer_keyboard_key`

**Computer Keyboard Key**. Permission: `read`. Contexts: `global`.

Presses or releases one of the computer MIDI keyboard's note keys, as typing it does: a press sends a note-on at the keyboard's velocity on MIDI channel 1, a release the note-off of the note that key started, even if the octave moved meanwhile. The notes reach the tracks whose MIDI From is Computer Keyboard or All Ins. A press fails while the keyboard is off. Changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `key` | string | yes | The note key's letter: A W S E D F T G Y H U J K O L P, from the lowest note up. |
| `pressed` | boolean | yes | Whether the key goes down (the note starts) or comes up (it ends). |

Result: [`KeyboardKeyResult`](Command-reference-types#keyboardkeyresult).

#### `midi.computer_keyboard_octave`

**Computer Keyboard Octave**. Permission: `read`. Contexts: `global`.

Moves the computer MIDI keyboard's octave by `steps`, as Z (down) and X (up) do: 12 semitones a step, from C-2 to C8 for the A key, stopping at the ends. Notes already held keep sounding until their keys come up. Works whether or not the keyboard is on. Changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `steps` | integer from -16 to 16 | yes | The steps to move: -1 for down (Z, C), 1 for up (X, V). Any number of steps is allowed; it stops at the ends of the range. |

Result: [`KeyboardInfo`](Command-reference-types#keyboardinfo).

#### `midi.computer_keyboard_velocity`

**Computer Keyboard Velocity**. Permission: `read`. Contexts: `global`.

Steps the computer MIDI keyboard's velocity by `steps` through 1, 20, 40, 60, 80, 100, 120, and 127, as C (lower) and V (raise) do, stopping at the ends. It starts at 100. Works whether or not the keyboard is on. Changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `steps` | integer from -16 to 16 | yes | The steps to move: -1 for down (Z, C), 1 for up (X, V). Any number of steps is allowed; it stops at the ends of the range. |

Result: [`KeyboardInfo`](Command-reference-types#keyboardinfo).

#### `midi.export_clip`

**Export MIDI Clip**. Permission: `external`. Contexts: `global`.

Writes a MIDI clip's notes as a type 1 Standard MIDI File at `path`, as the File menu's Export MIDI Clip does: its notes' pitches, starts, lengths and velocities, its tempo (the song's tempo where the clip starts) and its time signature. Fails for an audio clip, or for a file already at `path` unless `replace` is true. Writes a file outside the project; changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The MIDI clip to write. |
| `path` | string | yes | The file to write, absolute or relative to the app's working directory. Its folder must exist. `.mid` or `.midi` by convention. |
| `replace` | boolean | no | Replace a file already at `path`. Without it, an existing file is left alone and the export refused. |

Result: [`MidiExportResult`](Command-reference-types#midiexportresult).

#### `midi.import_file`

**Import MIDI File**. Permission: `external`. Contexts: `global`.

Reads a Standard MIDI File (type 0 or type 1) into the Arrangement, as dragging it in or the Create menu's Import MIDI File does: each of the file's tracks that has notes becomes a MIDI clip. With no `track`, each becomes a new MIDI track below the last one, named as a new track is; with a `track`, the file's one track with notes goes on that MIDI track. Clips start at `at`, or the insert marker. Each clip keeps the file's leading silence, is named after its track's name (or `Track N`), carries the file's time signature, loops its whole length, and lasts from its first note to its last note-off rounded up to a whole bar. With `import_tempo`, the file's tempo and time signature come into the song as Live's "Import tempo and time signature data into Arrangement?" answer Yes does: a single-tempo file sets the song's tempo, a file whose tempo changes writes Song Tempo automation over the clip and restores the tempo at its end, and a time-signature marker is written at the clip's start and one restoring the previous signature at its end. Off (the default), the song's tempo, automation and markers are left alone. A clip placed over part of another replaces that part, so a track never plays two clips at once; when a clip on `track` ends after `at`, it's destructive as well as external. One undo step. Reads a file outside the project.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | The Standard MIDI File to read, absolute or relative to the app's working directory. Its type 0 or type 1 tracks become clips. |
| `at` | [`Ticks`](Command-reference-types#ticks) or null | no | Where the first clip starts, in ticks (705,600 to the quarter note). Left out, the Arrangement's insert marker. |
| `import_tempo` | boolean | no | Whether to bring the file's tempo and time signature into the song, as Live's "Import tempo and time signature data into Arrangement?" asks. Off unless given, so an agent never changes the song's tempo by accident. |
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The MIDI track to put the file's clips on. Left out, each track of the file with notes gets a new MIDI track below the last one. |

Result: [`MidiImportResult`](Command-reference-types#midiimportresult).

#### `midi.ports`

**MIDI Ports**. Permission: `read`. Contexts: `global`.

Lists every MIDI input and output port the computer offers, each with its Track, Sync, Remote and MPE switches as the Settings window's Tempo & MIDI page shows them, and the computer MIDI keyboard's state. Changes nothing.

Default keys: none.

Arguments: none (send `{}`).

Result: [`MidiPortsResult`](Command-reference-types#midiportsresult).

#### `midi.set_port`

**Set MIDI Port**. Permission: `external`. Contexts: `global`.

Changes a MIDI port's Track, Sync, Remote and MPE switches, as the Settings window's MIDI ports table does; switches left out stay as they are. A port is open while its Track, Sync or Remote switch is on and closed when all three are off; MPE opens nothing by itself. An input's notes and controllers reach tracks only while its Track switch is on, and as MPE, each note on a channel of its own with its own pitch, slide and pressure, while its MPE switch is on too; Sync and Remote are kept and act when sync and MIDI mapping are built. Output ports have no MPE switch, and `mpe` on one is refused. The port's switches are kept for the next start, and aren't part of the set or an undo step. Opens or closes a device outside Beatlayer. Fails if the computer doesn't offer the port now.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `direction` | [`PortDirection`](Command-reference-types#portdirection) | yes | Input or output. |
| `name` | string | yes | The port's name, as `midi.ports` lists it. |
| `mpe` | boolean or null | no | MPE on or off, for an input. Left out, it stays as it is. |
| `remote` | boolean or null | no | Remote on or off. Left out, it stays as it is. |
| `sync` | boolean or null | no | Sync on or off. Left out, it stays as it is. |
| `track` | boolean or null | no | Track on or off. Left out, it stays as it is. |

Result: [`PortInfo`](Command-reference-types#portinfo).

#### `midi.toggle_computer_keyboard`

**Computer MIDI Keyboard**. Permission: `edit`. Contexts: `global`.

Switches the computer MIDI keyboard, as the Control Bar's switch and M do, to `on`, or to the other state if it's left out. While it's on, the letter keys play notes (A W S E D F T G Y H U J K O L P) to the tracks whose MIDI From is Computer Keyboard or All Ins; Z and X move its octave, C and V its velocity, and the letters it uses don't run their shortcuts unless Shift is held. Switching it off ends every note it holds. Whether it's on is kept for the next start, and isn't part of the set or an undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-MAP-003 | `M` | `M` | `global` | Turn the computer MIDI keyboard on or off | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | Switch it on or off. Left out, it switches to the other state. |

Result: [`KeyboardInfo`](Command-reference-types#keyboardinfo).

### Area `midi_tool`

#### `midi_tool.apply`

**Apply MIDI Tool**. Permission: `edit`. Contexts: `note-editor`, `clip-view`.

Applies a MIDI Tool once, with its settings, whether Auto is on or off. A transformation replaces its input (the given `notes`, the selected notes, the notes that start in the time selection, or the notes that start in the clip's loop); a generator writes notes into the range, replacing the notes at the same key that overlap them. `values` replace the tool's settings for those parameters and are kept. `seed` (0 to 4294967295) makes the random choices repeatable; left out, a new one is drawn. The notes written are selected afterwards. One undo step named after the tool, even when the notes come out unchanged. Cmd+Enter (S-NOTE-033) and Edit ▸ Apply Transformation/Generator run it. A transformation with no input is refused, and so is a run that would write more than 65536 notes. A call that would leave the clip fewer notes asks first. Read the notes in the query tool's `clip` (`data.midi.notes`).

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-NOTE-033 | `Cmd+Enter` | `Ctrl+Enter` | `note-editor` | Apply the current MIDI tool's settings | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows. |
| `notes` | array or null | no | The notes a transformation takes as input, by their place in the clip's notes in order. Left out, the Clip View's selection. |
| `range` | [`RangeArgs`](Command-reference-types#rangeargs) or null | no | The range to act on. Left out, the note editor's time selection or the clip's loop. |
| `seed` | integer or null | no | The seed, from 0 to 4294967295. Left out, a new one is drawn. |
| `tool` | string or null | no | The tool's ID. Left out, the chosen tool of the panel shown last. |
| `values` | object or null | no | Parameters to set before applying, by ID. They replace the tool's settings for those parameters and are kept as its settings. |

Result: [`MidiToolState`](Command-reference-types#miditoolstate).

#### `midi_tool.choose`

**Choose MIDI Tool**. Permission: `edit`. Contexts: `note-editor`, `clip-view`.

Chooses the tool the Transform or Generate panel shows for the track of a MIDI clip, as the Transformation or Generator Selector does: a transformation or a generator, by its ID from `midi_tool.list`. Each track remembers its choice, saved with the set. Changes no notes and is no undo step; read it back in `midi_tool.state`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `tool` | string | yes | The tool's ID, from `midi_tool.list`. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip whose track's panel shows the tool. Left out, the one the Clip View shows. |

Result: [`MidiToolState`](Command-reference-types#miditoolstate).

#### `midi_tool.close`

**Close MIDI Tool Application**. Permission: `read`. Contexts: `note-editor`, `clip-view`.

Closes the open MIDI Tool application, so the next change of a tool's parameters starts a new one on the notes as they are then. Leaves the notes as they are. View state: no undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows. |

Result: [`MidiToolState`](Command-reference-types#miditoolstate).

#### `midi_tool.list`

**List MIDI Tools**. Permission: `read`. Contexts: `note-editor`, `clip-view`.

Lists the MIDI Tools: every transformation, then every generator, in the order the Transformation and Generator Selectors list them. Each has its ID, name and kind, and its parameters: ID, name, kind (number, whole, choice, switch, pitch, pitch_range, division, breakpoints, levels, toggles or structured), range, default, unit, whether it counts scale degrees, and what it does. Changes nothing.

Default keys: none.

Arguments: none (send `{}`).

Result: [`ToolList`](Command-reference-types#toollist).

#### `midi_tool.reseed`

**Reseed MIDI Tool**. Permission: `edit`. Contexts: `note-editor`, `clip-view`.

Gives the open MIDI Tool application a new seed, or the one it is given, and runs the tool again on the notes it started from, as a tool's Reseed button does. Refused while no application is open. A call that would leave the clip fewer notes asks first. Read the seed in `midi_tool.state`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows. |
| `seed` | integer or null | no | The seed, from 0 to 4294967295. Left out, a new one is drawn. |

Result: [`MidiToolState`](Command-reference-types#miditoolstate).

#### `midi_tool.reset`

**Reset MIDI Tool**. Permission: `edit`. Contexts: `note-editor`, `clip-view`.

Puts every parameter of a MIDI Tool back to its default and leaves its Auto switch as it is. Changes no notes and is no undo step. Closes the open application. Read it back in `midi_tool.state`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows. |
| `tool` | string or null | no | The tool's ID. Left out, the chosen tool of the panel shown last. |

Result: [`MidiToolState`](Command-reference-types#miditoolstate).

#### `midi_tool.set`

**Set MIDI Tool Parameters**. Permission: `edit`. Contexts: `note-editor`, `clip-view`.

Sets one or more parameters of a MIDI Tool, by ID. The settings are one set for the whole set, saved with it, and changing them is no undo step. With the tool's Auto switch on, the change applies the tool at once (a transformation only while notes or a time selection are selected): the first change opens an application on the notes as they are, and each further change runs the tool again on the notes it started from, with the same seed. The application is one undo step named after the tool. A change that would leave the clip fewer notes asks first. Read the settings back in `midi_tool.state` and the notes in the query tool's `clip`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `values` | object | yes | The parameters to set, by ID, each in the form `midi_tool.list` gives its default. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows. |
| `tool` | string or null | no | The tool's ID. Left out, the chosen tool of the panel shown last. |

Result: [`MidiToolState`](Command-reference-types#miditoolstate).

#### `midi_tool.set_auto`

**Set MIDI Tool Auto**. Permission: `edit`. Contexts: `note-editor`, `clip-view`.

Switches a MIDI Tool's Auto switch. Switching it off while the tool's application is open puts the notes back as they were before it and closes the application, as one undo step; switching it on applies nothing until a parameter changes. Read it back in `midi_tool.state`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `auto` | boolean | yes | Whether Auto is on. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows. |
| `tool` | string or null | no | The tool's ID. Left out, the chosen tool of the panel shown last. |

Result: [`MidiToolState`](Command-reference-types#miditoolstate).

#### `midi_tool.state`

**MIDI Tool State**. Permission: `read`. Contexts: `note-editor`, `clip-view`.

Reports the MIDI Tools: the Clip View's right group's shown panel, the transformation and generator the clip's track shows, every tool's settings (its Auto switch, its parameters' values, whether they are all at their defaults), what a tool would act on now (the range, the time selection, the selected notes and the notes a transformation would take), and the open application with its tool, how many input notes it keeps, its range and its seed. Changes nothing.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows. |

Result: [`MidiToolState`](Command-reference-types#miditoolstate).

### Area `mixer`

#### `mixer.arm_exclusive`

**Arm Track Exclusively**. Permission: `edit`. Contexts: `track-headers`, `session`, `arrangement`.

Arms one track and disarms every other track, in one undo step, as a click on an Arm switch does while Exclusive Arm is on (Live's default). Only audio and MIDI tracks can be armed.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `mixer.set_arm`

**Arm Track**. Permission: `edit`. Contexts: `track-headers`, `session`, `arrangement`.

Arms or disarms one track for recording, leaving other tracks' arm switches as they are, so it records its input when recording starts (recording arrives in Phase 2; until then the switch is only saved). Only audio and MIDI tracks can be armed.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-TRACK-013 | `C` | `C` | `track-headers` | Arm the selected tracks for recording | toggles `arm` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |
| `arm` | boolean | yes | Whether it's armed. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `mixer.set_crossfade_assign`

**Assign Crossfade**. Permission: `edit`. Contexts: `track-headers`, `session`, `arrangement`.

Assigns a track to a side of the crossfader, as its A and B buttons under the mixer's Crossfader section do: `a`, `b`, or `none` (neither, where every track starts). A track's sides are exclusive, so assigning one releases the other; a track assigned to neither plays through at every crossfader position. Every track but Main can be assigned, and Main carries the crossfader itself (`mixer.set_crossfader`). The assignment is saved with the set, and undo releases it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track; every track but Main. |
| `assign` | [`CrossfadeAssign`](Command-reference-types#crossfadeassign) | yes | `a`, `b`, or `none`. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `mixer.set_crossfader`

**Set Crossfader**. Permission: `edit`. Contexts: `session`, `arrangement`.

Sets the Main track's crossfader, as the Crossfader section's fader does. `position` runs from 0 (the A end) through 0.5 (the centre, where a new set starts) to 1 (the B end). Tracks assigned to A and B fade between the two ends on the default Constant Power curve: at the centre each side plays at -3 dB, at either end the near side plays at 0 dB, the far side is silent, and a track assigned to neither plays through at every position. The engine glides to the new position over 20 ms, so a move never clicks. The position is saved with the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `position` | number from 0 to 1 | yes | The position: 0 is the A end, 0.5 the centre, 1 the B end. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `mixer.set_cue_mode`

**Cue Switches**. Permission: `edit`. Contexts: `global`.

Switches Cue mode, as the Main strip's Solo/Cue button and the Options menu's Solo Switches and Cue Switches do: with `enabled` true, every track's Solo switch becomes a Cue switch (`mixer.set_solo` sets it) that feeds the Cue Out at the Cue Volume (`mixer.set_cue_volume`) instead of silencing the other tracks, and Main plays what the activators leave. A cue-switched track is heard on the Cue Out after its devices and before its volume, pan and activator. It needs a Cue Out that shares no output channel with Main Out (`routing.set_cue_out`, `routing.set_main_out`): turning it on with an overlap is refused, and an overlap made later switches it off in effect. A new set is in Solo mode. The mode is saved with the set and is no undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean | yes | Whether the Solo switches are Cue switches. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `mixer.set_cue_volume`

**Set Cue Volume**. Permission: `edit`. Contexts: `global`.

Sets the Preview/Cue Volume knob on Main's strip, which scales the Cue Out in Cue mode, as a linear gain from 0 (-inf dB) to 1.995 (+6 dB); 1 (0 dB) is where a new set starts. The engine glides to the new value over 20 ms. The volume is saved with the set, and each change is one undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `volume` | number from 0 to 1.9952623149688795 | yes | The gain: 1 is unity (0 dB, where a new set starts) and 0 silence, up to 1.995 (+6 dB). |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `mixer.set_delay_compensation`

**Delay Compensation**. Permission: `edit`. Contexts: `global`.

Switches Delay Compensation, the Options menu item. On in a new set, it holds every path back so signals through high-latency devices reach the Main output aligned. While it's off, nothing is held back, no device's latency counts, and a track's Track Delay has no effect; the Track Delay and Hardware Latency controls are disabled, keeping their values. The setting is saved with the set, and each change is one undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean | yes | Whether compensation is on. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `mixer.set_keep_monitoring_latency`

**Keep Monitoring Latency**. Permission: `edit`. Contexts: `track-headers`, `session`, `arrangement`.

Sets a track's Keep Monitoring Latency, as its Track Options do. With monitoring In or Auto, it decides whether a monitored track keeps its delay compensation while Reduced Latency When Monitoring is on: with `enabled` true (a new track's), the track is compensated with the rest of the set; off, it is given the lowest possible latency. The setting is saved only where it's off, and each change is one undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |
| `enabled` | boolean | yes | Whether it keeps its compensation. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `mixer.set_mute`

**Activate/Deactivate Track**. Permission: `edit`. Contexts: `track-headers`, `session`, `arrangement`.

Switches a track's activator: `mute` true deactivates the track, so its output and its post-fader sends are silent (its pre-fader sends still carry it), and false activates it again. Use it to silence a track without deleting it. Every track but Main has an activator.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-TRACK-016 | `0` | `0` | `track-headers` | Deactivate the selected track | toggles `mute` |
| S-TRANS-010 | `F1..F8` | `F1..F8` | `global` | Turn track 1 to 8 on or off | toggles `mute` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |
| `mute` | boolean | yes | Whether it's muted. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `mixer.set_pan`

**Set Track Pan**. Permission: `edit`. Contexts: `session`, `arrangement`.

Sets a track's pan from -1 (fully left) through 0 (centre) to 1 (fully right). Use it to place a track in the stereo field. Panning keeps the power constant: at the centre both channels pass at 0 dB, and fully to one side that side is 3 dB louder and the other silent.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |
| `pan` | number from -1 to 1 | yes | The pan position, from −1 (left) through 0 (centre) to 1 (right). |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `mixer.set_pan_mode`

**Set Split Pan Mode**. Permission: `edit`. Contexts: `track-headers`, `session`, `arrangement`.

Sets a track's pan mode: `stereo` (the default) balances both channels with the one Pan control, and `split` gives each input channel its own control (`mixer.set_split_pan_left` and `mixer.set_split_pan_right`). Use it as the Pan control's context menu does. The mode is saved only where it isn't the default, and each change is one undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |
| `mode` | [`PanMode`](Command-reference-types#panmode) | yes | `stereo` or `split`. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `mixer.set_reduced_latency_monitoring`

**Reduced Latency When Monitoring**. Permission: `edit`. Contexts: `global`.

Switches Reduced Latency When Monitoring, the Options menu item, which is available only while Delay Compensation is on; the command refuses `enabled` true while compensation is off. With it on, a track whose input is monitored (Monitor In, or Auto while armed and not playing a clip) is given the lowest possible latency: its input isn't held back with the rest of the set, so it may be out of sync with tracks such as the returns, which stay compensated. A monitored track that keeps its monitoring latency (`mixer.set_keep_monitoring_latency`) is compensated as usual. The setting is saved with the set, and each change is one undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean | yes | Whether a monitored track is given the lowest possible latency. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `mixer.set_send`

**Set Send Level**. Permission: `edit`. Contexts: `session`, `arrangement`.

Sets how much of a track's signal its send feeds to the return track `to`, as a linear gain from 0 (-inf dB, where every send starts) to 1 (0 dB). Use it to put a track through a return's effects, such as a shared reverb. Audio, MIDI, and group tracks have a send to every return; the return's Pre/Post switch (`mixer.set_send_tap`) decides whether the send takes the track's signal before or after its pan, volume, and activator.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The sending track. |
| `to` | [`TrackId`](Command-reference-types#trackid) | yes | The return track the send feeds. |
| `level` | number from 0 to 1 | yes | The level: 1 is 0 dB, 0.5 about −6 dB, and 0 sends nothing. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `mixer.set_send_tap`

**Set Sends Pre/Post**. Permission: `edit`. Contexts: `session`, `arrangement`.

Sets a return track's Pre/Post switch, which decides where every send to that return takes its signal from each sending track: `post` (the default) after the track's pan, volume, and activator, so the send follows the fader; `pre` before them, straight after the track's devices, for a mix that ignores the faders, such as a monitor mix. Only return tracks have it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The return track. |
| `tap` | [`SendTap`](Command-reference-types#sendtap) | yes | `pre` or `post`. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `mixer.set_solo`

**Solo Track**. Permission: `edit`. Contexts: `track-headers`, `session`, `arrangement`.

Solos or unsolos one track, leaving other tracks' solo switches as they are, as a Cmd-click (Ctrl-click) on a Solo switch does; to solo one track alone, use `mixer.solo_exclusive`. While any track is soloed, only soloed tracks, the groups that hold them, and the tracks inside soloed groups are heard. Return tracks stay audible if Solo in Place is on (`mixer.set_solo_in_place`); soloing a return silences every other track's output but keeps their sends to it. In Cue mode (`mixer.set_cue_mode`) the switch is the track's Cue switch and silences nothing. Every track but Main can be soloed.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-TRACK-014 | `S` | `S` | `track-headers` | Solo the selected tracks | toggles `solo` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |
| `solo` | boolean | yes | Whether it's soloed. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `mixer.set_solo_in_place`

**Solo in Place**. Permission: `edit`. Contexts: `global`.

Switches Solo in Place, the Options menu item. On (the default in a new set), soloing an audio, MIDI, or group track keeps the return tracks audible, so the soloed track is heard with its sends' effects; off, soloing such a track silences the returns too. It doesn't change what soloing a return does. The setting is saved with the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean | yes | Whether soloing a track keeps the return tracks audible. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `mixer.set_split_pan_left`

**Set Split Pan Left**. Permission: `edit`. Contexts: `track-headers`, `session`, `arrangement`.

In Split Stereo Pan Mode, sets the left input channel's position, from -1 (fully left) through 0 (centre) to 1 (fully right). Each channel is placed on the constant-power pan law, so a control fully to one side puts that channel on that side 3 dB louder. The position is an automation and modulation target, glides over 20 ms, and is saved only where it isn't the centre; each change is one undo step. It does nothing outside split mode.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |
| `pan` | number from -1 to 1 | yes | The position, from −1 (left) through 0 (centre) to 1 (right). |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `mixer.set_split_pan_right`

**Set Split Pan Right**. Permission: `edit`. Contexts: `track-headers`, `session`, `arrangement`.

In Split Stereo Pan Mode, sets the right input channel's position, as `mixer.set_split_pan_left` sets the left.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |
| `pan` | number from -1 to 1 | yes | The position, from −1 (left) through 0 (centre) to 1 (right). |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `mixer.set_track_delay`

**Set Track Delay**. Permission: `edit`. Contexts: `track-headers`, `session`, `arrangement`.

Sets a track's Track Delay, which shifts the track's whole output in time: positive delays the track, negative plays it early (the other paths then wait for it). `delay` names its unit, as Hardware Latency does: `{"unit": "milliseconds", "value": 10.0}` from -1000 to 1000 (kept in milliseconds when the sample rate changes) or `{"unit": "samples", "value": 480}` from -192000 to 192000 (kept in samples). The delay is saved with the set, and each change is one undo step. It is refused while Delay Compensation is off (`mixer.set_delay_compensation`), keeping its value.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |
| `delay` | [`TrackDelay`](Command-reference-types#trackdelay) | yes | The delay and the unit it is in. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `mixer.set_volume`

**Set Track Volume**. Permission: `edit`. Contexts: `session`, `arrangement`.

Sets a track's volume as a linear gain: 1 is unity (0 dB), 0.5 is about -6 dB (10^(dB/20) converts decibels), 2 is about +6 dB, and 0 is silence (-inf dB). Use it to balance tracks; the Main track's volume sets the song's output level. The engine glides to the new level over 20 ms, so a change never clicks. The value must be finite and at least 0.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |
| `volume` | number, at least 0 | yes | The gain: 1 is unity (0 dB), 0.5 about −6 dB, and 0 silence. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `mixer.solo_exclusive`

**Solo Track Exclusively**. Permission: `edit`. Contexts: `track-headers`, `session`, `arrangement`.

Solos one track and unsolos every other track, in one undo step, as a click on a Solo switch does while Exclusive Solo is on (Live's default). Use it to hear one track on its own. To unsolo, use `mixer.set_solo` with `solo` false. Every track but Main can be soloed.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |

Result: [`ChangeSet`](Command-reference-types#changeset).

### Area `mixer_view`

#### `mixer_view.crossfader`

**Mixer Crossfader**. Permission: `read`. Contexts: `global`.

Shows or hides the mixers' Crossfader section, as View > Mixer Controls > Crossfader does: under the strips, a track's A and B assign buttons and, in Main's column, the crossfader itself. Hidden in a new set. Switches unless `shown` says which. Changes only the view; the assign and the position are in the set (`mixer.set_crossfade_assign`, `mixer.set_crossfader`).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `shown` | boolean or null | no | Show it (true) or hide it (false); switches it if left out. |

Result: [`MixerViewState`](Command-reference-types#mixerviewstate).

#### `mixer_view.devices`

**Mixer Devices**. Permission: `read`. Contexts: `global`.

Shows or hides the mixers' Devices section, as View > Mixer Controls > Devices does: between In/Out and Sends, each track's top-level devices in chain order, each with its activator and name. A click on a name selects the device and shows the Device View; a click on an activator switches the device. Hidden in a new install. Switches unless `shown` says which. Changes only the view; the devices and whether each is on are in the query tool's `track` devices, as `enabled`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `shown` | boolean or null | no | Show it (true) or hide it (false); switches it if left out. |

Result: [`MixerViewState`](Command-reference-types#mixerviewstate).

#### `mixer_view.focus`

**Move Focus to Mixer**. Permission: `read`. Contexts: `arrangement`.

Moves the keyboard focus to the Arrangement View's mixer, as Navigate > Mixer (Option-Shift-M) does, showing it if it's hidden: to the selected track's column, or the first track's. Left and Right then move the track selection. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-035 | `Option+Shift+M` | `Alt+Shift+M` | `arrangement` | Move focus to the mixer | runs it |

Arguments: none (send `{}`).

Result: [`MixerViewState`](Command-reference-types#mixerviewstate).

#### `mixer_view.fold_chains`

**Fold Rack Chains**. Permission: `read`. Contexts: `global`.

Folds a rack's chains out in the mixers as strips after the track's, as the fold button in the track's title bar does, or folds them back in. `rack` is the rack: a rack of more than one chain, on a track or inside another rack's chain. A track's fold button is for the instrument or drum rack it holds; a chain's is for the rack inside it. A rack of one chain has no chains to fold out. Switches unless `shown` says which. Changes only the view, and isn't saved with the set; the chains it shows read back in `mixer_view.state`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack whose chains fold out. |
| `shown` | boolean or null | no | Show them (true) or hide them (false); switches them if left out. |

Result: [`MixerViewState`](Command-reference-types#mixerviewstate).

#### `mixer_view.in_out`

**Mixer In/Out**. Permission: `read`. Contexts: `global`.

Shows or hides the mixers' In/Out section (input and output routing and monitoring), as View > Mixer Controls > In/Out does. Switches unless `shown` says which. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-VIEW-012 | `Cmd+Option+I` | `Ctrl+Alt+I` | `global` | Show or hide the mixer's In/Out section | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `shown` | boolean or null | no | Show it (true) or hide it (false); switches it if left out. |

Result: [`MixerViewState`](Command-reference-types#mixerviewstate).

#### `mixer_view.performance_impact`

**Performance Impact**. Permission: `read`. Contexts: `global`.

Shows or hides the mixers' Performance Impact section, as View > Mixer Controls > Performance Impact does: under each strip, the six segments that light up from the left with the track's share of the set's processing time. Hidden in a new set. Switches unless `shown` says which. Changes only the view; the shares themselves are in `mixer_view.state`, as `performance_impact_values`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `shown` | boolean or null | no | Show it (true) or hide it (false); switches it if left out. |

Result: [`MixerViewState`](Command-reference-types#mixerviewstate).

#### `mixer_view.return_tracks`

**Return Tracks**. Permission: `read`. Contexts: `global`.

Shows or hides the return tracks' columns in the mixers, as View > Mixer Controls > Return Tracks does. Switches unless `shown` says which. Changes only the view; the returns keep playing.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-TRACK-011 | `Cmd+Option+R` | `Ctrl+Alt+R` | `global` | Show or hide the return tracks | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `shown` | boolean or null | no | Show it (true) or hide it (false); switches it if left out. |

Result: [`MixerViewState`](Command-reference-types#mixerviewstate).

#### `mixer_view.return_tracks_scroll`

**Return Tracks Scroll with Tracks**. Permission: `read`. Contexts: `global`.

Scrolls the return tracks with the other tracks, in the Session View's grid, in the Arrangement View's lanes and in both mixers, as View > Mixer Controls > Return Tracks Scroll with Tracks does: the returns come after the drop area and only Main stays pinned at the right. Off in a new install, so the returns stay pinned, as in Live. It is an application setting, kept between launches and not saved with the set. Switches unless `on` says which. Changes only the view.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | Scroll the return tracks with the tracks (true) or pin them (false); switches it if left out. |

Result: [`MixerViewState`](Command-reference-types#mixerviewstate).

#### `mixer_view.scene_tempo`

**Scene Tempo and Time Signature**. Permission: `read`. Contexts: `global`.

Shows or hides the Session View's scene tempo and time signature fields, at the left of the Main track's column, as View > Scene Tempo and Time Signature does. Hidden in a new set. Switches unless `shown` says which. Changes only the view; a scene's own tempo and signature are in the set (`scene.set_tempo`, `scene.set_time_signature`).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `shown` | boolean or null | no | Show it (true) or hide it (false); switches it if left out. |

Result: [`MixerViewState`](Command-reference-types#mixerviewstate).

#### `mixer_view.scroll`

**Scroll Mixer**. Permission: `read`. Contexts: `global`.

Scrolls a mixer's track columns sideways by `x` points (positive towards the last track), as the wheel over the mixer does. The return tracks and Main stay put. It can't scroll before the first track or past the last. Acts on the view in front unless `view` names one. Changes only the view.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `x` | number | yes | Points to scroll sideways at 100%: positive towards the last track. |
| `view` | [`MixerOf`](Command-reference-types#mixerof) or null | no | Which view's mixer; the view in front if left out. |

Result: [`MixerViewState`](Command-reference-types#mixerviewstate).

#### `mixer_view.sends`

**Mixer Sends**. Permission: `read`. Contexts: `global`.

Shows or hides the mixers' Sends section (a send knob per return track), as View > Mixer Controls > Sends does. Switches unless `shown` says which. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-VIEW-013 | `Cmd+Option+S` | `Ctrl+Alt+S` | `global` | Show or hide the mixer's Sends section | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `shown` | boolean or null | no | Show it (true) or hide it (false); switches it if left out. |

Result: [`MixerViewState`](Command-reference-types#mixerviewstate).

#### `mixer_view.state`

**Mixer View State**. Permission: `read`. Contexts: `global`.

Reports what the mixers show: whether the Session View's and the Arrangement View's mixers are shown and how far each is scrolled, and which sections (In/Out, Sends, the volume strips, the return tracks, the Performance Impact, the Devices) show. The Performance Impact values are the engine's last, one entry per track: how many of the six segments are lit and the track's share of the set's processing time. Track values (volume, pan, the activator, Solo, Arm, routing, sends, the crossfader assignment) are in the set; read them with the query tool: a track with `detail: "full"` returns them as the set saves them. Changes nothing.

Default keys: none.

Arguments: none (send `{}`).

Result: [`MixerViewState`](Command-reference-types#mixerviewstate).

#### `mixer_view.toggle`

**Mixer**. Permission: `read`. Contexts: `global`.

Shows or hides the mixer, as View > Mixer and the Status Bar's mixer toggle do: in the Session View under the clip slots, in the Arrangement View under the track lanes, which it splits. Acts on the view in front unless `view` names one; switches unless `shown` says which. Each view keeps its own: a new set shows the Session's and hides the Arrangement's. Changes only the view, and isn't saved with the set.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-VIEW-014 | `Cmd+Option+M` | `Ctrl+Alt+M` | `global` | Show or hide the mixer (in the Arrangement) | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `shown` | boolean or null | no | Show it (true) or hide it (false); switches it if left out. |
| `view` | [`MixerOf`](Command-reference-types#mixerof) or null | no | Which view's mixer; the view in front if left out. |

Result: [`MixerViewState`](Command-reference-types#mixerviewstate).

#### `mixer_view.track_options`

**Track Options**. Permission: `read`. Contexts: `global`.

Shows or hides the tracks' Track Options sections, as View > Mixer Controls > Track Options does: under each strip, the track delay (with its ms/samples unit switch) and Keep Monitoring Latency. Hidden in a new set; shown only while this shows. Switches unless `shown` says which. Changes only the view; the delay and the Keep Monitoring Latency switch are in the set (`mixer.set_track_delay`, `mixer.set_keep_monitoring_latency`).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `shown` | boolean or null | no | Show it (true) or hide it (false); switches it if left out. |

Result: [`MixerViewState`](Command-reference-types#mixerviewstate).

#### `mixer_view.volume`

**Mixer Volume**. Permission: `read`. Contexts: `global`.

Shows or hides the mixers' strips (the peak level, pan, the activator, Solo, Arm, the volume fader, and the meter), as View > Mixer Controls > Volume does. Switches unless `shown` says which. Changes only the view; the Arrangement's track headers keep their controls.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `shown` | boolean or null | no | Show it (true) or hide it (false); switches it if left out. |

Result: [`MixerViewState`](Command-reference-types#mixerviewstate).

### Area `modulation`

#### `modulation.state`

**Modulation State**. Permission: `read`. Contexts: `global`.

Reports the parameters a track's clips and the modulators act on (all tracks' when `track` is left out): for each, the track and the parameter (a mixer control, a send, or a device's parameter), its base (what its automation, a modulator in Remote Control or its control sets), the value it played in the last block, the clip envelopes modulating it, each with its value at the play position and what it contributes, as a share of the parameter's travel, the modulator slots mapping it (`modulators`), and the modulator that holds it in Remote Control (`held_by`). A clip envelope modulates by a share: 0 to 1 for a volume or a send, which brings its level down to that share, and −1 to 1 for the rest. It reads back `clip.set_envelope_breakpoint` and the other clip envelope commands, and `modulator.map`. Changes nothing.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The track, or every track when left out. |

Result: [`ModulationState`](#modulationstate).

### Area `modulator`

#### `modulator.arm_map`

**Map**. Permission: `read`. Contexts: `device-view`.

Lights or puts out a modulator slot's Map button, as clicking it does. While one is lit, every parameter in the set that can be mapped is tinted, and clicking one maps it to the slot (`modulator.map`); Esc, or the button again (`armed`: false), puts it out and changes nothing. Lighting a button puts out the one that was lit. It changes only the view: it isn't an undo step, and `device_view.state` reports the lit button in `armed_map`. Only a modulator has slots.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `slot` | integer from 0 to 255 | yes | The slot, from 0 to 7. |
| `armed` | boolean or null | no | Arm (true) or disarm (false); switches if left out. |
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The modulator; the selected device if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `modulator.map`

**Map Modulator**. Permission: `edit`. Contexts: `device-view`.

Maps one of a modulator's slots (`slot`, 0 to 7; the Expression Control's are 0 to 4) to a parameter, as the slot's Map button and a click on the parameter's control do. `target` is a mixer control (`volume`, `pan` or `mute`) or a send of any track, or a parameter of any device on any track, but not a parameter of the modulator itself. The slot's earlier mapping is replaced; one modulator doesn't map one parameter twice. A modulator in Remote Control can't map a parameter another modulator in Remote Control holds. A modulator driven by audio, notes or MIDI (the Envelope Follower, Envelope MIDI, Shaper MIDI and Expression Control) doesn't map another modulator's parameters, nor one on a track that feeds its own track, which would make the two tracks wait on each other. The mapping is saved with the set, goes with its target when that is deleted, and shows in the `mappings` field of the query tool's `device`. One undo step (Map Modulator).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The modulator device. |
| `slot` | integer from 0 to 255 | yes | The slot, from 0 to 7. |
| `target` | [`ModTarget`](Command-reference-types#modtarget) | yes | The parameter to map: a mixer control or send of any track, or a parameter of any device but the modulator's own. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `modulator.set_shape`

**Edit Shape**. Permission: `edit`. Contexts: `device-view`.

Replaces the breakpoint shape of a Shaper or a Shaper MIDI, as every edit of its display does (adding, moving, bending or deleting a breakpoint, making one the sustain breakpoint, Clear and the six presets). `points` lists up to 64 breakpoints in order along the cycle, each with `x` (its place, 0 to 1), `y` (the output there, 0 to 1), `bend` (of the segment starting there, from -1 to 1, 0 straight) and `sustain` (true on the Shaper MIDI's sustain breakpoint, at most one in a shape). An empty list outputs 0. One undo step (Edit Shape).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The Shaper device. |
| `points` | array of [`ShapePoint`](Command-reference-types#shapepoint) | yes | The breakpoints, in order along the cycle (at most 64), each with its place and output from 0 to 1 and the bend of the segment starting there, from −1 to 1. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `modulator.unmap`

**Unmap Modulator**. Permission: `edit`. Contexts: `device-view`.

Removes the mapping of a modulator's slot (`slot`, 0 to 7; the Expression Control's are 0 to 4), as its Unmap button does: the parameter plays its own value again from the next frame. A slot with no mapping stays as it is. One undo step (Unmap Modulator).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) | yes | The modulator device. |
| `slot` | integer from 0 to 255 | yes | The slot, from 0 to 7. |

Result: [`ChangeSet`](Command-reference-types#changeset).

### Area `note`

#### `note.add`

**Add Note**. Permission: `edit`. Contexts: `note-editor`, `note-selection`.

Adds a note to a MIDI clip: pitch `key` (0 to 127; 60 is middle C), starting `start` ticks from the beginning of the clip's contents, lasting `length` ticks, with `velocity` (1 to 127; 100 unless given). With Draw Mode on, clicking the note area runs this for a note one grid step long. The new note is selected afterwards, and the edit is one undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `key` | integer from 0 to 255 | yes | The pitch, a MIDI key from 0 to 127; 60 is middle C. |
| `start` | [`Ticks`](Command-reference-types#ticks) | yes | Where the note starts, in ticks from the beginning of the clip's contents. Never negative. |
| `length` | [`Ticks`](Command-reference-types#ticks) | yes | How long the note lasts, in ticks. Always positive. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `velocity` | integer or null | no | The velocity, from 1 to 127; 100 unless given. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `note.adjust_value`

**Adjust Note Values**. Permission: `edit`. Contexts: `note-editor`, `note-selection`.

Changes one value of notes (`notes`, or the selected notes) by `by`, as the value keys and dragging a marker in an expression lane do: `field` is `velocity` or `release_velocity` (whole numbers, 1 to 127), `chance` (0 to 1; 0.1 is 10 %), or `velocity_deviation` (whole numbers, held to the room each note's velocity leaves: at most 127 less its velocity and at least 1 less). Each note is held within its range, so a change past an end brings it to that end, and a call that changes no note records no undo step. The edited notes stay selected, and the whole drag is one undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `field` | [`NoteField`](Command-reference-types#notefield) | yes | Which value to change. |
| `by` | number | yes | How much to add to each note's value; negative lowers it. Whole numbers for the whole-number fields; for `chance`, a fraction (0.1 is 10 %). |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `clips` | array or null | no | The clips, each with its notes, in place of `clip` and `notes` (Spec: multi-clip-editing R18). Left out with `clip` and `notes`, the selected notes of every clip shown, or of the active clip alone in Focus Mode. |
| `notes` | array or null | no | The notes, by their place in the clip's notes in order (by start, then pitch). Left out, the selected notes. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `note.chop`

**Chop Note(s) on Grid**. Permission: `edit`. Contexts: `note-selection`.

Chops notes (`notes`, or the selected notes), as Cmd-E (Ctrl-E) with notes selected does: each is cut at every line of `grid` (ticks apart; the editing grid if left out) that falls strictly inside it, or with `parts`, into that many equal parts, from 1 to 64. `steps` then change each note's number of parts, one part more or fewer or the next or previous power of two, as Cmd with Up and Down does while Cmd is held; the number stays from 1 to 64, and a note keeps parts of at least a tick. The parts keep what Split keeps, and stay selected. The edit is one undo step, `Chop Notes`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `grid` | [`Ticks`](Command-reference-types#ticks) or null | no | Cut at every line of a grid this many ticks apart. Left out (and without `parts`), the editing grid. |
| `notes` | array or null | no | The notes, by their place in the clip's notes in order. Left out, the selected notes. |
| `parts` | integer or null | no | Instead of the grid: cut every note into this many equal parts, from 1 to 64. |
| `steps` | array of [`ChopStep`](Command-reference-types#chopstep) | no | Changes to make to each note's parts after the first cut, in order, as Cmd with Up and Down does. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `note.copy`

**Copy Notes**. Permission: `read`. Contexts: `note-editor`, `note-selection`.

Copies notes (`notes`, or the selected notes, or with none selected the notes that start inside the time selection) to the note clipboard, keeping their pitches, values and their places in time from the earliest of them. The note clipboard is apart from the Arrangement's clip clipboard. Copy changes nothing in the set.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-002 | `Cmd+C` | `Ctrl+C` | `global` | Copy | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `clips` | array or null | no | The clips, each with its notes, in place of `clip` and `notes` (Spec: multi-clip-editing R18). Left out with `clip` and `notes`, the selected notes of every clip shown, or of the active clip alone in Focus Mode. |
| `notes` | array or null | no | The notes, by their place in the clip's notes in order (by start, then pitch). Left out, the selected notes, or with none selected the notes that start inside the time selection. |

Result: [`NoteClipboardState`](Command-reference-types#noteclipboardstate).

#### `note.cut`

**Cut Notes**. Permission: `destructive`. Contexts: `note-editor`, `note-selection`.

Copies notes to the note clipboard, as `note.copy` does, then deletes them, as `note.delete` does. Cmd-X (Ctrl-X) runs this on the selected notes, or with none selected the notes in the time selection. Because it removes the person's work, an agent asks first.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-001 | `Cmd+X` | `Ctrl+X` | `global` | Cut | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `clips` | array or null | no | The clips, each with its notes, in place of `clip` and `notes` (Spec: multi-clip-editing R18). Left out with `clip` and `notes`, the selected notes of every clip shown, or of the active clip alone in Focus Mode. |
| `notes` | array or null | no | The notes, by their place in the clip's notes in order (by start, then pitch). Left out, the selected notes, or with none selected the notes that start inside the time selection. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `note.deactivate`

**Deactivate Note(s)**. Permission: `edit`. Contexts: `note-editor`, `note-selection`.

Deactivates notes (`notes`, or the selected notes), as 0 does: a deactivated note keeps its place and values, is drawn grey and never plays. With `active` left out the notes are deactivated, or activated again when every one of them is deactivated already (the menu item then reads Activate Note(s)); `active` `true` or `false` sets them. The edit is one undo step, and the notes stay selected.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-NOTE-041 | `0` | `0` | `note-selection` | Deactivate the selected notes | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `active` | boolean or null | no | Whether the notes end up active (`true`) or deactivated (`false`). Left out, they are deactivated, or activated when every one of them is deactivated already. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `clips` | array or null | no | The clips, each with its notes, in place of `clip` and `notes` (Spec: multi-clip-editing R18). Left out with `clip` and `notes`, the selected notes of every clip shown, or of the active clip alone in Focus Mode. |
| `notes` | array or null | no | The notes, by their place in the clip's notes in order (by start, then pitch). Left out, the selected notes. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `note.delete`

**Delete Notes**. Permission: `destructive`. Contexts: `note-editor`, `note-selection`.

Deletes notes (`notes`, or the selected notes) from a MIDI clip. With Draw Mode on, clicking a note runs this. Delete (S-EDIT-005) runs it on the selected notes, or with none selected the notes in the time selection. Because it removes the person's work, an agent asks first. The edit is one undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-005 | `Delete` | `Delete` | `global` | Delete | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `clips` | array or null | no | The clips, each with its notes, in place of `clip` and `notes` (Spec: multi-clip-editing R18). Left out with `clip` and `notes`, the selected notes of every clip shown, or of the active clip alone in Focus Mode. |
| `notes` | array or null | no | The notes, by their place in the clip's notes in order (by start, then pitch). Left out, the selected notes. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `note.duplicate`

**Duplicate Notes**. Permission: `edit`. Contexts: `note-editor`, `note-selection`.

Puts a copy of notes (`notes`, or the selected notes, or with none selected the notes that start inside the time selection) straight after the time selection, selects the copy and moves the time selection onto it, so running it again lays down another. Cmd-D (Ctrl-D) runs this.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-004 | `Cmd+D` | `Ctrl+D` | `global` | Duplicate | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `clips` | array or null | no | The clips, each with its notes, in place of `clip` and `notes` (Spec: multi-clip-editing R18). Left out with `clip` and `notes`, the selected notes of every clip shown, or of the active clip alone in Focus Mode. |
| `notes` | array or null | no | The notes, by their place in the clip's notes in order (by start, then pitch). Left out, the selected notes, or with none selected the notes that start inside the time selection. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `note.fit_to_time`

**Fit to Time Range**. Permission: `edit`. Contexts: `note-editor`, `note-selection`.

Gives every note (`notes`, or the selected notes) the start and end of `range`, or of the time selection, as Cmd-Option-J (Ctrl-Alt-J) does. Each note's pressure points scale with it. Refused with no notes or no range. The edit is one undo step, `Fit to Time Range`.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-NOTE-008 | `Cmd+Option+J` | `Ctrl+Alt+J` | `note-editor` | Fit the selected notes to the time range | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `notes` | array or null | no | The notes, by their place in the clip's notes in order. Left out, the selected notes. |
| `range` | [`TickRange`](Command-reference-types#tickrange) or null | no | The range every note takes. Left out, the time selection. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `note.group`

**Group Notes**. Permission: `edit`. Contexts: `note-editor`, `note-selection`.

Puts notes (`notes`, or the selected notes) in a new probability group of `kind`: `play_all` plays all of its notes or none, `play_one` plays one of them, chosen evenly. Left out, `kind` is the one made last in this session, `play_all` until one is chosen. Notes leave the group they were in, a group left with fewer than two notes ends, and the new group's chance is that of its first note in the clip's order, which every note of it takes. Naming every note of one group changes its kind. Refused with fewer than two notes. One undo step, named Group Notes, or Change Group when it changes one group's kind; the notes stay selected. Read the groups back from the clip's `data.midi.groups` and each note's `group`.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-NOTE-031 | `Cmd+G` | `Ctrl+G` | `note-selection` | Group the selected notes (play all) | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `kind` | [`GroupKind`](Command-reference-types#groupkind) or null | no | How the group plays. Left out, the kind made last in this session, `play_all` until one is chosen. |
| `notes` | array or null | no | The notes, by their place in the clip's notes in order (by start, then pitch). Left out, the selected notes. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `note.join`

**Join Notes**. Permission: `edit`. Contexts: `note-editor`, `note-selection`.

Joins notes (`notes`, or the selected notes), as Cmd-J (Ctrl-J) does: the notes of each pitch that has two or more become one note from the earliest start among them to the latest end, with the values of the earliest of them. Every joined note's pressure points stay at their places in time, and where two overlap the later note's win. A pitch with one note is left alone, and the command is refused when there is nothing to join. The joined notes are selected afterwards. The edit is one undo step, `Join Notes`.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-NOTE-007 | `Cmd+J` | `Ctrl+J` | `note-editor` | Join the selected notes | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `notes` | array or null | no | The notes, by their place in the clip's notes in order. Left out, the selected notes. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `note.move`

**Move Notes**. Permission: `edit`. Contexts: `note-editor`, `note-selection`.

Moves notes (`notes`, or the selected notes) in time by `by` ticks and in pitch by `semitones`, as dragging them in the note editor does; dragging right and left runs it with `semitones` 0, and up and down snap the pitch. Nothing moves if any note would start before the clip's contents or leave the range of MIDI keys 0 to 127. With `copy` the notes are copied where they would have gone and the originals stay, as Option-dragging a note does. The moved notes stay selected, and the whole drag is one undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `by` | [`Ticks`](Command-reference-types#ticks) or null | no | How far to move them in time, in ticks; negative is earlier. Give `by` or `semitones`, or both. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `clips` | array or null | no | The clips, each with its notes, in place of `clip` and `notes` (Spec: multi-clip-editing R18). Left out with `clip` and `notes`, the selected notes of every clip shown, or of the active clip alone in Focus Mode. |
| `copy` | boolean or null | no | Copy them instead of moving them, as Option-dragging a note does: the copies land where the notes would have gone and the originals stay. |
| `notes` | array or null | no | The notes, by their place in the clip's notes in order (by start, then pitch). Left out, the selected notes. |
| `semitones` | integer or null | no | How far to move them in pitch, in semitones; negative is lower. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `note.paste`

**Paste Notes**. Permission: `edit`. Contexts: `note-editor`, `note-selection`.

Puts the note clipboard's notes into the clip at `at`, in ticks from the beginning of the clip's contents, or at the insert marker, or at the time selection's start, with their pitches, values and spacing, and selects them. It fails, changing nothing, if there is nothing on the clipboard. Cmd-V (Ctrl-V) runs this.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-003 | `Cmd+V` | `Ctrl+V` | `global` | Paste | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `at` | [`Ticks`](Command-reference-types#ticks) or null | no | Where to paste, in ticks from the beginning of the clip's contents. Left out, the insert marker, or the time selection's start. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `note.preview`

**Preview Note**. Permission: `edit`. Contexts: `global`, `clip-view`, `note-editor`, `note-selection`.

Plays a note on the track of a MIDI clip (`clip`, or the one the Clip View shows), through its devices and mixer, whether or not the song plays and whether or not the track is armed or monitoring: `on` presses it (`velocity`, 100 unless given) and a later call with `on` false releases it. A press with no release plays until the release, so an agent that presses must release. Needs the Preview switch on. It changes nothing in the set and is never an undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `key` | integer from 0 to 255 | yes | The pitch, a MIDI key from 0 to 127; 60 is middle C. |
| `on` | boolean | yes | Press (true) or release (false) the note. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip whose track plays the note. Left out, the one the Clip View shows. |
| `velocity` | integer or null | no | The velocity, from 1 to 127; 100 unless given. Used when `on`. |

Result: [`ClipViewState`](Command-reference-types#clipviewstate).

#### `note.quantize`

**Quantize**. Permission: `edit`. Contexts: `note-editor`, `note-selection`.

Quantises notes (`notes`, or the selected notes) to `grid`: each note moves `amount` percent of the way from its start (or its end, with `target` `note_end`) to the nearest grid line, so 100 percent lands it on the line and 50 percent halves its distance to it. The lines are laid out from each bar's start, as the note editor's grid is, and a spacing of whole bars counts bars from 1.1.1. `grid`, `target`, and `amount` left out use the Clip View's Quantize settings (`clip_view.quantize_settings`), which follow the note editor's editing grid until a grid is set. Quantising is one undo step, and the quantised notes stay selected.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-NOTE-011 | `Cmd+U` | `Ctrl+U` | `note-editor` | Quantise the selected notes | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `amount` | integer or null | no | How far each note moves toward its grid line, from 0 to 100 percent. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `clips` | array or null | no | The clips, each with its notes, in place of `clip` and `notes` (Spec: multi-clip-editing R18). Left out with `clip` and `notes`, the selected notes of every clip shown, or of the active clip alone in Focus Mode. |
| `grid` | [`Ticks`](Command-reference-types#ticks) or null | no | The grid line spacing in ticks, over the Quantize settings. Lines are laid out from each bar's start, as the editing grid's are; a spacing of whole bars counts bars from 1.1.1. |
| `notes` | array or null | no | The notes, by their place in the clip's notes in order (by start, then pitch). Left out, the selected notes. |
| `target` | [`QuantizeTarget`](Command-reference-types#quantizetarget) or null | no | What to move toward the grid. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `note.ramp_value`

**Ramp Note Values**. Permission: `edit`. Contexts: `note-editor`, `note-selection`.

Sets one value of notes (`notes`, or the selected notes) as a ramp, as the footer's Ramp Start and Ramp End do: the first note by start takes `from`, the last takes `to`, and those between take values on a straight line between them by their start times, notes that start together taking the same value (whole numbers for the whole-number fields). `field` takes the same fields and ranges as `note.set_value`; nothing changes if `from` or `to` is out of range. One note takes `from`, and so do notes that all start together. The edited notes stay selected, and the whole edit is one undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `field` | [`NoteField`](Command-reference-types#notefield) | yes | Which value to ramp. |
| `from` | number | yes | The value the first note takes. |
| `to` | number | yes | The value the last note takes. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `clips` | array or null | no | The clips, each with its notes, in place of `clip` and `notes` (Spec: multi-clip-editing R18). Left out with `clip` and `notes`, the selected notes of every clip shown, or of the active clip alone in Focus Mode. |
| `notes` | array or null | no | The notes, by their place in the clip's notes in order (by start, then pitch). Left out, the selected notes. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `note.randomize`

**Randomize Note Values**. Permission: `edit`. Contexts: `note-editor`, `note-selection`.

Moves one value of notes (`notes`, or the selected notes, or with none selected every note in the clip's span) at random, as the footer's Randomize does: each note takes a value drawn evenly from its value less `amount` to its value plus `amount`, held within the field's range and whole for the velocities. `field` is `velocity`, `release_velocity` or `chance`; `amount` is in the field's own units, 0 to 127 or 0 to 1 for `chance`. The same `seed` with the same notes gives the same values, each note keeping its own draw so a larger `amount` moves it further the same way; left out, each call draws afresh. An `amount` of 0 changes nothing. The edit is one undo step, and the notes stay selected.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `field` | [`NoteField`](Command-reference-types#notefield) | yes | Which value to randomise: `velocity`, `release_velocity` or `chance`. |
| `amount` | number | yes | How far from its value each note may move, in the field's own units: 0 to 127 for the velocities, 0 to 1 for `chance` (0.25 is 25 %). |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `clips` | array or null | no | The clips, each with its notes, in place of `clip` and `notes` (Spec: multi-clip-editing R18). Left out with `clip` and `notes`, the selected notes of every clip shown, or of the active clip alone in Focus Mode. |
| `notes` | array or null | no | The notes, by their place in the clip's notes in order (by start, then pitch). Left out, the selected notes, or with none selected every note in the clip's span. |
| `seed` | integer or null | no | Seeds the draw: the same seed with the same notes gives the same values. Left out, each call draws afresh. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `note.resize`

**Resize Notes**. Permission: `edit`. Contexts: `note-editor`, `note-selection`.

Moves notes' ends (`notes`, or the selected notes) by `by` ticks, as dragging a note's end in the note editor does: a positive `by` makes them longer, a negative one shorter, and every note keeps at least one tick of length. A note's start doesn't move. The resized notes stay selected, and the whole drag is one undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `by` | [`Ticks`](Command-reference-types#ticks) | yes | How far each note's end moves, in ticks; negative is shorter. A note keeps at least one tick of length. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `clips` | array or null | no | The clips, each with its notes, in place of `clip` and `notes` (Spec: multi-clip-editing R18). Left out with `clip` and `notes`, the selected notes of every clip shown, or of the active clip alone in Focus Mode. |
| `notes` | array or null | no | The notes, by their place in the clip's notes in order (by start, then pitch). Left out, the selected notes. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `note.set_expression`

**Set Note Expression**. Permission: `edit`. Contexts: `note-editor`, `note-selection`.

Replaces one expression envelope of notes (`notes`, or the selected notes) with `breakpoints`, as editing the Clip View's MPE tab does: `envelope` is `pitch` (the note's own pitch bend in semitones from its key, -48 to 48), `slide` (0 to 127) or `pressure` (0 to 127). Each breakpoint is an `at` in ticks counted from the note's start, from 0 to the note's length, a `value` in the envelope's range, and a `bend` from -1 to 1 for the segment starting there (0 is straight); they go in order of `at`, none twice. An empty list clears the envelope. Nothing changes if a value, a position or a bend is out of range, two breakpoints share a position, or the clip isn't a MIDI clip. One undo step, Set Note Expression; the notes stay selected. The clip query's notes read each envelope back.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `envelope` | [`Expression`](Command-reference-types#expression) | yes | Which envelope to replace: `pitch` (semitones from the note's key, −48 to 48), `slide` or `pressure` (0 to 127). |
| `breakpoints` | array of [`Breakpoint`](Command-reference-types#breakpoint) | yes | The breakpoints every one of the notes gets, each at a position in ticks counted from the note's start (0 to its length, in order, none twice), with a value in the envelope's range and an optional `bend` from −1 to 1 for the segment starting there. An empty list clears the envelope. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `notes` | array or null | no | The notes, by their place in the clip's notes in order (by start, then pitch). Left out, the selected notes. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `note.set_value`

**Set Note Value**. Permission: `edit`. Contexts: `note-editor`, `note-selection`.

Sets one value of notes (`notes`, or the selected notes) to `value`, or to each note's own entry of `values` (one for each note, in the order named), as typing a value or drawing across an expression lane does: `field` is `velocity` (whole numbers 1 to 127), `release_velocity` (whole numbers 1 to 127), `chance` (0 to 1), or `velocity_deviation` (whole numbers -127 to 127). Nothing changes if `value` is outside the field's range. A velocity deviation is held within the room each note's velocity leaves: at most 127 less its velocity and at least 1 less. The edited notes stay selected, and the whole drag is one undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `field` | [`NoteField`](Command-reference-types#notefield) | yes | Which value to set. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `clips` | array or null | no | The clips, each with its notes, in place of `clip` and `notes` (Spec: multi-clip-editing R18). Left out with `clip` and `notes`, the selected notes of every clip shown, or of the active clip alone in Focus Mode. |
| `notes` | array or null | no | The notes, by their place in the clip's notes in order (by start, then pitch). Left out, the selected notes. |
| `value` | number or null | no | The value, within the field's range, for every one of the notes. Give this or `values`. |
| `values` | array or null | no | One value for each of the notes, in the order they're named, each within the field's range: what drawing across a lane gives. Give this or `value`. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `note.split`

**Split Note(s)**. Permission: `edit`. Contexts: `note-editor`.

Splits notes at ticks, as holding E and clicking a note, or Cmd-E (Ctrl-E) with no notes selected, does. `notes` (or the selected notes, or with none selected every note) are each split at every tick of `at` (or of the time selection's start and end, or the insert marker) that falls strictly inside them; `cuts` instead names a tick for each note. A note split becomes parts that together cover it: the first keeps its start, the last its end, each keeps the note's pitch, velocity, release velocity, chance, deviation and deactivation, and its pressure points go with the part they fall in. A tick at or outside a note's start or end splits nothing, and when no note splits nothing changes and no undo step is recorded. The parts of the notes that were selected stay selected. The edit is one undo step, `Split Notes`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `at` | array or null | no | The ticks to split them at, from the beginning of the clip's contents. Left out, the time selection's start and end, or the insert marker. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `cuts` | array or null | no | Instead of `notes` and `at`: each note with its own tick, as dragging E across several notes splits each where the drag crosses it. |
| `notes` | array or null | no | The notes to split, by their place in the clip's notes in order. Left out, the selected notes, or with none selected every note. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `note.split_clip`

**Split Clip**. Permission: `edit`. Contexts: `note-editor`, `note-selection`.

Splits the Arrangement clip the Clip View shows at the start and end of the editor's time selection, each that falls strictly inside the clip, as `arrangement.split` does, and selects the part inside. Cmd-Shift-E (Ctrl-Shift-E) runs it. Refused for a Session clip, or with no time selection.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-NOTE-036 | `Cmd+Shift+E` | `Ctrl+Shift+E` | `note-editor` | Split an Arrangement clip at the time selection | runs it |

Arguments: none (send `{}`).

Result: [`EditResult`](Command-reference-types#editresult).

#### `note.step_record`

**Step Record**. Permission: `edit`. Contexts: `note-editor`, `note-selection`.

Step-records at the insert marker of a MIDI clip while its track is armed, Preview is on and the transport is stopped. Forward (Right): each held key (`held`, or the keys held on the track's MIDI input) is added at the insert marker, one grid step long at its velocity, and the marker moves one step on; held keys that this stepping just added are made one step longer instead, and a key let go is left as it is. Back (`back`, Left): the held notes just added are made one step shorter, a note left with no length is removed, and the marker moves one step back. With nothing held, the marker moves a step and leaves a rest. No record quantisation applies. One undo step, `Step Record`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `back` | boolean | no | Step back, as Left does, instead of forward, as Right does. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows. |
| `held` | array or null | no | The keys held, each with its velocity. Left out, the keys held on the track's MIDI input now; an empty list means no key is held. |

Result: [`StepRecordResult`](Command-reference-types#steprecordresult).

#### `note.stretch`

**Stretch Notes**. Permission: `edit`. Contexts: `note-editor`, `note-selection`.

Scales notes in time from the range `from` (or the time selection) to the range `to`, as dragging a note stretch marker does: `from`'s start goes to `to`'s start and its end to `to`'s end, and each note's start and end keep their place in proportion, so starts and lengths scale together. The notes are `notes`, or the selected notes, or with none selected those that start inside `from`. With `point`, what lies between the start and the point is scaled to end at the point's new place, and what lies between the point and the end to start there, as dragging the pseudo marker does. A `to` that ends before it starts mirrors the notes' order in time. A note's pressure points scale with it, and the breakpoints of the clip's linked envelopes inside `from` move by the same mapping, replacing any breakpoint they land on; unlinked envelopes stay. Refused, changing nothing, if a note would be shorter than a tick or start before the clip's contents. The time selection becomes `to`. The edit is one undo step, `Stretch Notes`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `to` | [`TickRange`](Command-reference-types#tickrange) | yes | The range it becomes: its start is where `from`'s start goes, and its end where `from`'s end goes. |
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `from` | [`TickRange`](Command-reference-types#tickrange) or null | no | The range being stretched. Left out, the time selection. |
| `notes` | array or null | no | The notes, by their place in the clip's notes in order. Left out, the selected notes, or with none selected the notes that start inside `from`. |
| `point` | [`StretchPoint`](Command-reference-types#stretchpoint) or null | no | A point inside `from` that goes somewhere else: what lies on either side of it is scaled to meet it there. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

#### `note.ungroup`

**Ungroup Notes**. Permission: `edit`. Contexts: `note-editor`, `note-selection`.

Takes notes (`notes`, or the selected notes) out of their probability groups, each keeping its group's chance as its own; a group left with fewer than two notes ends, and naming every note of a group ends it. One undo step, named Ungroup Notes; the notes stay selected. Read the groups back from the clip's `data.midi.groups` and each note's `group`.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-NOTE-032 | `Cmd+Shift+G` | `Ctrl+Shift+G` | `note-selection` | Ungroup the selected notes | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `notes` | array or null | no | The notes, by their place in the clip's notes in order (by start, then pitch). Left out, the selected notes. Naming every note of a group ends it. |

Result: [`NoteEditResult`](Command-reference-types#noteeditresult).

### Area `pad`

#### `pad.delete`

**Delete Pad**. Permission: `destructive`. Contexts: `device-view`.

Deletes the chains on a pad, with their devices and automation: one undo step (Delete Chain). Undo restores them, but because it removes the person's work an agent asks first.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `note` | integer from 0 to 255 | yes | The pad's note, 0 to 127. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The drum rack; the selected device if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `pad.drop`

**Drop on Pad**. Permission: `edit`. Contexts: `device-view`.

Drops what the browser drags onto a pad. One audio file in `samples` on an empty pad makes a chain on its note holding the sampler with the file loaded (or a chain made from the pad default that Save as Default Pad saved), named after the file; on a pad with a chain it replaces the chain's sampler and sample and keeps its effects. Several files go one to a pad, rising a note each from `note` (those past note 127 are left out), or with `layer` onto that one pad as an instrument rack with a chain per file. A `device` or `preset` goes at the end of the pad's chain if it is an audio effect, at the end of its MIDI effects if it is a MIDI effect, and in place of its instrument if it is an instrument; on an empty pad each makes a chain holding it. A pad of several chains takes no drop. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `note` | integer from 0 to 255 | yes | The pad's note; with several samples, the first of the pads they rise from. |
| `device` | [`NewDevice`](Command-reference-types#newdevice) or null | no | A device to drop, as `device.add` describes one. |
| `layer` | boolean | no | With several samples, layer them on this one pad (Cmd, or Alt on Windows and Linux) rather than spread them over pads. |
| `move_device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | A device to move onto the pad from where it is. |
| `preset` | string or null | no | A preset file to drop. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The drum rack; the selected device if left out. |
| `samples` | array of string | no | Audio files: one goes on the pad, several on pads rising from it. |

Result: [`PadDropped`](Command-reference-types#paddropped).

#### `pad.hot_swap`

**Hot-Swap Pad**. Permission: `read`. Contexts: `device-view`.

Makes a pad the target of hot-swap, as its Hot-Swap button does, or ends it: loading an item from the browser then lands on the pad as dropping it would (`pad.drop`). It ends the hot-swap of a device or a chain. Only a pad of one chain, or an empty one, can be the target. It changes only the view.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `note` | integer from 0 to 255 | yes | The pad's note. |
| `on` | boolean or null | no | Start (true) or end (false) hot-swapping the pad; switches if left out. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The drum rack; the selected device if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `pad.hot_swap_sample`

**Hot-Swap Sample**. Permission: `read`. Contexts: `device-view`.

A pad's Hot-Swap Sample button: it makes the pad the hot-swap target and opens the folder of the sample its chain plays in the browser, so loading a sample replaces the pad's (one undo step each). Pressing it again, the hot-swap bar's close button, Esc, Q, or going from the browser to another view ends it. Only a pad whose chain plays a sample has one.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `note` | integer from 0 to 255 | yes | The pad's note. |
| `on` | boolean or null | no | Start (true) or end (false) hot-swapping the pad; switches if left out. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The drum rack; the selected device if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `pad.preview`

**Preview Pad**. Permission: `edit`. Contexts: `device-view`.

Holds a pad's Preview button, or lets it go: while it is held each of the pad's chains plays its Receive note into itself alone at velocity 100 (C3 for a chain on All Notes), through the rest of the track's chain and its mixer, whether or not the song plays. A press with no release plays until the release, so an agent that presses must release. It changes nothing in the set and isn't an undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `note` | integer from 0 to 255 | yes | The pad's note. |
| `on` | boolean | yes | Press (true) or release (false) the Preview button. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The drum rack; the selected device if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `pad.rename`

**Rename Pad**. Permission: `edit`. Contexts: `device-view`.

Renames the chain of a pad that holds one chain: an empty name gives it the name a chain has without one. A pad of several chains can't be renamed. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `note` | integer from 0 to 255 | yes | The pad's note. |
| `name` | string | yes | The new name; empty gives the name a chain has without one. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The drum rack; the selected device if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `pad.save_default`

**Save as Default Pad**. Permission: `edit`. Contexts: `device-view`.

Saves the pad's chain as the default pad: a sample dropped on an empty pad afterwards makes its chain from that default, with the sample in the first sampler. The one saved last is used. A pad of one chain only. It changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `note` | integer from 0 to 255 | yes | The pad's note, 0 to 127. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The drum rack; the selected device if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `pad.select`

**Select Pad**. Permission: `read`. Contexts: `device-view`.

Selects a pad, as clicking it does, and its chains in the chain list, so the devices view shows them. The selected pad is the one D switches hot-swap to. It changes only the view.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `note` | integer from 0 to 255 | yes | The pad's note, 0 to 127. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The drum rack; the selected device if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `pad.set_mute`

**Mute Pad**. Permission: `edit`. Contexts: `device-view`.

Mutes a pad, or unmutes it: it switches off the Chain Activator of each of the pad's chains (a pad of several chains mutes them all, and a mixed pad mutes the rest). One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `note` | integer from 0 to 255 | yes | The pad's note. |
| `on` | boolean or null | no | Turn it on (true) or off (false); switches if left out, a mixed pad turning on. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The drum rack; the selected device if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `pad.set_solo`

**Solo Pad**. Permission: `edit`. Contexts: `device-view`.

Solos a pad, or unsolos it: it sets the Solo of each of the pad's chains, and leaves every other chain's as it is. While any drum chain is soloed the rack's return chains stay audible carrying only the soloed chains' sends. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `note` | integer from 0 to 255 | yes | The pad's note. |
| `on` | boolean or null | no | Turn it on (true) or off (false); switches if left out, a mixed pad turning on. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The drum rack; the selected device if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `pad.swap`

**Swap Pads**. Permission: `edit`. Contexts: `device-view`.

Drags one pad onto another: each pad's chains take the other pad's note as their Receive, so the set's clips play the other sound. With `layer` (Cmd, or Alt on Windows and Linux) both pads' chains are layered on `to` as one chain holding an instrument rack of them, and `from` is left empty. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `from` | integer from 0 to 255 | yes | The pad dragged. |
| `to` | integer from 0 to 255 | yes | The pad it's dropped on. |
| `layer` | boolean | no | Layer both pads' chains on `to` instead (Cmd, or Alt on Windows and Linux). |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The drum rack; the selected device if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

### Area `perception`

#### `perception.analyze`

**Analyze Audio**. Permission: `read`. Contexts: `global`.

Measures audio and reports numbers with units: loudness (integrated, momentary and short-term LUFS, loudness range in LU, true peak in dBTP, as ITU-R BS.1770-4 and EBU R 128 define them), sample peak and RMS in dBFS, the level in each octave band from 31.5 Hz to 16 kHz, the tempo in BPM, the key, and when transients start. Give `preview` to measure a preview, or a range (`start`, `length`, and `track`, as for `perception.preview`) to render one for the analysis, up to ten minutes. `measure` picks what to measure; left out, everything. Tempo and key are estimates from the audio, not the set's settings. A range renders as `perception.preview` does, refused likewise while the transport plays a set with a CLAP plug-in. Changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `length` | [`Ticks`](Command-reference-types#ticks) or null | no | How long the range is, in ticks (705,600 to the quarter note, so a 4/4 bar is 2,822,400). Left out, to the end of the time selection, or without one to the end of the set's last clip. |
| `measure` | array or null | no | What to measure. Left out, everything. |
| `preview` | integer or null | no | A preview to analyse, by the ID `perception.preview` gave. Left out, the range below is rendered for the analysis (up to ten minutes). |
| `start` | [`Position`](Command-reference-types#position) or null | no | Without `preview`: where the range starts, as ticks from 1.1.1 or bar.beat.sixteenth text such as `"9.1.1"`. Left out, the start of the Arrangement's time selection, or 1.1.1 without one. |
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | One track to hear on its own, as it sounds soloed: through its group tracks and the Main track, with the returns its sends reach while Solo in Place is on. Left out, the whole mix: the Main output. |

Result: [`AnalyzeResult`](Command-reference-types#analyzeresult).

#### `perception.capture_view`

**Capture View**. Permission: `read`. Contexts: `global`.

Captures one of the app's views as a PNG image, as the person sees it, for a model that reads images: the whole `window`, the `arrangement` or `session` view, the `mixer`, the `browser`, the `detail` area (Clip or Device View), or the `settings` window. The view must be on screen. The image is scaled to fit `max_size` pixels. Only the agent API's `capture_view` tool returns the image, and only while the app's window is open: headless (`bl-cli mcp`) there's no window to capture. Changes nothing.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `view` | [`View`](Command-reference-types#view) | yes | The view to capture. It must be on screen: the main window shows the Arrangement or the Session View, and the browser, the mixer, and the Settings window only while they're open. |
| `max_size` | integer or null | no | The longest side of the image, in pixels, from 256 to 4,096: a larger capture is scaled down to fit. Left out, 1,568. |

Result: [`CaptureResult`](Command-reference-types#captureresult).

#### `perception.preview`

**Preview Audio**. Permission: `read`. Contexts: `global`.

Renders a short audio preview of a range of the set, offline, through the engine that exports, and keeps it as a WAV file for you to listen to: the agent API's `preview` tool returns it as audio, and `uri` reads it as a resource. The range is `start` and `length` if given, otherwise the Arrangement's time selection, otherwise the whole set; it plays straight through, without the loop, and is cut to its first 30 seconds. `track` previews one track as it sounds soloed; left out, the whole mix. 16-bit stereo at 48 kHz is about 190 KB a second: a lower `sample_rate` makes it smaller. Plug-in devices render through the plug-ins the engine plays, lent to the render, so while the transport plays a set with a CLAP plug-in the preview is refused (run `transport.stop` first); otherwise rendering doesn't stop or disturb playback. The last 4 previews are kept, for `perception.analyze`. Changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `bit_depth` | one of `16`, `24`, `32` | no | Bits per sample: 16 (the default, with triangular dither), 24, or 32 (floating point). |
| `length` | [`Ticks`](Command-reference-types#ticks) or null | no | How long the range is, in ticks (705,600 to the quarter note, so a 4/4 bar is 2,822,400). Left out, to the end of the time selection, or without one to the end of the set's last clip. |
| `sample_rate` | integer or null | no | The preview's sample rate in hertz, from 8,000 to 192,000. Left out, the engine's rate. A lower rate makes a smaller file. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the range starts: ticks from 1.1.1, or bar.beat.sixteenth text such as `"9.1.1"`. Left out, the start of the Arrangement's time selection, or 1.1.1 without one. |
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | One track to hear on its own, as it sounds soloed: through its group tracks and the Main track, with the returns its sends reach while Solo in Place is on. Left out, the whole mix: the Main output. |

Result: [`PreviewResult`](Command-reference-types#previewresult).

### Area `plugin`

#### `plugin.configure`

**Configure Plug-In**. Permission: `edit`. Contexts: `device-view`.

Opens or closes a plug-in device's Plug-In Configure Mode (manual 24.1.2): while it is on, a parameter moved in the plug-in's own window joins the device's list of configured parameters, the ones its panel knobs and the automation and clip-envelope choosers show. `on` sets it, or switches it if left out. Configure mode itself is view state: it isn't an undo step and isn't saved with the set (the list is). Returns the Device View's state.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |
| `on` | boolean or null | no | Turn configure mode on (true) or off (false); switches if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `plugin.configure_param`

**Configure Plug-In Parameter**. Permission: `edit`. Contexts: `device-view`.

Adds one of a plug-in's parameters to the device's list of configured parameters, the ones its panel knobs and the automation and clip-envelope choosers show (manual 24.1.2). `index` places it in the list, or the end if left out; one already in the list moves there. One undo step, and the list is saved with the set. Returns `device.parameters`, each marked configured or not.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `param` | [`ParamId`](Command-reference-types#paramid) | yes | The parameter to add. |
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |
| `index` | integer or null | no | Where it goes in the list; at the end if left out. |

Result: [`DeviceParameters`](#deviceparameters).

#### `plugin.export_list`

**Export the Set's Plug-In List**. Permission: `external`. Contexts: `global`.

Writes the set's plug-in list to a text file, as the list's Export… button does: the set's name and the date, a header line, and one line per plug-in with its name, format, vendor, version, preset names, tracks, and `Missing` where this computer doesn't have it, separated by tabs. `path` is the file to write it to; left out, the app asks where to save it. The file is written outside the set, so an agent asks first. Returns the file written.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string or null | no | The file to write the list to. Left out, the app asks where to save it, as the list's Export… button does. |

Result: [`ExportedList`](Command-reference-types#exportedlist).

#### `plugin.info`

**Plug-In Info**. Permission: `read`. Contexts: `device-view`.

Reports what a plug-in device's plug-in is doing: its ID and file, whether it's running, the latency it reports in frames, what went wrong if anything, whether its editor window can open, is open, and is shown (a hidden window stays open), and its parameters' values as it reports them. Changes nothing.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |

Result: [`PluginInfo`](#plugininfo).

#### `plugin.list`

**List Plug-Ins in the Set**. Permission: `read`. Contexts: `global`.

Lists every plug-in the set uses, grouped by plug-in: its format, its identifier, name, the file the set says it came from, its vendor and version when the scanner knows them, the devices and tracks that use it, the preset names its devices hold, and whether this machine has it (missing when the scanner hasn't seen it, or says why it is blocklisted). Changes nothing.

Default keys: none.

Arguments: none (send `{}`).

Result: [`SetPluginList`](Command-reference-types#setpluginlist).

#### `plugin.load`

**Load Plug-In**. Permission: `external`. Contexts: `global`, `device-view`.

Loads a plug-in from its file or bundle (`path`: a `.clap` file, or a `.vst3` bundle or module) and adds it as a device, as `device.add` adds one: to the selected track (or `track`), at `index` or where its role goes, selected, one undo step (Insert Device). `plugin` picks one of the file's plug-ins by its ID (CLAP's, or a VST3 class ID); the first if left out. Its parameters become the device's, which `device.parameters` lists and `device.set_param` and automation change. The plug-in's code runs inside Beatlayer, so load only plug-ins you trust. The scanner (`plugin.scan`) lists the plug-ins on this machine; this command still loads one by its path.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | The plug-in's file or bundle (`.clap`, or `.vst3` for VST3). |
| `index` | integer or null | no | Where it goes in the chain; as `device.add` places it if left out. |
| `plugin` | string or null | no | Which of the file's plug-ins, by its ID; the first if left out. |
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The track; the selected track if left out. |

Result: [`PluginLoaded`](Command-reference-types#pluginloaded).

#### `plugin.load_au`

**Load Audio Unit**. Permission: `external`. Contexts: `global`, `device-view`.

Loads the Audio Unit with the given component description — its `type`, `subtype`, and `manufacturer`, four characters each, such as Apple's `aufx`, `dely`, `appl` for AUDelay — and adds it as a device, as `device.add` adds one: to the selected track (or `track`), at `index` or where its role goes, selected, one undo step (Insert Device). Its parameters become the device's, which `device.parameters` lists and `device.set_param` and automation change; its own state is saved with the set. Audio Units are macOS only: on Windows and Linux this fails with that reason. Its own editor window opens from `plugin.show_window`, as a CLAP plug-in's does, and a change made in it is one undo step. The unit's code runs inside Beatlayer, so load only units you trust.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `type` | string | yes | The component's type, four characters: `aufx` for an effect, `aumu` or `augn` for an instrument, `aumi` for a MIDI effect. |
| `subtype` | string | yes | The component's subtype, four characters, such as `dely` for Apple's AUDelay. |
| `manufacturer` | string | yes | The component's manufacturer, four characters, such as `appl` for Apple's units. |
| `index` | integer or null | no | Where it goes in the chain; as `device.add` places it if left out. |
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The track; the selected track if left out. |

Result: [`PluginLoaded`](Command-reference-types#pluginloaded).

#### `plugin.move_configured_param`

**Move Plug-In Parameter**. Permission: `edit`. Contexts: `device-view`.

Moves one entry of a plug-in device's configured list from `from` to `to` (manual 24.1.2), the order its panel knobs and the choosers show. One undo step. Returns `device.parameters`, each marked configured or not.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `from` | integer, at least 0 | yes | Where the parameter is now, 0 for the first. |
| `to` | integer, at least 0 | yes | Where it goes, 0 for the first. |
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |

Result: [`DeviceParameters`](#deviceparameters).

#### `plugin.rescan`

**Rescan Plug-Ins**. Permission: `external`. Contexts: `global`, `device-view`.

Scans the plug-ins in `paths` (or each format's system plug-in folders) again, ignoring the cache and clearing the blocklist for them, as the Rescan button does. Returns `plugin.scan`'s report; with `background`, returns at once and the browser lists what was found when the scan is done.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `background` | boolean | no | Scan the system folders in the background and return at once, with an empty report, as the Settings window's Rescan button does; the browser lists what was found when it's done. |
| `paths` | array or null | no | The files or folders to scan; each format's system plug-in folders if left out. |

Result: [`PluginScan`](#pluginscan).

#### `plugin.scan`

**Scan Plug-Ins**. Permission: `external`. Contexts: `global`, `device-view`.

Finds the plug-ins installed on this machine and describes each one: its format, its file, its identifier, name, vendor, version, and role in a chain. Scans the files or folders in `paths` for every hosted format, or, when `paths` is left out, the system plug-in folders of CLAP and of the formats the Plug-Ins settings switch on (`plugin.settings`: `vst3_system_folders`, and on macOS `use_audio_units_v2`). The app also runs this at start, in the background, and when one of those switches turns on. Each one is loaded in a separate process with a timeout, so a plug-in that crashes or hangs is put on a blocklist with the reason instead of taking Beatlayer down; a file whose size and modification time are unchanged is answered from the cache. Reads plug-in files outside the project, so an agent asks first.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `background` | boolean | no | Scan the system folders in the background and return at once, with an empty report, as the Settings window's Rescan button does; the browser lists what was found when it's done. |
| `paths` | array or null | no | The files or folders to scan; each format's system plug-in folders if left out. |

Result: [`PluginScan`](#pluginscan).

#### `plugin.set_panel_param`

**Set Plug-In Panel Parameter**. Permission: `edit`. Contexts: `device-view`.

Sets which of a plug-in device's own parameters a panel knob shows (D19): `index` is the knob, 0 for the first and up to seven, and `param` the parameter, or null to restore the knob to the plug-in's parameter at that place. The mapping is remembered per plug-in, so another device of the same plug-in keeps it, and it changes only the view: it isn't an undo step. Returns the Device View's state.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `index` | integer, at least 0 | yes | The knob, 0 for the first (leftmost) and up to [`PANEL_KNOBS`] − 1. |
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |
| `param` | [`ParamId`](Command-reference-types#paramid) or null | no | The parameter it shows, from the plug-in's own; `null` restores the knob to the plug-in's parameter at that place. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `plugin.set_window`

**Set Plug-In Window Place**. Permission: `read`. Contexts: `device-view`.

Records where a plug-in device's editor window sits and how big it is, in points (`frame`): its place is saved with the set beside the document, so moving or resizing a window is never an undo step. A plug-in window reopens where it was left. Returns `plugin.info`'s report.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `frame` | [`WindowFrame`](Command-reference-types#windowframe) | yes | Where its window sits and how big it is, in points. |
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |

Result: [`PluginInfo`](#plugininfo).

#### `plugin.settings`

**Plug-In Settings**. Permission: `edit`. Contexts: `global`.

Reads or changes how the browser shows plug-ins (IMP-07): `hidden` is the plug-ins to hide, as `format/plugin_id` keys; `show_hidden` whether hidden plug-ins still show; and `format_preference` the format to prefer when a plug-in exists in several. Also the Plug-In Sources switches of Settings ▸ Plug-Ins: `use_audio_units_v2`, `use_audio_units_v3` and `vst3_system_folders`, all off in a new install; the browser lists a format's plug-ins only while its switch is on (CLAP has none and is always listed), and turning one on scans that format in the background. Fields left out are unchanged. Returns the settings. A set that uses a hidden plug-in still loads it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `format_preference` | [`PluginFormat`](Command-reference-types#pluginformat) or null | no | The format to prefer when a plug-in exists in several. |
| `hidden` | array or null | no | The hidden plug-ins to remember, as `format/plugin_id` keys (IMP-07); empty hides none. |
| `show_hidden` | boolean or null | no | Whether the browser shows hidden plug-ins. |
| `use_audio_units_v2` | boolean or null | no | Use Audio Units v2 (Settings ▸ Plug-Ins): scan and list Audio Units on macOS. Turning it on scans them. |
| `use_audio_units_v3` | boolean or null | no | Use Audio Units v3 (Settings ▸ Plug-Ins). Kept; app-extension Audio Units aren't scanned yet. |
| `vst3_system_folders` | boolean or null | no | Use VST3 Plug-In System Folders (Settings ▸ Plug-Ins): scan and list the VST3 plug-ins in the format's system folders. Turning it on scans them. |

Result: [`PluginSettings`](#pluginsettings).

#### `plugin.show_window`

**Show Plug-In Window**. Permission: `read`. Contexts: `device-view`.

Opens or closes a plug-in device's editor, as the device's title bar button does; switches unless `shown` says which. On Windows and Linux the editor opens in a window Beatlayer owns, with the plug-in's own view embedded into it; on macOS, and for a plug-in that won't embed, in a floating window of the plug-in's own. An open window follows View ▸ Plug-In Windows and Auto-Hide Plug-In Windows, which hide and show it without closing it. It changes only the view: it isn't an undo step. Returns `plugin.info`'s report.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |
| `shown` | boolean or null | no | Open (true) or close (false) the window; switches if left out. |

Result: [`PluginInfo`](#plugininfo).

#### `plugin.unconfigure_param`

**Unconfigure Plug-In Parameter**. Permission: `edit`. Contexts: `device-view`.

Removes one parameter from a plug-in device's configured list (manual 24.1.2). A parameter that has automation, a clip envelope, or a MIDI, key or Macro mapping is refused, naming what it has, as Live warns before deleting one; `force` removes it anyway. One undo step. Returns `device.parameters`, each marked configured or not.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `param` | [`ParamId`](Command-reference-types#paramid) | yes | The parameter to remove. |
| `device` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The device; the selected one if left out. |
| `force` | boolean | no | Remove it even when it has automation, a clip envelope, or a mapping (the warning accepted). |

Result: [`DeviceParameters`](#deviceparameters).

### Area `rack`

#### `rack.delete_variation`

**Delete Macro Variation**. Permission: `destructive`. Contexts: `device-view`.

Deletes the variation at `index`. One undo step, `Delete Macro Variation`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack. |
| `index` | integer, at least 0 | yes | The variation's place in the rack's list, from 0. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `rack.duplicate_variation`

**Duplicate Macro Variation**. Permission: `edit`. Contexts: `device-view`.

Puts a copy of the variation at `index`, with the same name and values, straight after it. One undo step, `Duplicate Macro Variation`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack. |
| `index` | integer, at least 0 | yes | The variation's place in the rack's list, from 0. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `rack.invert_mapping`

**Invert Macro Mapping**. Permission: `edit`. Contexts: `device-view`.

Swaps a mapping's Min and Max, as Invert Range does. The mapped parameter takes the value the macro gives it now. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack. |
| `target` | [`MacroTarget`](Command-reference-types#macrotarget) | yes | The mapped parameter. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `rack.launch_variation`

**Launch Macro Variation**. Permission: `edit`. Contexts: `device-view`.

Sets every macro of a rack that isn't excluded from variations to the value the variation at `index` holds, at once and on one frame, as the Launch Macro Variation button does. Excluded macros keep their values. Each macro moved is a hand move on it, so its automation envelope is overridden and, while Automation Arm records, the move is written as its envelope. Continuous mapped parameters glide to their new values. One undo step, `Launch Macro Variation`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack. |
| `index` | integer, at least 0 | yes | The variation's place in the rack's list, from 0. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `rack.macros`

**Rack Macros**. Permission: `read`. Contexts: `device-view`.

Reports a rack's macros and mappings: each macro's number, name, colour, value from 0 to 1, how it reads, and whether Randomize leaves it alone, with each mapping's target, device and parameter names and its range in the parameter's units and as positions on its travel, and how many macros show. The query tool's `device` reports the same in its `macros` field.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The rack; the selected device if left out, which must be a rack. |

Result: [`MacroState`](Command-reference-types#macrostate).

#### `rack.map_macro`

**Map to Macro**. Permission: `edit`. Contexts: `device-view`.

Maps a parameter inside a rack to one of its macros, numbered 1 to 16, as Map mode's Map button does: `target` is `{"type": "device", "device": d, "param": p}` for a device inside the rack at any depth (or the rack's own chain selector), or `{"type": "chain", "chain": c, "param": "volume" | "pan" | "mute"}` for a chain's mixer. A parameter is mapped to one macro of a rack: mapping it to another moves its mapping there. A new mapping runs the whole of the parameter's travel. One undo step, `Map to Macro`. What it maps reads back in `rack.macros`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack. |
| `macro_number` | integer from 0 to 255 | yes | The macro, numbered from 1. |
| `target` | [`MacroTarget`](Command-reference-types#macrotarget) | yes | The parameter to map. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `rack.map_mode`

**Map Mode**. Permission: `edit`. Contexts: `device-view`.

Turns a rack's Map mode on or off, the selected device's or `rack`'s: with it on, every parameter the rack can map is tinted, a Map button shows under each shown macro, and the mappings list takes the browser's place. Turning on another rack's Map mode turns this one's off. Map mode is view state: it isn't an undo step and the set doesn't keep it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | Turn Map mode on (true) or off (false); switches if left out. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The rack; the selected device if left out, which must be a rack. |

Result: [`MacroState`](Command-reference-types#macrostate).

#### `rack.move_pads`

**Move the Pads**. Permission: `read`. Contexts: `device-view`.

Moves the sixteen notes a drum rack's pad view shows (the rack in focus, or `rack`): to `first` (a note, rounded down to a row), or by `groups` of sixteen notes and `rows` of four from where it is, as dragging the overview's selector, or Up and Down with Cmd (Alt on Windows and Linux) for a row, do. The view stays within notes 0 to 127. It changes only the view: it isn't an undo step, and the set keeps which notes show (`device_view.state`, the rack's `pads.first`).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `first` | integer or null | no | Show the sixteen notes from here (rounded down to a row); the view moves by `groups` and `rows` from where it is if left out. |
| `groups` | integer or null | no | How many groups of sixteen notes to move up (positive) or down. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The drum rack; the selected device if left out. |
| `rows` | integer or null | no | How many rows of four notes to move up or down. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `rack.overwrite_variation`

**Overwrite Macro Variation**. Permission: `edit`. Contexts: `device-view`.

Replaces every value the variation at `index` holds with the macros' values now, keeping its name and place, as the Overwrite Macro Variation button does. One undo step, `Overwrite Macro Variation`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack. |
| `index` | integer, at least 0 | yes | The variation's place in the rack's list, from 0. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `rack.randomize_macros`

**Randomize Macros**. Permission: `edit`. Contexts: `device-view`.

Sets every macro of a rack that has a mapping and isn't excluded from Randomization to a random position from 0 to 1, as the rack's Rand button does. Macros with no mapping, and excluded ones, keep their values. `seed` makes the values repeatable: the same seed gives the same values, and without one a new seed is picked. Each macro moved is a hand move on it, so its automation envelope is overridden. One undo step, `Randomize Macros`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack. |
| `seed` | integer or null | no | The seed; without one a new seed is picked. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `rack.rename_macro`

**Rename Macro**. Permission: `edit`. Contexts: `device-view`.

Gives macro `macro_number` a `name` of its own; an empty name gives it its default name: its one parameter's name, or "Macro N". One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack. |
| `macro_number` | integer from 0 to 255 | yes | The macro, numbered from 1. |
| `name` | string | yes | The name, or empty. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `rack.rename_variation`

**Rename Macro Variation**. Permission: `edit`. Contexts: `device-view`.

Gives the variation at `index` the `name` of its own. One undo step, `Rename Macro Variation`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack. |
| `index` | integer, at least 0 | yes | The variation's place in the rack's list, from 0. |
| `name` | string | yes | The name. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `rack.select_macro`

**Select Macro**. Permission: `edit`. Contexts: `device-view`.

Selects a macro in a rack's Macro Controls, or none, so Rename names it. It changes only the view: it isn't an undo step and the set doesn't keep it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `macro_number` | integer or null | no | The macro, numbered from 1; null, or left out, selects none. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The rack; the selected device if left out, which must be a rack. |

Result: [`MacroState`](Command-reference-types#macrostate).

#### `rack.select_variation`

**Select Macro Variation**. Permission: `edit`. Contexts: `device-view`.

Selects a variation in a rack's Macro Variations view, or none, so Rename, Duplicate and Delete act on it. It changes only the view: it isn't an undo step and the set doesn't keep it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `index` | integer or null | no | The variation's place in the rack's list, from 0; null, or left out, selects none. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The rack; the selected device if left out, which must be a rack. |

Result: [`MacroState`](Command-reference-types#macrostate).

#### `rack.set_auto_select`

**Auto Select**. Permission: `edit`. Contexts: `device-view`.

Switches a rack's Auto Select, the selected device's or `rack`'s: while it is on, the chain list selects every chain that is processing, which the engine publishes after each block: in an instrument or MIDI effect rack each chain a held note reached, in an audio effect rack each chain whose chain select zone holds the chain selector's value. The devices view follows. It changes only the view: neither the switch nor the selections it makes are undo steps, and the set keeps the switch.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean or null | no | Switch on (true) or off (false); switches if left out. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The rack; the selected device if left out, which must be a rack. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `rack.set_macro_colour`

**Change Macro Color**. Permission: `edit`. Contexts: `device-view`.

Colours macro `macro_number` with swatch `colour` of the palette of 5 rows of 14 (0 to 69), or clears its colour with null. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack. |
| `macro_number` | integer from 0 to 255 | yes | The macro, numbered from 1. |
| `colour` | integer or null | no | The swatch, or `null` for none. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `rack.set_macro_count`

**Show More or Fewer Macros**. Permission: `edit`. Contexts: `device-view`.

Sets how many of a rack's 16 macros its Macro Controls show, from 1 to 16, always the lowest-numbered ones, as Show More and Show Fewer do. It changes only the view: it isn't an undo step, and the set keeps the count.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `count` | integer from 0 to 255 | yes | How many macros show, from 1 to 16. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The rack; the selected device if left out, which must be a rack. |

Result: [`MacroState`](Command-reference-types#macrostate).

#### `rack.set_macro_info_text`

**Change Macro Info Text**. Permission: `edit`. Contexts: `device-view`.

Sets the info text of macro `macro_number`, which the Info View shows while the pointer is over it. Empty clears it. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack. |
| `macro_number` | integer from 0 to 255 | yes | The macro, numbered from 1. |
| `info` | string | yes | The text. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `rack.set_macro_randomize_excluded`

**Exclude Macro from Randomization**. Permission: `edit`. Contexts: `device-view`.

Leaves macro `macro_number` out of Randomize (`excluded` true), or puts it back (false). A new rack's macros aren't excluded. One undo step, saved with the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack. |
| `macro_number` | integer from 0 to 255 | yes | The macro, numbered from 1. |
| `excluded` | boolean | yes | Whether it's left out. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `rack.set_macro_style`

**Change Macro Style**. Permission: `edit`. Contexts: `device-view`.

Sets how macro `macro_number` is drawn and which positions it takes: `style` is `knob`, Live's continuous control, `stepped`, a knob that takes `steps` steps, or `radio_buttons`, a stepped macro drawn as its steps' buttons. A stepped macro takes from 2 to 16 steps, 8 by default, and only the positions `k / (steps - 1)`: a drag, an arrow key and `device.set_param` all move it a step at a time. A macro that becomes stepped moves to its nearest step. One undo step, saved with the set and with the rack in a preset.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack. |
| `macro_number` | integer from 0 to 255 | yes | The macro, numbered from 1. |
| `style` | [`MacroStyle`](Command-reference-types#macrostyle) | yes | The style. |
| `steps` | integer or null | no | How many steps a stepped macro takes, from 2 to 16; the macro's own number of steps when left out. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `rack.set_macro_variation_excluded`

**Exclude Macro from Variations**. Permission: `edit`. Contexts: `device-view`.

Leaves macro `macro_number` out of variations (`excluded` true), so no launch changes it, or puts it back (false). Storing and overwriting still record its value, so switching the exclusion off lets the next launch set it. One undo step, saved with the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack. |
| `macro_number` | integer from 0 to 255 | yes | The macro, numbered from 1. |
| `excluded` | boolean | yes | Whether it's left out. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `rack.set_mapped_value`

**Change parameter**. Permission: `edit`. Contexts: `device-view`.

Sets a parameter a rack's macro drives to `value`, in the parameter's own units, without overriding its own automation envelope, which waits while the macro drives it. The macro commands run it inside their own undo step; run it directly only to correct a mapped value.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `target` | [`MacroTarget`](Command-reference-types#macrotarget) | yes | The mapped parameter. |
| `value` | number | yes | The value, in the parameter's own units. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `rack.set_mapping_range`

**Change Macro Mapping**. Permission: `edit`. Contexts: `device-view`.

Sets the range of a mapping to `min` and `max`, each a position from 0 (the bottom of the parameter's travel) to 1 (its top); Min above Max inverts the mapping, so the parameter falls as the macro rises. The mapped parameter takes the value the macro gives it now. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack. |
| `target` | [`MacroTarget`](Command-reference-types#macrotarget) | yes | The mapped parameter. |
| `min` | number | yes | The bottom of the range. |
| `max` | number | yes | The top of the range. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `rack.set_view`

**Show or Hide a Rack's View**. Permission: `edit`. Contexts: `device-view`.

Shows or hides one of the views of a rack, the selected device or `rack`: the Macro Controls, the chain list (View > Show Chains and Hide Chains) or the selected chain's devices. With every view hidden the rack folds into its view column. It changes only the view: it isn't an undo step, and the set keeps which views each rack shows.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-DEV-012 | `Plus` | `Plus` | `device-view` | Show the selected rack's chain list | fixes `shown` = `true`; fixes `view` = `"chain_list"` |
| S-DEV-013 | `Minus` | `Minus` | `device-view` | Hide the selected rack's chain list | fixes `shown` = `false`; fixes `view` = `"chain_list"` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `view` | [`RackView`](Command-reference-types#rackview) | yes | The view. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The rack; the selected device if left out, which must be a rack. |
| `shown` | boolean or null | no | Show (true) or hide (false); switches if left out. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `rack.set_zone_editor`

**Show a Rack's Zone Editor**. Permission: `edit`. Contexts: `device-view`.

Shows the zone editor of a rack, the selected device or `rack`, beside its chain list: `editor` is `key` (the Key button), `velocity` (Vel) or `select` (Chain); an audio effect rack has only `select`, and a drum rack none. Leaving `editor` out, or null, hides it (Hide). It changes only the view: it isn't an undo step, and the set keeps which editor each rack shows.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `editor` | [`ZoneKind`](Command-reference-types#zonekind) or null | no | The editor to show: `key`, `velocity` (the Vel button) or `select` (the Chain button). None, or left out, is Hide. |
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The rack; the selected device if left out, which must be a rack. |

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `rack.show_variations`

**Show or Hide Macro Variations**. Permission: `read`. Contexts: `device-view`.

Shows or hides a rack's Macro Variations view, the selected device's or `rack`'s, as the Show/Hide Macro Variations view selector does. It changes only the view: it isn't an undo step, and the set keeps which views each rack shows. `rack.set_view` with the `variations` view does the same.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) or null | no | The rack; the selected device if left out, which must be a rack. |
| `shown` | boolean or null | no | Show the Macro Variations view (true) or hide it (false); switches if left out. |

Result: [`MacroState`](Command-reference-types#macrostate).

#### `rack.store_variation`

**Store Macro Variation**. Permission: `edit`. Contexts: `device-view`.

Stores every one of a rack's 16 macros' values as a new variation at the end of its list, named "Variation N", N one more than the highest number among the rack's variations named that way. A rack holds any number of variations. One undo step, `Store Macro Variation`. `rack.macros` reports the variations.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `rack.switch_hot_swap_target`

**Switch Hot-Swap Target**. Permission: `read`. Contexts: `global`.

While a drum rack is being hot-swapped, switches the target between the rack and the rack's last selected pad, as D does; with a pad the target an item loaded from the browser lands on the pad. It changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-VIEW-007 | `D` | `D` | `global` | Switch between a Drum Rack and its last selected pad | runs it |

Arguments: none (send `{}`).

Result: [`DeviceViewState`](Command-reference-types#deviceviewstate).

#### `rack.unmap_macro`

**Unmap Macro**. Permission: `edit`. Contexts: `device-view`.

Unmaps `target` from its rack's macro, as the mappings list's Delete does. The parameter keeps the value it has then and refuses no more. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rack` | [`DeviceId`](Command-reference-types#deviceid) | yes | The rack. |
| `target` | [`MacroTarget`](Command-reference-types#macrotarget) | yes | The parameter to unmap. |

Result: [`ChangeSet`](Command-reference-types#changeset).

### Area `routing`

#### `routing.set_cue_out`

**Set Cue Out**. Permission: `edit`. Contexts: `session`, `arrangement`.

Sets Main's Cue Out, the audio interface's output channels the cue mix goes to, as Main's In/Out section does: `channel` is a stereo pair of the interface's outputs, counted from 1; the default is the first pair, 1/2. It carries the cue mix once cue mode is built (a later package); the choice is kept and saved with the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `channel` | [`Channel`](Command-reference-types#channel) | yes | The pair: its first channel, counted from 1. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `routing.set_input`

**Set Input**. Permission: `edit`. Contexts: `session`, `arrangement`.

Sets where an audio or MIDI track takes its input from, as the In/Out section's Audio From or MIDI From chooser and its channel do. An audio track can take `external` (Ext. In, the audio interface's inputs, with a `channel`: a single channel (`{ "type": "mono", "channel": 3 }`) or a stereo pair (`{ "type": "pair", "channel": 3 }`, the pair 3/4), counted from 1), `resampling` (the Main output, for recording the mix; the track's own output and sends are then silent so it can't feed back), `none`, or `track` with another audio track, a group, a return track, or Main and a `tap`: `pre_fx` (before its devices), `post_fx` (after its devices, before its mixer), or `post_mixer` (its output, the default). A MIDI track can take `all_ins` (every MIDI input whose Track switch is on in the settings, and the computer MIDI keyboard), `computer_keyboard`, `port` with the port's `name` as the MIDI settings list it, `none`, or another MIDI track (which carries MIDI once MIDI playback is built). `channel` is 1 to 16 to take only that channel, or null (the default) for All Channels; only a port input has one. The input is heard only while the track monitors it (`routing.set_monitor`). A routing may make a loop, as in Live; the engine plays the routing that closes it as silence.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |
| `input` | [`Input`](Command-reference-types#input) | yes | The input. |
| `channel` | integer or null | no | The MIDI channel to take, 1 to 16, or `null` (or nothing) for All Channels. Only a MIDI port input has a channel. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `routing.set_main_out`

**Set Main Out**. Permission: `edit`. Contexts: `session`, `arrangement`.

Sets Main's Main Out, the audio interface's output channels the Main mix goes to, as Main's In/Out section does: `channel` is a stereo pair of the interface's outputs (`{ "type": "pair", "channel": 3 }` is the pair 3/4), counted from 1. The default is the first pair, 1/2.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `channel` | [`Channel`](Command-reference-types#channel) | yes | The pair: its first channel, counted from 1 (`{ "type": "pair", "channel": 3 }` is 3/4). |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `routing.set_midi_output`

**Set MIDI Output**. Permission: `edit`. Contexts: `session`, `arrangement`.

Sets where a MIDI track's MIDI goes, as its MIDI To chooser does: another MIDI track (give its ID; it arrives at its Track In), an output port (`{ "name": "Synth", "channel": 1 }`: the port's name as `midi.ports` lists it, with its Track switch on, and the channel to send on, 1 to 16), or `null` for No Output (a new MIDI track's). A track sends to a port the notes and controller, pitch bend and pressure messages that reach the end of its device chain (a track with an instrument sends none, the instrument playing them), at the moment their frame is heard at the audio interface's output; it keeps a missing port's name and sends again when the port returns. Choosing a port takes channel 1.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The MIDI track. |
| `to` | [`MidiTo`](Command-reference-types#midito) or null | no | Another MIDI track (its ID), an output port with its channel (`{ "name": "Synth", "channel": 1 }`), or `null` (or nothing) for No Output. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `routing.set_monitor`

**Set Monitor**. Permission: `edit`. Contexts: `session`, `arrangement`.

Sets an audio or MIDI track's Monitor switch: `in` always plays the track's input through its devices and silences its clips, `auto` plays the input while the track is armed, and `off` never plays it. A new track is `auto`. Use `in` to hear another track routed into this one.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |
| `monitor` | [`Monitor`](Command-reference-types#monitor) | yes | `in`, `auto`, or `off`. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `routing.set_output`

**Set Output**. Permission: `edit`. Contexts: `session`, `arrangement`.

Sets where a track's audio goes, as the In/Out section's Audio To chooser does: `default` (Main, or the group the track is in), `main` (Main, even from inside a group), `track` with another audio track (its input, heard while that track monitors it) or the track's own group, `sends_only` (only through its sends to the return tracks), or `external` (Ext. Out: the track plays on the audio interface's output channels, a single channel or a stereo pair, the first pair by default, and not into Main). Audio, group, and return tracks take any of these. A routing may make a loop, as in Live; the engine then plays the routing that closes the loop as silence.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |
| `output` | [`Output`](Command-reference-types#output) | yes | The output. |

Result: [`ChangeSet`](Command-reference-types#changeset).

### Area `scene`

#### `scene.create`

**Insert Scene**. Permission: `edit`. Contexts: `session`.

Inserts a new empty scene at `index` among the scenes, as Create ▸ Insert Scene (Cmd+I) does: it holds an empty slot in every audio and MIDI track. A new set opens with eight scenes. `id` must be a new ID the project has issued for it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | [`SceneId`](Command-reference-types#sceneid) | yes | The new scene's ID. |
| `index` | integer, at least 0 | yes | Where it goes among the scenes, from 0 to the number of scenes. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `scene.delete`

**Delete Scene**. Permission: `destructive`. Contexts: `session`.

Deletes a scene, and the clips in its slots with it; the clips in the other scenes stay. Undo restores everything it deleted, but because it removes the person's work an agent asks first.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `scene` | [`SceneId`](Command-reference-types#sceneid) | yes | The scene. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `scene.duplicate`

**Duplicate Scene**. Permission: `edit`. Contexts: `session`.

Copies a scene and the clips in its slots into a new scene directly after it, as Edit ▸ Duplicate does. `clips` lists every track that holds a clip in the scene, each with the new ID its copy takes; each copy is an independent clip. A scene whose slots are all empty copies no clips. `id` must be a new ID the project has issued for it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `scene` | [`SceneId`](Command-reference-types#sceneid) | yes | The scene. |
| `id` | [`SceneId`](Command-reference-types#sceneid) | yes | The new scene's ID. |
| `clips` | array of pair of [`TrackId`](Command-reference-types#trackid) and [`ClipId`](Command-reference-types#clipid) | yes | Each track that holds a clip in the scene, with the new ID its copy takes, each track once. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `scene.move`

**Move Scene**. Permission: `edit`. Contexts: `session`.

Moves a scene to `index` among the scenes, with the clips in its slots, as dragging a scene does. The index counts positions after the scene is taken out of its current place, so moving a scene down past its neighbour is its current index plus one.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `scene` | [`SceneId`](Command-reference-types#sceneid) | yes | The scene. |
| `index` | integer, at least 0 | yes | Where it goes among the scenes. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `scene.rename`

**Rename Scene**. Permission: `edit`. Contexts: `session`.

Renames a scene. A name may be empty: a scene without a name shows its number, which is its position.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `scene` | [`SceneId`](Command-reference-types#sceneid) | yes | The scene. |
| `name` | string | yes | The new name. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `scene.set_follow_actions`

**Set Scene Follow Actions**. Permission: `edit`. Contexts: `session`.

Changes a scene's follow actions, as the Scene View does: what the scene does after it was launched, over the scenes as a clip's do over its track's slots. `enabled` is the Follow Action switch; `action_a` and `action_b` are one of `no_action`, `stop`, `play_again`, `previous`, `next`, `first`, `last`, `any`, `other` and `jump`; `chance_a` is action A's chance in whole percent, 0 to 100, and action B has the rest; `jump_a` and `jump_b` are the slot (scene) numbers Jump goes to, 1 up to the number of scenes, and 0 for none, where Jump stops the scene; `linked` is Longest (on by default): the follow time is the multiplier times the scene's longest clip; off: `time`; `multiplier` is the Linked multiplier, a whole number from 1; and `time` is the Unlinked follow time in ticks, from a sixteenth (a bar is 2822400 ticks in 4/4). Fields left out stay as they are, and a number past its limit is held at the limit. One undo step. The defaults are off, A Next, B No Action, 100 %, Linked, 1x, one bar. While the song plays the action runs when the follow time has passed after the scene started, and the global switch (`session.set_follow_actions_enabled`) must be on.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `scene` | [`SceneId`](Command-reference-types#sceneid) | yes | The scene. |
| `action_a` | [`FollowAction`](Command-reference-types#followaction) or null | no | Action A. |
| `action_b` | [`FollowAction`](Command-reference-types#followaction) or null | no | Action B. |
| `chance_a` | integer or null | no | The chance of action A in whole percent, 0 to 100; B has the rest. |
| `enabled` | boolean or null | no | The Follow Action switch. |
| `jump_a` | integer or null | no | The slot (scene) number action A's Jump goes to: 1 up to the number of scenes, and 0 for none. |
| `jump_b` | integer or null | no | The slot (scene) number action B's Jump goes to. |
| `linked` | boolean or null | no | Linked (on a scene, Longest) or Unlinked. |
| `multiplier` | integer or null | no | The Linked multiplier, a whole number from 1. |
| `time` | [`Ticks`](Command-reference-types#ticks) or null | no | The Unlinked follow time in ticks, from a sixteenth. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `scene.set_tempo`

**Set Scene Tempo**. Permission: `edit`. Contexts: `session`.

Gives a scene a tempo, from 20 to 999 BPM, that launching the scene sets for the set, as the Tempo field in the Main column and the Scene View does. `tempo` left out or null switches the scene's tempo off, as double-clicking the field or Return to Default does, so launching it leaves the set's tempo as it is. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `scene` | [`SceneId`](Command-reference-types#sceneid) | yes | The scene. |
| `tempo` | [`Bpm`](Command-reference-types#bpm) or null | no | The tempo, or `None` for none of its own. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `scene.set_time_signature`

**Set Scene Time Signature**. Permission: `edit`. Contexts: `session`.

Gives a scene a time signature that launching the scene sets for the set, as the Signature field in the Main column and the Scene View does: a numerator from 1 to 99 over a denominator of 1, 2, 4, 8, or 16. `signature` left out or null switches the scene's signature off, so launching it leaves the set's signature as it is. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `scene` | [`SceneId`](Command-reference-types#sceneid) | yes | The scene. |
| `signature` | [`TimeSignature`](Command-reference-types#timesignature) or null | no | The signature, or `None` for none of its own. |

Result: [`ChangeSet`](Command-reference-types#changeset).

### Area `search`

#### `search.close`

**Close Search**. Permission: `read`. Contexts: `global`, `text-field`.

Closes the search field, removes the track outlines and shows every track again. Changes nothing in the set.

Default keys: none.

Arguments: none (send `{}`).

Result: [`SearchState`](#searchstate).

#### `search.commands`

**Find Commands**. Permission: `read`. Contexts: `global`.

The rows the Commands scope lists for `text`, in the order it lists them: every command a menu item, a context-menu item or a shortcut runs, once, with the arguments that item fixes, its label, the menu or context it belongs to, the keys bound to it now and whether it can run now. A word matches when it starts a word of the label or the menu, or appears in the command's description; rows that can't run now come last. Works with the field closed, and runs nothing: run a row by running its `command` with its `args`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `text` | string | yes | What was typed. |

Result: [`CommandRows`](Command-reference-types#commandrows).

#### `search.next`

**Search Next**. Permission: `read`. Contexts: `global`, `text-field`.

In the Tracks scope, selects the next matching track after the selected one in display order (the first when none is selected, wrapping from the last), as clicking its title bar would, and scrolls the view in front to it, unfolding any group that holds it: Return in the field. In the Commands scope, moves the highlight down a row, wrapping. Changes nothing in the set.

Default keys: none.

Arguments: none (send `{}`).

Result: [`SearchState`](#searchstate).

#### `search.open`

**Search Commands**. Permission: `read`. Contexts: `global`, `text-field`.

Opens the search field over the main view with the text empty, on the Commands scope (`commands`: the commands a menu item, a context-menu item or a shortcut runs) or the Tracks scope (`tracks`: tracks found by their name or by the name of a device on them). Help > Search Commands... and Cmd-Shift-P (Ctrl-Shift-P) open the first; Navigate > Find Track and Cmd-Shift-O (Ctrl-Shift-O) the second. With the field open it switches the scope and keeps the text. The field is view state: it isn't saved in the set and it isn't an undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-MENU-007 | `Cmd+Shift+P` | `Ctrl+Shift+P` | `global` | Open the command search | fixes `scope` = `"commands"` |
| S-FOCUS-015 | `Cmd+Shift+O` | `Ctrl+Shift+O` | `global` | Open the track search | fixes `scope` = `"tracks"` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `scope` | [`SearchScope`](Command-reference-types#searchscope) | yes | `commands` or `tracks`. |

Result: [`SearchState`](#searchstate).

#### `search.previous`

**Search Previous**. Permission: `read`. Contexts: `global`, `text-field`.

The reverse of `search.next`: in the Tracks scope, selects the previous matching track (Shift-Return in the field); in the Commands scope, moves the highlight up a row, wrapping. Changes nothing in the set.

Default keys: none.

Arguments: none (send `{}`).

Result: [`SearchState`](#searchstate).

#### `search.set_only_matches`

**Show Only Matches**. Permission: `read`. Contexts: `global`, `text-field`.

Switches Show Only Matches in the Tracks scope. While it's on and the text matches a track, the Arrangement's lanes, the Session View's columns and both mixers show only the matching tracks, the groups that hold them unfolded, and Main. The other tracks play, record and take edits as before. It's view state that ends with the search: it is off each time the field opens.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean | yes | Whether the setting is on. |

Result: [`SearchState`](#searchstate).

#### `search.set_scope`

**Set Search Scope**. Permission: `read`. Contexts: `global`, `text-field`.

Switches the open search field to the Commands or the Tracks scope and keeps its text. Changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `scope` | [`SearchScope`](Command-reference-types#searchscope) | yes | `commands` or `tracks`. |

Result: [`SearchState`](#searchstate).

#### `search.set_text`

**Type in Search**. Permission: `read`. Contexts: `global`, `text-field`.

Sets the text of the open search field, as typing does. The Commands scope then lists the rows `search.commands` gives for it, with the first highlighted; the Tracks scope outlines the tracks `search.tracks` gives. Changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `text` | string | yes | What was typed. |

Result: [`SearchState`](#searchstate).

#### `search.state`

**Search State**. Permission: `read`. Contexts: `global`.

What the search field shows: whether it is open, its scope, its text, the highlighted row, whether Show Only Matches is on, and the rows it lists, each with its command ID and the arguments it fixes, or its track ID.

Default keys: none.

Arguments: none (send `{}`).

Result: [`SearchState`](#searchstate).

#### `search.tracks`

**Find Tracks**. Permission: `read`. Contexts: `global`.

The tracks the Tracks scope lists for `text`, in display order: those with the text, ignoring case, in their name or in the name or own name of a device on them at any depth, plug-ins included. Each row says whether the track's name matched and which device did. Works with the field closed, and changes nothing.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `text` | string | yes | What was typed. |

Result: [`TrackRows`](Command-reference-types#trackrows).

### Area `session`

#### `session.back_to_arrangement`

**Back to Arrangement**. Permission: `read`. Contexts: `global`.

Returns every track to the Arrangement, as the Back to Arrangement button and F10 do. A Session clip that started has taken its track over from the Arrangement, and stays so after it stops, until this runs. It stops every track's Session clips at once, not on the launch quantisation grid, and drops launches and stops still queued; the Arrangement plays again from the playhead and the transport keeps running. It changes nothing in the set.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-TRANS-009 | `F10` | `F10` | `global` | Return every track to the Arrangement (Back to Arrangement) | runs it |

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `session.back_to_arrangement_track`

**Back to Arrangement (Track)**. Permission: `read`. Contexts: `global`.

Returns one track to the Arrangement, as the button in the track's Arrangement header does: its Session clip stops at once, a launch or a stop still queued on it is dropped, and its Arrangement clips play again from the playhead. Other tracks are not touched, and the transport keeps running. A track nothing took over just keeps playing its Arrangement. It changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |

Result: nothing (`null`).

#### `session.capture_and_insert_scene`

**Capture and Insert Scene**. Permission: `edit`. Contexts: `session`.

Inserts a new scene holding copies of the clips that are playing, each in its own track's slot, as Create > Capture and Insert Scene (Cmd-Shift-I, Ctrl-Shift-I) does, and the playing clips carry on in the copies without a break. The scene goes after the scene launched last, or after the selected scene when none has been launched since the set opened, and its tempo and time signature are set to the ones in force now. With nothing playing it inserts an empty scene with the same tempo and signature, and launches nothing. One undo step. The playing clips are the engine's, so it needs an engine that runs.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SES-009 | `Cmd+Shift+I` | `Ctrl+Shift+I` | `session` | Capture the playing clips into a new scene | runs it |

Arguments: none (send `{}`).

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `session.copy_clip_to_slot`

**Copy Clip to Slot**. Permission: `edit`. Contexts: `session`.

Copies a clip into a track's Session slot at `scene`, as Option-dragging (Ctrl on Windows and Linux) a clip between slots does. The target slot must be empty and the clip's data must match the track. The copy gets its own ID. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The clip to copy. |
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track whose slot it goes in. |
| `scene` | [`SceneId`](Command-reference-types#sceneid) | yes | The scene whose slot it goes in. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `session.create_follow_action_chain`

**Create Follow Action Chain**. Permission: `edit`. Contexts: `session`.

Chains the selected slots' clips, as the clip menu's Create Follow Action Chain (Cmd+Shift+Enter) does, a chain for each track in scene order: every clip gets Follow Action on, A Next at 100 %, B No Action and Linked 1x, so each launches the one after it when it ends. Where the next clip of the selection isn't the next slot, the clip gets A Jump to its slot instead, and the last clip jumps to the first, so the chain loops within the selection. Loop switches don't change. One undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SES-014 | `Cmd+Shift+Enter` | `Ctrl+Shift+Enter` | `session` | Create a follow action chain from the selected clips | runs it |

Arguments: none (send `{}`).

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `session.deactivate`

**Deactivate Clips**. Permission: `edit`. Contexts: `session`.

Switches the selected slots' clips off, or back on when they're all off, as pressing 0 does: a deactivated clip stays in place but doesn't play. One undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SES-018 | `0` | `0` | `session` | Deactivate the selected clip | runs it |

Arguments: none (send `{}`).

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `session.delete`

**Delete in the Session View**. Permission: `destructive`. Contexts: `session`.

Deletes the Session View's selection: the clips in the selected slots, or the selected scenes with the clips in their slots. Destructive, so an agent asks first. One undo step.

Default keys: none.

Arguments: none (send `{}`).

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `session.drop_files`

**Drop Files into a Slot**. Permission: `external`. Contexts: `session`.

Puts audio files dropped from the browser, Finder, or Explorer into the Session slot at `track` and `scene`, as dropping them on a slot does: one after another down that track's scenes, or, with `spread` (Cmd, Ctrl on Windows and Linux, held while dropping), across the tracks at `scene`. Each target slot must be empty. Each file becomes a Session clip of its length, starting at the clip's beginning. One undo step. Reads the files, outside the project, and registers them so the set keeps them. Clip files (`.blclip`) are placed as clips: in an empty slot on a track of their kind, bringing the track's devices when it has no clips and no devices; with no `track` (the Session's drop area), each on a new track of its kind in the scene, named after the file, with its devices; with `spread`, each on a track of its own across the tracks at `scene`. A track of the other kind, a group, return or Main track, and a slot holding a clip take none, and the command is refused.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `paths` | array of string | yes | The files' paths, in the order dropped. |
| `scene` | [`SceneId`](Command-reference-types#sceneid) | yes | The scene whose slot the first one goes in. |
| `spread` | boolean | no | With the command modifier (Cmd, Ctrl on Windows and Linux) held, spread them across the tracks instead of down the scenes. |
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The track whose slot they go in. Left out, the Session's drop area: clip files make a new track of their kind each, in the scene (audio files need a track). |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `session.duplicate_scene`

**Duplicate Scene**. Permission: `edit`. Contexts: `session`.

Copies the selected scene and the clips in its slots into a new scene directly after it, as Edit > Duplicate does. Each copied clip is independent. One undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `scene` | [`SceneId`](Command-reference-types#sceneid) or null | no | The scene; the selected one when left out. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `session.focus`

**Move Focus to the Session View**. Permission: `read`. Contexts: `global`.

Shows the Session View if the Arrangement View is in front, and moves the keyboard focus to it, as Navigate > Session View (Option-1, Alt-1) does, so its shortcuts apply. With the second window open, moves the focus to the window that shows the Session View and brings it to the front, without changing either window's view. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-FOCUS-002 | `Option+1` | `Alt+1` | `global` | Move focus to the Session View | runs it |

Arguments: none (send `{}`).

Result: [`SessionViewState`](Command-reference-types#sessionviewstate).

#### `session.insert_empty_midi_clip`

**Insert Empty MIDI Clip**. Permission: `edit`. Contexts: `session`.

Makes an empty one-bar MIDI clip in an empty MIDI slot, as Insert Empty MIDI Clip (Cmd-Shift-M, Ctrl-Shift-M) and double-clicking an empty MIDI slot do. The slot is the selected one, or the one `track` and `scene` name. The clip is one bar in the time signature in force at its start. One undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SES-007 | `Cmd+Shift+M` | `Ctrl+Shift+M` | `session` | Insert an empty MIDI clip | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `scene` | [`SceneId`](Command-reference-types#sceneid) or null | no | The scene; the selected slot's when left out. |
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The track; the selected slot's when left out. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `session.insert_scene`

**Insert Scene**. Permission: `edit`. Contexts: `session`.

Inserts a new, empty scene at `index` among the scenes, as Create > Insert Scene (Cmd-I, Ctrl-I) does; below the selection when `index` is left out. It holds an empty clip slot in every audio and MIDI track. One undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SES-008 | `Cmd+I` | `Ctrl+I` | `session` | Insert a scene | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `index` | integer or null | no | Where it goes among the scenes, from 0 to the number of scenes; below the selection when left out. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `session.larger_quantization`

**Larger Launch Quantization**. Permission: `read`. Contexts: `session`.

Moves the global launch quantisation one step larger up the Quantization Menu's list: none, 8 bars, 4 bars, 2 bars, 1 bar, 1/2, 1/2T, 1/4, 1/4T, 1/8, 1/8T, 1/16, 1/16T, 1/32. Cmd+2 with the Session View focused, and Options ▸ Larger Launch Quantization. The largest step stays. Saved with the set, and no undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SES-025 | `Cmd+2` | `Ctrl+2` | `session` | Make launch quantisation larger | runs it |

Arguments: none (send `{}`).

Result: [`LaunchSettings`](Command-reference-types#launchsettings).

#### `session.launch`

**Launch Clip**. Permission: `read`. Contexts: `session`.

Launches the clip in a track's Session slot at `scene`, as clicking the slot's launch button does. While the song plays the clip starts on the next line of the global launch quantisation grid, and until then the slot reads `queued`; while it's stopped the transport starts at once from the Arrangement position and the clip starts with it. A clip already playing on that track stops where the new one starts. The clip's launch mode (`clip.set_launch_mode`) says what the press does next: a Trigger, Gate or Repeat clip that already plays restarts on the grid, and a Toggle clip that plays is queued to stop. A Gate or Repeat clip stops when `session.release` follows. The engine publishes the slots' states with the playhead, so the UI can draw them. It changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track whose slot it is. |
| `scene` | [`SceneId`](Command-reference-types#sceneid) | yes | The scene whose slot it is. |

Result: nothing (`null`).

#### `session.launch_scene`

**Launch Scene**. Permission: `read`. Contexts: `session`.

Launches every clip of the scene at `scene`, as clicking the scene's launch button does: all of them start on one line of the launch quantisation grid, as one launch, so a scene's clips play together. While the song is stopped the transport starts at once. It changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `scene` | [`SceneId`](Command-reference-types#sceneid) | yes | The scene. |

Result: nothing (`null`).

#### `session.launch_selected`

**Launch the Selected Clips and Scenes**. Permission: `read`. Contexts: `session`.

Launches every selected slot that holds a clip and every selected scene, as Enter does in the Session View: each runs `session.launch` or `session.launch_scene`, so it waits for the launch quantisation grid while the song plays and starts the transport at once while it's stopped. A selected empty slot is skipped. Select a slot or a scene first. It changes nothing in the set.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SES-001 | `Enter` | `Enter` | `session` | Launch the selected clip, slot or scene | runs it |

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `session.overdub`

**Overdub Slot**. Permission: `external`. Contexts: `session`.

Records the notes an armed MIDI track plays into the MIDI clip that is playing in the slot (`track`, `scene`), a loop pass at a time: each pass adds its notes to the clip and is one undo step. A clip that does not loop overdubs until it ends. Launch the clip first; audio clips are never overdubbed. Ends like any recording: `session.stop_recording`, or `session.record` again, which pauses the overdub while the clip plays on. Recording captures input devices, so the person is asked first.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track whose slot it is. |
| `scene` | [`SceneId`](Command-reference-types#sceneid) | yes | The scene whose slot it is. |

Result: [`RecordingStarted`](Command-reference-types#recordingstarted).

#### `session.record`

**Record to Session**. Permission: `external`. Contexts: `global`, `session`.

The Session Record button (Playback ▸ Record to Session, Cmd+Shift+F9; Ctrl+Shift+F9 on Windows and Linux). Records every armed track into the Session View: a MIDI track whose clip is playing overdubs it, one note pass at a time; any other armed track records a new clip into the selected scene's slot if it is empty, else into the next empty slot below it on that track, and a scene is inserted at the end when there is none. The recording starts on the next line of the launch quantisation grid while the song plays, and from the playhead, after any count-in, while it is stopped, which starts the transport. The clip exists from the start and grows as it records. While a recording is under way the command ends it instead, as pressing the button again does: the new clips play on as loops from the next grid line. Audio goes to the project's Samples/Recorded/; the set must have been saved. Recording captures input devices, including a microphone, so the person is asked first. To end a recording without asking, run `session.stop_recording`.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SES-012 | `Cmd+Shift+F9` | `Ctrl+Shift+F9` | `session` | Record into the Session View | runs it |
| S-TRANS-008 | `Cmd+Shift+F9` | `Ctrl+Shift+F9` | `global` | Record into the Session View | runs it |

Arguments: none (send `{}`).

Result: [`RecordingStarted`](Command-reference-types#recordingstarted).

#### `session.record_slot`

**Record into Slot**. Permission: `external`. Contexts: `session`.

The Clip Record button in an empty slot of an armed track: records a new clip into that slot (`track`, `scene`), starting on the next grid line, or from the playhead with the transport stopped. The track must be armed and the slot empty: a slot with a clip has a launch button instead, which `session.launch` presses. The clip exists from the start and grows as it records; `session.launch` on the recording slot, or `session.stop_recording`, ends the recording and loops the clip, and `session.stop_track` ends it without looping. Audio goes to the project's Samples/Recorded/. Recording captures input devices, including a microphone, so the person is asked first.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track whose slot it is. |
| `scene` | [`SceneId`](Command-reference-types#sceneid) | yes | The scene whose slot it is. |

Result: [`RecordingStarted`](Command-reference-types#recordingstarted).

#### `session.release`

**Release Clip Launch Button**. Permission: `read`. Contexts: `session`.

Ends the press that `session.launch` began on the slot at `track` and `scene`, as letting go of the slot's launch button does. A clip in Gate mode stops on the next line of its launch quantisation grid, or at once with quantisation off, and a Repeat clip stops the same way after the quantum it is playing; a release never cancels a launch still queued, so the clip plays one quantum before it stops. A Trigger or Toggle clip ignores the release, and so does a slot that isn't playing. The clip's mode is read at the release. It changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track whose slot it is. |
| `scene` | [`SceneId`](Command-reference-types#sceneid) | yes | The scene whose slot it is. |

Result: nothing (`null`).

#### `session.scroll`

**Scroll the Session View**. Permission: `read`. Contexts: `session`.

Scrolls the Session View's scenes by `y` points (positive towards later scenes), as the wheel over the grid does. The returns and Main stay pinned. It can't scroll before the first scene or past the last. Changes only the view.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `y` | number | no | Points to scroll the scenes down: positive towards later scenes. |

Result: [`SessionViewState`](Command-reference-types#sessionviewstate).

#### `session.select`

**Select in the Session View**. Permission: `read`. Contexts: `session`.

Selects a slot, a scene, or a track's title bar, as clicking the grid does. `track` and `scene` together name a slot, `scene` alone a scene, and `track` alone a title bar. `mode` is `replace` for a plain click, `add` for Cmd-click (Ctrl on Windows and Linux), which adds the item or removes it when it's already selected, and `range` for Shift-click, which selects from the last item clicked to this one. Changes only the view.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `mode` | [`SessionSelectMode`](Command-reference-types#sessionselectmode) | no | How the click changes the selection. |
| `scene` | [`SceneId`](Command-reference-types#sceneid) or null | no | The scene, for a slot or a scene. |
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The track, for a slot or a title bar. |

Result: [`SessionViewState`](Command-reference-types#sessionviewstate).

#### `session.select_all`

**Select All Slots**. Permission: `read`. Contexts: `session`.

Selects every clip slot in the Session View, as Edit > Select All (Cmd-A, Ctrl-A) does in it. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SES-003 | `Cmd+A` | `Ctrl+A` | `session` | Select all clips and slots | runs it |

Arguments: none (send `{}`).

Result: [`SessionViewState`](Command-reference-types#sessionviewstate).

#### `session.select_edge`

**Select the Scene's First or Last Track**. Permission: `read`. Contexts: `session`.

Selects the first (Home) or last (End) track of the current scene, as Home and End do in the Session View. On the last track, End selects the scene itself. Changes only the view.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SES-020 | `Home`, `Fn+Left` | `Home` | `session` | Jump to the first track of the current scene | fixes `edge` = `"first"` |
| S-SES-021 | `End`, `Fn+Right` | `End` | `session` | Jump to the last track of the current scene | fixes `edge` = `"last"` |
| S-SES-022 | `End`, `Fn+Right` | `End` | `session` | From the last track, jump to the current scene | fixes `edge` = `"last"` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `edge` | [`SelectEdge`](Command-reference-types#selectedge) | no | Which edge to select. |

Result: [`SessionViewState`](Command-reference-types#sessionviewstate).

#### `session.set_follow_actions_enabled`

**Enable Follow Actions Globally**. Permission: `read`. Contexts: `session`.

Turns every clip's and scene's follow actions on or off (`enabled`; left out, the switch goes to the other state), as the Enable Follow Actions Globally switch in Main's status row does. Off, no follow action runs, whatever a clip's or scene's own Follow Action switch says; a clip that started while it was off follows nothing until it starts again. On by default. Saved with the set beside the launch quantisation, and no undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean or null | no | Whether follow actions run; left out, the switch goes to the other state. |

Result: [`LaunchSettings`](Command-reference-types#launchsettings).

#### `session.set_quantization`

**Set Global Launch Quantization**. Permission: `read`. Contexts: `global`.

Sets the global launch quantisation: the grid line a clip or a scene launch, or a stop, waits for while the song plays (`quantization`: `none`, a bar count like `2_bars`, or a note value from `half` to `thirty_second`, with `_triplet` forms). The Control Bar's Quantization Menu shows it, and Cmd+6 to Cmd+9 and Cmd+0 (Ctrl+6 to Ctrl+9 and Ctrl+0 on Windows and Linux) set the common ones. It's saved with the set beside the song and changing it is no undo step. A launch or a stop already queued keeps the frame it was queued for.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-GQ-001 | `Cmd+6` | `Ctrl+6` | `global` | Set global launch quantisation to a sixteenth note | fixes `quantization` = `"sixteenth"` |
| S-GQ-002 | `Cmd+7` | `Ctrl+7` | `global` | Set global launch quantisation to an eighth note | fixes `quantization` = `"eighth"` |
| S-GQ-003 | `Cmd+8` | `Ctrl+8` | `global` | Set global launch quantisation to a quarter note | fixes `quantization` = `"quarter"` |
| S-GQ-004 | `Cmd+9` | `Ctrl+9` | `global` | Set global launch quantisation to one bar | fixes `quantization` = `"1_bar"` |
| S-GQ-005 | `Cmd+0` | `Ctrl+0` | `global` | Turn global launch quantisation off | fixes `quantization` = `"none"` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `quantization` | [`LaunchQuantization`](Command-reference-types#launchquantization) | yes | The step launches and stops wait for. |

Result: [`LaunchSettings`](Command-reference-types#launchsettings).

#### `session.set_quantization_enabled`

**Launch Quantization Enabled**. Permission: `read`. Contexts: `session`.

Turns quantised launching on or off (`enabled`; left out, the switch goes to the other state): off, a launch or a stop takes effect at once whatever the quantisation says. Cmd+4 with the Session View focused, and Options ▸ Launch Quantization Enabled, which shows a check mark while it's on. Saved with the set, and no undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SES-027 | `Cmd+4` | `Ctrl+4` | `session` | Turn launch quantisation on or off | toggles `enabled` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean or null | no | Whether launches and stops are quantised; left out, the switch goes to the other state. |

Result: [`LaunchSettings`](Command-reference-types#launchsettings).

#### `session.smaller_quantization`

**Smaller Launch Quantization**. Permission: `read`. Contexts: `session`.

Moves the global launch quantisation one step smaller down the Quantization Menu's list: none, 8 bars, 4 bars, 2 bars, 1 bar, 1/2, 1/2T, 1/4, 1/4T, 1/8, 1/8T, 1/16, 1/16T, 1/32. Cmd+1 with the Session View focused, and Options ▸ Smaller Launch Quantization. The smallest step stays. Saved with the set, and no undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SES-024 | `Cmd+1` | `Ctrl+1` | `session` | Make launch quantisation smaller | runs it |

Arguments: none (send `{}`).

Result: [`LaunchSettings`](Command-reference-types#launchsettings).

#### `session.state`

**Session View State**. Permission: `read`. Contexts: `global`.

Reports what the Session View grid has selected: the slots, the scenes (their launch buttons or names), and the track title bars, and how far the scenes are scrolled. Changes nothing.

Default keys: none.

Arguments: none (send `{}`).

Result: [`SessionViewState`](Command-reference-types#sessionviewstate).

#### `session.stop_all`

**Stop All Clips**. Permission: `read`. Contexts: `session`.

Stops every track's playing clip, as Stop All Clips at the Main column's left does: all of them stop on the next line of the launch quantisation grid, as one stop. Launches still queued are dropped, and the transport keeps playing. It changes nothing in the set.

Default keys: none.

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `session.stop_recording`

**Stop Session Recording**. Permission: `read`. Contexts: `global`, `session`.

Ends the Session recording on the next grid line, without asking the person: the new clips it made play on as loops from there, and an overdubbed clip plays on as it was. A clip that is still being recorded is a clip of the length so far, even when nothing was played. Does nothing when no Session recording is under way.

Default keys: none.

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `session.stop_selected`

**Stop the Selected Tracks' Clips**. Permission: `read`. Contexts: `session`.

Stops the clip of every track that has a selected slot in the Session View, as Cmd+Enter (Ctrl+Enter on Windows and Linux) does: each stops on the next line of the launch quantisation grid, and launches still queued on those tracks are dropped. The transport keeps playing, and nothing in the set changes. Select a slot first.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SES-006 | `Cmd+Enter` | `Ctrl+Enter` | `session` | Stop the clips in the tracks that have a selected slot | runs it |

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `session.stop_track`

**Stop Track**. Permission: `read`. Contexts: `session`.

Stops the clip the track plays, as the track's stop button in the status row does: it stops on the next line of the launch quantisation grid, and until then the slot reads `queued to stop`. A launch still queued on the track is dropped, and the transport keeps playing. It changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |

Result: nothing (`null`).

#### `session.toggle_follow_actions`

**Toggle Follow Actions**. Permission: `edit`. Contexts: `session`.

Switches the Follow Action switch of the selected slots' clips on, or off when they are all on already, as Shift+Enter does: with some on and some off, they all go on. One undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SES-013 | `Shift+Enter` | `Shift+Enter` | `session` | Turn follow actions on or off for the selected clips | runs it |

Arguments: none (send `{}`).

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `session.triplet_quantization`

**Triplet Launch Quantization**. Permission: `read`. Contexts: `session`.

Makes the global launch quantisation the triplet of its note value, or the plain value again: 1/2 and 1/2T, 1/4 and 1/4T, 1/8 and 1/8T, 1/16 and 1/16T. `none` and the bar counts have no triplet, so it changes nothing while one of them is set. Cmd+3 with the Session View focused, and Options ▸ Triplet Launch Quantization. Saved with the set, and no undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SES-026 | `Cmd+3` | `Ctrl+3` | `session` | Toggle triplet launch quantisation | runs it |

Arguments: none (send `{}`).

Result: [`LaunchSettings`](Command-reference-types#launchsettings).

### Area `set`

#### `set.backups`

**Beatlayer Set Backups**. Permission: `read`. Contexts: `global`.

The open set's backups, in the project folder's `Backup` folder, newest first, each with the time it was made in local time. The list is empty when the set has no backups.

Default keys: none.

Arguments: none (send `{}`).

Result: [`Backups`](Command-reference-types#backups).

#### `set.collect_all_and_save`

**Collect All and Save**. Permission: `external`. Contexts: `global`.

Copies the files the open set uses that live outside its project folder into the project's `Samples/Imported` folder, re-points the set's media table at the copies, and saves the set, as File ▸ Collect All and Save does in Live, so the set no longer depends on files elsewhere. `groups` chooses which places to collect from: "other-project", "user-library" and "elsewhere"; all of them when none are given. Fails if the set has never been saved; use `set.save_as` to give it a project folder first. The result's `files` is how many files were copied.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `groups` | array of [`ExternalGroup`](Command-reference-types#externalgroup) | no | The groups to collect from: "other-project", "user-library" or "elsewhere". All of them when none are given. |
| `project` | string or null | no | The project folder to collect for, when it isn't the open set's: every set in it is rewritten, each keeping the version it replaces in its project's `Backup` folder (R16). |

Result: [`FileReport`](Command-reference-types#filereport).

#### `set.discard_changes`

**Don't Save**. Permission: `destructive`. Contexts: `global`.

Throws away the open set's unsaved changes, as choosing Don't Save when asked to save does: the set goes back to how it was when it was last opened or saved (a set never saved goes back to the factory default set), and its undo history is cleared. The changes can't be brought back. Nothing on disk changes. Does nothing if there are no unsaved changes.

Default keys: none.

Arguments: none (send `{}`).

Result: [`SetResult`](Command-reference-types#setresult).

#### `set.discard_recovery`

**Discard Recovery**. Permission: `destructive`. Contexts: `global`.

Declines to recover a set that `set.list_recoverable` lists, the one with `id` or the newest: its unsaved edits are removed from beside the set, so it isn't offered again, and a copy of its journal is kept in the recovery folder's Discarded folder for seven days. Its set file is untouched.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string or null | no | The recoverable set's `id`, as `set.list_recoverable` gives it. Leave it out for the newest. |

Result: [`DiscardedRecovery`](Command-reference-types#discardedrecovery).

#### `set.import_dawproject`

**Import DAWproject File**. Permission: `external`. Contexts: `global`.

Reads the DAWproject file at `path` and opens what it holds as a new set, in place of the open one, as opening a set does: it is refused while the open set has unsaved changes. The new set starts empty and holds what the file carries: its tracks, groups, returns and their mixer and routing, its clips with their notes, media, warping and loops, its scenes and slots, its tempo and time signature. It is unsaved, and its name is the file's name without `.dawproject` until it is first saved. The result's `report` says what the import left out or changed, and `set.import_report` gives that report again while the set the import made is open. Reads a file outside the project.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | The DAWproject file to read, absolute or relative to the app's working directory. |

Result: [`ImportDawProjectResult`](Command-reference-types#importdawprojectresult).

#### `set.import_report`

**DAWproject Import Report**. Permission: `read`. Contexts: `global`.

Reports what the last DAWproject import left out or changed: each thing, where it was, how many there were, and what Beatlayer did, and the application and version the file says made it. It gives the report again while the set the import made is open, and nothing after another set opens. Changes nothing.

Default keys: none.

Arguments: none (send `{}`).

Result: [`ImportReport`](Command-reference-types#importreport).

#### `set.later_recovery`

**Later Recovery**. Permission: `read`. Contexts: `global`.

Closes the recovery prompt the app shows at launch, leaving every set it listed to be offered again at the next launch: nothing is recovered and nothing is thrown away. The prompt's Later button runs it, and Esc does the same. Changes nothing in the set.

Default keys: none.

Arguments: none (send `{}`).

Result: [`RecoveryPrompt`](Command-reference-types#recoveryprompt).

#### `set.list_recoverable`

**List Recoverable Sets**. Permission: `read`. Contexts: `global`.

Lists the sets that Beatlayer, here or in an earlier run, stopped without closing (a crash, a forced quit, a power cut) while they had unsaved edits. Each has an `id` for `set.recover` or `set.discard_recovery`, its file (null if it had never been saved), how many edits followed its last save, and when the last was made. Sets open in another running instance aren't listed. Changes nothing.

Default keys: none.

Arguments: none (send `{}`).

Result: [`RecoverableSets`](Command-reference-types#recoverablesets).

#### `set.new`

**New Beatlayer Set**. Permission: `destructive`. Contexts: `global`.

Replaces the open set with the factory default set: four tracks (two MIDI, two audio) and two return tracks, shown in the Arrangement View. Unsaved changes to the open set are lost, and its undo history is cleared, so save first if they matter.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-FILE-001 | `Cmd+N` | `Ctrl+N` | `global` | Create a new set | runs it |

Arguments: none (send `{}`).

Result: [`SetResult`](Command-reference-types#setresult).

#### `set.open`

**Open Beatlayer Set...**. Permission: `external`. Contexts: `global`.

Opens the set file at `path` (or the only set in the project folder at `path`), replacing the open set and clearing its undo history. It refuses while the open set has unsaved changes: save them first with `set.save` or `set.save_as`, or throw them away with `set.discard_changes`, so losing work is always its own step. A person choosing the menu item or pressing the shortcut is asked whether to save, then picks the file in a dialog.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-FILE-002 | `Cmd+O` | `Ctrl+O` | `global` | Open a set | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | The set file's path, absolute or relative to the app's working directory. |

Result: [`SetResult`](Command-reference-types#setresult).

#### `set.open_backup`

**Open Beatlayer Set Backup**. Permission: `external`. Contexts: `global`.

Opens the backup at `path` as the set itself, as File ▸ Open Beatlayer Set Backups does: the set keeps its own file and name, its song is the backup's, and it opens unsaved with an empty undo history, so `set.save` makes the backup the set's current version. Refuses while the set has unsaved changes, as `set.open` does.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | The backup to open, by its path. |

Result: [`SetResult`](Command-reference-types#setresult).

#### `set.recover`

**Recover Set**. Permission: `destructive`. Contexts: `global`.

Opens a set that `set.list_recoverable` lists, the one with `id` or the newest, exactly as it was after its last journalled edit. It replaces the open set, whose undo history is cleared; if the open set had unsaved edits they're kept for recovery in turn. The recovered set is unsaved: use `set.save` to keep it in its file, or `set.save_as`. Use it when the user wants back the work a crash interrupted.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string or null | no | The recoverable set's `id`, as `set.list_recoverable` gives it. Leave it out for the newest. |

Result: [`RecoveredSet`](Command-reference-types#recoveredset).

#### `set.relink_missing`

**Relink Missing Files**. Permission: `external`. Contexts: `global`.

Searches for the files the open set uses that are missing or changed, and relinks each one to the file found with the same content, as Live's automatic search does. The search covers the set's project folder, the User Library, the folders the files were last in, and any `folders` given, each with its subfolders; `project` and `library` switch the first two off, and `folder` names the folder the Automatic Search's Search Folder chooses. A file with one candidate is relinked to it; a file with several keeps its row, and the candidates are in the result's `candidates`, so the person chooses. The result's `files` is how many files were relinked. It also runs by itself when a set is opened.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `folder` | string or null | no | The folder the Automatic Search's Search Folder names. |
| `folders` | array of string | no | Folders to search, each with its subfolders, absolute or relative to the app's working directory. May be empty. |
| `library` | boolean or null | no | Whether the User Library is searched. On unless asked otherwise. |
| `project` | boolean or null | no | Whether the set's project folder is searched. On unless asked otherwise. |

Result: [`FileReport`](Command-reference-types#filereport).

#### `set.restore`

**Restore**. Permission: `destructive`. Contexts: `global`.

Replaces the whole song with the one a row of `set.save_history` holds, as one undo step named `Restore Save Point` or `Restore Saved Version` that undo takes back. The set keeps its file and name, and the transport keeps playing. With Save Continuously on the restore is a new save point; every row stays listed. A row that can't be read changes nothing. Read the result back with the query tool's `song` (`undo.next_undo`).

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes | The row's `id`, as `set.save_history` gives it. |

Result: [`Restored`](Command-reference-types#restored).

#### `set.save`

**Save Beatlayer Set**. Permission: `destructive`. Contexts: `global`.

Saves the set to its file, replacing the file's previous contents, which are kept in the `Backup` folder of the set's project folder (the last 10 saves). Fails if the set has never been saved; use `set.save_as` to give it a file and a project folder first.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-FILE-003 | `Cmd+S` | `Ctrl+S` | `global` | Save the set | runs it |

Arguments: none (send `{}`).

Result: [`SetResult`](Command-reference-types#setresult).

#### `set.save_as`

**Save Beatlayer Set As...**. Permission: `external`. Contexts: `global`.

Saves the set under a new name or in a new place, always inside a project folder, and that file becomes the set's. `path` gives a folder and the set's name, such as `/Music/Tango.blset` (`.blset` is added if it's missing). If the folder is a project folder, one that already holds a `.blset` set, the set joins that project as `<name>.blset` there; a set of that name there is replaced, and the replaced version kept in that project's `Backup` folder. Otherwise a new project folder, `<name> Project`, is made in the folder (or `<name> Project 2` and so on if that name is taken, so nothing is overwritten), and the set is saved inside it, as `/Music/Tango Project/Tango.blset`. The result's `path` is where the set was saved. Moving to another project folder keeps the set using the same media files. A person choosing the menu item or pressing the shortcut picks the path in a dialog that opens in the set's project folder.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-FILE-004 | `Cmd+Shift+S` | `Ctrl+Shift+S` | `global` | Save the set under a new name | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | A folder and the set's name, as a set file's path such as `/Music/Tango.blset`, absolute or relative to the app's working directory. The set goes in that folder if it's a project folder (it holds a set already), and otherwise in a new `<name> Project` folder inside it; the result says where. |

Result: [`SetResult`](Command-reference-types#setresult).

#### `set.save_as_default`

**Save Beatlayer Set As Default Set...**. Permission: `destructive`. Contexts: `global`.

Saves the open set as the default set, which every new set starts from, as File ▸ Save Beatlayer Set As Default Set does in Live. `path` names the default set's file; left out it goes in the User Library's `Templates` folder, or beside the app's preferences when there is no User Library. The open set itself doesn't change and keeps its own file. The result's `path` is the default set's file.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string or null | no | The file to save the default set as, absolute or relative to the app's working directory. Left out, it goes in the User Library's `Templates` folder, or beside the app's preferences when there is no User Library. `.blset` is added if it's missing. |

Result: [`SetResult`](Command-reference-types#setresult).

#### `set.save_as_template`

**Save Beatlayer Set As Template...**. Permission: `destructive`. Contexts: `global`.

Saves the open set as a template in the User Library's `Templates` folder, making that folder if it isn't there, as File ▸ Save Beatlayer Set As Template does in Live. `name` names the template; left out it takes the open set's name. The open set itself doesn't change and keeps its own file. The result's `path` is the template's file.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string or null | no | The template's name, without the `.blset` extension; left out uses the open set's name. |

Result: [`SetResult`](Command-reference-types#setresult).

#### `set.save_copy`

**Save a Copy...**. Permission: `external`. Contexts: `global`.

Saves a copy of the open set at `path`, as File ▸ Save a Copy... does: in the folder when it is a project folder, otherwise in a new "<name> Project" folder. The copy names the same media files. The open set keeps its file, its name, its undo history and whether it has unsaved changes.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | Where to save the copy, as a save dialog gives it: a folder and the set's name, such as `/Music/Tango.blset`. |

Result: [`SavedCopy`](Command-reference-types#savedcopy).

#### `set.save_history`

**Save History**. Permission: `read`. Contexts: `global`.

Lists the open set's save history, newest first: the save points Save Continuously kept since the last save (none while it is off), then the set as last saved, then its backups. Each row has an `id` for `set.restore`, its kind (`save_point`, `saved` or `backup`), its time in UTC and its label, which is the edit's name for a save point. A set never saved has no rows. Changes nothing.

Default keys: none.

Arguments: none (send `{}`).

Result: [`SaveHistory`](Command-reference-types#savehistory).

### Area `settings`

#### `settings.next_page`

**Next Settings Page**. Permission: `read`. Contexts: `settings`.

Shows the next page of the Settings window, wrapping from the last to the first. Changes no setting.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SET-005 | `Option+Tab` | `Ctrl+Tab` | `settings` | Show the next settings page | runs it |

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `settings.previous_page`

**Previous Settings Page**. Permission: `read`. Contexts: `settings`.

Shows the previous page of the Settings window, wrapping from the first to the last. Changes no setting.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SET-006 | `Option+Shift+Tab` | `Ctrl+Shift+Tab` | `settings` | Show the previous settings page | runs it |

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `settings.set_appearance`

**Appearance**. Permission: `edit`. Contexts: `settings`.

Draws the theme in its light or dark colours, or follows the operating system's mode while Beatlayer runs (`follow-system`); a new install draws dark. Kept for the next start; changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `appearance` | [`Appearance`](Command-reference-types#appearance) | yes | `light`, `dark` or `follow-system`. |

Result: nothing (`null`).

#### `settings.set_auto_hide_plug_in_windows`

**Auto-Hide Plug-In Windows**. Permission: `edit`. Contexts: `settings`.

Switches Auto-Hide Plug-In Windows, on the Settings window's Plug-Ins page; it's on in a new install, as Live's is. While it's on, a floating device's window or a plug-in's editor window hides while another track is selected and comes back when its own track is selected again, as Live's plug-in windows do. A hidden window's device still floats, and a hidden editor stays open: hiding isn't docking or closing, isn't an undo step, and the set saves the device as floating. `device.windows` and `plugin.info` say which windows show. The setting is kept for the next start, and isn't part of the set. The result's `on` is the setting afterwards.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean | yes | Whether the setting is on. |

Result: [`SwitchResult`](Command-reference-types#switchresult).

#### `settings.set_auto_warp_long_samples`

**Auto-Warp Long Samples**. Permission: `edit`. Contexts: `settings`.

Switches Auto-Warp Long Samples on the Settings window's Record, Warp & Launch page; it's on in a new install, as Live's is. While it's on, a new audio clip of a long sample, one of 60 seconds or more, is warped with a warp marker on the first beat of every bar its analysis finds, and its 1.1.1 on the first beat; off, it is left unwarped. Clips already in the set keep their settings. The setting is kept for the next start, and isn't part of the set or an undo step. The result's `on` is the setting afterwards.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean | yes | Whether the setting is on. |

Result: [`SwitchResult`](Command-reference-types#switchresult).

#### `settings.set_automation_record_mode`

**Automation Record Mode**. Permission: `edit`. Contexts: `settings`.

Chooses the mode an Arrangement recording writes control moves in, the one the Control Bar's Automation Arm button's context menu chooses: `touch` (the default, Live's) writes a control's values while it is held, `latch` holds the last value a control was moved to until the recording stops, and `write` writes a moved control's envelope from where the recording started. A Session recording is unaffected. The mode is kept for the next start, and isn't part of the set or an undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `mode` | [`AutomationRecordMode`](Command-reference-types#automationrecordmode) | yes | `touch`, `latch` or `write`. |

Result: nothing (`null`).

#### `settings.set_brightness`

**Brightness**. Permission: `edit`. Contexts: `settings`.

Adds points of lightness to every background colour, from -50 to 50; 0 is the default. Chromatic colours and the track palette don't change. Kept for the next start; changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `value` | integer from -50 to 50 | yes | Points of lightness added to the backgrounds, from -50 to 50. |

Result: nothing (`null`).

#### `settings.set_collect_files_on_export`

**Collect Files on Export**. Permission: `edit`. Contexts: `settings`.

Chooses Collect Files on Export on the Settings window's Library page: what happens to the audio files a clip or a set uses when it is saved to the browser as a clip file or a set. `always` (a new install's choice) copies every such file that isn't already in the saved file's project into its `Samples/Imported` folder; `never` copies none, and the saved file names each file where it is; `ask` asks first, with Copy, Don't Copy and Cancel, and the commands that save to the browser refuse to run under it without their `copy` argument, so an agent asks the person first. Collect All and Save and device presets don't follow it. The setting is kept for the next start, and isn't part of the set or an undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `mode` | [`CollectFiles`](Command-reference-types#collectfiles) | yes | `always`, `never` or `ask`. |

Result: nothing (`null`).

#### `settings.set_color_hue`

**Color Hue**. Permission: `edit`. Contexts: `settings`.

Turns the hue of the interface's chromatic colours by this many degrees, from -180 to 180 in steps of 5; 0 is the default. Backgrounds and the track palette don't change. Kept for the next start; changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `degrees` | integer from -180 to 180 | yes | Degrees the interface's colours are turned, from -180 to 180. |

Result: nothing (`null`).

#### `settings.set_color_intensity`

**Color Intensity**. Permission: `edit`. Contexts: `settings`.

Multiplies the chroma of the interface's chromatic colours, from 0 to 200 percent in steps of 5; 100 is the default. Backgrounds and the track palette don't change. Kept for the next start; changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `percent` | integer from 0 to 200 | yes | A whole percentage from 0 to 200, in steps of 5. |

Result: nothing (`null`).

#### `settings.set_continuous_save`

**Save Continuously**. Permission: `edit`. Contexts: `settings`.

Turns Save Continuously on or off (it starts off). When on, every finished edit of a set that has a file is saved within a second, so reopening the set shows it without asking, and each edit is a save point in the set's history since its last normal save. Turning it on saves the open set's unsaved edits that way. When off, edits are still journalled for crash recovery, and only Save keeps them. Save still writes the set file either way.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean | yes | Whether Save Continuously is on. |

Result: [`ContinuousSave`](Command-reference-types#continuoussave).

#### `settings.set_create_fades_on_clip_edges`

**Create Fades on Clip Edges**. Permission: `edit`. Contexts: `settings`.

Switches Create Fades on Clip Edges, on the Settings window's Record, Warp & Launch page; it's on in a new install, as Live's is. While it's on, each audio clip added to the Arrangement from now on gets fades of 4 ms (0.004 s) at both edges, so a clip that starts or ends mid-waveform doesn't click; clips already in the set keep their fades, which `clip.set_fades` changes. The setting is kept for the next start, and isn't part of the set or an undo step. The result's `on` is the setting afterwards.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean | yes | Whether the setting is on. |

Result: [`SwitchResult`](Command-reference-types#switchresult).

#### `settings.set_default_launch_mode`

**Default Launch Mode**. Permission: `edit`. Contexts: `settings`.

Chooses Default Launch Mode on the Settings window's Record, Warp & Launch page: the launch mode (`trigger`, `gate`, `toggle` or `repeat`) a new Session clip starts with. It's `trigger` in a new install, as Live's is. Clips made so far keep their modes, and launch modes aren't built into clips yet, so for now it only keeps the choice. The setting is kept for the next start, and isn't part of the set or an undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `mode` | [`LaunchMode`](Command-reference-types#launchmode) | yes | The launch mode new clips start with. |

Result: nothing (`null`).

#### `settings.set_default_launch_quantization`

**Default Launch Quantization**. Permission: `edit`. Contexts: `settings`.

Chooses Default Launch Quantization on the Settings window's Record, Warp & Launch page: the launch quantisation a new Session clip starts with, one of the global quantisation's steps (see `clip.set_launch_quantization`), or `null` to follow the global quantisation (the default, Live's "Global"). Clips already in the set keep theirs. The setting is kept for the next start, and isn't part of the set or an undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `quantization` | [`LaunchQuantization`](Command-reference-types#launchquantization) or null | no | The quantisation new clips start with; `null` (or nothing) follows the global one, Live's "Global". |

Result: nothing (`null`).

#### `settings.set_default_warp_mode`

**Default Warp Mode**. Permission: `edit`. Contexts: `settings`.

Chooses Default Warp Mode on the Settings window's Record, Warp & Launch page: the warp mode (`beats`, `tones`, `texture`, `re_pitch`, `complex` or `complex_pro`) a new warped clip takes. It's `beats` in a new install, as Live's is. Clips already in the set keep their modes. The setting is kept for the next start, and isn't part of the set or an undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `mode` | [`DefaultWarpMode`](Command-reference-types#defaultwarpmode) | yes | The warp mode a new warped clip takes. |

Result: nothing (`null`).

#### `settings.set_grid_line_intensity`

**Grid Line Intensity**. Permission: `edit`. Contexts: `settings`.

Sets how strong the grid lines of the Arrangement, the Clip View's editors and the automation lanes are, from 0 to 200 percent in steps of 5; 100, the default, draws the theme's grid colour, 0 shows no line. Kept for the next start; changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `percent` | integer from 0 to 200 | yes | A whole percentage from 0 to 200, in steps of 5. |

Result: nothing (`null`).

#### `settings.set_high_contrast`

**High Contrast**. Permission: `edit`. Contexts: `settings`.

Switches High Contrast, off in a new install. On, text stands at a contrast ratio of at least 7:1 against its background, dimmed text at 4.5:1, and separators, outlines and the focus ring at 3:1, whatever the other Theme & Colors settings are. Kept for the next start; changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean | yes | Whether the setting is on. |

Result: nothing (`null`).

#### `settings.set_loop_warp_short_samples`

**Loop/Warp Short Samples**. Permission: `edit`. Contexts: `settings`.

Chooses Loop/Warp Short Samples on the Settings window's Record, Warp & Launch page: what a new audio clip of a short sample, one under 60 seconds, gets when it is dropped from the browser, loaded with Enter or imported. `unwarped_one_shot` leaves Warp and the loop off; `warped_one_shot` warps it as a loop of whole bars, the loop off; `warped_loop` does the same with the loop on; `auto`, what a new install has, makes a warped loop when the file's analysis finds a steady beat that fits 1, 2, 4, 8 or 16 bars, and an unwarped one-shot otherwise. Clips already in the set keep their settings. The setting is kept for the next start, and isn't part of the set or an undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `mode` | [`LoopWarpShortSamples`](Command-reference-types#loopwarpshortsamples) | yes | What a new clip of a short sample gets. |

Result: nothing (`null`).

#### `settings.set_outline_view_in_focus`

**Outline View in Focus**. Permission: `edit`. Contexts: `settings`.

Switches Outline View in Focus, on the Settings window's Display & Input page: while it's on, as it is in a new install (as Live's is), a border is drawn round the part of the main window that has the keyboard focus and an outline round the focused control; while it's off, nothing shows where the focus is. The setting is kept for the next start, and isn't part of the set or an undo step. The result's `on` is the setting afterwards.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean | yes | Whether the setting is on. |

Result: [`SwitchResult`](Command-reference-types#switchresult).

#### `settings.set_record_session_automation_in`

**Record Session Automation in**. Permission: `edit`. Contexts: `settings`.

Chooses Record Session automation in on the Settings window's Record, Warp & Launch page: `armed_tracks` (the default, Live's) records the control moves of a Session recording into the clips of the armed tracks, `all_tracks` into the playing clip of every track. Moves are recorded only while Automation Arm is on (`arrangement.automation_arm`). The setting is kept for the next start, and isn't part of the set or an undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `tracks` | [`SessionAutomationTracks`](Command-reference-types#sessionautomationtracks) | yes | `armed_tracks` or `all_tracks`. |

Result: nothing (`null`).

#### `settings.set_retune_on_tuning_load`

**Retune Set On Loading Tuning Systems**. Permission: `edit`. Contexts: `settings`.

Switches Retune Set On Loading Tuning Systems, the Options menu's item; it's off in a new install. With it off, loading, changing or removing a tuning leaves every note on its key. With it on, `tuning.load` and `tuning.remove` called without `retune` move every note of the MIDI clips on tracks that play the tuning to the key whose new pitch is nearest the pitch it had, and a person who loads or removes a tuning is asked first (Retune, or Cancel to change nothing). The setting is kept for the next start, and isn't part of the set or an undo step. The result's `on` is the setting afterwards.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean | yes | Whether the setting is on. |

Result: [`SwitchResult`](Command-reference-types#switchresult).

#### `settings.set_sample_editor`

**Sample Editor**. Permission: `edit`. Contexts: `settings`.

Chooses the sample editor on the Settings window's File & Folder page: the command the Edit button in the Clip View's Audio Utilities panel opens a clip's file in. `path` is the command: the program, its arguments, and the clip's file as the last one, or `null` for none, when Edit opens the File & Folder page instead. Run by a person from the Browse button without a `path`, it asks for a program. The setting is kept for the next start, and isn't part of the set or an undo step. The result's `path` is the editor in use afterwards.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string or null | no | The editor's command: the program, its arguments, and the clip's file as the last one. `null` for none, when Edit opens the File & Folder page instead. |

Result: [`SampleEditorResult`](Command-reference-types#sampleeditorresult).

#### `settings.set_select_next_scene_on_launch`

**Select Next Scene on Launch**. Permission: `edit`. Contexts: `settings`.

Switches Select Next Scene on Launch on the Settings window's Record, Warp & Launch page; it's on in a new install, as Live's is. While it's on, launching a scene (`session.launch_scene`) selects the scene after it, when there is one. The setting is kept for the next start, and isn't part of the set or an undo step. The result's `on` is the setting afterwards.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean | yes | Whether the setting is on. |

Result: [`SwitchResult`](Command-reference-types#switchresult).

#### `settings.set_select_on_launch`

**Select on Launch**. Permission: `edit`. Contexts: `settings`.

Switches Select on Launch on the Settings window's Record, Warp & Launch page; it's on in a new install, as Live's is. While it's on, launching a clip that sits in a slot (`session.launch`) selects that slot. The setting is kept for the next start, and isn't part of the set or an undo step. The result's `on` is the setting afterwards.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean | yes | Whether the setting is on. |

Result: [`SwitchResult`](Command-reference-types#switchresult).

#### `settings.set_start_recording_on_scene_launch`

**Start Recording on Scene Launch**. Permission: `edit`. Contexts: `settings`.

Switches Start Recording on Scene Launch on the Settings window's Record, Warp & Launch page; it's off in a new install, as Live's is. Session recording isn't built yet, so for now it only keeps the choice. The setting is kept for the next start, and isn't part of the set or an undo step. The result's `on` is the setting afterwards.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean | yes | Whether the setting is on. |

Result: [`SwitchResult`](Command-reference-types#switchresult).

#### `settings.set_temporary_folder`

**Temporary Folder**. Permission: `edit`. Contexts: `settings`.

Chooses the Temporary Folder on the Settings window's File & Folder page: where the files Reverse, Crop, Consolidate, Freeze and Bounce write go while the set has never been saved (the first save moves them into the project's `Samples/Processed` folders). `path` is an absolute path, made when it is first needed, or `null` for the default, a `Temporary` folder in Beatlayer's application-data folder. Files already written stay where they are. Run by a person from the Browse button without a `path`, it asks for a folder. The setting is kept for the next start, and isn't part of the set or an undo step. The result's `path` is the folder in use afterwards.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string or null | no | The folder's absolute path, or `null` for the default: a `Temporary` folder in Beatlayer's application-data folder. |

Result: [`TemporaryFolderResult`](Command-reference-types#temporaryfolderresult).

#### `settings.set_theme`

**Theme**. Permission: `edit`. Contexts: `settings`.

Chooses the theme every window draws, by its name: Beatlayer, or a theme from the User Library's Themes folder; `settings.state` lists them in `theme_colors.themes`. `dark` and `light`, which earlier versions took, set the Appearance instead. The choice is kept for the next start, and a theme that can't be read is drawn as Beatlayer. Changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `theme` | string | yes | A theme's name, as `settings.state`'s `theme_colors.themes` lists it. `dark` and `light`, which earlier versions took, set the Appearance instead. |

Result: nothing (`null`).

#### `settings.set_tone`

**Tone**. Permission: `edit`. Contexts: `settings`.

Tints the theme's neutral colours warm or cool, or leaves them as the theme gives them (`neutral`, the default); the chromatic colours aren't toned. Kept for the next start; changes nothing in the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `tone` | [`Tone`](Command-reference-types#tone) | yes | `neutral`, `warm` or `cool`. |

Result: nothing (`null`).

#### `settings.set_user_library`

**User Library**. Permission: `edit`. Contexts: `settings`.

Chooses the User Library's folder on the Settings window's Library page. `path` is an absolute path, or `null` for the default. The folder becomes the User Library at once: its starting folders (Clips, Defaults, Grooves, Presets, Samples, Tunings) are made in it if it has none, and it is indexed in the background. Nothing is moved from the folder before. Run by a person from the Browse button without a `path`, it asks for a folder. The setting is kept for the next start, and isn't part of the set or an undo step. The result's `path` is the User Library in use afterwards.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string or null | no | The folder's absolute path, or `null` for the default: a `User Library` folder in a Beatlayer folder in the Music folder (the Documents folder on Windows). |

Result: [`UserLibraryResult`](Command-reference-types#userlibraryresult).

#### `settings.set_warp_recorded_audio`

**Warp Recorded Audio**. Permission: `edit`. Contexts: `settings`.

Switches Warp recorded audio, on the Settings window's Record, Warp & Launch page, a Beatlayer addition (IMP-02); it's on in a new install, as Live warps its recordings. Clips have no warp settings yet, so for now recorded clips play at their file's own speed whether it's on or off; warping will read the setting for the clips a recording makes. The setting is kept for the next start, and isn't part of the set or an undo step. The result's `on` is the setting afterwards.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `on` | boolean | yes | Whether the setting is on. |

Result: [`SwitchResult`](Command-reference-types#switchresult).

#### `settings.state`

**Settings State**. Permission: `read`. Contexts: `global`.

Reports every preference the Settings window shows with a value, by page, in the form its own command takes it: Theme & Colors (`settings.set_theme`), Display & Input (zoom, Outline View in Focus, the Tab key settings), the audio device settings with Driver Error Compensation and the test tone (`audio.configure`, `audio.set_test_tone`), the MIDI ports and computer keyboard (`midi.set_port`), Create Fades on Clip Edges, Warp Recorded Audio, the Launch section, the automation recording mode (`settings.set_automation_record_mode`), the File & Folder page's Temporary Folder, sample editor and Save Continuously (`settings.set_temporary_folder`, `settings.set_sample_editor` and `settings.set_continuous_save`), Auto-Hide Plug-In Windows, the plug-ins the Browser hides and prefers (`plugin.settings`), the agent server and the assistant. The server's and the agents' tokens and the assistant's API key are never reported, only whether one is stored. Preferences aren't saved with the set. Changes nothing. Use it to check a `settings.set_*` command took effect.

Default keys: none.

Arguments: none (send `{}`).

Result: [`SettingsState`](#settingsstate).

### Area `slot`

#### `slot.set_stop_button`

**Add Stop Button**. Permission: `edit`. Contexts: `session`.

Adds or removes a Session slot's Clip Stop button, which the person reaches through Edit ▸ Remove Stop Button (Cmd+E on macOS, Ctrl+E on Windows) and the slot's and Session clip's context menus. The button stops the track's playing clip; the track's own stop button (its status row) and Stop All Clips do the same for one or every track. A slot has one until it's removed, so a set saved before this command loads with one in every slot of every audio and MIDI track. The switch is saved with the set, and undo adds or removes the button again.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-SES-005 | `Cmd+E` | `Ctrl+E` | `session` | Add or remove a clip stop button | toggles `stop_button` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track whose slot it is. |
| `scene` | [`SceneId`](Command-reference-types#sceneid) | yes | The scene whose slot it is. |
| `stop_button` | boolean | yes | Whether the slot keeps its Clip Stop button: `true` adds it, and `false` removes it. |

Result: [`ChangeSet`](Command-reference-types#changeset).

### Area `song`

#### `song.add_locator`

**Add Locator**. Permission: `edit`. Contexts: `arrangement`.

Adds a locator at a position, as the Set Locator button and Add Locator do. A locator with no name of its own is named with the next whole number. Two locators never share a position: adding one where another is leaves that one as it is. One undo step, `Add Locator`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `locator` | [`Locator`](Command-reference-types#locator) | yes | The locator, with a new ID. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `song.delete_locator`

**Delete Locator**. Permission: `destructive`. Contexts: `arrangement`.

Deletes a locator, as the Delete Locator button and the Delete key do. A song start time on it goes with it. One undo step, `Delete Locator`. Because it removes the person's work, an agent asks first.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `locator` | [`LocatorId`](Command-reference-types#locatorid) | yes | The locator. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `song.delete_tempo_breakpoint`

**Delete Tempo Breakpoint**. Permission: `edit`. Contexts: `global`.

Deletes the tempo breakpoint at `at` from the Main track's Song Tempo envelope, joining its neighbours with a straight segment. The first breakpoint, at 1.1.1, can't be deleted; `at` there is refused. A position with no breakpoint is refused too.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `at` | [`Ticks`](Command-reference-types#ticks) | yes | Where the breakpoint is. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `song.delete_time`

**Delete Time**. Permission: `destructive`. Contexts: `arrangement`.

Removes the span from `start` to `end` on every track, whichever tracks are selected, so what follows closes up: clips inside it are deleted, a clip across an edge is cut or split there (leave out `clips` and the part after a split gets a new ID), and every Arrangement clip, take-lane clip, automation breakpoint, tempo breakpoint, time-signature marker and locator at or after `end` moves earlier by the span's length. Markers and locators inside the span are deleted. The Session View's slots and the loop brace are left as they are. One undo step, `Delete Time`. Undo restores it, but because it removes the person's work an agent asks first. To delete the time selected as a person does, use `arrangement.delete_time`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `start` | [`Ticks`](Command-reference-types#ticks) | yes | Where the span starts: 0 (1.1.1) or later. |
| `end` | [`Ticks`](Command-reference-types#ticks) | yes | Where it ends, after `start`. |
| `clips` | array of [`ClipId`](Command-reference-types#clipid) | no | One new ID for each clip the span lies inside, which the part after the split takes, in track order; left out, the editor issues them. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `song.delete_time_signature_change`

**Delete Time Signature Change**. Permission: `edit`. Contexts: `global`, `arrangement`.

Deletes the time-signature marker at `at`, so the signature before it runs on through that position. The first marker, at 1.1.1, can't be deleted; `at` there is refused. A position with no marker is refused too.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `at` | [`Ticks`](Command-reference-types#ticks) | yes | Where the marker is. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `song.insert_time`

**Insert Silence**. Permission: `edit`. Contexts: `arrangement`.

Opens `length` ticks of empty time at `at` on every track, whichever tracks are selected: a clip across `at` is split there (leave out `clips` and the part after the split gets a new ID), and every Arrangement clip, take-lane clip, automation breakpoint, tempo breakpoint, time-signature marker and locator at or after `at` moves later by `length`. Each envelope, the tempo and the signature hold across the new time the value they had at `at`. The Session View's slots and the loop brace are left as they are. One undo step, `Insert Silence`. To insert silence at the time selection as a person does, use `arrangement.insert_silence`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `at` | [`Ticks`](Command-reference-types#ticks) | yes | Where the time opens: 0 (1.1.1) or later. |
| `length` | [`Ticks`](Command-reference-types#ticks) | yes | How much time opens; more than 0. |
| `clips` | array of [`ClipId`](Command-reference-types#clipid) | no | One new ID for each clip the time opens inside, which the part after the split takes, in track order; left out, the editor issues them. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `song.loop_to_next_locator`

**Loop to Next Locator**. Permission: `edit`. Contexts: `arrangement`.

Sets the Arrangement's loop brace from a locator to the next one and switches the loop on, as the locator's context menu does. The last locator has none after it, and is refused. One undo step, `Loop to Next Locator`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `locator` | [`LocatorId`](Command-reference-types#locatorid) | yes | The locator. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `song.move_locator`

**Move Locator**. Permission: `edit`. Contexts: `arrangement`.

Moves a locator to a new position, as dragging it does. A locator can't go before 1.1.1, and a move that would put two locators at one position changes nothing. One undo step, `Move Locator`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `locator` | [`LocatorId`](Command-reference-types#locatorid) | yes | The locator. |
| `to` | [`Ticks`](Command-reference-types#ticks) | yes | Where it goes: 0 (1.1.1) or later, and not where another locator already is. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `song.move_tempo_breakpoint`

**Move Tempo Breakpoint**. Permission: `edit`. Contexts: `global`.

Moves the tempo breakpoint at `at` to `to`, keeping its tempo, as dragging one along the Main track's Song Tempo envelope does. Both are tick positions, `to` is 0 (1.1.1) or later, and it mustn't land on another breakpoint. The first breakpoint, at 1.1.1, can't move; `at` there is refused.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `at` | [`Ticks`](Command-reference-types#ticks) | yes | Where the breakpoint is now. |
| `to` | [`Ticks`](Command-reference-types#ticks) | yes | Where it goes: 0 (1.1.1) or later, and not where another breakpoint already is. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `song.move_time_signature_change`

**Move Time Signature Change**. Permission: `edit`. Contexts: `global`, `arrangement`.

Moves the time-signature marker at `at` to `to`, as dragging it along the arrangement's time-signature lane does. Both are tick positions, `to` is 0 (1.1.1) or later, and it mustn't land on another marker. The first marker, at 1.1.1, can't move; `at` there is refused.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `at` | [`Ticks`](Command-reference-types#ticks) | yes | Where the marker is now. |
| `to` | [`Ticks`](Command-reference-types#ticks) | yes | Where it goes: 0 (1.1.1) or later, and not where another marker already is. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `song.rename_locator`

**Rename Locator**. Permission: `edit`. Contexts: `arrangement`.

Renames a locator, as Cmd-R (Ctrl-R) and Edit > Rename do. An empty name keeps the old one. One undo step, `Rename Locator`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `locator` | [`LocatorId`](Command-reference-types#locatorid) | yes | The locator. |
| `name` | string | yes | The new name. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `song.scales`

**Scale List**. Permission: `read`. Contexts: `global`.

Reports the scale list: every scale a set can use, in the order the Scale Name chooser shows them, with each scale's steps above the root in semitones. The names are the ones `clip.set_scale` and `song.set_scale` take. Changes nothing. Use it to read the scales a set has before setting one.

Default keys: none.

Arguments: none (send `{}`).

Result: [`ScaleList`](Command-reference-types#scalelist).

#### `song.set_locator_info_text`

**Set Locator Info Text**. Permission: `edit`. Contexts: `arrangement`.

Sets the info text of a locator, which the Info View shows while the pointer is over it. One undo step, `Edit Info Text`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `locator` | [`LocatorId`](Command-reference-types#locatorid) | yes | The locator. |
| `info_text` | string | yes | The new info text. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `song.set_lock_envelopes`

**Lock Envelopes**. Permission: `edit`. Contexts: `global`.

Switches Lock Envelopes, the switch above the track headers and the Options menu item. Off (the default in a new set), editing the Arrangement's clips carries their tracks' envelopes over the clips' spans with them: moving, copying, cutting, deleting, duplicating and pasting clips take the envelopes over the same spans. On, the envelopes stay where they are in the song and the clips move on their own. The setting is saved with the set, and each change is one undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean | yes | Whether the envelopes stay where they are. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `song.set_scale`

**Set Scale**. Permission: `edit`. Contexts: `global`.

Sets the set's current scale: whether its Scale Mode is on (`enabled`), its root note (`root`, 0 is C and 11 is B) and its scale (`name`, one of the names `song.scales` reads). It leaves the values it isn't given as they were. The current scale is what the Control Bar's scale controls show, what the clips made next take, and what a device or a tool reads where no clip plays. It is one undo step, named "Change Scale", and the set is saved with it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean or null | no | Whether the set's Scale Mode is on. |
| `name` | string or null | no | The scale's name, from the scale list. |
| `root` | integer or null | no | The root note: 0 (C) to 11 (B). |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `song.set_start`

**Set Song Start Time**. Permission: `edit`. Contexts: `arrangement`.

Sets where the song starts: at a locator, or at the loop brace's start. Choosing it where it is set clears it, so the song starts at the insert marker again. While it is set, Play starts the song there instead of at the insert marker. One undo step, `Set Song Start Time`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `start` | [`SongStart`](Command-reference-types#songstart) or null | no | Where the song starts; nothing clears it. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `song.set_start_time`

**Set Song Start Time**. Permission: `edit`. Contexts: `arrangement`.

Sets where the song starts: at a locator, or at the loop brace's start, as Set Song Start Time Here does. The song start time follows its locator or the brace as they move, and deleting the locator clears it. `null` clears it, so the song starts at the insert marker again. While it is set, Play starts the song there instead of at the insert marker.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clear` | boolean | no | Whether the song start time is cleared, so the song starts at the insert marker again. |
| `locator` | [`LocatorId`](Command-reference-types#locatorid) or null | no | The locator the song starts at. Left out, the selected one: the song starts there, or stops starting there if it already does. |
| `loop_brace` | boolean | no | Whether the song starts at the loop brace's start. |

Result: [`LocatorResult`](Command-reference-types#locatorresult).

#### `song.set_tempo`

**Set Tempo**. Permission: `edit`. Contexts: `global`.

Replaces the song's tempo map. To give the whole song one tempo, send a single constant segment at tick 0; add segments to change or ramp the tempo at given positions. Tempos are quarter notes per minute, from 1 to 1,000. Clips and notes keep their positions in ticks, so a new tempo changes when they sound, not where they sit in bars.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `tempo` | [`TempoMap`](Command-reference-types#tempomap) | yes | The new tempo map. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `song.set_tempo_breakpoint`

**Set Tempo Breakpoint**. Permission: `edit`. Contexts: `global`.

Sets the tempo at `at` on the Main track's Song Tempo envelope, adding a breakpoint there or replacing the one that's there, as dragging a breakpoint does. Tempos are quarter notes per minute, from 1 to 1,000, and `at` is 0 (1.1.1) or later. A breakpoint between two others splits the segment there, keeping the neighbours. Clips and notes keep their positions in ticks, so a new tempo changes when they sound, not where they sit in bars. Use `song.set_tempo` to replace the whole map at once.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `at` | [`Ticks`](Command-reference-types#ticks) | yes | Where the breakpoint sits: 0 (1.1.1) or later. |
| `bpm` | [`Bpm`](Command-reference-types#bpm) | yes | The tempo there, as quarter notes per minute. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `song.set_time_signature_change`

**Set Time Signature Change**. Permission: `edit`. Contexts: `global`, `arrangement`.

Sets the time-signature marker at `at` to `signature`, adding one when there's none, as Create > Insert Time Signature Change and the marker's numerator and denominator fields do. The marker sits anywhere at 0 (1.1.1) or later and always starts a new bar there, so a change before the previous bar is full cuts it short. Numerators run 1 to 99 and denominators are 1, 2, 4, 8, or 16. Use `song.set_time_signatures` to replace the whole map.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `at` | [`Ticks`](Command-reference-types#ticks) | yes | Where the marker sits: 0 (1.1.1) or later. |
| `signature` | [`TimeSignature`](Command-reference-types#timesignature) | yes | The signature from there on. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `song.set_time_signatures`

**Set Time Signatures**. Permission: `edit`. Contexts: `global`.

Replaces the song's time-signature map. To give the whole song one meter, send a single change at tick 0, such as 4/4; add changes to switch meter at given positions, each of which starts a new bar. Numerators run from 1 to 99 and denominators are 1, 2, 4, 8, or 16. It changes how positions are counted in bars and beats, not where clips sit in ticks.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `time_signatures` | [`TimeSignatureMap`](Command-reference-types#timesignaturemap) | yes | The new time-signature map. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `song.unfollow_tempo_automation`

**Unfollow Tempo Automation**. Permission: `edit`. Contexts: `global`.

Makes every clip that leads the tempo a follower and writes the tempo they set into the Main track's Song Tempo envelope as ordinary breakpoints, so the song plays exactly as it did and the envelope becomes editable. One undo step, and changes nothing when no clip leads.

Default keys: none.

Arguments: none (send `{}`).

Result: [`ChangeSet`](Command-reference-types#changeset).

### Area `stems`

#### `stems.cancel`

**Cancel**. Permission: `edit`. Contexts: `global`.

Stops the package download or the separation under way. A cancelled separation changes nothing in the set; a cancelled download keeps the packages it finished.

Default keys: none.

Arguments: none (send `{}`).

Result: [`StemsStatus`](#stemsstatus).

#### `stems.close`

**Close Separate Stems**. Permission: `read`. Contexts: `global`.

Closes the Separate Stems dialog. A download or separation under way goes on; `stems.cancel` stops it. Changes nothing in the set.

Default keys: none.

Arguments: none (send `{}`).

Result: [`StemsStatus`](#stemsstatus).

#### `stems.install`

**Download Required Packages Now**. Permission: `external`. Contexts: `global`.

Downloads and installs the open-source packages stem separation needs, ONNX Runtime and the Demucs model (about 350 MB together), into Beatlayer's application-data folder, checking each file's SHA-256. Returns at once; `stems.status` reports the progress. Installed packages aren't downloaded again. Changes nothing in the set.

Default keys: none.

Arguments: none (send `{}`).

Result: [`StemsStatus`](#stemsstatus).

#### `stems.open`

**Separate Stems to New Audio Tracks**. Permission: `read`. Contexts: `arrangement`.

Opens the Separate Stems dialog for an audio clip in the Arrangement (`clip`, or the selected clip). The first time, the dialog lists the packages stem separation needs (ONNX Runtime and the Demucs model), their sizes and where they install, with Download Required Packages Now and Cancel; once they're installed it offers Vocals, Drums, Bass and Others, High Speed or High Quality, and Separate. Changes nothing in the set: an agent calls `stems.separate` instead.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The audio clip to separate; the selected clip if left out. |

Result: [`StemsStatus`](#stemsstatus).

#### `stems.separate`

**Separate Stems**. Permission: `edit`. Contexts: `global`.

Separates an audio clip in the Arrangement into stems on new audio tracks, with a Demucs network running on this computer. `stems` chooses the parts (`vocals`, `drums`, `bass`, `others`; all four if left out); `quality` is `high_speed` (one pass) or `high_quality` (two passes averaged, about twice as long); `merge` puts two or three parts together on one track. The audio between the clip's Start and End markers, or through its loop, is separated at 44.1 kHz and written to the project's Samples/Processed/Stems folder. Each part gets a track below the clip's track, inside a new group track when there's more than one, with a copy of the clip playing that part; the original clip is deactivated. Playback stops first. Returns at once; `stems.status` reports the progress and the new tracks, and the whole edit is one undo step. Needs the packages `stems.install` downloads.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) | yes | The audio clip in the Arrangement to separate. |
| `merge` | boolean | no | Put the chosen parts together on one track: only with two or three parts. |
| `quality` | [`StemQuality`](Command-reference-types#stemquality) | no | `high_speed` (the default) or `high_quality`. |
| `stems` | array of [`StemKind`](Command-reference-types#stemkind) | no | Which parts to put on new tracks, one or more; all four if left out. |

Result: [`StemsStatus`](#stemsstatus).

#### `stems.status`

**Stem Separation Status**. Permission: `read`. Contexts: `global`.

Reads stem separation's state: whether its packages are installed (and each package's name, version, project page and download size), where they install, the download's progress, the separation's progress, the tracks the last separation made, and the dialog if it's open.

Default keys: none.

Arguments: none (send `{}`).

Result: [`StemsStatus`](#stemsstatus).

### Area `take_lane`

#### `take_lane.audition`

**Audition Take Lane**. Permission: `edit`. Contexts: `arrangement`, `take-lanes`.

Switches the audition of the take `lanes` (left out, the take lanes the selection is on: the headers, the time selection or the clips selected are on them) on or off, one lane for each track: of the lanes listed on one track, the last. Left without `on`, it switches them on, or off when each is auditioned already. While a take lane is auditioned its track plays it in place of its main lane (`take_lane.set_audition`). One undo step, `Audition Take Lane`. T runs it.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-COMP-003 | `T` | `T` | `take-lanes` | Audition the selected take lane | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `lanes` | array or null | no | The take lanes to audition; of those on one track, the last listed is the one. Left out, the take lanes the selection is on. |
| `on` | boolean or null | no | Switch them on (true) or off (false). Left out, they switch on, or off when every one of them is auditioned already. |

Result: [`LanesResult`](Command-reference-types#lanesresult).

#### `take_lane.comp_sources`

**Comp Sources**. Permission: `read`. Contexts: `arrangement`.

Reports which take-lane material a track's main lane uses: a main-lane clip uses a take-lane clip over the stretch where both lie when they play the same thing there, the same data apart from the Start and End markers, the loop brace and the fades, with the same clip envelopes and the same contents at every point. A deactivated main-lane clip uses nothing. `stretches` lists each, and `unused_lanes` the take lanes none of whose material is used, which `take_lane.delete_unused` deletes.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The audio or MIDI track. |

Result: [`CompSourcesResult`](Command-reference-types#compsourcesresult).

#### `take_lane.copy_to_main_lane`

**Copy Selection to Main Lane**. Permission: `edit`. Contexts: `arrangement`, `take-lanes`.

Copies a take lane's material in `start`..`end` to its track's main lane, at the same place (with `lanes`, `start` and `end` left out, it takes them from the selection: the take lanes the headers, the time selection or the clips selected are on, and the time or the clips' span; Enter runs it so): each of the lane's clips the range reaches, cut at the range's edges as Split cuts, is copied under a new ID onto the main lane, where it replaces what it covers. Where the lane has no clip in the range, the main lane is left as it was. Of several `lanes` on one track, the last listed is copied from; lanes on several tracks each copy to their own track. The copies are independent of the take-lane clips. It is one undo step, an edit, and destructive as well when it replaces or shortens a main-lane clip. A frozen track refuses it.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-COMP-002 | `Enter` | `Enter` | `take-lanes` | Copy the selected take-lane area to the main lane | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the range ends, after `start`. Left out, the selection's end. |
| `lanes` | array or null | no | The take lanes to copy from. Of those on one track, the last listed is copied from. Left out, the take lanes the selection is on: the headers selected, the lanes the time selection covers, or the lanes of the selected clips. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the range starts, in ticks or as `bar.beat.sixteenth` text. Left out, the time selection's start, or the selected clips'. |

Result: [`CompResult`](Command-reference-types#compresult).

#### `take_lane.create_clip`

**Create Clip on Take Lane**. Permission: `edit`. Contexts: `arrangement`.

Puts a new clip on a take lane, at `clip.start` for `clip.length` ticks (705,600 to the quarter note), as `clip.create` puts one on a main lane: an audio clip on an audio track's lane and a MIDI clip on a MIDI track's. `clip.id` must be a new ID the project has issued for it. It does not clear what the lane holds there. The clip is then edited by its ID with the `clip.*` commands, as a main-lane clip is.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `lane` | [`TakeLaneId`](Command-reference-types#takelaneid) | yes | The take lane. |
| `clip` | [`Clip`](Command-reference-types#clip) | yes | The clip, with a new ID. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `take_lane.delete`

**Delete Take Lane(s)**. Permission: `destructive`. Contexts: `arrangement`.

Deletes take lanes with their clips. The main lane is left as it was, and a deleted lane that was auditioned stops being. Undo restores them, but because it removes the person's work an agent asks first.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `lanes` | array of [`TakeLaneId`](Command-reference-types#takelaneid) | yes | The take lanes. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `take_lane.delete_all`

**Delete All Take Lanes**. Permission: `destructive`. Contexts: `arrangement`.

Deletes every take lane of each of the audio or MIDI `tracks`, with their clips. The main lane is left as it was. Undo restores them, but because it removes the person's work an agent asks first.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `tracks` | array of [`TrackId`](Command-reference-types#trackid) | yes | The audio or MIDI tracks. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `take_lane.delete_unused`

**Delete All Unused Take Lanes**. Permission: `destructive`. Contexts: `arrangement`.

Deletes each of the audio or MIDI `tracks`' take lanes none of whose material the main lane uses: a main-lane clip uses a take-lane clip over the stretch where both lie when they play the same thing there (`take_lane.comp_sources` lists what is used). The main lane is left as it was. Undo restores them, but because it removes the person's work an agent asks first.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `tracks` | array of [`TrackId`](Command-reference-types#trackid) | yes | The audio or MIDI tracks. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `take_lane.duplicate`

**Duplicate Take Lane(s)**. Permission: `edit`. Contexts: `arrangement`, `take-lanes`.

Puts a copy of each of the take `lanes` (left out, the take lanes whose headers are selected) directly after it, with its name and a copy of each of its clips under a new ID, in one undo step, and selects the copies. The result's `lanes` are the copies' IDs.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-COMP-005 | `Cmd+D` | `Ctrl+D` | `take-lanes` | Duplicate the selected take lane | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `lanes` | array or null | no | The take lanes to copy. Left out, the take lanes whose headers are selected. |

Result: [`LanesResult`](Command-reference-types#lanesresult).

#### `take_lane.insert`

**Insert Take Lane**. Permission: `edit`. Contexts: `arrangement`.

Adds an empty take lane to each of the audio or MIDI `tracks` (left out, the selected tracks): directly after the take lane of that track listed in `after` (left out, the take lanes whose headers are selected), or after its last take lane. Each is named `Take N`, one more than the highest number of a lane of the track named `Take` and a number, `Take 1` on a track with none. All of them are one undo step. The tracks' take lanes show afterwards, and Automation Mode is switched off to show them. The result's `lanes` are the new lanes' IDs.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-COMP-004 | `Shift+Option+T` | `Shift+Alt+T` | `arrangement` | Add a take lane | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `after` | array of [`TakeLaneId`](Command-reference-types#takelaneid) | no | Take lanes to add the new ones directly after, for the tracks they belong to. A track with none of them gets its new lane after its last take lane. |
| `tracks` | array or null | no | The audio or MIDI tracks to add a take lane to. Left out, the selected tracks. |

Result: [`LanesResult`](Command-reference-types#lanesresult).

#### `take_lane.move`

**Move Take Lane(s)**. Permission: `edit`. Contexts: `arrangement`.

Moves take lanes, which must all be on one track, to a new place among that track's take lanes, keeping their order: `index` counts from 0, the lane nearest the main lane, among the lanes that are not moved. The main lane stays first.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `lanes` | array of [`TakeLaneId`](Command-reference-types#takelaneid) | yes | The take lanes. |
| `index` | integer, at least 0 | yes | The place they take among the track's other take lanes, counted from 0 for the lane nearest the main lane. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `take_lane.move_comp_edge`

**Move Comp Edge**. Permission: `edit`. Contexts: `arrangement`.

Moves the boundary between two adjacent main-lane clips that each play a take-lane clip (`take_lane.comp_sources`) from `from` to `to`: the earlier clip's right edge and the later clip's left edge move together, each playing on what its take-lane clip plays there. The boundary goes no further than the growing clip's take-lane clip reaches, and leaves each clip at least a tick long. It is one undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The audio or MIDI track. |
| `from` | [`Position`](Command-reference-types#position) | yes | Where two adjacent main-lane clips meet now. |
| `to` | [`Position`](Command-reference-types#position) | yes | Where they should meet. |

Result: [`CompResult`](Command-reference-types#compresult).

#### `take_lane.rename`

**Rename Take Lane**. Permission: `edit`. Contexts: `arrangement`.

Gives a take lane a new name. An empty name is refused.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `lane` | [`TakeLaneId`](Command-reference-types#takelaneid) | yes | The take lane. |
| `name` | string | yes | Its new name, which can't be empty. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `take_lane.replace_with_take`

**Replace with Next or Previous Take**. Permission: `edit`. Contexts: `arrangement`.

Replaces a track's main-lane material in `start`..`end` with the next take's (`direction` `next`, the take lane below) or the previous take's (`previous`, the one above). With `track`, `start`, `end` and `lane` left out it takes them from the selection, on each audio or MIDI track the selection is on, as Cmd+Down and Cmd+Up do. The take is placed as `take_lane.copy_to_main_lane` places it, skipping take lanes with no clip in the range. With `lane` given, the selection is on that take lane and the next or previous take is counted from it; left out, the selection is on the main lane, and each main-lane clip's part of the range is counted from the take lane it uses (`take_lane.comp_sources`), a part that uses none from before the first take lane. A part with no take lane left in that direction is left as it was. It is one undo step, an edit, and destructive as well when it replaces or shortens a main-lane clip. A frozen track refuses it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `direction` | [`TakeDirection`](Command-reference-types#takedirection) | yes | Whether to take the next or the previous take. |
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the range ends, after `start`. Left out, the selection's end. |
| `lane` | [`TakeLaneId`](Command-reference-types#takelaneid) or null | no | The take lane the selection is on, from which the next or previous take is counted. Left out with `track` given, the selection is on the main lane, and each of its clips counts from the take lane it uses; left out with `track`, the selection says. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the range starts, in ticks or as `bar.beat.sixteenth` text. Left out, the time selection's start, or the selected clips'. |
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The audio or MIDI track whose main lane is changed. Left out, each audio or MIDI track the selection is on. |

Result: [`CompResult`](Command-reference-types#compresult).

#### `take_lane.set_audition`

**Audition Take Lane**. Permission: `edit`. Contexts: `arrangement`.

Switches the audition of a take lane on or off. While a take lane is auditioned, its track plays that lane's clips in place of its main lane's, from the next block; a track has at most one, so switching one on switches off the one auditioned before. Session clips are unaffected. It is saved with the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `lane` | [`TakeLaneId`](Command-reference-types#takelaneid) | yes | The take lane. |
| `on` | boolean | yes | Whether it is auditioned. |

Result: [`ChangeSet`](Command-reference-types#changeset).

### Area `track`

#### `track.add_take_lane`

**Add Take Lane**. Permission: `edit`. Contexts: `arrangement`.

Adds a take lane under an audio or MIDI track's main lane, after the lanes it has, or at `index` among them (0 is the lane nearest the main lane). `lane.name` names it and `lane.clips` are the clips it holds, each with a `name`, a `start` and `length` in ticks (705,600 to the quarter note), and `data`: audio as `clip.create` takes it, or tagged `audio` or `midi`. The lane and its clips are given IDs when `id` is left out. A lane holds clips of its track's kind. The track plays only its main lane, or the take lane that is auditioned in its place (`take_lane.set_audition`); recording adds a lane for every take and copies the latest to the main lane. Read the lanes back with the query tool's `track` `take_lanes`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The audio or MIDI track. |
| `lane` | [`NewTakeLane`](Command-reference-types#newtakelane) | yes | The lane and its clips. |
| `index` | integer or null | no | Where among the track's take lanes the new one goes, counted from 0 for the lane nearest the main lane. Left out, after the last. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `track.bounce_in_place`

**Bounce Track in Place**. Permission: `destructive`. Contexts: `arrangement`, `session`, `track-headers`.

Renders the selected tracks to audio and replaces each with an audio track holding it: no devices, the track's name with " (Bounce)" after it, its volume, pan, sends, activator, solo, output routing, and mixer automation, and its clips playing the bounced audio. `tracks` names them (left out, the selected tracks). A group is bounced as one track, after its mixer. The files go into Samples/Processed/Bounce. It is destructive, since it deletes the track's devices and clips, and undoing it gives the source track back exactly.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `channels` | [`Channels`](Command-reference-types#channels) | no | How many channels the bounced files hold. |
| `tracks` | array or null | no | The tracks to bounce. Left out, the selected tracks. |

Result: [`BounceResult`](Command-reference-types#bounceresult).

#### `track.bounce_to_new_track`

**Bounce to New Track**. Permission: `edit`. Contexts: `arrangement`, `session`, `track-headers`.

Renders the selected clips, or the time selection on the selected tracks, to audio on a new track directly after each source track, and switches the source material off. `tracks` names the source tracks (left out, the selected ones), `clips` the clips to bounce (left out, the selected clips, or the time selection), and `start` and `end` the time selection. The new track takes its source's name with " (Bounce)" after it, its colour, and its mixer settings, and the files go into Samples/Processed/Bounce. It is an edit.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-BOUNCE-001 | `Cmd+B` | `Ctrl+B` | `global` | Bounce the selection to a new audio track | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `channels` | [`Channels`](Command-reference-types#channels) | no | How many channels the bounced files hold. |
| `clips` | array or null | no | The clips to bounce. Left out, the selected clips, or the time selection on the tracks. |
| `end` | [`Position`](Command-reference-types#position) or null | no | Where the time selection ends. Left out, the Arrangement's time selection. |
| `start` | [`Position`](Command-reference-types#position) or null | no | Where the time selection starts. Left out, the Arrangement's time selection. |
| `tracks` | array or null | no | The tracks to bounce. Left out, the selected tracks. |

Result: [`BounceResult`](Command-reference-types#bounceresult).

#### `track.clear_frozen`

**Clear Tracks Frozen**. Permission: `edit`. Contexts: `track-headers`, `arrangement`, `session`.

Plays tracks through their devices and clips again, dropping their frozen audio and restoring the clip data the freeze kept. `tracks` names them. `track.unfreeze` is the command a person and an agent run.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `tracks` | array of [`TrackId`](Command-reference-types#trackid) | yes | The tracks to unfreeze. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `track.copy`

**Copy Track(s)**. Permission: `read`. Contexts: `track-headers`.

Copies the selected tracks (`tracks`, or the tracks named) to the clipboard, with everything they hold under new IDs, and changes nothing in the set. The clipboard holds whichever was copied last, these tracks or the Arrangement's material. Copying is never an undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-002 | `Cmd+C` | `Ctrl+C` | `global` | Copy | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `tracks` | array or null | no | The tracks; the selected tracks if left out. |

Result: [`TracksCopied`](Command-reference-types#trackscopied).

#### `track.create`

**Insert Track**. Permission: `edit`. Contexts: `global`.

Creates an empty track: audio (holds audio clips), MIDI (holds MIDI clips), group (holds other tracks), or return (receives sends). It starts at unity volume and centre pan, with no devices or clips. Audio, MIDI, and group tracks go at `index` among the top-level tracks, or inside the group `parent`; return tracks go at `index` among the returns. `id` must be a new ID the project has issued for it. The Main track always exists and can't be created.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-TRACK-001 | `Cmd+T` | `Ctrl+T` | `global` | Insert an audio track | fixes `kind` = `"audio"` |
| S-TRACK-002 | `Cmd+Shift+T` | `Ctrl+Shift+T` | `global` | Insert a MIDI track | fixes `kind` = `"midi"` |
| S-TRACK-003 | `Cmd+Option+T` | `Ctrl+Alt+T` | `global` | Insert a return track | fixes `kind` = `"return"` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | [`TrackId`](Command-reference-types#trackid) | yes | The new track's ID. |
| `kind` | [`TrackKind`](Command-reference-types#trackkind) | yes | Its kind. |
| `name` | string | yes | Its name. |
| `index` | integer, at least 0 | yes | Where it goes in its list, from 0 to the list's length. |
| `parent` | [`TrackId`](Command-reference-types#trackid) or null | no | The group to put it in, or `null` (or nothing) for the top level. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `track.create_bounced_track`

**Create Bounced Track**. Permission: `edit`. Contexts: `track-headers`, `arrangement`, `session`.

Makes a new audio track directly after the track that was bounced, holding the bounced audio. `bounced` is what the new track holds. `track.bounce_to_new_track` is the command a person and an agent run: it renders the file and applies this one. Used directly, it names a file the caller has already written.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `source` | [`TrackId`](Command-reference-types#trackid) | yes | The track that was bounced. |
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The new track's ID. |
| `bounced` | [`BouncedTrack`](Command-reference-types#bouncedtrack) | yes | What the new track holds. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `track.cut`

**Cut Track(s)**. Permission: `destructive`. Contexts: `track-headers`.

Copies the selected tracks (`tracks`, or the tracks named) to the clipboard, with everything they hold under new IDs, and deletes them as Delete does, as one undo step named Cut Track(s). The clipboard holds whichever was copied last, these tracks or the Arrangement's material.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-001 | `Cmd+X` | `Ctrl+X` | `global` | Cut | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `tracks` | array or null | no | The tracks; the selected tracks if left out. |

Result: [`TracksCopied`](Command-reference-types#trackscopied).

#### `track.delete`

**Delete Track**. Permission: `destructive`. Contexts: `track-headers`.

Deletes a track with its clips and devices. Deleting a group track also deletes every track inside it. Use it to remove a track the song no longer needs; to silence a track and keep it, use `mixer.set_mute`. Undo restores everything it deleted, but because it removes the person's work an agent asks first. The Main track can't be deleted.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-TRACK-018 | `Delete` | `Delete` | `track-headers` | Delete the track from its title bar | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `track.duplicate`

**Duplicate Track(s)**. Permission: `edit`. Contexts: `track-headers`.

Duplicates the selected tracks (`tracks`, or the tracks named), each straight after itself, with everything it holds: its name (the next number where the name starts with the track's number), colour, mixer, sends, routing, devices with their states and sidechains, its Arrangement clips, take lanes and Session clips, its automation and clip envelopes, and its frozen state, all under new IDs. A reference between tracks copied together points at the copies; a reference to a track not copied stays as it is. The copies become the selected tracks. One undo step, named Duplicate Track(s). Main can't be duplicated.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-004 | `Cmd+D` | `Ctrl+D` | `global` | Duplicate | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `tracks` | array or null | no | The tracks; the selected tracks if left out. |

Result: [`TracksDuplicated`](Command-reference-types#tracksduplicated).

#### `track.duplicate_without_clips`

**Duplicate Track Without Clips**. Permission: `edit`. Contexts: `global`, `arrangement`, `session`, `track-headers`.

Duplicates tracks (`tracks`, or the selected tracks) without their clips or arrangement automation: each copy goes straight after its track, with its name (the next number where the name starts with the track's number), mixer settings, sends, routing, and devices with their settings, and the copies become the selected tracks. A group's copy holds copies of its tracks, without clips. Use it to start a new part with a track's sound. One undo step, named Duplicate Track(s) Without Clips. Main can't be duplicated.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `tracks` | array or null | no | The tracks; the selected tracks if left out. |

Result: [`TracksDuplicated`](Command-reference-types#tracksduplicated).

#### `track.freeze`

**Freeze Track**. Permission: `edit`. Contexts: `arrangement`, `session`, `track-headers`.

Renders the selected tracks to audio and plays that instead of their devices: an audio or MIDI track's Arrangement from 1.1.1 to the end of its last tail, and each Session clip on its own, taken after the devices and before the mixer. `tracks` names them (left out, the selected tracks). A group renders its tracks through their mixers and devices and, for each return they send to, the sum of those sends; a return renders from 1.1.1 to the end of the set. The track keeps its mixer, and its clips keep their places; its devices and clip settings are locked while frozen. The freeze runs offline through the processed-file writer, one undo step when every file is whole. It's an edit.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-TRACK-017 | `Cmd+Option+Shift+F` | `Ctrl+Alt+Shift+F` | `track-headers` | Freeze or unfreeze the selected tracks | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `tracks` | array or null | no | The tracks to freeze or unfreeze. Left out, the selected tracks. |

Result: [`FreezeResult`](Command-reference-types#freezeresult).

#### `track.group`

**Group Tracks**. Permission: `edit`. Contexts: `global`, `arrangement`, `session`, `track-headers`.

Groups tracks (`tracks`, or the selected tracks): inserts a group track named "Group" where the first track was, moves the tracks into it in order, routes each member to the group and the group to Main, leaves the group unfolded, and selects it. One undo step, named Group Tracks.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-TRACK-006 | `Cmd+G` | `Ctrl+G` | `track-headers` | Group the selected tracks | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `tracks` | array or null | no | The tracks to group; the selected tracks if left out. |

Result: [`TracksGrouped`](Command-reference-types#tracksgrouped).

#### `track.move`

**Move Track**. Permission: `edit`. Contexts: `track-headers`.

Moves a track to `index` in the top-level track list, or inside the group `parent`. A return track moves among the returns. The index counts positions after the track is taken out of its current place, so moving a track down past its neighbour is its current index plus one. Use it to reorder tracks or to put tracks into or out of groups. A group can't go inside itself, and the Main track can't be moved.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |
| `index` | integer, at least 0 | yes | Where it goes in that list. |
| `parent` | [`TrackId`](Command-reference-types#trackid) or null | no | The group to move it into, or `null` (or nothing) for the top level. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `track.paste`

**Paste Track(s)**. Permission: `edit`. Contexts: `track-headers`.

Pastes the tracks on the clipboard, with everything they hold under new IDs, straight after the last selected track, at its level and inside its group when it is in one, or after the last track when none is selected. Each paste makes new copies, and the tracks pasted are selected afterwards. One undo step, named Paste Track(s). References to tracks that are not in the set are settled as a set added from another set settles them. The files the tracks play go into the set's media table. With the Arrangement's material on the clipboard it is unavailable: that is pasted with `arrangement.paste`.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-EDIT-003 | `Cmd+V` | `Ctrl+V` | `global` | Paste | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The track to paste after; the last selected track if left out. |

Result: [`TracksCopied`](Command-reference-types#trackscopied).

#### `track.paste_bounced_audio`

**Paste Bounced Audio**. Permission: `edit`. Contexts: `arrangement`, `session`, `track-headers`.

Renders what Copy last put on the clipboard as it is at the moment of pasting, and places it as Paste places clips: on the track, or in the slot, named. The destination is an audio track, an empty MIDI track, which becomes an audio track, or a take lane. The audio replaces what it covers. With nothing copied, or with the copied source deleted, the command is unavailable. It is an edit, and destructive when it would replace or shorten a clip.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-BOUNCE-002 | `Cmd+Option+V` | `Ctrl+Alt+V` | `arrangement` | Paste bounced audio into the lane or slot | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `at` | [`Position`](Command-reference-types#position) or null | no | Where the audio goes in the Arrangement. Left out, the time selection's start, or the insert marker. |
| `channels` | [`Channels`](Command-reference-types#channels) | no | How many channels the pasted file holds. |
| `lane` | [`TakeLaneId`](Command-reference-types#takelaneid) or null | no | The take lane to paste onto, of an audio track. The first source's audio goes on it, and each later source's on the take lane at the same place among the take lanes of the track it lands on, a lane being added where the track has none there. Left out, the main lane. |
| `scene` | [`SceneId`](Command-reference-types#sceneid) or null | no | The Session slot to paste into. Left out, the Arrangement. |
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The track to paste onto. Left out, the selected track. |

Result: [`BounceResult`](Command-reference-types#bounceresult).

#### `track.rename`

**Rename Track**. Permission: `edit`. Contexts: `track-headers`.

Renames a track. A name may be empty, and tracks may share a name. It changes only the name in the track's title bar.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-TRACK-004 | `Cmd+R` | `Ctrl+R` | `track-headers` | Rename the selected track | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track. |
| `name` | string | yes | The new name. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `track.set_bounced`

**Set Track Bounced**. Permission: `destructive`. Contexts: `track-headers`, `arrangement`, `session`.

Replaces a track with the audio track a bounce made: no devices, the track's name with " (Bounce)" after it, its mixer settings, and its clips playing the bounce file. `bounced` is what the new track holds. `track.bounce_in_place` is the command a person and an agent run: it renders the file and applies this one. Used directly, it names a file the caller has already written.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The track that was bounced. |
| `bounced` | [`BouncedTrack`](Command-reference-types#bouncedtrack) | yes | What the bounced track holds. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `track.set_devices_enabled`

**Deactivate All Devices**. Permission: `edit`. Contexts: `global`, `arrangement`, `session`, `track-headers`.

Switches every top-level device on the tracks (`tracks`, or the selected tracks) off, or on with `enabled`: true, as the track context menu's Deactivate All Devices does. It reaches only the tracks' own devices, not the devices inside a rack. With `enabled` left out it switches: off, unless every top-level device on the tracks is already off and there is one, when it turns them on. One undo step either way, named Deactivate All Devices or Activate All Devices.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean or null | no | Switch the devices on (true) or off (false); when left out, off unless every top-level device on the tracks is already off, when on. |
| `tracks` | array or null | no | The tracks; the selected tracks if left out. |

Result: [`DevicesEnabled`](Command-reference-types#devicesenabled).

#### `track.set_frozen`

**Set Tracks Frozen**. Permission: `edit`. Contexts: `track-headers`, `arrangement`, `session`.

Marks tracks frozen with the files a freeze rendered, and makes their clips play those files instead of running the track's devices. `frozen` names each track and the audio its freeze rendered. `track.freeze` is the command a person and an agent run: it renders the files and applies this one. Used directly, it names files the caller has already written.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `frozen` | array of pair of [`TrackId`](Command-reference-types#trackid) and [`FrozenTrack`](Command-reference-types#frozentrack) | yes | Each track and the audio its freeze rendered. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `track.set_tuning_bypass`

**Bypass Tuning**. Permission: `edit`. Contexts: `track-headers`, `session`, `arrangement`.

Switches a MIDI track's Bypass Tuning, as its In/Out section's switch does. On, the track plays twelve equal steps whatever tuning the set holds, and its clips' editors show twelve-step keys; off (a new track's), it plays the tuning. A track that holds a Drum Rack plays twelve equal steps whatever the switch says. Only MIDI tracks have it. The switch is saved with the set only where it's on, and each change is one undo step, named "Bypass Tuning".

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) | yes | The MIDI track. |
| `bypass` | boolean | yes | Whether it bypasses the tuning. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `track.unfreeze`

**Unfreeze Track**. Permission: `edit`. Contexts: `arrangement`, `session`, `track-headers`.

Plays the selected frozen tracks through their devices and clips again, from the set as it now is, so edits made while frozen stay. Their freeze files stay on disk, so undoing the unfreeze freezes them again without rendering. `tracks` names them (left out, the selected tracks). It's an edit.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `tracks` | array or null | no | The tracks to freeze or unfreeze. Left out, the selected tracks. |

Result: [`FreezeResult`](Command-reference-types#freezeresult).

#### `track.ungroup`

**Ungroup Tracks**. Permission: `edit`. Contexts: `global`, `arrangement`, `session`, `track-headers`.

Ungroups a group track (`track`, or the selected track): removes the group track, moves its members back where it was in order, routes each member to Main (or parent group default), and selects the first member. One undo step, named Ungroup Tracks.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-TRACK-007 | `Cmd+Shift+G` | `Ctrl+Shift+G` | `track-headers` | Ungroup the selected group track | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `track` | [`TrackId`](Command-reference-types#trackid) or null | no | The group track to ungroup; the selected track if left out. |

Result: [`TracksUngrouped`](Command-reference-types#tracksungrouped).

### Area `transport`

#### `transport.continue`

**Continue Playback**. Permission: `read`. Contexts: `global`.

Resumes playback from where it last stopped rather than from the insert marker. It does nothing while the song plays. It changes nothing in the project.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-TRANS-002 | `Shift+Space` | `Shift+Space` | `global` | Continue playing from where playback stopped | runs it |

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `transport.insert_marker_to_playhead`

**Move Insert Marker To Playhead**. Permission: `read`. Contexts: `global`, `arrangement`.

Moves the insert marker to the playhead: where the song is playing now, or where playback stopped. Use it to start again later from the current point. It changes nothing in the project.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-033 | `Cmd+Shift+Space` | `Ctrl+Shift+Space` | `arrangement` | Move the insert marker to the play position | runs it |

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `transport.locate`

**Set Arrangement Position**. Permission: `read`. Contexts: `global`.

Moves the insert marker, where playback starts, to `position`, in ticks from the start of the arrangement (705,600 to the quarter note, so bar 2 of a 4/4 song is 2,822,400), as typing into the Control Bar's Arrangement Position fields does. While the song plays, playback jumps there at once; while it's stopped, `transport.continue` still resumes where playback stopped. With `quantized` set, the jump waits while the song plays for the next line of the global launch quantisation and lands on that line's exact frame, as a locator's jump and a click in the scrub area do (the transport spec, R22); with the quantisation off or None, it jumps at once. Position 0 returns to 1.1.1, as the Home key and Return Play Position to 1.1.1 do. A position before 0 is taken as 0. It changes nothing in the project.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-TRANS-005 | `Home`, `Fn+Left` | `Home` | `global` | Move the insert marker to the start | fixes `position` = `0` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `position` | [`Ticks`](Command-reference-types#ticks) | yes | The new insert marker, in ticks from 1.1.1. A position before 1.1.1 is taken as 1.1.1. |
| `quantized` | boolean | no | Whether the jump waits for the next line of the global launch quantisation while the song plays, as a locator's jump and a click in the scrub area do (the transport spec, R22). With it off, or with the quantisation off or None, the jump happens at once. |

Result: nothing (`null`).

#### `transport.play`

**Play**. Permission: `read`. Contexts: `global`.

Starts playback from the insert marker, as the Control Bar's Play button does; while the song plays, starts it again from the insert marker. When the song has a song start time (the transport spec, R21), it starts from that instead and leaves the insert marker where it is. Set the insert marker first with `transport.locate`. With the Arrangement loop on, playback that reaches the loop's end goes on from its start. It changes nothing in the project.

Default keys: none.

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `transport.play_from_insert_marker`

**Play From Insert Marker**. Permission: `read`. Contexts: `global`, `arrangement`.

Starts playback from the insert marker, even when the song has a song start time (the transport spec, R21). Until the arrangement has time selections, this does what `transport.play` does. It changes nothing in the project.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ARR-032 | `Option+Space` | `Ctrl+Space` | `arrangement` | Play from the insert marker in the selected clip | runs it |

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `transport.play_stop`

**Play/Stop**. Permission: `read`. Contexts: `global`.

Stops playback if the song is playing, and otherwise starts it from the insert marker: the space bar, and the Playback menu's Play item, which reads Stop while the song plays. Unlike `transport.stop`, it never returns to 1.1.1. An agent that knows what it wants should use `transport.play` or `transport.stop` instead.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-TRANS-001 | `Space` | `Space` | `global` | Play from the start marker, or stop | runs it |

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `transport.return_to_start`

**Return Play Position to 1.1.1**. Permission: `read`. Contexts: `global`.

Moves the insert marker, where playback starts, back to the start of the arrangement (1.1.1), as the Playback menu's Return Play Position to 1.1.1 does. While the song plays, playback jumps there at once; while it's stopped, `transport.continue` still resumes where playback stopped. The same as `transport.locate` at position 0, which the Home key runs. It changes nothing in the project.

Default keys: none.

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `transport.set_loop`

**Set Loop Brace**. Permission: `edit`. Contexts: `global`, `arrangement`.

Moves the Arrangement loop brace to start at `start` and run for `length` ticks (705,600 to the quarter note; a 4/4 bar is 2,822,400), as the Control Bar's Loop Start and Loop Length fields do. It doesn't switch the loop on or off: use `transport.set_loop_enabled` for that. While the loop is on, playback that reaches the brace's end jumps back to its start; playback that starts at or after the end plays on. The start must be 0 (1.1.1) or later and the length more than 0. The brace is saved with the set, and undo moves it back.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `start` | [`Ticks`](Command-reference-types#ticks) | yes | Where the loop starts: 0 (1.1.1) or later. |
| `length` | [`Ticks`](Command-reference-types#ticks) | yes | How long it is: more than 0. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `transport.set_loop_enabled`

**Arrangement Loop On/Off**. Permission: `edit`. Contexts: `global`, `arrangement`.

Switches the Arrangement loop on or off, as the Control Bar's Loop switch does, leaving the brace where it is. With it on, playback that reaches the brace's end jumps back to its start, on the exact sample, until it's switched off or playback stops. Use `transport.set_loop` to move the brace first. The switch is saved with the set, and undo switches it back.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean | yes | Whether playback loops between the brace's start and end. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `transport.set_metronome_count_in`

**Metronome Count-In**. Permission: `edit`. Contexts: `global`.

Sets the metronome count-in length: `none`, `1_bar`, `2_bars`, or `4_bars`. When enabled, starting playback or recording plays the chosen bars of metronome clicks before the transport moves. The setting is saved with the set, and undo restores it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `count_in` | [`CountIn`](Command-reference-types#countin) | yes | The count-in duration in bars: none, 1 bar, 2 bars, or 4 bars. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `transport.set_metronome_enabled`

**Metronome**. Permission: `edit`. Contexts: `global`.

Switches the metronome on or off, as the Control Bar's Metronome switch and the Playback menu's Metronome item do. When on, the metronome clicks on each beat of the song, with the downbeat accented. The switch is saved with the set, and undo switches it back.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-TRANS-011 | `O` | `O` | `global` | Turn the metronome on or off | toggles `enabled` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean | yes | Whether the metronome clicks during playback. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `transport.set_metronome_only_while_recording`

**Hear Metronome Only While Recording**. Permission: `edit`. Contexts: `global`.

Switches whether the metronome clicks only while recording or during playback as well, as the Playback menu and Metronome Settings menu do. The setting is saved with the set, and undo switches it back.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `only_while_recording` | boolean | yes | When on, clicks only sound while recording. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `transport.set_metronome_rhythm`

**Metronome Rhythm**. Permission: `edit`. Contexts: `global`.

Sets the rhythmic division the metronome clicks at: `auto` (follows the time signature's denominator), `1_bar`, `1/2`, `1/2t`, `1/4`, `1/4t`, `1/8`, `1/8t`, `1/16`, or `1/16t`. If a division exceeds the bar length under the current time signature, clicks follow the auto interval. The setting is saved with the set, and undo restores it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `rhythm` | [`MetronomeRhythm`](Command-reference-types#metronomerhythm) | yes | The rhythm division. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `transport.set_metronome_sound`

**Metronome Sound**. Permission: `edit`. Contexts: `global`.

Chooses the metronome's sound character: `classic`, `click`, or `wood`. All sounds are synthesized in code. The setting is saved with the set, and undo restores it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `sound` | [`MetronomeSound`](Command-reference-types#metronomesound) | yes | The synthesised sound character. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `transport.set_midi_overdub`

**MIDI Arrangement Overdub**. Permission: `edit`. Contexts: `global`.

Switches MIDI Arrangement Overdub on or off, as the Control Bar's overdub switch does. With it on, notes recorded into the Arrangement merge into the MIDI clips already on the track instead of replacing them. The switch is saved with the set, and undo switches it back.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean | yes | When on, MIDI recorded into the Arrangement merges into the clips already there instead of replacing them. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `transport.set_punch_in`

**Punch-In**. Permission: `edit`. Contexts: `global`.

Switches Punch-In on or off, as the Control Bar's Punch-In switch does. With it on, recording into the Arrangement starts at the Arrangement loop brace's start, whether or not the Loop switch is on: playback that starts before the brace records nothing until it reaches the brace, and playback that starts inside the brace records from where it starts. The metronome's "only while recording" setting sounds from the punch-in point. Use `transport.set_loop` to move the brace. The switch is saved with the set, and undo switches it back.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean | yes | Whether recording starts at the brace's start. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `transport.set_punch_out`

**Punch-Out**. Permission: `edit`. Contexts: `global`.

Switches Punch-Out on or off, as the Control Bar's Punch-Out switch does. With it on, recording into the Arrangement ends at the Arrangement loop brace's end, whether or not the Loop switch is on: the recording stops there, playback carries on, and Arrangement Record stays on but writes nothing more. Use `transport.set_loop` to move the brace. The switch is saved with the set, and undo switches it back.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean | yes | Whether recording ends at the brace's end. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `transport.set_recording`

**Set Recording**. Permission: `external`. Contexts: `global`.

Sets whether the transport is recording: while it is, each armed audio track records its input into the project's Samples/Recorded/, each armed MIDI track records the notes it receives, and the recording becomes a clip on its track when it ends; a count-in starts it a bar or more later. With MIDI Arrangement Overdub on, recorded notes merge into the MIDI clips already there. Features like Hear Metronome Only While Recording follow it too. Recording captures input devices, including a microphone, so the person is asked first, whichever way you set it: to stop a recording without asking, run `transport.stop_recording`.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `recording` | boolean | yes | Whether the transport is recording. |

Result: nothing (`null`).

#### `transport.state`

**Transport Status**. Permission: `read`. Contexts: `global`.

Reports what the Control Bar's transport section shows: whether the song plays, the play position and the insert marker (in ticks from 1.1.1, and the Arrangement Position fields' bar.beat.sixteenth), the Arrangement loop's start, length, and switch, the tempo, and the time signature, the metronome, Arrangement Record and whether a take is running or the count-in is sounding, Punch-In and Punch-Out, MIDI Arrangement Overdub, Automation Arm and the mode an Arrangement recording writes control moves in, the recording under way (its armed tracks and dropped frames) and what the last recording came to, and whether the audio engine runs so the transport can play. Every `transport.set_*` setting reads back here. Changes nothing. Use it to check where the song is before and after `transport.play`, `transport.stop`, `transport.locate`, or `transport.set_loop`.

Default keys: none.

Arguments: none (send `{}`).

Result: [`TransportState`](#transportstate).

#### `transport.stop`

**Stop**. Permission: `read`. Contexts: `global`.

Stops playback, as the Control Bar's Stop button does, and keeps the position where it stopped, so `transport.continue` can resume there. Run it again while stopped to return the insert marker and the play position to the start of the arrangement (1.1.1), as pressing Stop twice does. It changes nothing in the project.

Default keys: none.

Arguments: none (send `{}`).

Result: nothing (`null`).

#### `transport.stop_recording`

**Stop Recording**. Permission: `read`. Contexts: `global`.

Stops recording, the same as `transport.set_recording` with `recording` false, and without asking the person. The recording becomes a clip on its track; playback goes on. It does nothing when the transport isn't recording.

Default keys: none.

Arguments: none (send `{}`).

Result: nothing (`null`).

### Area `tuning`

#### `tuning.load`

**Load Tuning**. Permission: `external`. Contexts: `global`.

Reads a Scala `.scl` file, or an `.ascl` file read as one, and makes it the set's tuning in place of any other, as one undo step named "Load Tuning". The set keeps the tuning inside it. A file that holds no pitches, a count that doesn't match its lines, a ratio of 0 or less, or a pseudo-octave at or below the unison is refused with an error naming the problem, and the set's tuning stays as it was. The tuning is named after the file, without its extension, and takes the default reference pitch (octave 3, degree 0, 261.626 Hz) and the 128 notes that put degree 0 of that octave on key 60. With `retune` true, every note of the MIDI clips on tracks that play the tuning moves to the key whose new pitch is nearest the pitch it had; left out, `retune` follows Retune Set On Loading Tuning Systems. The result is the tuning, as `tuning.state` reads it. Reads a file outside the project.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | The `.scl` or `.ascl` file to read, absolute or relative to the app's working directory. The tuning is named after the file, without its extension. |
| `retune` | boolean or null | no | Whether every note of the MIDI clips on tracks that play the tuning moves to the key whose new pitch is nearest the pitch it had. Left out, it follows Retune Set On Loading Tuning Systems. |

Result: [`TuningState`](#tuningstate).

#### `tuning.remove`

**Remove Tuning**. Permission: `destructive`. Contexts: `global`.

Removes the set's tuning, which puts the set back to twelve equal steps. With `retune` true, every note of the MIDI clips on tracks that play the tuning moves to the key nearest the pitch it had under the tuning; with it false the notes keep their keys and may sound other pitches. Refused when the set has no tuning. It is one undo step, named "Remove Tuning", and undo brings the tuning back. `tuning.state` reads it back.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `retune` | boolean | no | Whether the notes are retuned. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `tuning.set`

**Set Tuning**. Permission: `edit`. Contexts: `global`.

Makes a tuning, given whole (`tuning`: its name, description, the `cents` of its degrees above the unison with the pseudo-octave last, optional note `names` and `link`, its `reference` pitch and its `range` of notes), the set's tuning in place of any other. `tuning.load` makes one from a `.scl` or `.ascl` file instead. With `retune` true, every note of the MIDI clips on tracks that play the tuning moves to the key whose new pitch is nearest the pitch it had (the lower key on a tie; of two overlapping notes that land on one key the earlier is shortened, and of two that start together the shorter is deleted); with it false the notes keep their keys. A tuning that breaks the rules (no pitches, a pseudo-octave at or below the unison, a range of more than 128 notes) is refused and the set's tuning stays as it was. It is one undo step, named "Load Tuning", and the set is saved with the tuning inside it. `tuning.state` reads it back.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `tuning` | [`Tuning`](Command-reference-types#tuning) | yes | The tuning. |
| `retune` | boolean | no | Whether the notes are retuned. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `tuning.set_range`

**Set Tuning Range**. Permission: `edit`. Contexts: `global`.

Sets the set's tuning's note range: the `lowest` note, which key 0 plays, and the `highest`, each an `octave` and a `degree`. Given one, the other moves by as many notes, so the number of notes stays; given both, they are the range. A range of more than 128 notes, or one that starts above its end, is refused. Keys above the highest note play nothing. Refused when the set has no tuning. It is one undo step, named "Change Tuning Range". `tuning.state` reads it back.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `highest` | [`TuningNote`](Command-reference-types#tuningnote) or null | no | The highest note. |
| `lowest` | [`TuningNote`](Command-reference-types#tuningnote) or null | no | The lowest note. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `tuning.set_reference`

**Set Tuning Reference Pitch**. Permission: `edit`. Contexts: `global`.

Sets the set's tuning's reference pitch: an `octave`, a `degree` of the tuning and a `frequency` in Hz; a value left out stays as it was. Changing the octave or the degree only names another note as the reference: the frequency becomes that note's present frequency and nothing sounds different. Changing the frequency moves every pitch of the set by one ratio. Refused when the set has no tuning, for a degree the tuning doesn't have, or for a frequency that isn't above 0. It is one undo step, named "Change Reference Pitch". `tuning.state` reads it back.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `degree` | integer or null | no | The reference note's degree. |
| `frequency` | number or null | no | The reference note's frequency in Hz. |
| `octave` | integer or null | no | The reference note's octave. |

Result: [`ChangeSet`](Command-reference-types#changeset).

#### `tuning.state`

**Tuning State**. Permission: `read`. Contexts: `global`.

Reports the set's tuning: its name, description, how many notes it holds to the pseudo-octave, the pitch of each in cents, the pseudo-octave's size, the note names and link where it has them, the reference pitch (octave, degree and frequency in Hz), the note range (the lowest note, which key 0 plays, and the highest) and the frequency of each key 0 to 127 (null for a key above the range, which plays nothing). `tuning` is null when the set plays twelve equal steps. Changes nothing. The commands that change the tuning read back through it.

Default keys: none.

Arguments: none (send `{}`).

Result: [`TuningState`](#tuningstate).

### Area `view`

#### `view.clip_envelope`

**Clip View Envelope**. Permission: `read`. Contexts: `clip-view`, `envelope`.

Chooses the parameter whose envelope the Clip View's Envelopes tab shows and edits, as its device and control choosers do: `target` is a control of the shown clip's track's mixer, one of its sends, or a parameter of a device in its chain, named as `clip.set_envelope_breakpoint` names it; `null` shows none. Changes only the view, so it's no undo step. Editing the envelope is done by the `clip.*envelope*` commands. The result says which parameter shows.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `target` | [`AutomationTarget`](Command-reference-types#automationtarget) or null | no | The parameter of the shown clip's track whose envelope the Envelopes tab shows, or `null` to show none. |

Result: [`ClipViewState`](Command-reference-types#clipviewstate).

#### `view.clip_tab`

**Clip View Tab**. Permission: `read`. Contexts: `clip-view`, `note-editor`, `sample-editor`, `envelope`.

Chooses the tab the Clip View shows for its clip: `notes` (the MIDI Note Editor, Option+Shift+1) or `envelopes` (the clip's envelopes, Option+Shift+2). Left out, `tab` goes on to the next tab and round to the first after the last (Option+Tab). The Clip View shows the clip most recently selected, in the Arrangement or in a Session slot. Changes only the view, so it's no undo step and isn't saved with the set. The result says which tab shows.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-CLIPMODE-001 | `Option+Tab` | `Ctrl+Tab` | `sample-editor` | Switch between the Sample and Envelopes tabs | runs it |
| S-CLIPMODE-002 | `Option+Tab` | `Ctrl+Tab` | `note-editor` | Cycle the Notes, Envelopes and MPE tabs | runs it |
| S-CLIPMODE-003 | `Option+Shift+1` | `Alt+Shift+1` | `clip-view` | Show the Content Editor (the Sample or Notes tab) | fixes `tab` = `"notes"` |
| S-CLIPMODE-004 | `Option+Shift+2` | `Alt+Shift+2` | `clip-view` | Show the Envelope Editor (the Envelopes tab) | fixes `tab` = `"envelopes"` |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `tab` | [`ClipTab`](Command-reference-types#cliptab) or null | no | The tab to show. Left out, the Clip View goes on to the next one. |

Result: [`ClipViewState`](Command-reference-types#clipviewstate).

#### `view.close_plug_in_windows`

**Close All Plug-in Windows**. Permission: `read`. Contexts: `global`.

Closes every open plug-in editor window at once, as View ▸ Close All Plug-in Windows does. It closes editors only: floating native device windows stay as they are, so it changes nothing in the set, isn't an undo step, and is in the read class. It has no key. Returns how many editor windows it closed.

Default keys: none.

Arguments: none (send `{}`).

Result: [`ClosedPlugInWindows`](Command-reference-types#closedpluginwindows).

#### `view.draw_mode`

**Draw Mode**. Permission: `read`. Contexts: `global`.

Switches Draw Mode (B; Options ▸ Draw Mode), which changes what a click in the MIDI Note Editor's note area does: with it on, clicking empty grid adds a note one grid step long, and clicking a note removes it; with it off, clicking selects. Changes nothing in the set and isn't an undo step. The result says whether it's on.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-GRID-001 | `B` | `B` | `global` | Toggle Draw Mode | runs it |

Arguments: none (send `{}`).

Result: [`ClipViewState`](Command-reference-types#clipviewstate).

#### `view.expand_clip_view`

**Expand Clip View**. Permission: `read`. Contexts: `clip-view`.

Gives the Clip View its largest height, the one that leaves the main view 80 points, and run again gives back the height it had before. Refused while the Clip View is hidden. Dragging the detail area's top edge, or hiding the Clip View, ends the expansion. Changes nothing in the set and isn't an undo step. The result is the detail area's state, whose `expanded` says which way it went. With the second window open it acts on the window `window` names, `main` or `second`, and on the window with the focus without it.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-NOTE-030 | `Cmd+Option+E` | `Ctrl+Alt+E` | `clip-view` | Expand the Clip View to full size | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `window` | [`WindowName`](Command-reference-types#windowname) or null | no | The window to act on, `main` or `second`. Left out, the window with the focus. |

Result: [`DetailState`](Command-reference-types#detailstate).

#### `view.fold_notes`

**Fold to Notes**. Permission: `read`. Contexts: `clip-view`, `note-editor`.

Folds or unfolds the MIDI Note Editor (F, View ▸ Fold to Notes): while it's folded, the editor shows only the key rows that hold notes, one under the next, and not the empty rows between them. `clip` names the clip; left out, the one the editor shows. `folded` says which way; left out, it switches. Folding changes nothing in the set and isn't an undo step: it's saved with the set beside the song, so it's there again when the set is reopened. The result says whether the editor is folded now.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-NOTE-038 | `F` | `F` | `note-editor` | Fold the editor to the key tracks that hold notes | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `clip` | [`ClipId`](Command-reference-types#clipid) or null | no | The MIDI clip. Left out, the one the Clip View shows (the Arrangement's selected clip). |
| `folded` | boolean or null | no | Fold (true) or unfold (false); switches if left out. |

Result: [`ClipViewState`](Command-reference-types#clipviewstate).

#### `view.full_screen`

**Full Screen**. Permission: `read`. Contexts: `global`.

Switches the main window into or out of full-screen mode. Changes nothing in the set. With the second window open it acts on the window `window` names, `main` or `second`, and on the window with the focus without it.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-VIEW-001 | `Ctrl+Cmd+F` | `F11` | `global` | Toggle full-screen mode | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `window` | [`WindowName`](Command-reference-types#windowname) or null | no | The window to act on, `main` or `second`. Left out, the window with the focus. |

Result: [`ViewResult`](Command-reference-types#viewresult).

#### `view.lane`

**Note Editor Lane**. Permission: `read`. Contexts: `clip-view`, `note-editor`.

Makes one of the MIDI Note Editor's expression lanes the active lane, whose controls the footer shows, and shows it: `velocity` (the default), `chance` or `release_velocity`; `velocity_deviation` is the Velocity lane, which shows it. Choosing a lane in the Lane Selector does the same. Changes only the view, so it's no undo step and isn't saved with the set.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `lane` | [`NoteField`](Command-reference-types#notefield) | yes | Which value the lane shows. |

Result: [`ClipViewState`](Command-reference-types#clipviewstate).

#### `view.lanes`

**Expression Lanes**. Permission: `read`. Contexts: `clip-view`, `note-editor`.

Shows, hides and swaps the MIDI Note Editor's expression lanes (`velocity`, `chance`, `release_velocity`, always in that order from the top), and holds Randomize's amounts. With `lane`: `show` shows or hides it as the Lane Selector does (left out, it switches), `swap` hides it and shows in its place the first hidden lane after it, going round to the first (Swap Lane in the lane header's menu), and `amount` sets its Randomize amount, 0 to 127, or 0 to 100 (a percentage) for `chance`. `all` is the Show/Hide All Expression Editors switch: `false` hides every lane and `true` shows them again as they were. A new editor shows the Velocity lane alone, with every amount 0. Changes only the view, so it's no undo step and isn't saved with the set. The result is the Clip View's state, which lists the lanes shown.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `all` | boolean or null | no | The Show/Hide All Expression Editors switch: `false` hides every lane and `true` shows them again as they were; left out, nothing changes. |
| `amount` | integer or null | no | With `lane`: set its Randomize amount, 0 to 127, or 0 to 100 (a percentage) for `chance`. |
| `lane` | [`NoteField`](Command-reference-types#notefield) or null | no | The lane the other fields but `all` act on: `velocity`, `chance` or `release_velocity` (`velocity_deviation` is the Velocity lane). |
| `show` | boolean or null | no | With `lane`: show it (`true`) or hide it (`false`); left out, the Lane Selector's choice, which switches it. Showing a lane makes it the active lane. |
| `swap` | boolean or null | no | With `lane`: hide it and show in its place the first hidden lane after it, going round to the first (the lane header's Swap Lane). |

Result: [`ClipViewState`](Command-reference-types#clipviewstate).

#### `view.set_browser_width`

**Set Browser Width**. Permission: `read`. Contexts: `global`.

Sets the browser's width to `points`, in points at 100% zoom, as dragging the browser's right edge does one frame at a time; a width outside 70 to 4000 points is brought within them, and a window too narrow for it shows the browser narrower, leaving the main view 160 points. Both windows' browsers take it, and it is kept for the next start. Read in `view.state`'s `window.browser_width`. Changes nothing in the set and isn't an undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `points` | number | yes | The browser's width in points at 100%, from 70 to 4000. |

Result: [`ViewResult`](Command-reference-types#viewresult).

#### `view.set_detail_height`

**Set Clip View Height**. Permission: `read`. Contexts: `global`.

Sets the Clip View's height to `points`, in points at 100% zoom and at least 100, as dragging the detail area's top edge does one frame at a time; a window too short for it shows the Clip View less tall, down to 100 points. Ends an expansion. The Device View's height doesn't change. Changes nothing in the set and isn't an undo step. The result is the detail area's state. With the second window open it acts on the window `window` names, `main` or `second`, and on the window with the focus without it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `points` | number | yes | The Clip View's height in points at 100%, at least 100. |
| `window` | [`WindowName`](Command-reference-types#windowname) or null | no | The window whose detail area it sets, `main` or `second`. Left out, the window with the focus. |

Result: [`DetailState`](Command-reference-types#detailstate).

#### `view.set_plugin_list_only_missing`

**Show Only Missing Plug-Ins**. Permission: `read`. Contexts: `global`.

Switches Show Only Missing in the list of the set's plug-ins: while it is on, only the plug-ins this computer doesn't have show. `only_missing` says which way; left out, it switches. Changes only the view: it isn't saved with the set and isn't an undo step. The result says whether it shows and whether Show Only Missing is on.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `only_missing` | boolean or null | no | Show only the plug-ins this computer doesn't have (true) or all of them (false); switches if left out. |

Result: [`PluginListState`](Command-reference-types#pluginliststate).

#### `view.set_zoom`

**Zoom**. Permission: `edit`. Contexts: `global`, `settings`.

Sets the interface zoom to `percent`, a whole percentage from 50 to 200, as the Zoom setting on the Settings window's Display & Input page does: every window's panes, controls, and text scale together and keep their places, and the main window grows if it's smaller than its minimum size at that zoom (as far as the screen allows). The result's `zoom` is the new zoom as a factor, 1.5 for 150%. The zoom is kept for the next start. Changes nothing in the set and isn't an undo step. With the second window open it acts on the window `window` names, `main` or `second`, and on the window with the focus without it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `percent` | integer from 50 to 200 | yes | The interface zoom as a whole percentage, from 50 to 200; 100 is the size layout.md measures Live at. |
| `window` | [`WindowName`](Command-reference-types#windowname) or null | no | The window to zoom, `main` or `second`; `second` while the second window is closed sets the zoom it opens at. Left out, the window with the focus. |

Result: [`ViewResult`](Command-reference-types#viewresult).

#### `view.show_detail_views`

**Show Clip and Device View**. Permission: `read`. Contexts: `global`.

Shows the Clip View and the Device View together, the Clip View above the Device View, as Option-click (Alt-click) on either view's toggle does. With both showing already it changes nothing. Changes nothing in the set and isn't an undo step. The result is the detail area's state. With the second window open it acts on the window `window` names, `main` or `second`, and on the window with the focus without it.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-VIEW-005 | `Option+click a view toggle` | `Alt+click a view toggle` | `global` | Show Device View and Clip View together (stack them) | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `window` | [`WindowName`](Command-reference-types#windowname) or null | no | The window to act on, `main` or `second`. Left out, the window with the focus. |

Result: [`DetailState`](Command-reference-types#detailstate).

#### `view.state`

**View State**. Permission: `read`. Contexts: `global`.

Reports what the view commands switch: the main view (Arrangement or Session), whether the browser and the Info View show, full-screen mode and the zoom (`view.toggle_session_arrangement`, `view.toggle_browser`, `view.toggle_info_view`, `view.full_screen`, `view.set_zoom`), the Clip View with Draw Mode, the lane, Fold and the selected notes (`view.toggle_clip_view`, `view.draw_mode`, `view.lane`, `view.fold_notes`), the detail area under `detail`: which of the Clip View and the Device View show, the Clip View's height and where the focus is (`view.toggle_clip_view`, `view.toggle_device_view`, `view.show_detail_views`, `view.switch_detail_view`, `view.toggle_detail_area`, `view.expand_clip_view`, `view.set_detail_height`, `focus.clip_view`, `focus.device_view`), the assistant's panel, the Undo History (`view.toggle_undo_history`), the Save History (`view.toggle_save_history`), whether plug-in windows are shown (`view.toggle_plug_in_windows`), the second window under `second_window`: whether it is open, its main view, browser, full-screen mode, zoom, frame and detail area (`view.toggle_second_window`, and the commands above with `window` set to `second`), and `focused_window`, `main` or `second`, the window the commands that act on one window act on without `window`. Changes nothing. The Arrangement's own view is in `arrangement.state`, the Mixer's in `mixer_view.state`, the Session View's in `session.state` and the Device View's in `device_view.state`.

Default keys: none.

Arguments: none (send `{}`).

Result: [`ViewState`](#viewstate).

#### `view.switch_detail_view`

**Toggle Clip/Device View**. Permission: `read`. Contexts: `global`.

With one of the Clip View and the Device View showing, shows the other in its place; with both showing, moves the keyboard focus to the Clip View's editor if the Device View has it, and to the Device View otherwise; with neither showing, shows the view that showed alone last, the Device View in a new session. Shift+Tab does this while Use Tab Key to Move Focus is off; F12 does it always. Changes nothing in the set and isn't an undo step. The result is the detail area's state. With the second window open it acts on the window `window` names, `main` or `second`, and on the window with the focus without it.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-VIEW-004 | `Shift+Tab`, `F12` | `Shift+Tab`, `F12` | `global` | Switch the detail area between Device View and Clip View | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `window` | [`WindowName`](Command-reference-types#windowname) or null | no | The window to act on, `main` or `second`. Left out, the window with the focus. |

Result: [`DetailState`](Command-reference-types#detailstate).

#### `view.toggle_assistant`

**Assistant**. Permission: `read`. Contexts: `global`.

Opens or closes the built-in assistant's panel: a full-height pane at the main window's right edge, beside the main view, the detail area and the Status Bar, or a window of its own while the person has floated it. The Control Bar's last control and the View menu's Assistant item do the same. A new session starts with it closed. Changes nothing in the set and isn't an undo step. It belongs to the person using the app, so the agent API refuses it.

Default keys: none.

Arguments: none (send `{}`).

Result: [`AssistantPanelState`](Command-reference-types#assistantpanelstate).

#### `view.toggle_browser`

**Browser**. Permission: `read`. Contexts: `global`.

Shows or hides the browser at the left of the main window; the main view widens to fill its place. Changes nothing in the set. With the second window open it acts on the window `window` names, `main` or `second`, and on the window with the focus without it.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-VIEW-010 | `Cmd+Option+B`, `Cmd+Option+5` | `Ctrl+Alt+B`, `Ctrl+Alt+5` | `global` | Show or hide the browser | runs it |
| S-BRW-002 | `Cmd+Option+B` | `Ctrl+Alt+B` | `global` | Show or hide the browser | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `window` | [`WindowName`](Command-reference-types#windowname) or null | no | The window to act on, `main` or `second`. Left out, the window with the focus. |

Result: [`ViewResult`](Command-reference-types#viewresult).

#### `view.toggle_clip_view`

**Clip View**. Permission: `read`. Contexts: `global`.

Shows or hides the Clip View in the detail area, which holds the MIDI Note Editor for the Arrangement's selected MIDI clip, and leaves the Device View as it is: with the Device View showing, showing the Clip View stacks it above the Device View. It shows the clip the Arrangement has selected, with its notes, and selecting another MIDI clip switches the editor to it, clearing the note selection. Changes nothing in the set and isn't an undo step. The result is the detail area's state, as `view.state` reports it under `detail`. With the second window open it acts on the window `window` names, `main` or `second`, and on the window with the focus without it.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-VIEW-015 | `Cmd+Option+3` | `Ctrl+Alt+3` | `global` | Show or hide the Clip View | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `window` | [`WindowName`](Command-reference-types#windowname) or null | no | The window to act on, `main` or `second`. Left out, the window with the focus. |

Result: [`DetailState`](Command-reference-types#detailstate).

#### `view.toggle_detail_area`

**Hide Device View**. Permission: `read`. Contexts: `global`.

Hides whichever of the Clip View and the Device View show, and run again shows the same ones again; with neither showing and nothing hidden this way, shows the Device View. The View menu's item reads Hide or Show followed by the views it would hide or bring back. Changes nothing in the set and isn't an undo step. The result is the detail area's state. With the second window open it acts on the window `window` names, `main` or `second`, and on the window with the focus without it.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-VIEW-022 | `Cmd+Option+L` | `Ctrl+Alt+L` | `global` | Hide or show the detail area (the Clip View or Device View) | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `window` | [`WindowName`](Command-reference-types#windowname) or null | no | The window to act on, `main` or `second`. Left out, the window with the focus. |

Result: [`DetailState`](Command-reference-types#detailstate).

#### `view.toggle_device_view`

**Device View**. Permission: `read`. Contexts: `global`.

Shows or hides the Device View in the detail area, which shows the selected track's devices, and leaves the Clip View as it is: with the Clip View showing, showing the Device View stacks it below the Clip View. Changes nothing in the set and isn't an undo step. The result is the detail area's state, as `view.state` reports it under `detail`. With the second window open it acts on the window `window` names, `main` or `second`, and on the window with the focus without it.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-VIEW-016 | `Cmd+Option+4` | `Ctrl+Alt+4` | `global` | Show or hide the Device View | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `window` | [`WindowName`](Command-reference-types#windowname) or null | no | The window to act on, `main` or `second`. Left out, the window with the focus. |

Result: [`DetailState`](Command-reference-types#detailstate).

#### `view.toggle_file_manager`

**File Manager**. Permission: `read`. Contexts: `global`.

Shows the File Manager in the detail area's place, or hides it, as File ▸ Manage Files and View ▸ File Manager do. `view` chooses which files it lists: "set" for the open set's, "project" for a project folder's, "user-library" for the User Library's. `project` names the project folder Manage Project works on, when it isn't the open set's. The File Manager's state is view state: it isn't saved in the set and it isn't an undo step.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `open` | boolean or null | no | Whether it shows (`true`) or hides (`false`). Left out, it shows when it is hidden and hides when it shows. |
| `project` | string or null | no | The project folder Manage Project shows, when it isn't the open set's. |
| `view` | [`Scope`](Command-reference-types#scope) or null | no | Which files the File Manager shows: "set", "project" or "user-library". Left out, it keeps the view it shows. |

Result: [`FileManagerState`](Command-reference-types#filemanagerstate).

#### `view.toggle_full_height_browser`

**Full-Height Browser**. Permission: `edit`. Contexts: `global`.

Runs the browser column from under the Control Bar down to the Status Bar, instead of to the detail area's top; the Info View and the Clip or Device View stay open, under the main view to the browser's right. Calling it again puts the column back. Kept for the next start. Read in `view.state`'s `window.full_height_browser`. Changes nothing in the set.

Default keys: none.

Arguments: none (send `{}`).

Result: [`ViewResult`](Command-reference-types#viewresult).

#### `view.toggle_info_view`

**Info**. Permission: `read`. Contexts: `global`.

Shows or hides the Info View at the bottom left of the main window, which reads whatever the pointer is over: the control's name, the help text of the command it runs, and its key on a separate line, and shows nothing while the pointer is over empty space. A new set opens with it shown, as in Live. Changes nothing in the set and isn't an undo step.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-VIEW-008 | `Shift+Slash` | `Shift+Slash` | `global` | Show or hide the Info View | runs it |

Arguments: none (send `{}`).

Result: [`ViewResult`](Command-reference-types#viewresult).

#### `view.toggle_plug_in_windows`

**Plug-In Windows**. Permission: `read`. Contexts: `global`.

Shows or hides every floating device's window and every plug-in's editor window at once, as View ▸ Plug-In Windows does for Live's plug-in windows (Cmd-Option-P); switches unless `shown` says which. Hidden windows' devices still float, and a hidden editor stays open: it isn't docking or closing, isn't an undo step, and changes nothing in the set. Floating a device shows the windows again. Only runs while a device floats or a plug-in window is open. The result's `on` is whether they're shown afterwards.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-DEV-009 | `Cmd+Option+P` | `Ctrl+Alt+P` | `global` | Show or hide all open plug-in windows | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `shown` | boolean or null | no | Show (true) or hide (false) them; switches if left out. |

Result: [`SwitchResult`](Command-reference-types#switchresult).

#### `view.toggle_plugin_list`

**Plug-In List**. Permission: `read`. Contexts: `global`.

Shows or hides the list of the set's plug-ins in the detail area's place, where the File Manager opens (L-OTH-002), in front of the Clip or Device View. The list holds every plug-in the set uses, with its format, vendor, version, the preset names its devices hold, the tracks it is on, and whether this computer has it. Whether it shows is view state: it isn't saved with the set and isn't an undo step. The result says whether it shows and whether Show Only Missing is on.

Default keys: none.

Arguments: none (send `{}`).

Result: [`PluginListState`](Command-reference-types#pluginliststate).

#### `view.toggle_save_history`

**Save History**. Permission: `read`. Contexts: `global`.

Shows or hides the Save History panel at the right of the main window, where the Undo History opens (showing one hides the other). The panel lists the open set's save points, then its saved versions, newest first; `set.save_history` lists the same rows and `set.restore` restores one. Whether it shows is view state: it isn't saved with the set and isn't an undo step. Changes nothing in the set.

Default keys: none.

Arguments: none (send `{}`).

Result: [`SaveHistoryState`](Command-reference-types#savehistorystate).

#### `view.toggle_second_window`

**Second Window**. Permission: `read`. Contexts: `global`.

Opens the second window, or closes it if it is open: a window with its own Control Bar, main view, detail area and Status Bar, showing the main view the main window doesn't (the Arrangement View while the main window shows the Session View), without the browser. It opens at 990 by 703 points the first time and afterwards where and as big as it was. Both windows show one set. Closing it moves its Clip and Device Views into the main window. Whether it is open is saved with the set, but isn't an undo step and doesn't change the set. The result is the second window's state, as `view.state` reports it under `second_window`.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-VIEW-002 | `Cmd+Shift+W` | `Ctrl+Shift+W` | `global` | Show or hide the second window | runs it |

Arguments: none (send `{}`).

Result: [`SecondWindowState`](Command-reference-types#secondwindowstate).

#### `view.toggle_session_arrangement`

**Toggle Arrangement/Session View**. Permission: `read`. Contexts: `global`.

Switches the main view between the Arrangement View and the Session View. A new set opens in the Arrangement View. With the second window open, the two windows swap their main views. Which main view the main window shows is saved with the set, but switching it isn't an undo step and doesn't change the set.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-VIEW-003 | `Tab` | `Tab` | `global` | Switch between Session and Arrangement (when Tab doesn't move focus) | runs it |

Arguments: none (send `{}`).

Result: [`ViewResult`](Command-reference-types#viewresult).

#### `view.toggle_undo_history`

**Undo History**. Permission: `read`. Contexts: `global`.

Shows or hides the Undo History panel at the right of the main window, in the column the Learn View uses. The panel lists the set's steps, newest first, with the ones that can be redone greyed, and clicking a row returns the set to that point. Whether it shows is view state: it isn't saved with the set and isn't an undo step. Changes nothing in the set.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-VIEW-021 | `Cmd+Option+Z` | `Ctrl+Alt+Z` | `global` | Open the Undo History | runs it |

Arguments: none (send `{}`).

Result: [`UndoHistoryState`](Command-reference-types#undohistorystate).

#### `view.zoom_in`

**Zoom In**. Permission: `edit`. Contexts: `global`.

Makes the whole interface larger by one step of 10%, up to 200%: every window's panes, controls, and text scale together and keep their places. From a zoom between steps it goes to the next step up. The zoom is kept for the next start. Changes nothing in the set and isn't an undo step. With the second window open it acts on the window `window` names, `main` or `second`, and on the window with the focus without it.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ZOOM-001 | `Cmd+Plus` | `Ctrl+Plus` | `global` | Zoom the interface in | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `window` | [`WindowName`](Command-reference-types#windowname) or null | no | The window to act on, `main` or `second`. Left out, the window with the focus. |

Result: [`ViewResult`](Command-reference-types#viewresult).

#### `view.zoom_out`

**Zoom Out**. Permission: `edit`. Contexts: `global`.

Makes the whole interface smaller by one step of 10%, down to 50%: every window's panes, controls, and text scale together and keep their places. From a zoom between steps it goes to the next step down. The zoom is kept for the next start. Changes nothing in the set and isn't an undo step. With the second window open it acts on the window `window` names, `main` or `second`, and on the window with the focus without it.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-ZOOM-002 | `Cmd+Minus` | `Ctrl+Minus` | `global` | Zoom the interface out | runs it |

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `window` | [`WindowName`](Command-reference-types#windowname) or null | no | The window to act on, `main` or `second`. Left out, the window with the focus. |

Result: [`ViewResult`](Command-reference-types#viewresult).

#### `view.zoom_reset`

**Reset Zoom to 100%**. Permission: `edit`. Contexts: `global`.

Returns the interface zoom to 100%, the size Live's layout is measured at. The zoom is kept for the next start. Changes nothing in the set and isn't an undo step. With the second window open it acts on the window `window` names, `main` or `second`, and on the window with the focus without it.

Default keys: none.

Arguments:

| Name | Type | Required | Description |
|---|---|---|---|
| `window` | [`WindowName`](Command-reference-types#windowname) or null | no | The window to act on, `main` or `second`. Left out, the window with the focus. |

Result: [`ViewResult`](Command-reference-types#viewresult).

### Area `window`

#### `window.close`

**Close Window**. Permission: `read`. Contexts: `global`, `dialog`, `settings`.

Closes the frontmost secondary window, such as the Settings window. The main window stays open; quit to close it. From the keyboard or the File menu it acts only while a secondary window is in front, as in Live, where Close Window is disabled with only the main window open.

Default keys:

| Shortcut | macOS | Windows | Context | Action in the reference | Binding |
|---|---|---|---|---|---|
| S-FILE-009 | `Cmd+W` | `Ctrl+W` | `global` | Close the frontmost window | runs it |
| S-VIEW-020 | `Esc` | `Esc` | `dialog` | Close the frontmost window or dialog | runs it |
| S-SET-007 | `Esc` | `Esc` | `settings` | Close the Settings window | runs it |

Arguments: none (send `{}`).

Result: nothing (`null`).

