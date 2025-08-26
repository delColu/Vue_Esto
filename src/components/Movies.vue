<script setup>
import {ref, computed} from 'vue';
import { toStars } from '../util';

const props = defineProps({
  movies: {
    type: Object,
    required: true
  }
});

const showratings = true;
// let average = computed(movies.rating)
</script>

<template>
  <li v-if="showratings === true">
    <div>
      <p>Movie Name: {{ movies.title }}</p>
      <p v-if="movies.rating >= 8" class="top-rated">Movie Rating: {{ movies.rating }}</p>
      <p v-else class="average-rated">Movie Rating: {{ movies.rating }}</p>
      <!-- <p>Average: {{average}}</p> -->
      <p>Stars: {{ toStars(movies.rating) }}</p>
    </div>
  </li>

  <li v-else>
    <div>
      <p>Movie Name: {{ movies.title }}</p>
    </div>
  </li>
</template>

<style>
.top-rated{
  color: gold;
  font-weight: bold;
}

.average-rated {
  color: gray;
}
</style>
