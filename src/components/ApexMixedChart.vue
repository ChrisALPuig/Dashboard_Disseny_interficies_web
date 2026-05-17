<template>

  <div class="box-mixedChart">

    <VueApexCharts
      type="line"
      height="100%"
      :options="options"
      :series="series"
    />

  </div>

</template>

<script setup lang="ts">

import VueApexCharts from 'vue3-apexcharts';

import {
  withDefaults,
  defineProps
} from 'vue';

import type {
  ApexAxisChartSeries
} from 'apexcharts';

const props = withDefaults(

  defineProps<{
    series: ApexAxisChartSeries;
    options?: ApexCharts.ApexOptions;
  }>(),

  {
    options: () => ({
      chart: {
        type: 'line',
        stacked: false,
        background: 'transparent',
      },

      theme: {
        mode: 'dark',
      },

      title: {
        text: 'Mixed Chart',
        align: 'left',
        style: {
          fontSize: '16px',
          fontWeight: 'bold',
          color: '#8C8C8C',
        },
      },

      stroke: {
        width: [0, 2, 4],
        curve: 'smooth'
      },

      plotOptions: {
        bar: {
          columnWidth: '50%'
        }
      },

      fill: {
        opacity: [0.85, 0.25, 1],
      },

      labels: [
        '01/01/2003',
        '02/01/2003',
        '03/01/2003',
        '04/01/2003',
        '05/01/2003',
        '06/01/2003',
        '07/01/2003',
        '08/01/2003',
        '09/01/2003',
        '10/01/2003',
        '11/01/2003'
      ],

      xaxis: {
        type: 'datetime',
        labels: {
          style: {
            colors: '#8C8C8C'
          }
        }
      },

      yaxis: {
        labels: {
          style: {
            colors: '#8C8C8C'
          }
        }
      },

      grid: {
        borderColor: '#555',
      },

      legend: {
        position: 'top'
      },

      tooltip: {
        theme: 'dark',
      }
    })
  }

);

</script>

<style scoped>

.box-mixedChart{
  display: flex;
  flex-direction: column;

  width: 100%;
  height: 100%;

  min-height: 290px;

  padding: 16px;
}

</style>