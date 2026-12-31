<script lang="ts">
  import { onMount } from 'svelte';
  import { getCurrentWebviewWindow } from '@tauri-apps/api/webviewWindow';
  import {
    exerciseAdd,
    exerciseChangeDir,
    exerciseDelete,
    exerciseGetState,
    exerciseList,
    exerciseOpenDir,
    exerciseRename,
    exerciseReorder,
    exerciseSetNote,
    exerciseSetReps,
    exerciseSetWeight,
    onExerciseChanged,
    openFolderPicker,
    setSetting,
  } from '$lib/ipc';
  import { settings } from '$lib/stores/settings';
  import type { Exercise, ExerciseState } from '$lib/types';
  import { exerciseError, parseReps, parseWeight, repsText, weightText } from '$lib/utils/exercise';
  import SettingsToggle from '$lib/components/settings/SettingsToggle.svelte';
  import * as m from '$paraglide/messages.js';

  let list = $state<Exercise[]>([]);
  let info = $state<ExerciseState | null>(null);
  let newName = $state('');
  let confirmingId = $state<number | null>(null);
  // Folder waiting for "use the file that is already there?" (null = default).
  let pendingDir = $state<{ dir: string | null } | null>(null);
  // Note being edited. Kept apart from `list`, so reloading never disturbs typing.
  let note = $state<{ id: number; text: string } | null>(null);
  let noteTimer: ReturnType<typeof setTimeout>;
  let listError = $state('');
  let dirError = $state('');

  async function load() {
    try {
      info = await exerciseGetState();
      list = await exerciseList();
    } catch (e) {
      list = [];
      listError = exerciseError(e);
    }
  }

  onMount(() => {
    load();
    const unlisten = onExerciseChanged(load);
    // The window closes once this has finished.
    const unlistenClose = getCurrentWebviewWindow().onCloseRequested(saveNote);
    return () => {
      saveNote();
      unlistenClose.then((fn) => fn());
      unlisten.then((fn) => fn());
    };
  });

  /** Run a list change; returns whether it succeeded. */
  async function change(action: () => Promise<void>): Promise<boolean> {
    listError = '';
    try {
      await action();
      return true;
    } catch (e) {
      listError = exerciseError(e);
      return false;
    }
  }

  async function add() {
    if (await change(() => exerciseAdd(newName))) newName = '';
  }

  async function rename(ex: Exercise, input: HTMLInputElement) {
    if (input.value.trim() === ex.name) {
      input.value = ex.name;
      return;
    }
    if (!(await change(() => exerciseRename(ex.id, input.value)))) input.value = ex.name;
  }

  async function setWeight(ex: Exercise, input: HTMLInputElement) {
    listError = '';
    if (input.value.trim() === weightText(ex.weight_kg)) return;
    const kg = parseWeight(input.value);
    if (kg === undefined) listError = m.exercise_err_weight();
    else if (await change(() => exerciseSetWeight(ex.id, kg))) return;
    input.value = weightText(ex.weight_kg);
  }

  async function setReps(ex: Exercise, input: HTMLInputElement) {
    listError = '';
    if (input.value.trim() === repsText(ex.reps)) return;
    const reps = parseReps(input.value);
    if (reps === undefined) listError = m.exercise_err_reps();
    else if (await change(() => exerciseSetReps(ex.id, reps))) return;
    input.value = repsText(ex.reps);
  }

  async function saveNote() {
    clearTimeout(noteTimer);
    if (!note) return;
    const { id, text } = note;
    const saved = list.find((e) => e.id === id);
    if (saved && text.trim() !== (saved.note ?? '')) await change(() => exerciseSetNote(id, text));
  }

  /** Save while typing too, in case the app is quit. */
  function noteInput() {
    clearTimeout(noteTimer);
    noteTimer = setTimeout(saveNote, 500);
  }

  function toggleNote(ex: Exercise) {
    const open = note?.id !== ex.id;
    saveNote();
    note = open ? { id: ex.id, text: ex.note ?? '' } : null;
  }

  function move(index: number, by: number) {
    const ids = list.map((e) => e.id);
    [ids[index], ids[index + by]] = [ids[index + by], ids[index]];
    change(() => exerciseReorder(ids));
  }

  async function remove(id: number) {
    confirmingId = null;
    await change(() => exerciseDelete(id));
  }

  async function toggleMain() {
    settings.set(
      await setSetting(
        'exercise_table_in_main',
        $settings.exercise_table_in_main ? 'false' : 'true'
      )
    );
  }

  async function changeDir(dir: string | null, useExisting = false) {
    dirError = '';
    pendingDir = null;
    try {
      if ((await exerciseChangeDir(dir, useExisting)) === 'exists') pendingDir = { dir };
      else listError = '';
    } catch (e) {
      dirError = exerciseError(e);
    }
  }

  async function pickDir() {
    const dir = await openFolderPicker(info?.dir ?? '');
    if (dir) await changeDir(dir);
  }
</script>

