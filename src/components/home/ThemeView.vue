<template>
  <div class="bg-white py-10 lg:py-[120px] relative">
    <div class="max-w-[1320px] mx-auto w-full px-3 flex items-center justify-between flex-wrap lg:flex-nowrap">
      <img src="/src/assets/images/home/theme-deco1.png" alt="deco-1" class="hidden lg:block absolute inset-0 z-1 w-full m-auto">
      <div class="w-full md:max-w-[716px] mx-auto order-2 z-2">
        <ul class="list-none mb-4 lg:mb-5 flex gap-4 lg:gap-6 flex-wrap lg:flex-nowrap lg:pe-20">
          <li class="sm:flex-1 w-full">
            <div class="overflow-hidden rounded-3xl border bg-white border-nertral-40">
              <div class="h-60"><img src="/src/assets/images/home/theme-img1.jpg" alt="" class="object-cover h-full w-full"></div>
              <div class="p-6">
                <h3 class="text-xl/tight text-black font-bold mb-2">ZOBAA 專屬推薦行程</h3>
                <p class="text-nertral-80 text-base/normal">嚴選深度行程，豐富旅行靈感</p>
              </div>
            </div>
          </li>
          <li class="sm:flex-1 w-full">
            <div class="overflow-hidden rounded-3xl border bg-white border-nertral-40">
              <div class="h-60"><img src="/src/assets/images/home/theme-img2.jpg" alt="" class="object-cover h-full w-full"></div>
              <div class="p-6">
                <h3 class="text-xl/tight text-black font-bold mb-2">ZOBAA 專屬推薦行程</h3>
                <p class="text-nertral-80 text-base/normal">嚴選深度行程，豐富旅行靈感</p>
              </div>
            </div>
          </li>
        </ul>
        <ul class="list-none flex gap-4 lg:gap-6 flex-wrap lg:flex-nowrap lg:ps-20">
          <li class="sm:flex-1 w-full">
            <div class="overflow-hidden rounded-3xl border bg-white border-nertral-40">
              <div class="h-60"><img src="/src/assets/images/home/theme-img3.jpg" alt="" class="object-cover h-full w-full"></div>
              <div class="p-6">
                <h3 class="text-xl/tight text-black font-bold mb-2">ZOBAA 專屬推薦行程</h3>
                <p class="text-nertral-80 text-base/normal">嚴選深度行程，豐富旅行靈感</p>
              </div>
            </div>
          </li>
          <li class="sm:flex-1 w-full">
            <div class="overflow-hidden rounded-3xl border bg-white border-nertral-40">
              <div class="h-60"><img src="/src/assets/images/home/theme-img4.jpg" alt="" class="object-cover h-full w-full"></div>
              <div class="p-6">
                <h3 class="text-xl/tight text-black font-bold mb-2">ZOBAA 專屬推薦行程</h3>
                <p class="text-nertral-80 text-base/normal">嚴選深度行程，豐富旅行靈感</p>
              </div>
            </div>
          </li>
        </ul>
      </div>
      <div class="md:max-w-[716px] lg:max-w-full mx-auto font-bold mb-10 lg:mb-0 flex-1 flex lg:justify-end w-100 md:ps-5 order-1 md:order-2 z-2">
        <div class="w-full lg:w-auto">
          <h2 class="text-primary-100 text-3xl/tight lg:text-5xl/tight xl:text-7xl/tight mb-6">ZOBAA!<br>踏上旅程的<br>第一站</h2>
          <p class="text-primary-60 leading-normal text-sm lg:text-xl">探索最熱門的旅遊主題，<br>從旅人必備攻略到獨家優惠，<br>全都為你精挑細選。</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts">
  import { ref, computed } from 'vue';
  const cards = ref([
    {
      title:'ZOBAA 專屬推薦行程',
      description: '嚴選深度行程，豐富旅行靈感',
      imgUrl: '/src/assets/images/home/theme-img1.jpg',
    },
    {
      title:'旅人攻略集合',
      description: '景點、交通、私房景點一次掌握',
      imgUrl: '/src/assets/images/home/theme-img2.jpg',
    },
    {
      title:'優惠機票、酒店',
      description: '即時比價，聰明出發不踩雷',
      imgUrl: '/src/assets/images/home/theme-img1.jpg',
    },
    {
      title:'銀行專屬優惠',
      description: '使用指定卡別享受獨家旅遊好康',
      imgUrl: '/src/assets/images/home/theme-img2.jpg',
    },
  ]);

  // const group1 = computed(() => cards.value.slice(0, 2));
  // const group2 = computed(() => cards.value.slice(2));
</script>

<style scoped>
  /* h2 {
    font-size: clamp(2rem, calc(10vw + 1rem), 4.5rem);
    line-height: 1.2;
  } */
</style>