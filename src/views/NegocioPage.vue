<template>
  <ion-page>

    <!-- HEADER -->
    <ion-header :translucent="true">
      <ion-toolbar>

        <ion-buttons slot="start">
          <ion-menu-button color="primary"></ion-menu-button>
        </ion-buttons>

        <ion-title>🚀 Negocio</ion-title>

      </ion-toolbar>
    </ion-header>

    <!-- CONTENT -->
    <ion-content :fullscreen="true" class="ion-padding">

      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">🚀 Negocio</ion-title>
        </ion-toolbar>
      </ion-header>

      <!-- GRID PRINCIPAL -->
      <ion-grid class="dashboard-grid">

        <!-- 🟢 FILA 1 -->
        <ion-row class="ion-row-1">

          <ion-col size="6" size-lg="3">
            <div class="box">
              <SparkLine v-bind="sparkData1" />
            </div>
          </ion-col>

          <ion-col size="6" size-lg="3">
            <div class="box">
              <SparkLine v-bind="sparkData2" />
            </div>
          </ion-col>

          <ion-col size="6" size-lg="3">
            <div class="box">
              <SparkLine v-bind="sparkData3" />
            </div>
          </ion-col>

          <ion-col size="6" size-lg="3">
            <div class="box">
              <SparkLine v-bind="sparkData4" />
            </div>
          </ion-col>

        </ion-row>

        <!-- 🔵 FILA 2 -->
        <ion-row class="ion-row-2">

          <ion-col size="12" size-lg="9">
            <div class="box">
              <ApexMixedChart :series="dataMixedChartSeries" />
            </div>
          </ion-col>

          <ion-col size="12" size-lg="3">
            <div class="box">
              <EchartsGauge
                :value="dataGauge"
                title="DESCARGAS"
              />
            </div>
          </ion-col>

        </ion-row>

        <!-- 🟠 FILA 3 -->
        <ion-row class="ion-row-3">

          <ion-col size="12" size-lg="6">
            <div class="box">
              <ApexMixedChart :series="dataMixedChartSeries" />
            </div>
          </ion-col>

          <ion-col size="12" size-lg="6">
            <div class="box">
              <EchartsMap
                :data="dataDownloadsEU"
                title="Descargas UE"
                subtitle="KPI: 8 Países > 1K"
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

import {
  navigateOutline,
  cashOutline,
  peopleOutline,
  cartOutline
} from 'ionicons/icons';

/* COMPONENTES */

import EchartsMap from '@/components/EchartsMap.vue';

import SparkLine from '@/components/SparkLine.vue';

import ApexMixedChart from '@/components/ApexMixedChart.vue';

import EchartsGauge from '@/components/EchartsGauge.vue';

const sparkData1 = ref({
  title: "CLICKS",
  value: "1234",
  bgColor: "gradient-blue",
  textColor: "white",
  iconName: navigateOutline,
  chartOptions: {
    chart: {
      id: 'clicks',
      type: 'area',
      sparkline: { enabled: true }
    },
    stroke: { curve: 'smooth', width: 3 },
    colors: ['#fff'],
    tooltip: { theme: 'dark' }
  },
  chartSeries: [
    { data: [10, 22, 18, 30, 25, 40, 38, 50, 45, 60, 55, 70, 65, 80] }
  ]
});

const sparkData2 = ref({
  ...sparkData1.value,
  title: "VENTAS",
  value: "$8.4K",
  bgColor: "gradient-green",
  iconName: cashOutline,
  chartSeries: [
    { data: [200, 250, 300, 280, 350, 400, 380, 420, 460, 500, 550, 600, 580, 650] }
  ]
});

const sparkData3 = ref({
  ...sparkData1.value,
  title: "USUARIOS",
  value: "932",
  bgColor: "gradient-purple",
  iconName: peopleOutline,
  chartSeries: [
    { data: [400, 420, 450, 470, 500, 530, 600, 650, 700, 750, 800, 850, 900, 932] }
  ]
});

const sparkData4 = ref({
  ...sparkData1.value,
  title: "PEDIDOS",
  value: "312",
  bgColor: "gradient-orange",
  iconName: cartOutline,
  chartSeries: [
    { data: [50, 60, 55, 70, 80, 90, 85, 100, 120, 140, 160, 180, 200, 220] }
  ]
});

/* 📈 MIXED CHART */

const dataMixedChartSeries = ref([
  {
    name: 'Column',
    type: 'column',
    data: [12, 25, 18, 30, 22, 40, 35, 50, 45, 60, 55, 70]
  },
  {
    name: 'Area',
    type: 'area',
    data: [20, 35, 28, 45, 38, 55, 48, 65, 60, 75, 70, 85]
  },
  {
    name: 'Line',
    type: 'line',
    data: [15, 30, 25, 40, 35, 50, 45, 60, 55, 70, 65, 80]
  }
]);

/* 🌡️ GAUGE */

const dataGauge = ref(84);

/* 🌍 MAPA */

const dataDownloadsEU = ref([
  { name: "Germany", value: 22000 },
  { name: "France", value: 18000 },
  { name: "Spain", value: 24000 },
  { name: "Italy", value: 15000 },
  { name: "Netherlands", value: 12000 },
  { name: "Poland", value: 11000 },
  { name: "Portugal", value: 6000 },
  { name: "Belgium", value: 9000 },
  { name: "Sweden", value: 8000 },
  { name: "Finland", value: 5000 }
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
  --ion-grid-column-padding: 10px;
}

.box{
  background: #1E1E1E;

  border-radius: 10px;

  height: 100%;
  max-height: 100%;

  min-height: 120px;

  overflow: hidden;

  display: flex;
  flex-direction: column;

  justify-content: center;
  align-items: center;
}

/* DESKTOP */

@media (min-width: 992px){

  ion-grid{
    height: 100%;
  }

  .ion-row-1{
    height: 20%;
    max-height: 20%;
  }

  .ion-row-2{
    height: 40%;
    max-height: 40%;
  }

  .ion-row-3{
    height: 40%;
    max-height: 40%;
  }

}

</style>