<div class="section">
  <div class="group-heading">{m.exercise_group_list({ n: list.length })}</div>
  <p class="note">{m.exercise_list_note()}</p>

  <ol>
    {#each list as ex, i (ex.id)}
      <li>
        {#if confirmingId === ex.id}
          <span class="confirm">{m.exercise_delete_confirm({ name: ex.name })}</span>
          <button class="btn danger" onclick={() => remove(ex.id)}>{m.exercise_delete()}</button>
          <button class="btn" onclick={() => (confirmingId = null)}>{m.exercise_cancel()}</button>
        {:else}
          <span class="num">{i + 1}</span>
          <input
            value={ex.name}
            maxlength="60"
            aria-label={`${i + 1}`}
            onblur={(e) => rename(ex, e.currentTarget)}
            onkeydown={(e) => {
              if (e.key === 'Escape') e.currentTarget.value = ex.name;
              if (e.key === 'Enter' || e.key === 'Escape') e.currentTarget.blur();
            }}
          />
          <label class="value reps">
            <input
              value={repsText(ex.reps)}
              inputmode="numeric"
              maxlength="3"
              placeholder="–"
              title={m.exercise_reps()}
              aria-label={`${ex.name}: ${m.exercise_reps()}`}
              onblur={(e) => setReps(ex, e.currentTarget)}
              onkeydown={(e) => {
                if (e.key === 'Escape') e.currentTarget.value = repsText(ex.reps);
                if (e.key === 'Enter' || e.key === 'Escape') e.currentTarget.blur();
              }}
            />
            ×
          </label>
          <label class="value weight">
            <input
              value={weightText(ex.weight_kg)}
              inputmode="decimal"
              maxlength="6"
              placeholder="–"
              title={m.exercise_weight()}
              aria-label={`${ex.name}: ${m.exercise_weight()}`}
              onblur={(e) => setWeight(ex, e.currentTarget)}
              onkeydown={(e) => {
                if (e.key === 'Escape') e.currentTarget.value = weightText(ex.weight_kg);
                if (e.key === 'Enter' || e.key === 'Escape') e.currentTarget.blur();
              }}
            />
            kg
          </label>
          <button
            class="icon"
            class:has-note={!!ex.note}
            title={m.exercise_note()}
            aria-label={`${ex.name}: ${m.exercise_note()}`}
            aria-expanded={note?.id === ex.id}
            onclick={() => toggleNote(ex)}
          >
            <svg width="13" height="13" viewBox="0 0 14 14" fill="none" stroke="currentColor">
              <path d="M2 1.5h10v11H2zM4.5 5h5M4.5 7.5h5M4.5 10h3" stroke-width="1.2" />
            </svg>
          </button>
          <button
            class="icon"
            disabled={i === 0}
            title={m.exercise_move_up()}
            aria-label={m.exercise_move_up()}
            onclick={() => move(i, -1)}>↑</button
          >
          <button
            class="icon"
            disabled={i === list.length - 1}
            title={m.exercise_move_down()}
            aria-label={m.exercise_move_down()}
            onclick={() => move(i, 1)}>↓</button
          >
          <button
            class="icon"
            disabled={list.length === 1}
            title={m.exercise_delete()}
            aria-label={m.exercise_delete()}
            onclick={() => (confirmingId = ex.id)}>✕</button
          >
          {#if note?.id === ex.id}
            <!-- svelte-ignore a11y_autofocus -->
            <textarea
              bind:value={note.text}
              rows="4"
              maxlength="2000"
              autofocus
              placeholder={m.exercise_note_placeholder()}
              aria-label={`${ex.name}: ${m.exercise_note()}`}
              oninput={noteInput}
              onblur={saveNote}
              onkeydown={(e) => {
                if (e.key === 'Escape') toggleNote(ex);
              }}></textarea>
          {:else if ex.note}
            <button class="preview" title={ex.note} onclick={() => toggleNote(ex)}>{ex.note}</button
            >
          {/if}
        {/if}
      </li>
    {/each}
  </ol>

  <form
    class="add"
    onsubmit={(e) => {
      e.preventDefault();
      add();
    }}
  >
    <input bind:value={newName} maxlength="60" placeholder={m.exercise_add_placeholder()} />
    <button class="btn" type="submit" disabled={!newName.trim()}>{m.exercise_add()}</button>
  </form>
  {#if listError}<p class="error">{listError}</p>{/if}

  <div class="group-heading">{m.exercise_group_table()}</div>
  <SettingsToggle
    label={m.exercise_toggle_main()}
    description={m.exercise_toggle_main_desc()}
    checked={$settings.exercise_table_in_main}
    onclick={toggleMain}
  />

  <div class="group-heading">{m.exercise_group_storage()}</div>
  <p class="note">{m.exercise_storage_note()}</p>
  <p class="path">{info?.dir ?? ''}</p>
  {#if pendingDir}
    <div class="exists">
      <span>{m.exercise_exists_confirm()}</span>
      <div class="buttons">
        <button class="btn" onclick={() => (pendingDir = null)}>{m.exercise_cancel()}</button>
        <button class="btn" onclick={() => changeDir(pendingDir?.dir ?? null, true)}
          >{m.exercise_use_existing()}</button
        >
      </div>
    </div>
  {:else}
    <div class="buttons">
      <button class="btn" onclick={pickDir}>{m.exercise_change_folder()}</button>
      <button
        class="btn"
        onclick={() => exerciseOpenDir().catch((e) => (dirError = exerciseError(e)))}
        >{m.exercise_open_folder()}</button
      >
      {#if info && !info.is_default_dir}
        <button class="btn" onclick={() => changeDir(null)}>{m.exercise_use_default()}</button>
      {/if}
    </div>
  {/if}
  {#if dirError}<p class="error">{dirError}</p>{/if}
</div>

<style>
  .section {
    display: flex;
    flex-direction: column;
    padding-bottom: 24px;
  }

  .group-heading {
    font-size: 0.68rem;
    font-weight: 600;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--color-foreground-darker, var(--color-foreground));
    opacity: 0.6;
    padding: 16px 20px 6px;
  }

  .note {
    padding: 0 20px 8px;
    font-size: 0.78rem;
    line-height: 1.5;
    color: var(--color-foreground-darker, var(--color-foreground));
  }

  ol {
    list-style: none;
  }

  li,
  .add {
    display: flex;
    align-items: center;
    gap: 6px;
    min-height: 40px;
    padding: 4px 20px;
  }

  li {
    flex-wrap: wrap;
    border-bottom: 1px solid var(--color-separator);
  }

  /* The note takes the full line below the exercise, aligned with its name. */
  textarea,
  .preview {
    flex: 0 0 calc(100% - 26px);
    margin-left: 26px;
    padding: 5px 8px;
    border-radius: 4px;
    font: inherit;
    font-size: 0.78rem;
    line-height: 1.45;
  }

  textarea {
    resize: vertical;
    min-height: 48px;
    margin-bottom: 6px;
    background: var(--color-hover);
    border: 1px solid var(--color-accent);
    color: var(--color-foreground);
    outline: none;
    user-select: text;
  }

  .preview {
    margin-top: -6px;
    padding-top: 0;
    background: none;
    border: none;
    color: var(--color-foreground-darker, var(--color-foreground));
    text-align: left;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
    cursor: pointer;
  }

  .preview:hover {
    color: var(--color-foreground);
  }

  .num {
    width: 20px;
    font-size: 0.8rem;
    color: var(--color-foreground-darker, var(--color-foreground));
  }

  .confirm {
    flex: 1;
    font-size: 0.8rem;
  }

  input {
    flex: 1;
    min-width: 0;
    padding: 5px 8px;
    background: transparent;
    border: 1px solid transparent;
    border-radius: 4px;
    color: var(--color-foreground);
    font: inherit;
    font-size: 0.85rem;
    outline: none;
  }

  .value {
    display: flex;
    align-items: center;
    gap: 4px;
    font-size: 0.8rem;
    color: var(--color-foreground-darker, var(--color-foreground));
  }

  .weight {
    margin-right: 8px;
  }

  .value input {
    width: 58px;
    flex: none;
    text-align: right;
  }

  .reps input {
    width: 44px;
  }

  input:hover,
  .value input,
  .add input {
    border-color: color-mix(in oklch, var(--color-foreground) 18%, transparent);
  }

  input:focus {
    border-color: var(--color-accent);
    background: var(--color-hover);
  }

  .icon {
    width: 26px;
    height: 26px;
    background: none;
    border: none;
    border-radius: 4px;
    color: var(--color-foreground-darker, var(--color-foreground));
    cursor: pointer;
  }

  .icon svg {
    display: block;
    margin: auto;
  }

  .icon.has-note {
    color: var(--color-accent);
  }

  .icon:hover:not(:disabled) {
    background: var(--color-hover);
    color: var(--color-foreground);
  }

  button:disabled {
    opacity: 0.3;
    cursor: default;
  }

  .btn {
    padding: 6px 14px;
    background: none;
    border: 1px solid color-mix(in oklch, var(--color-foreground) 18%, transparent);
    border-radius: 4px;
    color: var(--color-foreground);
    font: inherit;
    font-size: 0.8rem;
    cursor: pointer;
  }

  .btn:hover:not(:disabled) {
    border-color: var(--color-accent);
  }

  .btn.danger {
    color: var(--color-focus-round);
  }

  .buttons {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    padding: 4px 20px;
  }

  .path {
    margin: 0 20px 8px;
    padding: 7px 10px;
    border-radius: 4px;
    background: var(--color-hover);
    font-size: 0.8rem;
    overflow-wrap: anywhere;
    user-select: text;
  }

  .exists {
    font-size: 0.8rem;
    line-height: 1.5;
  }

  .exists span {
    display: block;
    padding: 0 20px 6px;
  }

  .error {
    padding: 6px 20px;
    font-size: 0.8rem;
    color: var(--color-focus-round);
  }
</style>
