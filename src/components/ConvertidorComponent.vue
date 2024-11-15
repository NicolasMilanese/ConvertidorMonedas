<template>
    <div>
      <div class="container pt-3">
        <div class="row">
          <div class="col-lg-12">
            <div class="form-group">
              <label for="cantidad">Ingrese Cantidad</label>
              <input
                type="number"
                class="form-control form-control-lg"
                id="cantidad"
                placeholder="Ingrese cantidad.."
                v-model="cantidad"
                v-on:keyup="onChange"
              />
            </div>
          </div>
        </div>
        <div class="row">
          <div class="col-lg-6">
            <div class="form-group">
              <label for="tengo">Tengo</label>
              <select
                class="form-control form-control-lg"
                id="tengo"
                v-model="tengo"
                v-on:change="onChange()"
              >
                <option v-for="(moneda, index) in monedas" v-bind:key="index">
                  {{ moneda }}
                </option>
              </select>
            </div>
          </div>
          <div class="col-lg-6">
            <div class="form-group">
              <label for="quiero">Quiero</label>
              <select
                class="form-control form-control-lg"
                id="quiero"
                v-model="quiero"
                v-on:change="onChange()"
              >
                <option v-for="(moneda, index) in monedas" v-bind:key="index">
                  {{ moneda }}
                </option>
              </select>
            </div>
          </div>
        </div>
        <div class="text-center pt-3">
          <h5 v-if="cantidad > 0">
            <span class="badge badge-success resultado">
              {{ formatNumber(cantidad) }} {{ tengo }}
            </span>
            <span class="badge badge-dark"> SON </span>
            <span class="badge badge-success resultado">
              {{ formatNumber(getTotal(total)) }} {{ quiero }}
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
        monedas: ["USD", "EUR", "LIBRA", "ARS"],
        cantidad: 0,
        tengo: "USD",
        quiero: "EUR",
        total: 0,
      };
    },
    methods: {
      onChange() {
        switch (this.tengo) {
          case "USD":
            if (this.quiero === "USD") {
              this.total = this.cantidad;
            }
            if (this.quiero === "EUR") {
              this.total = this.cantidad * 0.95;
            }
            if (this.quiero === "LIBRA") {
              this.total = this.cantidad * 0.79;
            }
            if (this.quiero === "ARS") {
              this.total = this.cantidad * 1000;
            }
            break;
  
          case "EUR":
            if (this.quiero === "USD") {
              this.total = this.cantidad * 1.05;
            }
            if (this.quiero === "EUR") {
              this.total = this.cantidad;
            }
            if (this.quiero === "LIBRA") {
              this.total = this.cantidad * 0.84;
            }
            if (this.quiero === "ARS") {
              this.total = this.cantidad * 1050;
            }
            break;
  
          case "LIBRA":
            if (this.quiero === "USD") {
              this.total = this.cantidad * 1.26;
            }
            if (this.quiero === "EUR") {
              this.total = this.cantidad * 1.20;
            }
            if (this.quiero === "LIBRA") {
              this.total = this.cantidad;
            }
            if (this.quiero === "ARS") {
              this.total = this.cantidad * 1250;
            }
            break;
  
          case "ARS":
            if (this.quiero === "USD") {
              this.total = this.cantidad * 0.0010;
            }
            if (this.quiero === "EUR") {
              this.total = this.cantidad * 0.00095;
            }
            if (this.quiero === "LIBRA") {
              this.total = this.cantidad * 0.00079;
            }
            if (this.quiero === "ARS") {
              this.total = this.cantidad;
            }
            break;
          default:
        }
      },
      getTotal(valor) {
        return valor;
      },
      formatNumber(value) {
        return value.toLocaleString(); 
      }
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
  