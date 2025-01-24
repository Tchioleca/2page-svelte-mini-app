<script>
    import { onMount } from 'svelte';
    import { page } from '$app/stores';
  
    let coinId;
    let coinDetails;
  
    //  get the current parameters test if working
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
        const res = await fetch(`https://api.coingecko.com/api/v3/coins/${coinId}?localization=false&market_data=true&community_data=true&developer_data=true&sparkline=false`, options);
        coinDetails = await res.json();
      } catch (err) {
        console.error(err);
      }
    }
  </script>
  
  <style>
    .container {
      max-width: 800px;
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
    .coin-details p {
      margin: 5px 0;
    }
    .coin-details .price {
      font-size: 1.5em;
      color: green;
    }
    .coin-details .market-cap {
      font-size: 1.2em;
      color: #555;
    }
    .coin-details .image {
    text-align: center;
    margin-bottom: 20px;
  }
  .coin-details .image img {
    max-width: 100px;
    height: auto;
  }
  </style>
  
  <div class="container">
    {#if coinDetails}
      <div class="coin-details">
        <div class="image">
            <img src={coinDetails.image.large} alt={coinDetails.name} />
          </div>
        <h2>{coinDetails.name} ({coinDetails.symbol.toUpperCase()})</h2>
        <p class="price">Current Price: ${coinDetails.market_data.current_price.usd}</p>
        <p class="market-cap">Market Cap: ${coinDetails.market_data.market_cap.usd}</p>
        <p><strong>24h Trading Volume:</strong> ${coinDetails.market_data.total_volume.usd}</p>
        <p><strong>Circulating Supply:</strong> {coinDetails.market_data.circulating_supply}</p>
        <p><strong>All-Time High:</strong> ${coinDetails.market_data.ath.usd} on {new Date(coinDetails.market_data.ath_date.usd).toLocaleDateString()}</p>
        <p><strong>All-Time Low:</strong> ${coinDetails.market_data.atl.usd} on {new Date(coinDetails.market_data.atl_date.usd).toLocaleDateString()}</p>
        
        
      </div>
    {:else}
      <p>Loading...</p>
    {/if}
  </div>
  