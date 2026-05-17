<template>

  <div class="chart-container">

    <apexchart
      type="radar"
      height="100%"
      :options="chartOptions"
      :series="series"
    />

  </div>

</template>

<script setup lang="ts">

import { ref } from 'vue';

const series = ref([
  {
    name: 'Performance',
    data: [80, 90, 70, 85, 60]
  }
]);

const chartOptions = ref({

  chart: {
    toolbar: {
      show: false
    },
    background: 'transparent'
  },

  theme: {
    mode: 'dark'
  },

  xaxis: {
    categories: [
      'CPU',
      'RAM',
      'DISK',
      'NETWORK',
      'SECURITY'
    ],

    labels: {
      style: {
        colors: '#fff'
      }
    }
  },

  yaxis: {
    show: false
  },

  stroke: {
    width: 2
  },

  fill: {
    opacity: 0.4
  },

  markers: {
    size: 4
  },

  legend: {
    labels: {
      colors: '#fff'
    }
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