<script>
    import { createEventDispatcher } from 'svelte';
    let query = '';
    const dispatch = createEventDispatcher();
  
    function handleInput() {
      dispatch('search', query);
    }
  </script>
  
  <input
    type="text"
    bind:value={query}
    on:input={handleInput}
    placeholder="Search for a coin..."
  />
  