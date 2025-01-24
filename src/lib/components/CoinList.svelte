<script>
    import { createEventDispatcher } from 'svelte';
    export let filteredCoins = [];
    const dispatch = createEventDispatcher();
  
    function handleSelect(id) {
      dispatch('select', id);
    }
  </script>
  
  <ul>
    {#each filteredCoins as coin}
      <li on:click={() => handleSelect(coin.id)}>
        {coin.name} ({coin.symbol})
      </li>
    {/each}
  </ul>
  