<template>
  <div class="layout-default">
    <header>
      <h1>Corporate Site</h1>
      <nav>
        <NuxtLink to="/">Home</NuxtLink>
        <NuxtLink to="/about">About Us</NuxtLink>
      </nav>
    </header>
    
    <main>
      <slot />
    </main>

    <footer>
      <p>&copy; 2026 Corporate Site. All rights reserved.</p>
    </footer>
  </div>
</template>

<style scoped>
.layout-default {
  font-family: 'Inter', sans-serif;
  color: #333;
}
header {
  padding: 1rem;
  background-color: #f8f9fa;
  border-bottom: 1px solid #dee2e6;
}
nav a {
  margin-right: 1rem;
  color: #007bff;
  text-decoration: none;
}
main {
  padding: 2rem 1rem;
  min-height: 50vh;
}
footer {
  padding: 1rem;
  background-color: #f8f9fa;
  text-align: center;
  border-top: 1px solid #dee2e6;
}
</style>
