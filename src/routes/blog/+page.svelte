<script>
  import Counter from '$lib/components/Counter.svelte';
</script>

<div class="max-w-4xl mx-auto px-4 py-8">
  <h1 class="text-3xl font-bold mb-6">我的第一篇博客文章</h1>
  
  <p class="mb-6 text-gray-600">这是一个使用 HTML 创建的示例博客文章</p>
  
  <h2 class="text-2xl font-semibold mt-8 mb-4">介绍</h2>
  
  <p class="mb-6">这是使用 HTML 创建的第一篇博客文章。我们可以直接使用 HTML 和 Svelte 组件来创建页面。</p>
  
  <h2 class="text-2xl font-semibold mt-8 mb-4">为什么选择 HTML？</h2>
  
  <ul class="list-disc pl-6 mb-6">
    <li class="mb-2"><strong>完全控制</strong>：可以直接控制页面的每个元素和样式</li>
    <li class="mb-2"><strong>灵活性</strong>：可以实现更复杂的布局和交互</li>
    <li class="mb-2"><strong>性能</strong>：不需要额外的 Markdown 解析步骤</li>
  </ul>
  
  <h2 class="text-2xl font-semibold mt-8 mb-4">示例代码</h2>
  
  <p class="mb-4">我们可以在页面中直接使用 Svelte 组件：</p>
  
  <div class="bg-gray-100 p-4 rounded-lg mb-6">
    <pre><code  class="language-svelte">{@html `&lt;script&gt;
  let count = \$state(0);
&lt;/script&gt;

&lt;button on:click={() =&gt; count++}&gt;
  点击次数: {count}
&lt;/button&gt;`}</code></pre>
  </div>
  
  <Counter />
  
  <h2 class="text-2xl font-semibold mt-8 mb-4">结论</h2>
  
  <p class="mb-6">使用 HTML 和 Svelte 可以创建功能强大的页面，特别适合需要精细控制的网站。</p>
</div>

<style>
  /* 添加一些 CSS 样式来美化页面 */
code {
  font-family: 'Courier New', Courier, monospace;
  color: rgb(0, 0, 0);
}

</style>