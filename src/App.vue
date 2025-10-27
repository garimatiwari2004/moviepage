<template>
  <div>
    <!-- Top Navigation (Desktop) -->
    <div class="bg-gray-800 md:flex justify-between p-4 text-white hidden">
      <div class="flex gap-4 items-center">
        <span class="font-bold text-green-500 uppercase">TMDB</span>
        <a href="#" class="hover:text-gray-300">Movies</a>
        <a href="#" class="hover:text-gray-300">TV Shows</a>
        <a href="#" class="hover:text-gray-300">People</a>
        <a href="#" class="hover:text-gray-300">More</a>
      </div>
      <div class="flex gap-4 items-center">
        <a href="#" class="hover:text-gray-300 flex items-center">
          <PlusCircle />
        </a>
        <a href="#" class="hover:text-gray-300">Language</a>
        <a href="#" class="hover:text-gray-300">Login</a>
        <a href="#" class="hover:text-gray-300">Join</a>
        <a href="#" class="hover:text-gray-300">
          <Search />
        </a>
      </div>
    </div>

    <!-- Mobile Navbar -->
    <div class="bg-gray-900 text-white p-4 flex justify-between items-center md:hidden">
      <span class="font-bold text-green-500 uppercase">TMDB</span>
      <button @click="toggleMenu" class="focus:outline-none">
        <svg
          v-if="!isOpen"
          xmlns="http://www.w3.org/2000/svg"
          class="h-6 w-6"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
        >
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
        </svg>
        <svg
          v-else
          xmlns="http://www.w3.org/2000/svg"
          class="h-6 w-6"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
        >
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <!-- Mobile Dropdown Menu -->
    <div
      v-if="isOpen"
      class="bg-gray-800 text-white px-6 py-4 flex flex-col space-y-2 md:hidden"
    >
      <a href="#" class="hover:text-yellow-400 transition">Overview</a>
      <a href="#" class="hover:text-yellow-400 transition">Media</a>
      <a href="#" class="hover:text-yellow-400 transition">Fandom</a>
      <a href="#" class="hover:text-yellow-400 transition">Share</a>
    </div>

    <!-- Center Navbar (Desktop) -->
    <nav class="bg-white text-black py-4 shadow-lg relative hidden md:block">
      <div class="max-w-7xl mx-auto flex items-center justify-center px-6">
        <ul class="flex space-x-8 relative">
          <li class="relative group">
            <a href="#" class="hover:text-yellow-400 transition">Overview</a>
            <ul
              class="absolute left-1/2 -translate-x-1/2 top-8 z-20 bg-gray-200 rounded-lg shadow-lg py-2 opacity-0 pointer-events-none group-hover:opacity-100 group-hover:pointer-events-auto transition duration-300 min-w-[160px]"
            >
              <li><a href="#" class="block px-4 py-2 hover:bg-gray-700">Popular</a></li>
              <li><a href="#" class="block px-4 py-2 hover:bg-gray-700">Top Rated</a></li>
              <li><a href="#" class="block px-4 py-2 hover:bg-gray-700">Upcoming</a></li>
            </ul>
          </li>

          <li class="relative group">
            <a href="#" class="hover:text-yellow-400 transition">Media</a>
            <ul
              class="absolute left-1/2 -translate-x-1/2 top-8 z-20 bg-gray-200 rounded-lg shadow-lg py-2 opacity-0 pointer-events-none group-hover:opacity-100 group-hover:pointer-events-auto transition duration-300 min-w-[160px]"
            >
              <li><a href="#" class="block px-4 py-2 hover:bg-gray-700">Popular</a></li>
              <li><a href="#" class="block px-4 py-2 hover:bg-gray-700">Top Rated</a></li>
              <li><a href="#" class="block px-4 py-2 hover:bg-gray-700">On Air</a></li>
            </ul>
          </li>

          <li class="relative group">
            <a href="#" class="hover:text-yellow-400 transition">Fandom</a>
            <ul
              class="absolute left-1/2 -translate-x-1/2 top-8 z-20 bg-gray-200 rounded-lg shadow-lg py-2 opacity-0 pointer-events-none group-hover:opacity-100 group-hover:pointer-events-auto transition duration-300 min-w-[160px]"
            >
              <li><a href="#" class="block px-4 py-2 hover:bg-gray-700">Popular</a></li>
              <li><a href="#" class="block px-4 py-2 hover:bg-gray-700">Top Rated</a></li>
              <li><a href="#" class="block px-4 py-2 hover:bg-gray-700">On Air</a></li>
            </ul>
          </li>

          <li class="relative group">
            <a href="#" class="hover:text-yellow-400 transition">Share</a>
            <ul
              class="absolute left-1/2 -translate-x-1/2 top-8 z-20 bg-gray-200 rounded-lg shadow-lg py-2 opacity-0 pointer-events-none group-hover:opacity-100 group-hover:pointer-events-auto transition duration-300 min-w-[160px]"
            >
              <li><a href="#" class="block px-4 py-2 hover:bg-gray-700">Popular</a></li>
              <li><a href="#" class="block px-4 py-2 hover:bg-gray-700">Top Rated</a></li>
              <li><a href="#" class="block px-4 py-2 hover:bg-gray-700">On Air</a></li>
            </ul>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Movie Card -->
    <HelloWorld :movie="movie" />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { PlusCircle, Search } from 'lucide-vue-next'
import HelloWorld from './components/HelloWorld.vue'

const isOpen = ref(false)
const toggleMenu = () => (isOpen.value = !isOpen.value)

const movie = {
  Title: "Guardians of the Galaxy Vol. 2",
  Year: "2017",
  Rated: "PG-13",
  Released: "05 May 2017",
  Runtime: "136 min",
  Genre: "Action, Adventure, Comedy",
  Director: "James Gunn",
  Poster: "https://m.media-amazon.com/images/M/MV5BNWE5MGI3MDctMmU5Ni00YzI2LWEzMTQtZGIyZDA5MzQzNDBhXkEyXkFqcGc@._V1_SX300.jpg",
}
</script>
