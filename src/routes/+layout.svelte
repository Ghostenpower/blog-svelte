<script>
  import '../app.css';
  import favicon from '$lib/assets/favicon.svg';
  import Navbar from '$lib/components/Navbar.svelte';
  import { page } from '$app/stores';
//   import { setupViewTransition } from 'sveltekit-view-transition';
  import { browser } from '$app/environment';

//   // 提升 transition 到模块作用域
//   let transition;
//   if (browser) {
//     ({ transition } = setupViewTransition({
//       shouldApply: ({ from, to }) => !!from && !!to, // 简化逻辑
//       applyImmediately: true
//     }));
//   }

  let { children } = $props();
</script>

<svelte:head>
  <link rel="icon" href={favicon} />
</svelte:head>

<div class="flex min-h-screen flex-col pt-16">
  <Navbar />
  <main class="flex-grow">
    {#if children}
      {#key $page.url.pathname}
        {@render children()}
      {/key}
    {/if}
  </main>
</div>