<template>
  <div>
    <!-- Sección de Monedas -->
    <div class="container pt-3">
      <div class="row">
        <div class="col-lg-12">
          <h1>Monedas</h1>
          <div class="form-group">
            <label for="cantidadMoneda">Ingrese Cantidad</label>
            <input
              type="number"
              class="form-control form-control-lg"
              id="cantidadMoneda"
              placeholder="Ingrese cantidad..."
              v-model="cantidadMoneda"
              v-on:keyup="onChangeMoneda"
            />
          </div>
        </div>
      </div>

      <div class="row">
        <div class="col-lg-6">
          <div class="form-group">
            <label for="tengoMoneda">Tengo</label>
            <select
              class="form-control form-control-lg"
              id="tengoMoneda"
              v-model="tengoMoneda"
              v-on:change="onChangeMoneda"
            >
              <option v-for="(moneda, index) in monedas" :key="index" :value="moneda">
                {{ moneda.nombre }}
              </option>
            </select>
          </div>
        </div>
        <div class="col-lg-6">
          <div class="form-group">
            <label for="quieroMoneda">Quiero</label>
            <select
              class="form-control form-control-lg"
              id="quieroMoneda"
              v-model="quieroMoneda"
              v-on:change="onChangeMoneda"
            >
              <option v-for="(moneda, index) in monedas" :key="index" :value="moneda">
                {{ moneda.nombre }}
              </option>
            </select>
          </div>
        </div>
      </div>

      <div class="text-center pt-3">
        <h5 v-if="cantidadMoneda > 0">
          <span class="badge badge-success resultado">
            {{ formatNumber(cantidadMoneda) }} {{ tengoMoneda.nombre }}
          </span>
          <span class="badge badge-dark"> SON </span>
          <span class="badge badge-success resultado">
            {{ formatNumber(totalMoneda) }} {{ quieroMoneda.nombre }}
          </span>
        </h5>
      </div>
    </div>

    <!-- Sección de Criptomonedas -->
    <div class="container pt-3">
      <div class="row">
        <div class="col-lg-12">
          <h1>Criptomonedas</h1>
          <div class="form-group">
            <label for="cantidadCripto">Ingrese Cantidad</label>
            <input
              type="number"
              class="form-control form-control-lg"
              id="cantidadCripto"
              placeholder="Ingrese cantidad.."
              v-model="cantidadCripto"
              v-on:keyup="onChangeCripto"
            />
          </div>
        </div>
      </div>

      <div class="row">
        <div class="col-lg-6">
          <div class="form-group">
            <label for="tengoCripto">Tengo</label>
            <select
              class="form-control form-control-lg"
              id="tengoCripto"
              v-model="tengoCripto"
              v-on:change="onChangeCripto"
            >
              <option v-for="(cripto, index) in criptomonedas" :key="index" :value="cripto">
                {{ cripto.nombre }}
              </option>
            </select>
          </div>
        </div>
        <div class="col-lg-6">
          <div class="form-group">
            <label for="quieroCritpo">Quiero</label>
            <select
              class="form-control form-control-lg"
              id="quieroCripto"
              v-model="quieroCripto"
              v-on:change="onChangeCripto"
            >
              <option v-for="(cripto, index) in criptomonedas" :key="index" :value="cripto">
                {{ cripto.nombre }}
              </option>
            </select>
          </div>
        </div>
      </div>

      <div class="text-center pt-3">
        <h5 v-if="cantidadCripto > 0">
          <span class="badge badge-success resultado">
            {{ formatNumber(cantidadCripto) }} {{ tengoCripto.nombre }}
          </span>
          <span class="badge badge-dark"> SON </span>
          <span class="badge badge-success resultado">
            {{ formatNumber(totalCripto) }} {{ quieroCripto.nombre }}
          </span>
        </h5>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      // Monedas de cambio
      monedas: [
        {nombre: "USD", tasaDeCambio: 1},
        {nombre: "EUR", tasaDeCambio: 0.86},
        {nombre: "LIBRA", tasaDeCambio: 0.76},
        {nombre: "ARS", tasaDeCambio: 1405.06},
      ],
      
      // Criptomonedas con sus tasas de cambio
      criptomonedas: [
        {nombre:"BTC"},
        {nombre:"ETH"},
        {nombre:"LTC"},
        {nombre:"BNB"},
      ],

      // Variables de cantidad y tipo de moneda/cripto
      cantidadMoneda: 0,
      tengoMoneda: { nombre: "USD", tasaDeCambio: 1 },
      quieroMoneda: {nombre: "EUR", tasaDeCambio: 0.86},
      totalMoneda: 0,

      cantidadCripto: 0,
      tengoCripto: {nombre:"BTC"},
      quieroCripto: {nombre:"ETH"},
      totalCripto: 0,
    };
  },
  methods: {
    // Método para realizar la conversión de monedas
    onChangeMoneda() {
      if (this.tengoMoneda.nombre === this.quieroMoneda.nombre) {
        this.totalMoneda = this.cantidadMoneda; // No hay conversión si las monedas son iguales
      } else {
        this.totalMoneda = (this.cantidadMoneda * this.quieroMoneda.tasaDeCambio) / this.tengoMoneda.tasaDeCambio;
      }
    },

    // Método para realizar la conversión entre criptomonedas
    onChangeCripto() {
      if (this.tengoCripto.nombre === this.quieroCripto.nombre) {
        this.totalCripto = this.cantidadCripto; // No hay conversión si las criptos son iguales
      } else {
        const tasaCambio = this.getTasaCambioDirecta(this.tengoCripto, this.quieroCripto);
        this.totalCripto = this.cantidadCripto * tasaCambio; 
      }
    },

    // Método para obtener la tasa de cambio directa entre dos criptomonedas
    getTasaCambioDirecta(origen, destino) {
      const tasasDeCambio = {
        "BTC": {
          "ETH": 29.99956356, 
          "LTC": 1013,     
          "BNB": 101.80906854,       
        },
        "ETH": {
          "BTC": 0.03332146,  
          "LTC": 33.81048260,             
          "BNB": 3.38855329,              
        },
        "LTC": {
          "BTC": 0.00098242,  
          "ETH": 0.02961241,             
          "BNB": 0.10050962,              
        },
        "BNB": {
          "BTC": 0.00976713,  
          "ETH": 0.29455889,             
          "LTC": 9.97645352,              
        },
      };
      
      return tasasDeCambio[origen.nombre] ? tasasDeCambio[origen.nombre][destino.nombre] : 1;
    },

    formatNumber(value) {
      return value.toFixed(2); 
    },
  },
};
</script>

<style scoped>
.badge {
  margin: 2px;
  font-size: 150%;
}
label {
  font-weight: 700;
  font-size: 130%;
}
h1 {
  text-align: center;
}
.resultado {
  background-color: rgb(0, 185, 185);
  color: white;
  padding: 15px;
  border-radius: 8px;
  display: inline-block;
  min-width: 100px;
  text-align: center;
}
</style>
