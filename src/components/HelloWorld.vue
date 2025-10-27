<template class="min-w-full">
  <div class="w-full bg-gray-900 border relative  bg-cover bg-center  overflow-hidden"
    :style="{ backgroundImage: `url(${movie.Poster})` }">
    <div class="absolute inset-0 bg-gray-900/90 z-0"></div>
    <!-- Poster and basic info -->
    <div class="flex w-full flex-col md:flex-row justify-between md:justify-start min-h-screen z-10  text-white p-6 gap-6">
      <div class="ml-5 md:ml-15 mr-6 md:mr-8 z-10">
        <img :src="movie.Poster" alt="Poster" class=" rounded-xl shadow-lg h-auto md:h-[75%] w-[500px]" />
      </div>
      <div class="flex-col flex space-y-6 z-10">
        <h1 class="text-3xl font-bold">{{ movie.Title }} ({{ movie.Year }})</h1>
        <p class="text-gray-400 space-x-2"><button class="bg-gray-800 p-1 border border-gray-300 rounded-xl text-gray-300"><a href="">{{
          movie.Rated }}</a></button><a href="">{{ movie.Released }}</a>|<a href="">{{ movie.Genre }}</a> | <a
            href="">{{ movie.Runtime }}</a> </p>
        <!-- <div class="mt-2 text-white -z-0">{{ movie.Plot }}</div> -->


        <!-- Ratings -->
        <!-- <div class="mt-4">
          <div v-for="rating in movie.Ratings" :key="rating.Source" class="text-sm">
            <strong>{{ rating.Source }}:</strong> {{ rating.Value }}
          </div>
          <p class="text-sm mt-1">Metascore: {{ movie.Metascore }}</p>
          <p class="text-sm">IMDB Rating: {{ movie.imdbRating }} ({{ movie.imdbVotes }} votes)</p>
        </div> -->
        <div class="flex gap-2 items-center">
          <div>
            <div><button class="rounded-full p-4 border-b-5 border-l-5  border-green-500">76%</button></div>
          </div>
          <div class="text-xl font-bold">User Score</div>
          <div><button class="bg-gray-600 p-2 rounded-xl cursor-pointer">What's your <span
                class="underline font-bold text-md">vibe</span>?</button></div>
        </div>
        <div class="flex gap-4">
          <Menu class="rounded-full border border-white hover:text-gray-900 bg-gray-600 p-1 text-xl cursor-pointer"
            size="40px"></Menu>
          <Heart class="rounded-full border border-white  hover:text-gray-900 bg-gray-600 p-1 text-xl cursor-pointer"
            size="40px" />
          <Bookmark class="rounded-full border border-white  hover:text-gray-900 bg-gray-600 p-1 text-xl cursor-pointer"
            size="40px" />
          <Play class="rounded-full border border-white  hover:text-gray-900 bg-gray-600 p-1 text-xl cursor-pointer"
            size="40px" />

        </div>
        <div>
          <p class="text-white text-xl">Anyone can save the galaxy once</p>
        </div>
        <div class="">
          <strong class="text-amber-50 ">{{ movie.Plot }}</strong>
        </div>
        <div class="flex gap-4">
        <div class="group relative p-6 bg-gray-900 rounded-2xl shadow-lg overflow-hidden cursor-pointer hover:bg-gray-800 transition-all">
        <h2 class="text-xl font-semibold text-yellow-400 mb-2">Director</h2>
        <p class="text-gray-300 group-hover:text-white transition-all duration-300">
          {{movie.Director}}
        </p>
      </div>
        <!-- Characters -->
        <div
          class="group relative p-6 bg-gray-900 hover:bg-gray-800 rounded-2xl shadow-lg overflow-hidden ">
          <h2 class="text-xl font-semibold text-yellow-400 mb-2 text-center">Characters</h2>

          <ul class="space-y-2 pl-2 flex flex-col md:flex-row flex-wrap justify-center gap-4">
            <li v-for="(char, index) in characters" :key="index"
              class=" text-gray-400 cursor-pointer hover:text-amber-300 hover:-translate-y-1 ">
              {{ char }}
              <!-- <span
                class="absolute left-0 top-0 text-yellow-400 opacity-0 group-hover:opacity-100 transition-opacity">★
              </span> -->
            </li>
          </ul>
        </div>
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
import { Bookmark, Heart, Menu, Play } from 'lucide-vue-next';
const characters = [
  "Stan Lee",
  "Steve Englehart",
  "Larry Lieber",
  "Bill Mantlo",
  "Keith Giffen",
  "Jim Starlin",
  "Steve Gerber",
  "Val Mayerik",
  "Jack Kirby",
];

defineProps({
  movie: {
    type: Object,
    required: true,
  },
});
</script>
