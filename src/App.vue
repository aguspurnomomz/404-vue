<template>
  <main class="not-found">
    <div class="card">
      <h1>404</h1>
      <h2>Halaman Tidak Ditemukan</h2>
      <p>
        Maaf, halaman yang kamu cari tidak tersedia atau sedang dalam perbaikan.
      </p>
    </div>
  </main>
</template>

<script>
export default {
  name: 'App',
}
</script>

<style scoped>
.not-found {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #f8fafc;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  padding: 20px;
}

.card {
  text-align: center;
  max-width: 420px;
}

h1 {
  font-size: 6rem;
  font-weight: 800;
  margin: 0;
  line-height: 1;
  color: #0f172a;
}

h2 {
  font-size: 1.5rem;
  margin: 12px 0 8px;
  color: #334155;
}

p {
  font-size: 0.95rem;
  color: #64748b;
  line-height: 1.6;
  margin: 0;
}
</style>