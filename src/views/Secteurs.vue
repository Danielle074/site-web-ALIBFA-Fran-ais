<template>
  <div class="sectors-page">

    <!-- ========================================================= -->
    <!--  HERO – AVEC PHOTO IMPORTÉE                               -->
    <!-- ========================================================= -->
    <section
      class="relative text-white px-4 overflow-hidden min-h-[70vh] md:min-h-[80vh] flex items-center bg-primary/10"
    >
      <div class="absolute inset-0 w-full h-full">
        <img
          :src="heroImage"
          alt="Alibfa Solutions - Secteurs"
          class="w-full h-full object-cover object-center"
        />
      </div>

      <div class="absolute inset-0 bg-linear-to-t from-primary/40 via-primary/20 to-transparent"></div>
      <div class="absolute inset-0 bg-linear-to-b from-black/30 to-transparent"></div>

      <div class="absolute -top-20 -right-20 w-80 h-80 bg-secondary/5 rounded-full blur-3xl"></div>
      <div class="absolute -bottom-20 -left-20 w-80 h-80 bg-tertiary/5 rounded-full blur-3xl"></div>

      <div class="container mx-auto max-w-5xl relative z-10 py-12">
        <div class="text-center">
          <span class="inline-block px-4 py-1.5 rounded-full bg-secondary/40 text-white text-sm font-medium tracking-wider uppercase mt-8 backdrop-blur-sm border border-white/20">
            Notre expertise
          </span>
          <h1 class="text-4xl md:text-6xl lg:text-7xl font-bold leading-tight drop-shadow-lg">
            Secteurs <br class="hidden sm:block" />
            <span class="text-tertiary">d'intervention</span>
          </h1>
          <p class="mt-6 text-lg md:text-xl text-white/95 max-w-3xl mx-auto leading-relaxed drop-shadow-md">
            Nous accompagnons les organismes gouvernementaux, les organisations à but non lucratif
            et les institutions financières dans leurs enjeux de conformité et d'audit.
          </p>
          <div class="mt-8 flex flex-wrap justify-center gap-3">
            <span class="px-4 py-2 rounded-full bg-white/15 backdrop-blur-sm border border-white/20 text-sm drop-shadow-md">
              <i class="bx bx-check-circle mr-1 text-secondary"></i> 3 secteurs clés
            </span>
            <span class="px-4 py-2 rounded-full bg-white/15 backdrop-blur-sm border border-white/20 text-sm drop-shadow-md">
              <i class="bx bx-check-circle mr-1 text-secondary"></i> Expertise reconnue
            </span>
            <span class="px-4 py-2 rounded-full bg-white/15 backdrop-blur-sm border border-white/20 text-sm drop-shadow-md">
              <i class="bx bx-check-circle mr-1 text-secondary"></i> Approche sur mesure
            </span>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  PRÉSENTATION – Pourquoi ces secteurs ?                  -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-white">
      <div class="container mx-auto max-w-5xl text-center">
        <span class="inline-block px-4 py-1.5 rounded-full bg-primary/10 text-primary text-sm font-medium tracking-wider uppercase mb-4">
          Notre public
        </span>
        <h2 class="text-3xl md:text-5xl font-bold text-primary">
          Des organisations <span class="text-secondary">diversifiées</span>
        </h2>
        <p class="mt-4 text-lg text-gray-600 max-w-3xl mx-auto leading-relaxed">
          Alibfa Solutions intervient auprès de structures aux besoins spécifiques,
          en apportant des solutions adaptées à chaque secteur.
        </p>
        <div class="mt-8 grid grid-cols-1 sm:grid-cols-3 gap-6 max-w-4xl mx-auto">
          <div
            v-for="(sector, index) in sectorHighlights"
            :key="index"
            class="bg-primary/5 p-6 rounded-2xl border border-primary/10 hover:bg-primary/10 transition-all duration-300 hover:-translate-y-1"
          >
            <i :class="sector.icon" class="text-4xl text-secondary mb-3"></i>
            <h3 class="text-lg font-bold text-primary">{{ sector.title }}</h3>
            <p class="text-sm text-gray-600 mt-1">{{ sector.subtitle }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  SECTEURS DÉTAILLÉS                                      -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-senary">
      <div class="container mx-auto max-w-6xl">
        <div class="text-center mb-12">
          <span class="inline-block px-4 py-1.5 rounded-full bg-primary/10 text-primary text-sm font-medium tracking-wider uppercase mb-4">
            Domaines d'intervention
          </span>
          <h2 class="text-3xl md:text-5xl font-bold text-primary">
            Trois <span class="text-secondary">secteurs</span>, une expertise
          </h2>
          <p class="mt-4 text-lg text-gray-600 max-w-2xl mx-auto">
            Découvrez comment nous accompagnons chaque secteur avec des prestations ciblées.
          </p>
        </div>

        <div class="space-y-12">
          <div
            v-for="(sector, index) in sectors"
            :key="index"
            class="bg-white rounded-3xl shadow-lg overflow-hidden hover:shadow-2xl transition-all duration-500 hover:-translate-y-1"
          >
            <div class="grid md:grid-cols-5 gap-0">
              <!-- Bande colorée à gauche -->
              <div class="md:col-span-1 hidden md:block" :style="{ backgroundColor: sector.color }"></div>
              <!-- Contenu -->
              <div class="md:col-span-4 p-8 md:p-10">
                <div class="flex items-start gap-4">
                  <i :class="sector.icon" class="text-5xl" :style="{ color: sector.color }"></i>
                  <div class="flex-1">
                    <div class="flex flex-wrap items-center gap-3 mb-2">
                      <h3 class="text-2xl md:text-3xl font-bold text-primary">{{ sector.title }}</h3>
                      <span class="px-3 py-1 text-xs rounded-full" :style="{ backgroundColor: sector.color + '20', color: sector.color }">
                        {{ sector.badge }}
                      </span>
                    </div>
                    <p class="text-gray-700 leading-relaxed">{{ sector.description }}</p>
                    <div class="mt-4 grid sm:grid-cols-2 gap-3">
                      <div
                        v-for="(point, idx) in sector.points"
                        :key="idx"
                        class="flex items-start gap-2 text-sm text-gray-600"
                      >
                        <i class="bx bx-check-circle text-secondary text-base mt-0.5"></i>
                        <span>{{ point }}</span>
                      </div>
                    </div>
                    <div class="mt-4 p-3 bg-primary/5 rounded-xl border border-primary/10">
                      <p class="text-xs font-medium text-primary">
                        <i class="bx bx-bullseye text-secondary mr-1"></i>
                        {{ sector.objective }}
                      </p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  DISPONIBILITÉ & TYPES DE CONTRATS                       -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-white">
      <div class="container mx-auto max-w-6xl">
        <div class="grid md:grid-cols-2 gap-12">
          <!-- Disponibilité -->
          <div>
            <span class="inline-block px-4 py-1.5 rounded-full bg-secondary/10 text-secondary text-sm font-medium tracking-wider uppercase mb-4">
              Disponibilité
            </span>
            <h3 class="text-2xl font-bold text-primary mb-4">
              Où intervenons-nous ?
            </h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div class="bg-primary/5 p-6 rounded-2xl text-center hover:bg-primary/10 transition-all duration-300 border border-primary/10">
                <i class="bx bx-laptop text-4xl text-secondary"></i>
                <p class="text-lg font-semibold text-primary mt-2">À distance</p>
                <p class="text-sm text-gray-600">Remote</p>
              </div>
              <div class="bg-primary/5 p-6 rounded-2xl text-center hover:bg-primary/10 transition-all duration-300 border border-primary/10">
                <i class="bx bx-building text-4xl text-secondary"></i>
                <p class="text-lg font-semibold text-primary mt-2">Sur site</p>
                <p class="text-sm text-gray-600">On‑site</p>
              </div>
            </div>
            <p class="mt-4 text-sm text-gray-600 text-center">
              <i class="bx bx-map text-secondary mr-1"></i>
              Basés à Burtonsville, Maryland – Interventions nationales
            </p>
          </div>

          <!-- Types de contrats -->
          <div>
            <span class="inline-block px-4 py-1.5 rounded-full bg-primary/10 text-primary text-sm font-medium tracking-wider uppercase mb-4">
              Contrats
            </span>
            <h3 class="text-2xl font-bold text-primary mb-4">
              Types pris en charge
            </h3>
            <ul class="space-y-3">
              <li
                v-for="(contract, index) in contractTypes"
                :key="index"
                class="flex items-start gap-3 bg-senary p-4 rounded-xl hover:bg-primary/10 transition-all duration-300"
              >
                <i class="bx bx-check-circle text-secondary text-xl mt-0.5"></i>
                <span class="text-gray-700">{{ contract }}</span>
              </li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  POSITIONNEMENT PRINCIPAL                                -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-primary/5">
      <div class="container mx-auto max-w-4xl text-center">
        <span class="inline-block px-4 py-1.5 rounded-full bg-primary/10 text-primary text-sm font-medium tracking-wider uppercase mb-4">
          Notre positionnement
        </span>
        <h2 class="text-3xl md:text-5xl font-bold text-primary">
          Alibfa Solutions <span class="text-secondary">ne fournit pas du personnel</span>
        </h2>
        <p class="mt-4 text-lg text-gray-600 leading-relaxed max-w-3xl mx-auto">
          Nous apportons des <strong class="text-primary">solutions</strong> concrètes,
          orientées vers les résultats, pour rétablir la conformité et réduire les risques
          dans les délais convenus.
        </p>
        <div class="mt-8 flex flex-wrap justify-center gap-4">
          <div class="bg-white p-4 rounded-xl shadow-sm border border-primary/10 flex items-center gap-3">
            <i class="bx bx-target-lock text-2xl text-secondary"></i>
            <span class="text-sm font-medium text-gray-700">Périmètre défini</span>
          </div>
          <div class="bg-white p-4 rounded-xl shadow-sm border border-primary/10 flex items-center gap-3">
            <i class="bx bx-list-check text-2xl text-secondary"></i>
            <span class="text-sm font-medium text-gray-700">Livrables convenus</span>
          </div>
          <div class="bg-white p-4 rounded-xl shadow-sm border border-primary/10 flex items-center gap-3">
            <i class="bx bx-calendar text-2xl text-secondary"></i>
            <span class="text-sm font-medium text-gray-700">Calendrier précis</span>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  APPEL À L'ACTION                                        -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-primary text-white">
      <div class="container mx-auto max-w-4xl text-center">
        <h2 class="text-3xl md:text-5xl font-bold mb-4">
          Vous correspondez à <span class="text-tertiary">l'un de ces secteurs</span> ?
        </h2>
        <p class="text-lg text-white/70 max-w-2xl mx-auto mb-8">
          Discutons de vos besoins spécifiques et découvrons comment Alibfa Solutions
          peut vous accompagner vers la conformité et la performance.
        </p>
        <div class="flex flex-wrap justify-center gap-4">
          <router-link
            to="/contact"
            class="px-8 py-3 rounded-full bg-secondary hover:bg-secondary/80 text-white font-medium transition-all duration-300 shadow-lg hover:shadow-xl hover:scale-105"
          >
            Nous contacter
          </router-link>
          <router-link
            to="/services"
            class="px-8 py-3 rounded-full bg-white/10 backdrop-blur-sm hover:bg-white/20 text-white font-medium transition-all duration-300 border border-white/20 hover:border-white/40"
          >
            Voir nos services
          </router-link>
        </div>
      </div>
    </section>

  </div>
</template>

<script setup lang="ts">
// ==============================================================
// 1. IMPORT DE L'IMAGE DU HERO
// ==============================================================
import heroImage from '@/assets/images/illustration.jpg' // ← remplace par ton chemin

// ==============================================================
// 2. DONNÉES TYPÉES
// ==============================================================

interface SectorHighlight {
  icon: string
  title: string
  subtitle: string
}

const sectorHighlights: SectorHighlight[] = [
  {
    icon: 'bx bx-building',
    title: 'Gouvernement',
    subtitle: 'Organismes publics'
  },
  {
    icon: 'bx bx-heart',
    title: 'ONG / Associations',
    subtitle: 'Organisations à but non lucratif'
  },
  {
    icon: 'bx bx-coin-stack',
    title: 'Services financiers',
    subtitle: 'Institutions financières'
  }
]

interface Sector {
  icon: string
  title: string
  badge: string
  description: string
  points: string[]
  objective: string
  color: string
}

const sectors: Sector[] = [
  {
    icon: 'bx bx-building',
    title: 'Gouvernement',
    badge: 'Organismes publics',
    description: 'Accompagnement des entités gouvernementales dans le respect des exigences réglementaires, l\'optimisation des processus d\'audit et la gestion des risques institutionnels.',
    points: [
      'Conformité réglementaire',
      'Audit de performance',
      'Gestion des subventions',
      'Rapports financiers'
    ],
    objective: 'Renforcer la transparence et l\'efficacité des services publics.',
    color: '#292D6C'
  },
  {
    icon: 'bx bx-heart',
    title: 'ONG & Associations',
    badge: 'Organisations à but non lucratif',
    description: 'Soutien aux structures associatives pour une gestion financière rigoureuse, une conformité aux obligations légales et une préparation sereine aux audits.',
    points: [
      'Contrôle interne',
      'Suivi des fonds',
      'Préparation aux audits',
      'Gestion des risques'
    ],
    objective: 'Assurer la pérennité et la crédibilité des missions sociales.',
    color: '#47B06E'
  },
  {
    icon: 'bx bx-coin-stack',
    title: 'Services financiers',
    badge: 'Institutions financières',
    description: 'Expertise pour les banques, assurances et autres acteurs financiers face aux enjeux de conformité, de lutte contre la fraude et de gestion des risques.',
    points: [
      'Conformité financière',
      'Audit interne',
      'Gestion des risques',
      'Contrôle des processus'
    ],
    objective: 'Renforcer la confiance et la performance financière.',
    color: '#7B7FA1'
  }
]

const contractTypes: string[] = [
  'Marchés en dessous du seuil de micro-achat',
  'Contrats selon les procédures d\'acquisition simplifiées',
  'Contrats de gré à gré ou à concurrence limitée',
  'Bons de commande (Task Orders) et accords-cadres (BPA)'
]
</script>

<style scoped>
/* ============================================================
   ANIMATIONS
   ============================================================ */

@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.sectors-page section {
  animation: fade-in-up 0.8s ease-out forwards;
}

/* ============================================================
   RESPONSIVE
   ============================================================ */
@media (max-width: 640px) {
  .sectors-page .hero-title {
    font-size: 2rem;
  }
}
</style>
