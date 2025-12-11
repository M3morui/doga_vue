<template>
  <nav class="navbar navbar-dark bg-dark">
    <div class="container d-flex justify-content-center">    
      <div>
        <RouterLink to="/" class="nav-link d-inline text-light px-3">Kezdőlap</RouterLink>
        <RouterLink to="/receptek" class="nav-link d-inline text-light px-3">Receptek</RouterLink>
      </div>
    </div>
  </nav>
</template>
<script setup>
import { RouterLink } from 'vue-router'
</script>