<script lang="ts">
  import { EmojiPicker } from '@gyen/frimousse';
  import EditableSpan from '#lib/editableSpan.svelte';
  import * as Field from "#lib/components/ui/field/index.js";
  import { Input } from "#lib/components/ui/input/index.js";
  
  


  // a bit of an anti-pattern to design around editing this everywhere...
  
  let editing_emoji = $state(false)
  let emoji = $state("🔊")
  let name = $state("new sound")

  function save_emoji(new_emoji) {
    emoji = new_emoji
    editing_emoji = false;
  }

  // modified from: https://github.com/KilledByAPixel/ZzFX/blob/master/index.html
  class BuildSetting {
	step: number;
	  min: number;
	  max: number;
	  name: string;
	  display: string;
	  description: string;
	  def: number;

    constructor(step, min, max, name, display, description, def=undefined as number|undefined) {
        this.step = step
        this.min = min
        this.max = max
        this.name = name
        this.display = display
        this.description = description
        this.def = def ?? 0
    }
    
  }
  const settings = 
[
	new BuildSetting(.1, -1e9, 1e9, 'volume', 'Volume', 'Volume scale (percent)', 0),
	new BuildSetting(.05, -1e9, 1e9, 'randomness', 'Randomness', 'How much to randomize frequency (percent Hz)', 0),
    new BuildSetting(1, -1e9, 1e9, 'frequency', 'Frequency', 'Frequency of sound (Hz)'),
    new BuildSetting(1, 0, 5, 'shape', 'Wave Shape', 'Shape of the sound wave', 1),
    new BuildSetting(.1, 0, 1e9, 'shapeCurve', 'Shape Curve', 'Squarenes of wave (0=square, 1=normal, 2=pointy), for square waves 0-2 is duty cycle'),
    new BuildSetting(.01, 0, 3, 'attack', 'Attack', 'Attack time, how fast sound starts (seconds)'),
    new BuildSetting(.01, 0, 1, 'decay', 'Decay', 'Decay time, how long to reach sustain after attack (seconds)'),
    new BuildSetting(.01, 0, 3, 'sustain', 'Sustain', 'Sustain time, how long sound holds (seconds)'),
    new BuildSetting(.01, 0, 3, 'release', 'Release', 'Release time, how fast sound fades out (seconds)'),
    new BuildSetting(.1, -1e9, 1e9, 'sustainVolume', 'Sustain Volume', 'Volume level for sustain (percent)'),
    new BuildSetting(.1, -1e9, 1e9, 'slide', 'Slide', 'How much to slide frequency (kHz/s)'),
    new BuildSetting(.1, -1e9, 1e9, 'deltaSlide', 'Delta Slide', 'How much to change slide (kHz/s/s)'),
    new BuildSetting(50, -1e9, 1e9, 'pitchJump', 'Pitch Jump', 'Frequency of pitch jump (Hz)'),
    new BuildSetting(.01, -1e9, 1e9, 'pitchJumpTime', 'Pitch Jump Time', 'Time of pitch jump (seconds)'),
    new BuildSetting(.01, -1e9, 1e9, 'repeatTime', 'Repeat Time', 'Resets some parameters periodically (seconds)', 1, 0, 1),
    new BuildSetting(.01, 0, 1, 'tremolo', 'Tremolo', 'Trembling effect, rate controlled by repeat time (precent)'),
    new BuildSetting(.1, -1e9, 1e9, 'noise', 'Noise', 'How much random noise to add (percent)'),
    new BuildSetting(.1, -1e9, 1e9, 'bitCrush', 'Bit Crush', 'Resamples at a lower frequency in (samples*100)'),
    new BuildSetting(.01, 0, 1e9, 'delay', 'Delay', 'Overlap sound with itself for reverb and flanger effects (seconds)', 1, 0, 1),
    new BuildSetting(1, -1e9, 1e9, 'modulation', 'Modulation', 'Frequency of modulation wave, negative flips phase (Hz)'),
    new BuildSetting(1, -1e9, 1e9, 'filter', 'Filter', 'Filter cutoff frequency, positive for HPF, negative for LPF (Hz)'),
]

  let data = $state(settings.map((s)=>s.def))

</script>

<main>
<h1>
    <EditableSpan style="font-size:3em;" bind:value={name} />
</h1>
    {#if !editing_emoji}
        <span style="font-size:3em;" onclick={()=>{editing_emoji=true}}>{emoji}</span>
    {:else}


<EmojiPicker.Root onEmojiSelect={({ emoji }) => {save_emoji(emoji)}}>
  <EmojiPicker.Search />
  <EmojiPicker.Viewport>
    <EmojiPicker.Loading>Loading…</EmojiPicker.Loading>
    <EmojiPicker.Empty>
      No emoji found.
    </EmojiPicker.Empty>
    <EmojiPicker.List />
  </EmojiPicker.Viewport>
</EmojiPicker.Root>
{/if}

{#each settings as setting, index  }
<Field.Field class="grid max-w-sm grid-cols-2">
	<Field.Label for={setting.name}>{setting.display}</Field.Label>
	<Input id={setting.name} bind:value={data[index]} min={setting.min} max={setting.max} step={setting.step} type="number" />
	<Field.Description class="col-span-2">{setting.description}</Field.Description>
</Field.Field>
    
{/each}

</main>

<style>
main {
	flex-grow:0;
    text-align: center;
    padding:3em;
    max-height: 100vh;
    overflow-y: auto;
}

:global {
[frimousse-root] {
  display: flex;
  flex-direction: column;
  width: fit-content;
  height: 352px;
  background: light-dark(#fff, #171717);
  isolation: isolate;
}
[frimousse-category-header] {
  height:auto !important
}
[frimousse-search] {
  position: relative;
  z-index: 10;
  appearance: none;
  margin: 8px 8px 0;
  padding: 8px 10px;
  background: light-dark(#f5f5f5, #262626);
  border-radius: 6px;
  font-size: 14px;
}

[frimousse-viewport] {
  position: relative;
  flex: 1;
  outline: none;
}

[frimousse-loading],
[frimousse-empty] {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  color: light-dark(#737373, #a3a3a3);
  font-size: 14px;
}

[frimousse-list] {
  padding-block-end: 12px;
  user-select: none;
}

[frimousse-category-header] {
  padding: 12px 12px 6px;
  background: light-dark(#fff, #171717);
  color: light-dark(#525252, #a1a1a1);
  font-size: 12px;
  font-weight: 500;
}

[frimousse-row] {
  padding-inline: 12px;
  scroll-margin-block: 12px;
}

[frimousse-emoji] {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  border-radius: 6px;
  background: transparent;
  font-size: 18px;

  &[data-active] {
    background: light-dark(#f5f5f5, #262626);
  }
}
}
</style>