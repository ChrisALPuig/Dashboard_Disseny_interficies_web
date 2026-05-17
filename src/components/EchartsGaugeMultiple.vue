<template>
  <div class="gauge-multiple">
    <VEChart class="gauge-chart" :option="options" autoresize />
  </div>
</template>

<script setup lang="ts">

import { ref, watchEffect } from 'vue';

// ECharts core
import { use } from "echarts/core";
import VEChart from "vue-echarts";

import { GaugeChart } from "echarts/charts";
import { CanvasRenderer } from "echarts/renderers";
import { TooltipComponent } from "echarts/components";

use([GaugeChart, CanvasRenderer, TooltipComponent]);

/* 📦 PROPS */
const props = defineProps<{
  segments: {
    value: number;
    name: string;
    color: string;
    min: number;
    max: number;
  }[];
}>();

/* 📊 OPTIONS */
const options = ref({});

watchEffect(() => {

  options.value = {
    series: props.segments.map((s, index) => {

      const size = 100 - index * 18;

      return {
        type: 'gauge',
        startAngle: 90,
        endAngle: -270,
        min: s.min,
        max: s.max,

        center: ['50%', '55%'],
        radius: `${size}%`,

        pointer: {
          show: true,
          length: '60%',
          itemStyle: {
            color: s.color
          }
        },

        progress: {
          show: true,
          width: 12,
          itemStyle: {
            color: s.color
          }
        },

        axisLine: {
          lineStyle: {
            width: 12,
            color: [
              [1, '#2a2a2a']
            ]
          }
        },

        axisTick: {
          show: false
        },

        splitLine: {
          show: false
        },

        axisLabel: {
          show: false
        },

        detail: {
          valueAnimation: true,
          fontSize: 14,
          offsetCenter: [0, `${-20 + index * 15}%`],
          formatter: `{value}`,
          color: '#fff'
        },

        title: {
          show: true,
          offsetCenter: [0, `${15 + index * 15}%`],
          color: '#8C8C8C',
          fontSize: 12
        },

        data: [
          {
            value: s.value,
            name: s.name
          }
        ]
      };
    })
  };

});

</script>

<style scoped>

.gauge-multiple {
  width: 100%;
  height: 100%;
  min-height: 300px;
  display: flex;
  justify-content: center;
  align-items: center;
}

.gauge-chart {
  width: 100%;
  height: 100%;
}

</style>