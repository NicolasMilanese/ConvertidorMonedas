<template>
  <div>
    <nav class="navbar navbar-light bg-light">
      <span class="navbar-brand mb-0 h1">Convertidor de monedas</span>
    </nav>
  </div>
</template>

<script>
export default {
  name: 'NavbarComponent'
};
</script>

<style scoped>
/* Cambiar el fondo */
.navbar.navbar-light.bg-light {
  background-color:rgb(0, 185, 185) !important;
  display: flex;
  justify-content: center;  
  align-items: center;     
}

.navbar .navbar-brand {
  color: white !important;
}
</style>
