<template>

  <div
    class="spark-card"
    :class="bgColor"
  >

    <!-- TOP -->
    <div class="spark-header">

      <div>
        <h3>{{ title }}</h3>
        <h1>{{ value }}</h1>
      </div>

      <ion-icon
        :icon="iconName"
        class="spark-icon"
      />

    </div>

    <!-- CHART -->
    <VueApexCharts
      width="100%"
      height="80"
      type="area"
      :options="chartOptions"
      :series="chartSeries"
    />

  </div>

</template>

<script setup lang="ts">

import VueApexCharts from 'vue3-apexcharts';

import { IonIcon } from '@ionic/vue';

defineProps({
  title: String,
  value: String,
  bgColor: String,
  textColor: String,
  iconName: String,
  chartOptions: Object,
  chartSeries: Array
});

</script>

<style scoped>

.spark-card{
  width: 100%;
  height: 100%;

  padding: 16px;

  border-radius: 10px;

  display: flex;
  flex-direction: column;
  justify-content: space-between;

  color: white;
}

.spark-header{
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.spark-header h1{
  margin: 0;
  font-size: 28px;
}

.spark-header h3{
  margin: 0;
  font-size: 14px;
}

.spark-icon{
  font-size: 40px;
  opacity: 0.7;
}

/* GRADIENTES */

.gradient-blue{
  background: linear-gradient(135deg,#2193b0,#6dd5ed);
}

.gradient-purple{
  background: linear-gradient(135deg,#cc2b5e,#753a88);
}

.gradient-green{
  background: linear-gradient(135deg,#11998e,#38ef7d);
}

.gradient-orange{
  background: linear-gradient(135deg,#f46b45,#eea849);
}

</style>