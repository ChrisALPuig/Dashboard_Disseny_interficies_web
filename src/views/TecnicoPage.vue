<template>
  <ion-page>

    <ion-header :translucent="true">
      <ion-toolbar>

        <ion-buttons slot="start">
          <ion-menu-button color="primary"></ion-menu-button>
        </ion-buttons>

        <ion-title>📈 Técnico</ion-title>

      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true" class="ion-padding">

      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">📈 Técnico</ion-title>
        </ion-toolbar>
      </ion-header>

      <ion-grid class="dashboard-grid">

        <!-- 🟢 FILA 1 -->
        <ion-row class="ion-row-1">

          <ion-col size="12" size-lg="4">
            <div class="box">
              <SparkLine v-bind="sparkCPU" />
            </div>
          </ion-col>

          <ion-col size="6" size-lg="4">
            <div class="box">
              <SparkLine v-bind="sparkRAM" />
            </div>
          </ion-col>

          <ion-col size="6" size-lg="4">
            <div class="box">
              <SparkLine v-bind="sparkStorage" />
            </div>
          </ion-col>

        </ion-row>

        <!-- 🔵 FILA 2 -->
        <ion-row class="ion-row-2">

          <ion-col size="12" size-md="3" push-md="9">
            <div class="box">
              <EchartsGauge
                :value="apiStatus"
                title="APIs STATUS"
              />
            </div>
          </ion-col>

          <!-- 🔥 NUEVO GRÁFICO CENTRO -->
          <ion-col size="12" size-md="9" pull-md="3">
            <div class="box chart-box big-chart">
              <EchartsGaugeMultiple :segments="centerSegments" />
            </div>
          </ion-col>

        </ion-row>

        <!-- 🟠 FILA 3 -->
        <ion-row class="ion-row-3">

          <ion-col size="12" size-lg="4.5">
            <div class="box">
              <ApexMixedChart :series="trafficSeries" />
            </div>
          </ion-col>

          <ion-col size="12" size-lg="4.5">
            <div class="box">
              <ApexMixedChart :series="servicesSeries" />
            </div>
          </ion-col>

          <ion-col size="12" size-lg="3">
            <div class="box">
              <EchartsGauge
                :value="alerts"
                title="ALERTAS"
              />
            </div>
          </ion-col>

        </ion-row>

      </ion-grid>

    </ion-content>

  </ion-page>
</template>

<script setup lang="ts">

import { ref } from 'vue';
import {
  IonButtons,
  IonContent,
  IonHeader,
  IonMenuButton,
  IonPage,
  IonTitle,
  IonToolbar,
  IonGrid,
  IonRow,
  IonCol
} from '@ionic/vue';

import SparkLine from '@/components/SparkLine.vue';
import ApexMixedChart from '@/components/ApexMixedChart.vue';
import EchartsGauge from '@/components/EchartsGauge.vue';
import EchartsGaugeMultiple from '@/components/EchartsGaugeMultiple.vue';

/* 🟢 SPARKLINES */

const sparkCPU = ref({
  title: "CPU",
  value: "74%",
  bgColor: "gradient-blue",
  iconName: "hardware-chip-outline",
  chartOptions: {
    chart: { type: 'area', sparkline: { enabled: true } },
    stroke: { curve: 'smooth', width: 2 },
    colors: ['#fff'],
    tooltip: { theme: 'dark' }
  },
  chartSeries: [
    { data: [22, 28, 35, 40, 38, 45, 50, 55, 60, 58, 65, 70, 72, 74] }
  ]
});

const sparkRAM = ref({
  title: "RAM",
  value: "5.1GB",
  bgColor: "gradient-purple",
  iconName: "server-outline",
  chartOptions: {
    chart: { type: 'line', sparkline: { enabled: true } },
    stroke: { curve: 'smooth', width: 2 },
    colors: ['#fff']
  },
  chartSeries: [
    { data: [2.5, 3.0, 3.2, 3.8, 4.0, 4.3, 4.5, 4.8, 5.0, 5.1, 5.1, 5.1] }
  ]
});

const sparkStorage = ref({
  title: "STORAGE",
  value: "83%",
  bgColor: "gradient-orange",
  iconName: "cloud-outline",
  chartOptions: {
    chart: { type: 'area', sparkline: { enabled: true } },
    stroke: { curve: 'smooth', width: 2 },
    colors: ['#fff']
  },
  chartSeries: [
    { data: [55, 58, 60, 63, 67, 70, 72, 75, 78, 80, 82, 83] }
  ]
});

/* 🌐 STATUS */

const apiStatus = ref(95);
const alerts = ref(23);

/* 📊 BOTTOM CHARTS */

const trafficSeries = ref([
  { name: 'Traffic', type: 'area', data: [12, 18, 25, 30, 28, 40, 55, 60, 70, 75, 80, 85] }
]);

const servicesSeries = ref([
  { name: 'Services', type: 'column', data: [5, 8, 12, 18, 22, 28, 32, 36, 40, 45, 50, 55] }
]);

/* 🔥 CENTRO KPI */

const centerSegments = ref([
  { value: 95, name: 'CPU', color: '#3b82f6', min: 0, max: 100 },
  { value: 82, name: 'RAM', color: '#a855f7', min: 0, max: 100 },
  { value: 73, name: 'DISK', color: '#f97316', min: 0, max: 100 },
  { value: 91, name: 'NET', color: '#22c55e', min: 0, max: 100 }
]);

</script>

<style scoped>

.dashboard-grid{
  height: 100%;
}

ion-row{
  overflow: hidden;
}

ion-col{
  max-height: 100%;
  --ion-grid-column-padding:10px;
}

/* 🧱 CARD */
.box{
  background: #1E1E1E;
  border-radius: 10px;

  height: 100%;
  min-height: 160px;

  display: flex;
  justify-content: center;
  align-items: stretch;

  overflow: hidden;
  color: white;
}

/* 📊 CHART CENTER */
.chart-box {
  width: 100%;
  height: 100%;
  padding: 12px;
}

/* 🔥 CENTRO MÁS GRANDE */
.big-chart {
  min-height: 380px;
  height: 100%;
}

/* FIX ECHARTS */
.chart-box :deep(div) {
  width: 100% !important;
  height: 100% !important;
}

/* DESKTOP */
@media (min-width: 992px){

  ion-grid{
    height: 100%;
  }

  .ion-row-1{
    height: 20%;
  }

  .ion-row-2{
    height: 45%;
  }

  .ion-row-3{
    height: 35%;
  }
}

</style>