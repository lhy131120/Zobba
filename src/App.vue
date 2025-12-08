<script setup lang="ts">
  import FooterView from './components/FooterView.vue';
  import HeaderView from './components/HeaderView.vue';
  import HomeHeroView from './components/home/HomeHeroView.vue';
  import RecommendView from './components/home/RecommendView.vue';
  import ThemeView from './components/home/ThemeView.vue';
</script>

<template>
  <header>
    <HeaderView></HeaderView>
  </header>
  <main>
    <HomeHeroView></HomeHeroView>
    <RecommendView></RecommendView>
    <ThemeView></ThemeView>
  </main>
  <footer>
    <FooterView></FooterView>
  </footer>
</template>


