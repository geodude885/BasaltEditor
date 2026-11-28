<script lang="ts">
  import { alphaOf, coloursOf, endOf, laneOf, zoneOf } from "../../model/chart";
  import { DIFFICULTIES, LANE_COLOURS, LANE_GUTTER, MAPS, WALL_COLOUR, WALL_DEFAULT } from "../../model/constants";
  import {
    resizeLane, setArenaSpot, setLane, setLaneColour, setMusic, setRules, setSound, setTopLevelValueOrRemoveIfEmpty, setWallsShown, setZone,
    type StructureSound,
  } from "../../model/edits";
  import { density } from "../../model/problems";
  import { round } from "../../model/tempo";
  import type { LoadedChart } from "../../model/types";
  import { endWithSong, toast } from "../../store/actions";
  import { doc } from "../../store/document.svelte";
  import { session } from "../../store/session.svelte";
  import { ui } from "../../store/ui.svelte";
  import { chooseCover, newChart } from "../../store/files";
  import { library } from "../../store/library.svelte";
  import SongPicker from "../SongPicker.svelte";
  import { songLength } from "../../store/playback";
  import { checked, num, optionalNum, text } from "../fields";

  const c = $derived(doc.chart);
  const lane = $derived(laneOf(c));
  const arena = $derived(c.arena ?? { map: "ring" as const, at: { x: 0, z: -6, facing: 0 } });
  const stats = $derived(density(c, doc.tempo));
  const end = $derived(endOf(c, doc.tempo));
  const colours = $derived(coloursOf(c));
  const song = $derived(session.song?.buffer ? songLength() : null);
  const walls = $derived(colours.walls);
  const m = $derived(c.music);

  const set = <K extends keyof LoadedChart>(key: K, value: LoadedChart[K] | undefined | "") =>
    doc.change([key], () => setTopLevelValueOrRemoveIfEmpty(c, key, value));
  const changeColours = (mutate: () => void) => doc.change(["colours"], mutate);

  /** Structure sounds a chart can turn down: judged by ear, so sliders rather than numbers. */
  const SOUNDS: [StructureSound, string, string][] = [
    ["spawn", "Spawn", "Structures rising or appearing as they spawn"],
    ["slide", "Slide", "Grounded structures scraping along the floor"],
    ["flight", "Flight", "The whoosh in the air, and the launch sound"],
    ["grounded", "Landing", "Landing on, or lifting off, the floor"],
  ];

  function setLength(length: number): void {
    if (!(length > 2) || Math.abs(length - lane.length) < 0.001) return;
    doc.change([], () => resizeLane(c, length));
    toast(`Lane is now ${length} m, events moved to fit`);
  }
</script>

