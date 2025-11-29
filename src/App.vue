<script setup>
import { ref, computed } from "vue";

const numero1 = ref(0);
const numero2 = ref(0);
const operacao = ref("+");

const resultado = computed(() => {
  const n1 = Number(numero1.value);
  const n2 = Number(numero2.value);

  switch (operacao.value) {
    case "+":
      return n1 + n2;
    case "-":
      return n1 - n2;
    case "*":
      return n1 * n2;
    case "/":
      return n2 !== 0 ? n1 / n2 : "Erro (divisão por zero)";
  }
});
</script>

<template>
  <div style="max-width: 300px; margin: 40px auto; font-size: 20px;">
    <h2>Calculadora Aritmética</h2>

    <input type="number" v-model="numero1" placeholder="Número 1" />

    <select v-model="operacao">
      <option value="+">Somar</option>
      <option value="-">Subtrair</option>
      <option value="*">Multiplicar</option>
      <option value="/">Dividir</option>
    </select>

    <input type="number" v-model="numero2" placeholder="Número 2" />

    <p>Resultado: <strong>{{ resultado }}</strong></p>
  </div>
</template>

<style>
input, select {
  display: block;
  margin: 10px 0;
  padding: 6px;
  font-size: 18px;
  width: 100%;
}
</style>
