<template>
  <ion-page>

    <!-- HEADER -->
    <ion-header :translucent="true">

      <ion-toolbar>

        <ion-buttons slot="start">
          <ion-menu-button color="primary"></ion-menu-button>
        </ion-buttons>

        <ion-title>🎯 KPIs</ion-title>

      </ion-toolbar>

    </ion-header>

    <!-- CONTENT -->
    <ion-content :fullscreen="true" class="ion-padding">

      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">🎯 KPIs</ion-title>
        </ion-toolbar>
      </ion-header>

      <!-- 🚀 KPIs NEGOCIO -->
      <h1 class="section-title">🚀 KPIs de Negocio</h1>

      <ion-accordion-group expand="inset" :multiple="true">

        <ion-accordion
          v-for="item in smartGoals"
          :key="item.id"
          :value="item.id.toString()"
        >

          <ion-item slot="header">
            <ion-label>
              {{ item.id }}. {{ item.title }}
            </ion-label>
          </ion-item>

          <div class="accordion-content" slot="content">

            <p class="description">
              {{ item.description }}
            </p>

            <ion-list :inset="true">

              <ion-item
                v-for="(element, index) in item.smart"
                :key="index"
              >
                <ion-label>
                  <b>{{ element.letter }}</b> → {{ element.content }}
                </ion-label>
              </ion-item>

            </ion-list>

          </div>

        </ion-accordion>

      </ion-accordion-group>

      <br>

      <!-- 📈 KPIs TÉCNICOS -->
      <h1 class="section-title">📈 KPIs Técnicos</h1>

      <ion-accordion-group expand="inset" :multiple="true">

        <ion-accordion
          v-for="item in technicalGoals"
          :key="item.id"
          :value="item.id.toString()"
        >

          <ion-item slot="header">
            <ion-label>
              {{ item.id }}. {{ item.title }}
            </ion-label>
          </ion-item>

          <div class="accordion-content" slot="content">

            <p class="description">
              {{ item.description }}
            </p>

            <ion-list :inset="true">

              <ion-item
                v-for="(element, index) in item.smart"
                :key="index"
              >
                <ion-label>
                  <b>{{ element.letter }}</b> → {{ element.content }}
                </ion-label>
              </ion-item>

            </ion-list>

          </div>

        </ion-accordion>

      </ion-accordion-group>

    </ion-content>

  </ion-page>
</template>

<script setup lang="ts">

import {
  IonAccordion,
  IonAccordionGroup,
  IonButtons,
  IonContent,
  IonHeader,
  IonItem,
  IonLabel,
  IonList,
  IonMenuButton,
  IonPage,
  IonTitle,
  IonToolbar
} from '@ionic/vue';

import { ref } from 'vue';

/* =======================================================
   TYPES
======================================================= */

interface SmartElement {
  letter: string;
  content: string;
}

interface SmartGoal {
  id: number;
  title: string;
  description: string;
  smart: SmartElement[];
}

/* =======================================================
   🚀 KPIs NEGOCIO (MEJORADOS)
======================================================= */

const smartGoals = ref<SmartGoal[]>([
  {
    id: 1,
    title: "Incrementar tráfico orgánico",
    description:
      "Aumentar el tráfico orgánico del sitio web mediante SEO técnico, contenido optimizado y estrategia de keywords durante los próximos 90 días.",

    smart: [
      { letter: "S", content: "Incrementar tráfico orgánico cualificado" },
      { letter: "M", content: "+60% visitas desde búsqueda orgánica" },
      { letter: "A", content: "SEO técnico + contenido semanal optimizado" },
      { letter: "R", content: "Reducir dependencia de publicidad pagada" },
      { letter: "T", content: "90 días" }
    ]
  },

  {
    id: 2,
    title: "Mejorar tasa de conversión",
    description:
      "Optimizar el funnel de conversión para aumentar el porcentaje de usuarios que completan una compra o registro.",

    smart: [
      { letter: "S", content: "Optimizar conversión web y checkout" },
      { letter: "M", content: "+25% tasa de conversión" },
      { letter: "A", content: "A/B testing + mejoras UX/UI" },
      { letter: "R", content: "Incrementar ingresos sin más tráfico" },
      { letter: "T", content: "60 días" }
    ]
  },

  {
    id: 3,
    title: "Reducir churn de clientes",
    description:
      "Disminuir la tasa de cancelación de clientes mejorando onboarding, soporte y valor del producto.",

    smart: [
      { letter: "S", content: "Reducir churn mensual" },
      { letter: "M", content: "-30% tasa de cancelación" },
      { letter: "A", content: "Onboarding guiado + soporte proactivo" },
      { letter: "R", content: "Mejorar retención de ingresos recurrentes" },
      { letter: "T", content: "120 días" }
    ]
  }
]);

/* =======================================================
   📈 KPIs TÉCNICOS (MEJORADOS)
======================================================= */

const technicalGoals = ref<SmartGoal[]>([
  {
    id: 1,
    title: "Reducir latencia API",
    description:
      "Optimizar rendimiento backend reduciendo el tiempo medio de respuesta en endpoints críticos.",

    smart: [
      { letter: "S", content: "Reducir latencia backend" },
      { letter: "M", content: "<120ms promedio" },
      { letter: "A", content: "Caching + optimización consultas DB" },
      { letter: "R", content: "Mejor experiencia de usuario" },
      { letter: "T", content: "45 días" }
    ]
  },

  {
    id: 2,
    title: "Aumentar disponibilidad del sistema",
    description:
      "Garantizar alta disponibilidad del sistema mediante arquitectura resiliente y monitoreo continuo.",

    smart: [
      { letter: "S", content: "Mejorar uptime global" },
      { letter: "M", content: "99.95% disponibilidad" },
      { letter: "A", content: "Load balancing + failover automático" },
      { letter: "R", content: "Minimizar caídas de servicio" },
      { letter: "T", content: "6 meses" }
    ]
  },

  {
    id: 3,
    title: "Reducir errores en producción",
    description:
      "Disminuir bugs críticos en producción mediante automatización de pruebas y observabilidad.",

    smart: [
      { letter: "S", content: "Reducir errores críticos" },
      { letter: "M", content: "-50% incidencias" },
      { letter: "A", content: "CI/CD + tests automatizados" },
      { letter: "R", content: "Mayor estabilidad del sistema" },
      { letter: "T", content: "90 días" }
    ]
  }
]);

</script>

<style scoped>

.section-title{
  font-size: 28px;
  font-weight: bold;
  margin-top: 20px;
  margin-bottom: 15px;
}

.accordion-content{
  padding: 20px;
  background: #111827;
  border-radius: 0 0 12px 12px;
}

.description{
  margin-bottom: 15px;
  line-height: 1.6;
}

ion-item{
  border-radius: 10px;
}

ion-accordion.accordion-expanding ion-item[slot='header'],
ion-accordion.accordion-expanded ion-item[slot='header'] {
  --background: rgba(var(--ion-color-primary-rgb), 0.14);
  --color: var(--ion-color-primary);
}

ion-accordion.accordion-collapsed ion-item[slot='header'] {
  --background: var(--ion-color-light);
  --color: var(--ion-color-dark);
}

</style>