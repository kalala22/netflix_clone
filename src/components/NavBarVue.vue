<template>
  <nav class="flex items-center justify-between mt-2">
    <div>
      <img :src="logoNetflix" alt="logo Netflix" class="w-28" />
    </div>
    <div class="text-white flex items-center gap-28">
      <ul v-for="link in links" :key="link.name">
        <li>
          <a :href="link.href">{{ link.name }}</a>
          <font-awesome-icon :icon="link.icone" class="" />
        </li>
      </ul>
      <img :src="profilImg" alt="" class="rounded-full" />
    </div>
  </nav>
</template>
<script setup lang="ts">
import logoNetflix from '@/assets/Images/Netflix_Logo_PMS.png'
import profilImg from '@/assets/Images/profilImg.png'
import type { Link } from '@/types/InterfaceTypes.ts'
import { ref } from 'vue'

const links = ref<Link[]>([
  { name: 'Home', href: '#' },
  { name: 'Movies', href: '#' },
  { name: 'Series', href: '#' },
  { name: 'My List', href: '#' },
  { icone: 'magnifying-glass' },
  { icone: 'bell' },
])
</script>
