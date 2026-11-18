
<template>
  <!-- ANIMATED SAKURA BACKGROUND -->
  <div
    class="fixed inset-0 z-0 h-full w-full overflow-hidden pointer-events-none
           bg-linear-to-b from-rose-200 via-rose-300 to-rose-400"
  >
    <ul class="absolute inset-0 h-full w-full overflow-hidden">
      <li
        v-for="(petal, index) in petals"
        :key="index"
        class="petal absolute bottom-[-150px] block list-none"
        :style="{
          left: petal.left,
          width: petal.size,
          height: petal.size,
          animationDelay: petal.delay,
          animationDuration: petal.duration
        }"
      ></li>
    </ul>
  </div>
</template>

<script setup>
const petals = [
  { left: '12%', size: '30px', delay: '1.5s', duration: '10s' },
  { left: '86%', size: '80px', delay: '0s', duration: '20s' },
  { left: '70%', size: '100px', delay: '0s', duration: '5.5s' },
  { left: '42%', size: '150px', delay: '0s', duration: '15s' },
  { left: '65%', size: '40px', delay: '0s', duration: '20s' },
  { left: '15%', size: '110px', delay: '0s', duration: '3.5s' }
]
</script>

<style scoped>
.petal {
  background: linear-gradient(
    135deg,
    rgba(255, 255, 255, 0.75),
    rgba(255, 182, 193, 0.65),
    rgba(232, 150, 174, 0.55)
  );

  border-radius: 100% 0 100% 0;
  box-shadow: inset 2px 2px 5px rgba(255, 255, 255, 0.4);

  animation: float-petal 20s linear infinite;
}

@keyframes float-petal {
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
