
<template>
  <header
    class="
      relative z-20 flex flex-row flex-wrap
      justify-between items-center
      px-[50px] py-5
      bg-[oklch(89.2%_0.058_10.001)]
      shadow-[0_2px_5px_rgba(0,0,0,0.05)]
      max-[640px]:px-5 max-[640px]:py-[15px]
    "
  >

    <!-- LOGO -->
    <NuxtLink
      to="/"
      class="
        text-2xl font-bold
        text-[oklch(27.1%_0.105_12.094)]
        hover:text-rose-500 hover:scale-105
        transition-all duration-300
        cursor-pointer hover:shadow-rose-950/40
      "
    >
      MYKOO
    </NuxtLink>

    <!-- MOBILE HAMBURGER -->
    <div
      id="hamburger"
      class="
        hidden text-[oklch(27.1%_0.105_12.094)]
        max-[640px]:block
        text-[2rem] cursor-pointer
      "
      @click="toggleMenu"
    >
      {{ isMenuOpen ? '✖' : '☰' }}
    </div>

    <!-- NAVIGATION -->
    <div
      class="breadcrumbs
        max-[640px]:!block
        max-[640px]:absolute
        max-[640px]:top-[calc(100%+2px)]
        max-[640px]:right-5
        max-[640px]:w-[260px]
        max-[640px]:z-[999]"
      :class="isMenuOpen ? '' : 'max-[640px]:!hidden'"
    >
      <ul
        class="
          flex gap-5
          max-[640px]:!flex
          max-[640px]:flex-col
          max-[640px]:w-full
          max-[640px]:gap-[5px]
          max-[640px]:p-[10px]
          max-[640px]:m-0
          max-[640px]:list-none
          max-[640px]:bg-[rgba(255,228,230,0.94)]
          max-[640px]:backdrop-blur-[12px]
          max-[640px]:border-2
          max-[640px]:border-[rgba(190,24,93,0.4)]
          max-[640px]:rounded-[14px]
          max-[640px]:shadow-[0_5px_15px_rgba(76,5,25,0.18)]
          max-[640px]:[&>li+li]:before:!hidden
        "
      >

        <!-- HOME -->
        <li class="max-[640px]:w-full">
          <NuxtLink
            to="/"
            @click="isMenuOpen = false"
            class="
              inline-flex items-center gap-2
              no-underline
              text-[oklch(27.1%_0.105_12.094)]
              text-base font-bold
              transition-colors duration-300
              hover:text-[oklch(71.2%_0.194_13.428)]
              max-[640px]:flex max-[640px]:items-center
              max-[640px]:justify-start max-[640px]:w-full
              max-[640px]:box-border max-[640px]:gap-3
              max-[640px]:px-3 max-[640px]:py-[11px]
              max-[640px]:rounded-lg max-[640px]:text-left
              max-[640px]:hover:bg-[rgba(244,63,94,0.18)]
              max-[640px]:[&.router-link-active]:bg-[rgba(244,63,94,0.18)]
              max-[640px]:[&.router-link-active]:text-[#9F1239]
            "
          >
            <span class="hidden max-[768px]:inline-flex max-[768px]:items-center max-[768px]:justify-center max-[768px]:w-6 max-[768px]:shrink-0">
              <PhHouse :size="20" weight="regular" />
            </span>
            Home
          </NuxtLink>
        </li>

        <!-- ABOUT -->
        <li class="max-[640px]:w-full">
          <NuxtLink
            to="/about-me"
            @click="isMenuOpen = false"
            class="
              inline-flex items-center gap-2
              no-underline
              text-[oklch(27.1%_0.105_12.094)]
              text-base font-bold
              transition-colors duration-300
              hover:text-[oklch(71.2%_0.194_13.428)]
              max-[640px]:flex max-[640px]:items-center
              max-[640px]:justify-start max-[640px]:w-full
              max-[640px]:box-border max-[640px]:gap-3
              max-[640px]:px-3 max-[640px]:py-[11px]
              max-[640px]:rounded-lg max-[640px]:text-left
              max-[640px]:hover:bg-[rgba(244,63,94,0.18)]
              max-[640px]:[&.router-link-active]:bg-[rgba(244,63,94,0.18)]
              max-[640px]:[&.router-link-active]:text-[#9F1239]
            "
          >
            <span class="hidden max-[768px]:inline-flex max-[768px]:items-center max-[768px]:justify-center max-[768px]:w-6 max-[768px]:shrink-0">
              <PhUser :size="20" weight="regular" />
            </span>
            About
          </NuxtLink>
        </li>

        <!-- TECH STACK -->
        <li class="max-[640px]:w-full">
          <NuxtLink
            to="/tech-stack"
            @click="isMenuOpen = false"
            class="
              inline-flex items-center gap-2
              no-underline
              text-[oklch(27.1%_0.105_12.094)]
              text-base font-bold
              transition-colors duration-300
              hover:text-[oklch(71.2%_0.194_13.428)]
              max-[640px]:flex max-[640px]:items-center
              max-[640px]:justify-start max-[640px]:w-full
              max-[640px]:box-border max-[640px]:gap-3
              max-[640px]:px-3 max-[640px]:py-[11px]
              max-[640px]:rounded-lg max-[640px]:text-left
              max-[640px]:hover:bg-[rgba(244,63,94,0.18)]
              max-[640px]:[&.router-link-active]:bg-[rgba(244,63,94,0.18)]
              max-[640px]:[&.router-link-active]:text-[#9F1239]
            "
          >
            <span class="hidden max-[768px]:inline-flex max-[768px]:items-center max-[768px]:justify-center max-[768px]:w-6 max-[768px]:shrink-0">
              <PhCode :size="20" weight="regular" />
            </span>
            Tech Stack
          </NuxtLink>
        </li>

        <!-- CERTIFICATION -->
        <li class="max-[640px]:w-full">
          <NuxtLink
            to="/cert"
            @click="isMenuOpen = false"
            class="
              inline-flex items-center gap-2
              no-underline
              text-[oklch(27.1%_0.105_12.094)]
              text-base font-bold
              transition-colors duration-300
              hover:text-[oklch(71.2%_0.194_13.428)]
              max-[640px]:flex max-[640px]:items-center
              max-[640px]:justify-start max-[640px]:w-full
              max-[640px]:box-border max-[640px]:gap-3
              max-[640px]:px-3 max-[640px]:py-[11px]
              max-[640px]:rounded-lg max-[640px]:text-left
              max-[640px]:hover:bg-[rgba(244,63,94,0.18)]
              max-[640px]:[&.router-link-active]:bg-[rgba(244,63,94,0.18)]
              max-[640px]:[&.router-link-active]:text-[#9F1239]
            "
          >
            <span class="hidden max-[768px]:inline-flex max-[768px]:items-center max-[768px]:justify-center max-[768px]:w-6 max-[768px]:shrink-0">
              <PhCertificate :size="20" weight="regular" />
            </span>
            Certification
          </NuxtLink>
        </li>

      </ul>
    </div>

  </header>
</template>

<script setup>
import { PhHouse, PhUser, PhCode, PhCertificate } from '@phosphor-icons/vue'
import { ref } from 'vue'

const isMenuOpen = ref(false)

function toggleMenu() {
  isMenuOpen.value = !isMenuOpen.value
}
</script>
