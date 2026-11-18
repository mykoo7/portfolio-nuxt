
<template>
  <!-- ANIMATED COBWEB BACKGROUND -->
  <div
    class="fixed inset-0 z-0 h-full w-full overflow-hidden pointer-events-none
           bg-linear-to-b from-rose-200 via-rose-300 to-rose-400"
  >
    <ul class="absolute inset-0 h-full w-full overflow-hidden">
      <li
        v-for="(web, index) in webs"
        :key="index"
        class="web absolute bottom-[-150px] block list-none bg-contain bg-no-repeat"
        :style="{
          left: web.left,
          width: web.size,
          height: web.size,
          animationDelay: web.delay,
          animationDuration: web.duration
        }"
      ></li>
    </ul>
  </div>
</template>

<script setup>
const webs = [
  { left: '12%', size: '30px', delay: '1.5s', duration: '10s' },
  { left: '86%', size: '80px', delay: '0s', duration: '20s' },
  { left: '70%', size: '100px', delay: '0s', duration: '5.5s' },
  { left: '42%', size: '150px', delay: '0s', duration: '15s' },
  { left: '65%', size: '40px', delay: '0s', duration: '20s' },
  { left: '15%', size: '110px', delay: '0s', duration: '3.5s' }
]
</script>

<style scoped>
.web {
  background-image: url('/images/error/cobweb.png');
  opacity: 0.45;
  animation: float-web 20s linear infinite;
}

@keyframes float-web {
  0% {
    transform: translateY(0) rotate(0deg);
    opacity: 1;
  }

  100% {
    transform: translateY(-800px) rotate(360deg);
    opacity: 0;
  }
}
</style>
