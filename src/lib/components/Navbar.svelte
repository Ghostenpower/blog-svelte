<script>
  import ThemeToggle from '$lib/components/ThemeToggle.svelte';
  
  // 定义导航项
  let navItems = [
    { name: '首页', href: '/' },
    { name: '关于', href: '/about' },
    { name: '博客', href: '/blog' }
  ];
</script>

<header class="fixed top-0 left-0 right-0 backdrop-blur-md bg-white/80 dark:bg-gray-900/80 border-b border-white/20 dark:border-gray-800/50 z-50">
  <div class="container mx-auto px-4 py-3 flex justify-between items-center">
    <!-- Logo 或网站标题 -->
    <div class="text-xl font-bold text-gray-900 dark:text-white">
      我的博客
    </div>
    
    <!-- 导航菜单 -->
    <nav class="hidden md:flex space-x-6">
      {#each navItems as item}
        <a 
          href={item.href} 
          class="text-gray-700 hover:text-gray-900 dark:text-gray-300 dark:hover:text-white transition-colors duration-200"
        >
          {item.name}
        </a>
      {/each}
    </nav>
    
    <!-- 右侧功能区 -->
    <div class="flex items-center space-x-4">
      <ThemeToggle />
    </div>
  </div>
</header>

<style>
  /* 确保导航栏在滚动时保持在顶部 */
  header {
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
  }
</style>