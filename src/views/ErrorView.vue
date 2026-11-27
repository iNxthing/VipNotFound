<template>
  <main class="error-page">
    <article class="error-card">
      <img src="../assets/geass.png" alt="Vip Not Found Icon" class="error-card__icon">
      <h1 class="error-card__title">Vip Not Found</h1>
      <p class="error-card__text">Ups! Parece que este VIP ya no existe. El enlace que seguiste ya no está disponible.</p>
    </article>
  </main>
</template>

<script>
export default {
  name: 'ErrorView'
}
</script>

<style scoped>
.error-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  background: #0f0a17;
}

.error-card {
  width: 100%;
  max-width: 420px;
  padding: 32px;
  text-align: center;
  background: #171021;
  border: 1px solid #2a1b3d;
  border-radius: 12px;
}

.error-card__icon {
  width: 80px; /* Tamaño del icono */
  height: 80px;
  margin: 0 auto 20px;
  display: block;
}

.error-card__title {
  margin: 0 0 10px;
  font-size: 20px;
  color: #e5e0f0;
}

.error-card__text {
  margin: 0;
  font-size: 14px;
  color: #8b8399;
}
</style>