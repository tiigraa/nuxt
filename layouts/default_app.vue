<template>
  <div>
    <nav>
      <NuxtLink to="/">Главная</NuxtLink>
      <NuxtLink to="/about">О нас</NuxtLink>
    </nav>
    <main>
      <NuxtPage />
    </main>
  </div>
</template>

<style>
nav {
  padding: 20px;
  background: #f5f5f5;
  margin-bottom: 20px;
}

nav a {
  margin-right: 15px;
  text-decoration: none;
  color: #333;
}

nav a:hover {
  color: #007bff;
}

.router-link-active {
  font-weight: bold;
  color: #007bff;
}
</style>