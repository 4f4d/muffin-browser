<script lang="ts">
  type IconName = 'back' | 'forward' | 'reload' | 'home' | 'download' | 'more' | 'plus' | 'search';
  let { name }: { name: IconName } = $props();
</script>

<svg viewBox="0 0 24 24" aria-hidden="true" focusable="false">
  {#if name === 'back'}
    <path d="m12 19-7-7 7-7"/><path d="M19 12H5"/>
  {:else if name === 'forward'}
    <path d="M5 12h14"/><path d="m12 5 7 7-7 7"/>
  {:else if name === 'reload'}
    <path d="M21 12a9 9 0 1 1-9-9c2.52 0 4.93 1 6.74 2.74L21 8"/><path d="M21 3v5h-5"/>
  {:else if name === 'home'}
    <path d="M15 21v-8a1 1 0 0 0-1-1h-4a1 1 0 0 0-1 1v8"/><path d="M3 10a2 2 0 0 1 .709-1.528l7-6a2 2 0 0 1 2.582 0l7 6A2 2 0 0 1 21 10v9a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/>
  {:else if name === 'download'}
    <path d="M12 15V3"/><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><path d="m7 10 5 5 5-5"/>
  {:else if name === 'more'}
    <circle cx="12" cy="12" r="1"/><circle cx="19" cy="12" r="1"/><circle cx="5" cy="12" r="1"/>
  {:else if name === 'plus'}
    <path d="M5 12h14"/><path d="M12 5v14"/>
  {:else if name === 'search'}
    <path d="m21 21-4.34-4.34"/><circle cx="11" cy="11" r="8"/>
  {/if}
</svg>
