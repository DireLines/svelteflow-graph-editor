<script lang="ts">
  import { globals } from "./App.svelte";
  import type { NodeData } from "./graph";
  import { renderMarkdown } from "./markdown";

  let { nodeId, onClose }: { nodeId: string; onClose: () => void } = $props();

  const node = globals.graph.getNode(nodeId) as NodeData | null;

  // local draft state, committed on save
  let label = $state(node?.label ?? "");
  let description = $state(node?.description ?? "");
  let showPreview = $state(false);

  const preview = $derived(renderMarkdown(description));

  let labelEditable: HTMLElement;
  // commit label immediately on blur, like editing the title outside the modal
  const handleLabelBlur = () => {
    label = labelEditable.innerText.trim();
    globals.graph.updateNode(nodeId, { label });
    globals.refresh();
  };
  const handleLabelKeydown = (e: KeyboardEvent) => {
    // stop here so the outer handler / app shortcuts don't also fire
    e.stopPropagation();
    if (e.key === "Enter") {
      e.preventDefault();
      labelEditable.blur(); // triggers handleLabelBlur -> saves label
    }
  };

  const nextFrame = () => new Promise<void>((r) => requestAnimationFrame(() => requestAnimationFrame(() => r())));

  // by default persist the user's edits; Cancel passes commit=false.
  // resize the edited node to fit its children (its label may have changed), then close.
  const closeModal = async (commit = true) => {
    if (commit) {
      globals.graph.updateNode(nodeId, { label, description });
    }
    await globals.refresh();
    await nextFrame(); // let the new label paint so its size is measured correctly
    globals.resizeNodeToEncapsulateChildren(nodeId, {});
    globals.refresh();
    onClose();
  };

  const save = () => closeModal(true);
  const cancel = () => closeModal(false);

  // bubble-phase handler: inner (title / textarea) handlers run first
  const handleKeydown = (e: KeyboardEvent) => {
    e.stopPropagation(); // keep app/svelteflow shortcuts from firing while editing
    if (e.key === "Escape") {
      closeModal(true); // exiting = keep changes
    } else if ((e.metaKey || e.ctrlKey) && e.key === "Enter") {
      save();
    }
  };

  // catch Escape even when focus isn't inside the modal (the bubble handler above
  // only fires when a modal element is focused, so it stops here otherwise)
  const handleWindowKeydown = (e: KeyboardEvent) => {
    if (e.key === "Escape") {
      closeModal(true);
    }
  };
</script>

<svelte:window onkeydown={handleWindowKeydown} />

