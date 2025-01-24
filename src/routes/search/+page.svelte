<script>
    import { onMount } from 'svelte';
    import { goto } from '$app/navigation';
  
    let searchQuery = '';
    let coins = [];
    let filteredCoins = [];
  
    // Fetch function
    onMount(async () => {
      const options = {
        method: 'GET',
        headers: {
          accept: 'application/json',
          'x-cg-demo-api-key': 'CG-irVpz77L5aiueyepgAuLXH43'
        }
      };
  
      try {
        const res = await fetch('https://api.coingecko.com/api/v3/coins/list', options);
        coins = await res.json();
        filteredCoins = coins;
      } catch (err) {
        console.error(err);
      }
    });
  
    // Filter query
    function handleSearch() {
      const query = searchQuery.toLowerCase();
      filteredCoins = coins.filter(coin => coin.name.toLowerCase().includes(query));
    }
  
    // on click route to coin details
    function selectCoin(coinId) {
      goto(`/search/${coinId}`);
    }
  </script>
  
  <style>
    .container {
      max-width: 600px;
      margin: 0 auto;
      padding: 20px;
    }
    .container {
      max-width: 600px;
      margin: 0 auto;
      padding: 20px;
    }
    .search-bar {
      width: 100%;
      padding: 10px;
      margin-bottom: 20px;
      font-size: 1em;
    }
    .coin-list {
      list-style: none;
      padding: 0;
    }
    .coin-item {
      padding: 10px;
      border-bottom: 1px solid #ddd;
      cursor: pointer;
      /* Add hover effect , add boxx efect*/
    }
    .coin-item:hover {
      background-color: #f9f9f9;
    }
  </style>
  
  <div class="container">
    <h1>Search for a Cryptocurrency</h1>
    <input
      class="search-bar"
      type="text"
      placeholder="Enter coin name..."
      bind:value={searchQuery}
      on:input={handleSearch}
    />
    <ul class="coin-list">
      {#each filteredCoins as coin}
        <li class="coin-item" on:click={() => selectCoin(coin.id)}>
          {coin.name}
        </li>
      {/each}
      <!-- add js to onlly show items when searched and limit the list for better ux?-->
    </ul>
  </div>
  