<template>
  <div class="fondo">
    <NavbarComponent />
    <ConvertidorComponent />
  </div>
</template>

<script>
import NavbarComponent from './components/NavbarComponent.vue';
import ConvertidorComponent from './components/ConvertidorComponent.vue';


export default {
  name: 'App',
  components: {
    NavbarComponent,
    ConvertidorComponent
  }
}
</script>

<style>
.fondo{
  background: rgb(3, 3, 3);
  height: 100vh;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  color: rgb(0, 185, 185);}
</style>
