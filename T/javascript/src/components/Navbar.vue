<template>
  <nav class="navbar">
    <router-link to="/">Home</router-link>
    <router-link to="/monday">Monday</router-link>
    <router-link to="/tuesday">Tuesday</router-link>
    <router-link to="/wednesday">Wednesday</router-link>
    <router-link to="/thursday">Thursday</router-link>
    <router-link to="/friday">Friday</router-link>
  </nav>
</template>

<style scoped>
.navbar {
  display: flex;
  gap: 20px;
  padding: 20px;
  background-color: #2563eb;
}

a {
  color: white;
  text-decoration: none;
  font-weight: bold;
}

a.router-link-active {
  color: yellow;
}
</style>