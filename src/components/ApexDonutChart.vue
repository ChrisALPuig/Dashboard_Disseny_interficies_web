<template>

  <div class="chart-container">

    <apexchart
      type="donut"
      height="100%"
      :options="chartOptions"
      :series="series"
    />

  </div>

</template>

<script setup lang="ts">

import { ref } from 'vue';

const series = ref([44, 55, 13, 33]);

const chartOptions = ref({

  labels: [
    'CPU',
    'RAM',
    'DISK',
    'NETWORK'
  ],

  chart: {
    background: 'transparent'
  },

  theme: {
    mode: 'dark'
  },

  legend: {
    position: 'bottom',

    labels: {
      colors: '#fff'
    }
  },

  dataLabels: {
    enabled: true
  },

  stroke: {
    width: 0
  }

});

</script>

<style scoped>

.chart-container{
  width: 100%;
  height: 100%;
  padding: 10px;
}

</style>