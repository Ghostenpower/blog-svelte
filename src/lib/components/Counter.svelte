<script>
  let count = $state(0);
</script>

<button 
  class="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600 transition-colors duration-200"
  on:click={() => count++}
>
  点击次数: {count}
</button>

<style>
  button {
    font-family: inherit;
    font-size: inherit;
    cursor: pointer;
  }
</style>