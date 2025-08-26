<script setup>
import { ref, computed } from 'vue';
import Movies from './components/Movies.vue'
import MovieHeader from './components/MovieHeader.vue'

const movies = ref([
  { id: 1, title: 'Banana', rating: 1},
  { id: 2, title: 'Apple', rating: 10},
]);


const average = computed(() => {
  const sum = movies.value.reduce((total, m) => total + m.rating, 0);
  return (sum / movies.value.length).toFixed(2);
});

</script>

<template>
  <MovieHeader msg="Very cool fruits" />


  <Movies
        v-for="movie in movies"
        :key="movie.id"
        :movies="movie"
      />
  

      <h3>Average Rating: {{ average }}</h3>
</template>

<style>

</style>