{#if ui.confirmNew}
  <div class="confirm">
    Start a new chart? {library.available ? "This one stays in Your charts." : "Changes to this one that aren't saved will be lost."}
    <button class="primary" onclick={() => { ui.confirmNew = false; void newChart(); }}>Start new</button>
    <button onclick={() => { ui.confirmNew = false; }}>Keep editing</button>
  </div>
{/if}

<div class="cards">
  <div class="stat"><b>{stats.shots}</b><span>projectiles</span></div>
  <div class="stat"><b>{stats.average.toFixed(2)}</b><span>per second</span></div>
  <div class="stat"><b>{stats.peak.toFixed(1)}</b><span>busiest 2 s, per s</span></div>
  <div class="stat"><b>{round(end, 1)}s</b><span>long</span></div>
</div>

<h3>About</h3>
<div class="grid2">
  <label><span>Name</span><input value={c.name ?? ""} onchange={e => set("name", text(e))} /></label>
  <label><span>Author</span><input value={c.author ?? ""} onchange={e => set("author", text(e))} /></label>
  <label><span>Difficulty</span>
    <input list="difficulties" value={c.difficulty ?? ""} onchange={e => set("difficulty", text(e))} />
    <datalist id="difficulties">{#each DIFFICULTIES as d (d)}<option>{d}</option>{/each}</datalist>
  </label>
  <label><span>Ends at (s)</span><input type="number" step="0.5" value={c.end ?? ""} placeholder="3 s after the last event" onchange={e => set("end", optionalNum(e))} /></label>
</div>
<label><span>Description</span><input value={c.description ?? ""} onchange={e => set("description", text(e))} /></label>
{#if song != null && song - end > 1}
  <div class="confirm">The battle ends at {round(end, 1)} s, but the song runs to {round(song, 1)} s. <button onclick={endWithSong}>End with the song</button></div>
{/if}

<h3>Arena and lane</h3>
<div class="grid3">
  <label><span>Map</span>
    <select value={(arena.map ?? "ring").toLowerCase()} onchange={e => doc.change(["arena"], () => { c.arena = { map: text(e) as (typeof MAPS)[number] }; })}>
      {#each MAPS as m (m)}<option>{m}</option>{/each}
    </select>
  </label>
  <label><span>Length m</span><input type="number" step="1" min="3" value={lane.length} onchange={e => setLength(num(e))} /></label>
  <label><span>Width m</span><input type="number" step="0.5" min="1" value={lane.width} onchange={e => doc.change(["lane"], () => setLane(c, { width: num(e) }))} /></label>
  <label title="Room beside the lane on each side before its walls. 0 puts the walls on the lane's edges"><span>Gutter m</span><input type="number" step="0.1" min="0" value={c.lane?.gutter ?? ""} placeholder={String(LANE_GUTTER)} onchange={e => doc.change(["lane"], () => setLane(c, { gutter: optionalNum(e) ?? LANE_GUTTER }))} /></label>
</div>
<div class="grid3">
  <label><span>Start x</span><input type="number" step="0.1" value={arena.at?.x ?? ""} placeholder="0 (the map's centre)" onchange={e => doc.change(["arena"], () => setArenaSpot(c, optionalNum(e), arena.at?.z, arena.at?.facing))} /></label>
  <label><span>Start z</span><input type="number" step="0.1" value={arena.at?.z ?? ""} placeholder="0" onchange={e => doc.change(["arena"], () => setArenaSpot(c, arena.at?.x, optionalNum(e), arena.at?.facing))} /></label>
  <label><span>Facing °</span><input type="number" step="5" value={arena.at?.facing ?? ""} placeholder="0 (north)" onchange={e => doc.change(["arena"], () => setArenaSpot(c, arena.at?.x, arena.at?.z, optionalNum(e)))} /></label>
</div>
<div class="note">Easiest in game: turn on Chart editing, press SETUP on the picker, walk the lane, then SAVE.</div>

<h3>Your zone and rules</h3>
<div class="grid3">
  <label><span>Zone length m</span><input type="number" step="0.5" min="0.5" value={c.playerZone?.length ?? ""} placeholder={String(zoneOf(c).length)} onchange={e => doc.change(["playerZone"], () => setZone(c, optionalNum(e), c.playerZone?.height))} /></label>
  <label><span>Zone height m</span><input type="number" step="0.5" min="1" value={c.playerZone?.height ?? ""} placeholder="3.5" onchange={e => doc.change(["playerZone"], () => setZone(c, c.playerZone?.length, optionalNum(e)))} /></label>
  <label><span>Clean up still structures after s</span><input type="number" step="0.5" min="0" value={c.rules?.breakStillAfter ?? ""} placeholder="3 (0 = never)" onchange={e => doc.change(["rules"], () => setRules(c, c.rules?.playerSpawns ?? "all", optionalNum(e), c.rules?.breakBehind))} /></label>
  <label><span>You may spawn</span>
    <select value={(c.rules?.playerSpawns ?? "all").toLowerCase()} onchange={e => doc.change(["rules"], () => setRules(c, text(e), c.rules?.breakStillAfter, c.rules?.breakBehind))}>
      <option value="all">everything</option><option value="discs">discs only</option><option value="none">nothing (moves only)</option>
    </select>
  </label>
  <label title="Quietly breaks any structure wholly past the player's end of the lane, including ones they spawn behind themselves"><span>Break structures behind player</span><input type="checkbox" checked={!!c.rules?.breakBehind} onchange={e => doc.change(["rules"], () => setRules(c, c.rules?.playerSpawns ?? "all", c.rules?.breakStillAfter, checked(e)))} /></label>
</div>
<div class="note">You cannot go past the zone's line or above its height. Structures and actors pass through both.</div>

<h3>Structure sounds</h3>
<div class="grid2">
  {#each SOUNDS as [key, label, hint] (key)}
    <label title={hint}>
      <span>{label} {Math.round((c.sounds?.[key] ?? 1) * 100)}%</span>
      <input type="range" min="0" max="1" step="0.05" value={c.sounds?.[key] ?? 1}
        onchange={e => doc.change(["sounds"], () => setSound(c, key, num(e)))} />
    </label>
  {/each}
</div>
<div class="note">Turn the slide down when many grounded structures scrape at once. Breaks and hits keep the game's volume. These apply to the player's own structures too while the chart plays.</div>

<h3>Lane colours</h3>
<div class="grid2">
  {#each LANE_COLOURS as [key, label, mine] (key)}
    <label>
      <span>{label}{#if colours[key]} <a href="#default" onclick={e => { e.preventDefault(); changeColours(() => setLaneColour(c, key, undefined)); }}>default</a>{/if}</span>
      <input type="color" value={(colours[key] ?? mine).slice(0, 7)} onchange={e => changeColours(() => setLaneColour(c, key, text(e)))} />
    </label>
  {/each}
</div>
<div class="grid3">
  <label><span>Show walls</span><input type="checkbox" checked={!!walls} onchange={e => changeColours(() => setWallsShown(c, checked(e), (walls ?? WALL_COLOUR).slice(0, 7), alphaOf(walls ?? WALL_DEFAULT)))} /></label>
  <label><span>Wall colour</span><input type="color" disabled={!walls} value={(walls ?? WALL_COLOUR).slice(0, 7)} onchange={e => changeColours(() => setWallsShown(c, true, text(e), alphaOf(walls)))} /></label>
  <label><span>Wall opacity {Math.round(alphaOf(walls ?? WALL_DEFAULT) * 100)}%</span>
    <input type="range" min="0.05" max="0.8" step="0.05" disabled={!walls} value={alphaOf(walls ?? WALL_DEFAULT)} onchange={e => changeColours(() => setWallsShown(c, true, (walls ?? WALL_COLOUR).slice(0, 7), num(e)))} />
  </label>
</div>
<div class="note">Walls are invisible unless shown: then a see-through pane marks each one, as high as your zone.</div>

<h3>Song and cover</h3>
<SongPicker />
<div class="grid2">
  <label><span>Chart starts at song s</span><input type="number" step="0.01" value={m?.offset ?? 0} onchange={e => doc.change(["music"], () => setMusic(c, m?.file ?? "", num(e), m?.volume ?? 1))} /></label>
  <label><span>Volume</span><input type="number" step="0.05" min="0" max="1" value={m?.volume ?? 1} onchange={e => doc.change(["music"], () => setMusic(c, m?.file ?? "", m?.offset ?? 0, num(e)))} /></label>
</div>
<div class="note">
  {#if (m?.offset ?? 0) < 0}
    Silence first: the song starts {round(-(m?.offset ?? 0), 2)} s into the chart.
  {:else}
    Skip an intro, or line beat 1 up with the first downbeat. A negative start adds silence before the song.
  {/if}
</div>
<div class="grid2">
  <div class="cover">
    <label><span>Cover image</span><input value={c.cover ?? ""} placeholder="cover.png" onchange={e => set("cover", text(e).trim() || undefined)} /></label>
    <button onclick={chooseCover}>{c.cover ? "Change cover…" : "Choose cover…"}</button>
  </div>
  {#if session.cover}
    <img src={session.cover} alt="Cover" />
  {:else}
    <div class="note">Choose a PNG or JPEG to see it here.</div>
  {/if}
</div>

<style>
  .cards { display: grid; grid-template-columns: repeat(auto-fill, minmax(150px, 1fr)); gap: 8px; }
  .stat { display: grid; gap: 2px; padding: 8px 10px; border: 1px solid var(--line); border-radius: 8px; }
  .stat b { font: 600 20px var(--mono); font-variant-numeric: tabular-nums; }
  .stat span { font-size: 11px; color: var(--text-dim); text-transform: uppercase; letter-spacing: .05em; }
  img { max-height: 96px; max-width: 100%; border-radius: 6px; }
  .cover { display: grid; gap: 6px; align-content: start; }
</style>