<!-- svelte-ignore a11y_click_events_have_key_events, a11y_no_static_element_interactions -->
<div class="modal-backdrop" onclick={() => closeModal(true)}>
  <div class="modal" onclick={(e) => e.stopPropagation()} onkeydown={handleKeydown} role="dialog" tabindex="-1">
    <div class="modal-header">
      <h2
        class="node-title"
        bind:this={labelEditable}
        contenteditable="true"
        spellcheck="false"
        onblur={handleLabelBlur}
        onkeydown={handleLabelKeydown}
      >
        {label}
      </h2>
      <button class="close-btn" title="close" onclick={() => closeModal(true)}>✕</button>
    </div>

    <div class="field field-grow">
      <div class="field-label-row">
        <span class="field-label">Description</span>
        <div class="mode-toggle">
          <button
            class="mode-btn"
            class:active={!showPreview}
            title="edit markdown"
            onclick={() => (showPreview = false)}>md</button
          >
          <button
            class="mode-btn"
            class:active={showPreview}
            title="preview"
            onclick={() => (showPreview = true)}>🔍</button
          >
        </div>
      </div>
      {#if showPreview}
        <div class="markdown-preview">
          {#if description.trim()}
            {@html preview}
          {:else}
            <em class="empty-hint">Nothing to preview</em>
          {/if}
        </div>
      {:else}
        <textarea
          class="description-input"
          bind:value={description}
          spellcheck="false"
          placeholder="Write a longer description in Markdown…"
        ></textarea>
      {/if}
    </div>

    <div class="modal-footer">
      <span class="hint">⌘/Ctrl+Enter or Esc to save · Cancel to discard</span>
      <div class="footer-btns">
        <button class="btn" onclick={cancel}>Cancel</button>
        <button class="btn btn-primary" onclick={save}>Save</button>
      </div>
    </div>
  </div>
</div>

<style>
  .modal-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.55);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 100000;
  }
  .modal {
    width: 40vw;
    height: 90vh;
    display: flex;
    flex-direction: column;
    gap: 14px;
    background: #252526;
    color: #f8f8f8;
    border: 1px solid #3c3c3c;
    border-radius: 10px;
    padding: 18px 20px 16px;
    box-shadow: 0 12px 48px rgba(0, 0, 0, 0.6);
    font-family: sans-serif;
  }
  .modal-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
  }
  .node-title {
    margin: 0;
    flex: 1;
    font-size: 24px;
    font-weight: 800;
    line-height: 1.2;
    color: rgba(255, 255, 255, 0.95);
    padding: 4px 8px;
    border-radius: 6px;
    outline: none;
    cursor: text;
  }
  .node-title:hover {
    background: #2d2d2d;
  }
  .node-title:focus {
    background: #1e1e1e;
    box-shadow: 0 0 0 1px #0e639c;
  }
  .close-btn {
    background: transparent;
    border: none;
    color: #aaa;
    font-size: 16px;
    cursor: pointer;
    padding: 4px 6px;
    border-radius: 4px;
  }
  .close-btn:hover {
    background: #3c3c3c;
    color: #fff;
  }
  .field {
    display: flex;
    flex-direction: column;
    gap: 6px;
    min-height: 0;
  }
  .field-grow {
    flex: 1;
    min-height: 0;
  }
  .field-label,
  .field-label-row .field-label {
    font-size: 12px;
    font-weight: 600;
    color: #aaa;
    text-transform: uppercase;
    letter-spacing: 0.04em;
  }
  .field-label-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
  }
  .mode-toggle {
    display: flex;
    border: 1px solid #3c3c3c;
    border-radius: 5px;
    overflow: hidden;
  }
  .mode-btn {
    background: transparent;
    border: none;
    color: #999;
    font-size: 12px;
    line-height: 1;
    padding: 3px 9px;
    cursor: pointer;
  }
  .mode-btn + .mode-btn {
    border-left: 1px solid #3c3c3c;
  }
  .mode-btn:hover {
    color: #fff;
  }
  .mode-btn.active {
    background: #0e639c;
    color: #fff;
  }
  .description-input {
    width: 100%;
    box-sizing: border-box;
    background: #1e1e1e;
    color: #f8f8f8;
    border: 1px solid #3c3c3c;
    border-radius: 6px;
    padding: 8px 10px;
    font-family: inherit;
    font-size: 14px;
  }
  .description-input:focus {
    outline: none;
    border-color: #0e639c;
  }
  .description-input {
    flex: 1;
    min-height: 0;
    resize: none;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    line-height: 1.5;
  }
  .markdown-preview {
    flex: 1;
    min-height: 0;
    overflow-y: auto;
    background: #1e1e1e;
    border: 1px solid #3c3c3c;
    border-radius: 6px;
    padding: 10px 14px;
    font-size: 14px;
    line-height: 1.6;
  }
  .markdown-preview :global(h1),
  .markdown-preview :global(h2),
  .markdown-preview :global(h3) {
    margin: 0.6em 0 0.3em;
    line-height: 1.25;
  }
  .markdown-preview :global(p) {
    margin: 0.5em 0;
  }
  .markdown-preview :global(ul),
  .markdown-preview :global(ol) {
    margin: 0.5em 0;
    padding-left: 1.4em;
  }
  .markdown-preview :global(code) {
    background: #2d2d2d;
    padding: 1px 5px;
    border-radius: 4px;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: 0.9em;
  }
  .markdown-preview :global(pre) {
    background: #2d2d2d;
    padding: 10px 12px;
    border-radius: 6px;
    overflow-x: auto;
  }
  .markdown-preview :global(pre) :global(code) {
    background: transparent;
    padding: 0;
  }
  .markdown-preview :global(a) {
    color: #4daafc;
  }
  .markdown-preview :global(blockquote) {
    margin: 0.5em 0;
    padding-left: 12px;
    border-left: 3px solid #3c3c3c;
    color: #bbb;
  }
  .empty-hint {
    color: #666;
  }
  .modal-footer {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
  }
  .hint {
    font-size: 11px;
    color: #777;
  }
  .footer-btns {
    display: flex;
    gap: 8px;
  }
  .btn {
    background: #3a3a3a;
    color: #f8f8f8;
    border: 1px solid #4a4a4a;
    border-radius: 6px;
    padding: 7px 16px;
    font-size: 13px;
    cursor: pointer;
  }
  .btn:hover {
    background: #464646;
  }
  .btn-primary {
    background: #0e639c;
    border-color: #0e639c;
  }
  .btn-primary:hover {
    background: #1177bb;
  }
</style>
