<script>
  import { onMount } from 'svelte';
  import { page } from '$app/stores';

  let coinId;
  let coinDetails;

  // Subscribe to the page store to get the current parameters
  $: coinId = $page.params.coinId;

  // Fetch coin details when the component mounts or coinId changes
  onMount(fetchCoinDetails);
  $: if (coinId) fetchCoinDetails();

  async function fetchCoinDetails() {
    const options = {
      method: 'GET',
      headers: {
        accept: 'application/json',
        'x-cg-demo-api-key': 'CG-irVpz77L5aiueyepgAuLXH43'
      }
    };

    try {
      const res = await fetch(`https://api.coingecko.com/api/v3/coins/${coinId}`, options);
      coinDetails = await res.json();
    } catch (err) {
      console.error(err);
    }
  }
</script>

<style>
  /* Add your styles here */
  .container {
    max-width: 600px;
    margin: 0 auto;
    padding: 20px;
  }
  .coin-details {
    border: 1px solid #ddd;
    padding: 20px;
    border-radius: 8px;
  }
  .coin-details h2 {
    margin-top: 0;
  }
</style>

<div class="container">
  {#if
::contentReference[oaicite:0]{index=0}
 

  