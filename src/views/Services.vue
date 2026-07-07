<template>
  <div class="services-page">

    <!-- ========================================================= -->
    <!--  HERO – IMAGE VISIBLE, OVERLAY LÉGER                     -->
    <!-- ========================================================= -->
    <section
      class="relative text-white px-4 overflow-hidden min-h-[70vh] md:min-h-[80vh] flex items-center bg-primary/10"
    >
      <!-- Conteneur de l'image -->
      <div class="absolute inset-0 w-full h-full">
        <img
          :src="heroImage"
          alt="Alibfa Solutions - Services"
          class="w-full h-full object-cover object-center"
        />
      </div>

      <!-- Overlay très léger pour la lisibilité -->
      <div class="absolute inset-0 bg-linear-to-t from-primary/40 via-primary/20 to-transparent"></div>
      <div class="absolute inset-0 bg-linear-to-b from-black/50 to-transparent"></div>

      <!-- Cercles décoratifs (très discrets) -->
      <div class="absolute -top-20 -right-20 w-80 h-80 bg-secondary/5 rounded-full blur-3xl"></div>
      <div class="absolute -bottom-20 -left-20 w-80 h-80 bg-tertiary/5 rounded-full blur-3xl"></div>

      <div class="container mx-auto max-w-5xl relative z-10 py-12">
        <div class="text-center">
          <span class="inline-block px-4 py-1.5 rounded-full bg-secondary/40 text-white text-sm font-medium tracking-wider uppercase mt-8 backdrop-blur-sm border border-white/20">
            Nos services
          </span>
          <h1 class="text-4xl md:text-6xl lg:text-7xl font-bold leading-tight drop-shadow-lg">
            Des solutions <br class="hidden sm:block" />
            <span class="text-tertiary">sur‑mesure</span>
          </h1>
          <p class="mt-6 text-lg md:text-xl text-white/95 max-w-3xl mx-auto leading-relaxed drop-shadow-md">
            Alibfa Solutions propose des prestations d'audit, de conformité et de conseil
            pour rétablir la confiance et optimiser vos processus.
          </p>
          <div class="mt-8 flex flex-wrap justify-center gap-3">
            <span class="px-4 py-2 rounded-full bg-white/15 backdrop-blur-sm border border-white/20 text-sm drop-shadow-md">
              <i class="bx bx-check-circle mr-1 text-secondary"></i> 10+ ans d'expertise
            </span>
            <span class="px-4 py-2 rounded-full bg-white/15 backdrop-blur-sm border border-white/20 text-sm drop-shadow-md">
              <i class="bx bx-check-circle mr-1 text-secondary"></i> Approche résultats
            </span>
            <span class="px-4 py-2 rounded-full bg-white/15 backdrop-blur-sm border border-white/20 text-sm drop-shadow-md">
              <i class="bx bx-check-circle mr-1 text-secondary"></i> Accompagnement complet
            </span>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  PRÉSENTATION GÉNÉRALE                                   -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-white">
      <div class="container mx-auto max-w-5xl text-center">
        <span class="inline-block px-4 py-1.5 rounded-full bg-primary/10 text-primary text-sm font-medium tracking-wider uppercase mb-4">
          Notre offre
        </span>
        <h2 class="text-3xl md:text-5xl font-bold text-primary">
          Des services ciblés pour <span class="text-secondary">vos enjeux</span>
        </h2>
        <p class="mt-4 text-lg text-gray-600 max-w-3xl mx-auto leading-relaxed">
          Alibfa Solutions fournit des services de supervision financière, d'audit et de conseil
          aux organismes gouvernementaux, aux organisations à but non lucratif et aux institutions
          financières.
        </p>
        <div class="mt-8 grid grid-cols-1 sm:grid-cols-3 gap-4 max-w-3xl mx-auto">
          <div class="bg-primary/5 p-4 rounded-xl border border-primary/10">
            <i class="bx bx-building text-3xl text-secondary"></i>
            <p class="text-sm font-medium text-primary mt-1">Gouvernement</p>
          </div>
          <div class="bg-primary/5 p-4 rounded-xl border border-primary/10">
            <i class="bx bx-heart text-3xl text-secondary"></i>
            <p class="text-sm font-medium text-primary mt-1">ONG / Associations</p>
          </div>
          <div class="bg-primary/5 p-4 rounded-xl border border-primary/10">
            <i class="bx bx-coin-stack text-3xl text-secondary"></i>
            <p class="text-sm font-medium text-primary mt-1">Services financiers</p>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  4 DOMAINES DE SERVICES – VERSION AVEC IMAGES & MODAL    -->
    <!-- ========================================================= -->
    <section class="py-24 px-6 md:px-12 relative overflow-hidden" style="background: linear-gradient(135deg, var(--color-senary) 0%, var(--color-quinary) 100%);">
      <!-- Effets décoratifs -->
      <div class="absolute top-0 right-0 w-96 h-96 rounded-full opacity-5" style="background-color: var(--color-primary);"></div>
      <div class="absolute bottom-0 left-0 w-80 h-80 rounded-full opacity-5" style="background-color: var(--color-primary);"></div>

      <div class="max-w-7xl mx-auto text-center relative z-10">
        <div class="mb-12">
          <span class="inline-block px-4 py-1 rounded-full text-xs font-semibold tracking-wider mb-4" style="background-color: rgba(41, 45, 108, 0.1); color: var(--color-primary);">
            Nos domaines d'expertise
          </span>
          <h2 class="text-4xl md:text-5xl font-extrabold mb-4" style="color: var(--color-primary);">
            Principaux <span style="color: var(--color-secondary);">domaines de services</span>
          </h2>
          <div class="w-20 h-1 mx-auto rounded-full" style="background-color: var(--color-primary);"></div>
          <p class="text-gray-600 mt-6 max-w-2xl mx-auto">
            Des prestations sur mesure pour rétablir la conformité et réduire les risques.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-4 gap-6">
          <!-- Carte service -->
          <div v-for="(card, index) in serviceCards" :key="index" class="group cursor-pointer" @click="openServiceCard(card)">
            <div class="relative h-80 rounded-2xl overflow-hidden shadow-lg hover:shadow-2xl transition-all duration-500 group-hover:-translate-y-3">
              <!-- Image -->
              <img :src="card.img" class="absolute inset-0 w-full h-full object-cover transition duration-700 group-hover:scale-110" />
              <!-- Overlay avec dégradé -->
              <div class="absolute inset-0" style="background: linear-gradient(to top, var(--color-primary) 0%, transparent 50%);"></div>
              <!-- Contenu -->
              <div class="absolute bottom-0 left-0 right-0 p-6 text-left z-10">
                <div class="text-4xl font-bold text-white/30 mb-2">{{ String(index + 1).padStart(2, '0') }}</div>
                <h3 class="text-2xl font-bold text-white mb-2 drop-shadow-lg">{{ card.title }}</h3>
                <div class="w-12 h-0.5 rounded-full mb-3" style="background-color: var(--color-secondary);"></div>
                <p class="text-white/80 text-sm">{{ card.shortDescription }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Modal Service -->
      <transition name="fade">
        <div v-if="selectedService" class="fixed inset-0 bg-black/10 bg-opacity-60 flex items-center justify-center z-50 p-4" @click.self="selectedService = null">
          <div class="bg-white rounded-2xl shadow-2xl max-w-2xl w-full overflow-hidden relative animate-scaleIn">
            <div class="relative h-48 overflow-hidden">
              <img :src="selectedService.img" class="w-full h-full object-cover" />
              <div class="absolute inset-0" style="background: linear-gradient(135deg, var(--color-primary) 0%, transparent 100%);"></div>
              <button @click="selectedService = null" class="absolute top-4 right-4 bg-white/20 backdrop-blur-sm text-white w-10 h-10 rounded-full flex items-center justify-center hover:bg-white/30 transition text-xl">
                ✕
              </button>
            </div>
            <div class="p-8">
              <h3 class="text-3xl font-bold mb-4" style="color: var(--color-primary);">{{ selectedService.title }}</h3>
              <p class="text-gray-600 mb-6">{{ selectedService.fullDescription }}</p>
              <ul class="space-y-3">
                <li v-for="(detail, i) in selectedService.details" :key="i" class="flex items-start gap-3">
                  <svg class="w-5 h-5 mt-0.5 flex-shrink-0" style="color: var(--color-secondary);" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
                  </svg>
                  <span class="text-gray-700">{{ detail }}</span>
                </li>
              </ul>
              <!-- Affichage de l'objectif -->
              <div class="mt-6 p-4 bg-primary/5 rounded-xl border border-primary/10">
                <p class="text-sm font-medium text-primary">
                  <i class="bx bx-bullseye text-secondary mr-1"></i>
                  Objectif : {{ selectedService.objective }}
                </p>
              </div>
            </div>
          </div>
        </div>
      </transition>
    </section>

    <!-- ========================================================= -->
    <!--  POINTS FORTS OPÉRATIONNELS                              -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-white">
      <div class="container mx-auto max-w-6xl">
        <div class="text-center mb-12">
          <span class="inline-block px-4 py-1.5 rounded-full bg-secondary/10 text-secondary text-sm font-medium tracking-wider uppercase mb-4">
            Pourquoi Alibfa
          </span>
          <h2 class="text-3xl md:text-5xl font-bold text-primary">
            Des résultats <span class="text-secondary">avant tout</span>
          </h2>
          <p class="mt-4 text-lg text-gray-600 max-w-2xl mx-auto">
            Notre approche est guidée par des principes solides qui font la différence.
          </p>
        </div>

        <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
          <div
            v-for="(point, index) in operationalPoints"
            :key="index"
            class="bg-primary/5 p-6 rounded-2xl hover:bg-primary/10 transition-all duration-300 hover:-translate-y-1 border border-primary/5"
          >
            <i class="bx bx-check-circle text-secondary text-2xl mb-3"></i>
            <p class="text-gray-700 leading-relaxed">{{ point }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  FONCTIONNEMENT & TYPES DE CONTRATS                     -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-senary">
      <div class="container mx-auto max-w-6xl">
        <div class="grid lg:grid-cols-2 gap-12">
          <div>
            <span class="inline-block px-4 py-1.5 rounded-full bg-primary/10 text-primary text-sm font-medium tracking-wider uppercase mb-4">
              Fonctionnement
            </span>
            <h3 class="text-2xl font-bold text-primary mb-4">
              Types de contrats pris en charge
            </h3>
            <ul class="space-y-3">
              <li
                v-for="(contract, index) in contractTypes"
                :key="index"
                class="flex items-start gap-3 bg-white p-4 rounded-xl shadow-sm hover:shadow-md transition-all duration-300"
              >
                <i class="bx bx-check-circle text-secondary text-xl mt-0.5"></i>
                <span class="text-gray-700">{{ contract }}</span>
              </li>
            </ul>
          </div>
          <div>
            <span class="inline-block px-4 py-1.5 rounded-full bg-primary/10 text-primary text-sm font-medium tracking-wider uppercase mb-4">
              Processus
            </span>
            <h3 class="text-2xl font-bold text-primary mb-4">
              Chaque mission débute par :
            </h3>
            <div class="flex flex-col gap-3">
              <div
                v-for="(step, index) in missionSteps"
                :key="index"
                class="flex items-center gap-4 bg-white p-4 rounded-xl shadow-sm hover:shadow-md transition-all duration-300"
              >
                <span class="w-8 h-8 rounded-full bg-secondary/20 flex items-center justify-center text-secondary font-bold shrink-0">
                  {{ index + 1 }}
                </span>
                <span class="text-gray-700 font-medium">{{ step }}</span>
              </div>
            </div>
            <div class="mt-6 p-4 bg-primary/10 rounded-xl border border-primary/20 text-center">
              <p class="text-sm text-primary font-medium">
                <i class="bx bx-time-five mr-1"></i> Délais convenus et livrables clairs
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  CODES NAICS                                             -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-white">
      <div class="container mx-auto max-w-6xl">
        <div class="text-center mb-12">
          <span class="inline-block px-4 py-1.5 rounded-full bg-primary/10 text-primary text-sm font-medium tracking-wider uppercase mb-4">
            Classification
          </span>
          <h2 class="text-3xl md:text-5xl font-bold text-primary">
            Codes <span class="text-secondary">NAICS</span>
          </h2>
          <p class="mt-4 text-lg text-gray-600 max-w-2xl mx-auto">
            Notre activité est référencée sous les codes suivants.
          </p>
        </div>

        <div class="grid sm:grid-cols-2 gap-4 max-w-4xl mx-auto">
          <div
            v-for="(code, index) in naicsCodes"
            :key="index"
            class="bg-primary/5 p-5 rounded-2xl hover:bg-primary/10 transition-all duration-300 hover:-translate-y-1 border-l-4"
            :style="{ borderLeftColor: code.color }"
          >
            <div class="font-mono text-lg font-bold text-primary">{{ code.code }}</div>
            <div class="text-sm text-gray-600">{{ code.label }}</div>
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
          Prêt à <span class="text-tertiary">optimiser</span> vos processus ?
        </h2>
        <p class="text-lg text-white/70 max-w-2xl mx-auto mb-8">
          Contactez-nous dès aujourd'hui pour échanger sur vos besoins et découvrir
          comment Alibfa Solutions peut vous accompagner.
        </p>
        <div class="flex flex-wrap justify-center gap-4">
          <router-link
            to="/contact"
            class="px-8 py-3 rounded-full bg-secondary hover:bg-secondary/80 text-white font-medium transition-all duration-300 shadow-lg hover:shadow-xl hover:scale-105"
          >
            Demander une consultation
          </router-link>
          <router-link
            to="/about"
            class="px-8 py-3 rounded-full bg-white/10 backdrop-blur-sm hover:bg-white/20 text-white font-medium transition-all duration-300 border border-white/20 hover:border-white/40"
          >
            En savoir plus
          </router-link>
        </div>
      </div>
    </section>

  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

// ==============================================================
// 1. IMPORT DE L'IMAGE DU HERO
// ==============================================================
import heroImage from '@/assets/images/decouverte.jpg' // ← remplace par ton chemin

// ==============================================================
// 2. IMPORT DES IMAGES POUR LES SERVICES
//    (tu peux remplacer par tes propres fichiers)
// ==============================================================
import service1Img from '@/assets/images/header1.jpg'
import service2Img from '@/assets/images/header2.jpg'
import service3Img from '@/assets/images/header3.jpg'
import service4Img from '@/assets/images/illustration.jpg'

// ==============================================================
// 3. DONNÉES TYPÉES
// ==============================================================

// Interface pour les cartes de services (version avec images)
interface ServiceCard {
  img: string
  title: string
  shortDescription: string
  fullDescription: string
  details: string[]
  objective: string
}

// Données des 4 services avec images
const serviceCards = ref<ServiceCard[]>([
  {
    img: service1Img,
    title: 'Audit interne & revue financière',
    shortDescription: 'Planification complète, tests des transactions, identification des faiblesses et rapports concrets.',
    fullDescription: 'Nous réalisons des audits internes complets, en examinant vos processus financiers et opérationnels. Nous identifions les lacunes, proposons des corrections et vous aidons à mettre en place des contrôles robustes.',
    details: [
      'Planification complète des audits internes',
      'Examen des documents financiers et tests',
      'Identification des faiblesses de contrôle',
      'Rapports avec recommandations concrètes'
    ],
    objective: 'Identifier ce qui fonctionne et corriger ce qui ne fonctionne pas.'
  },
  {
    img: service2Img,
    title: 'Suivi de la conformité & évaluation des contrôles',
    shortDescription: 'Cartographie des exigences, évaluation des politiques et procédures, tests de rapprochement.',
    fullDescription: 'Nous vous aidons à naviguer dans le labyrinthe des exigences réglementaires. Nous cartographions les obligations, évaluons l\'efficacité de vos contrôles internes et renforçons votre dispositif de conformité.',
    details: [
      'Cartographie des exigences réglementaires',
      'Évaluation des politiques et procédures',
      'Vérification des dossiers de programmes',
      'Tests de rapprochement des paiements'
    ],
    objective: 'Renforcer la conformité avant l\'arrivée des auditeurs.'
  },
  {
    img: service3Img,
    title: 'Préparation aux audits & préparation organisationnelle',
    shortDescription: 'Évaluation de l\'état de préparation, organisation des pièces justificatives et formation.',
    fullDescription: 'Nous vous préparons à affronter les audits externes avec sérénité. Nous évaluons votre état de préparation, organisons vos dossiers justificatifs et formons vos équipes aux bonnes pratiques.',
    details: [
      'Évaluation de l\'état de préparation',
      'Organisation et vérification des pièces',
      'Formation et accompagnement du personnel',
      'Présentation à la direction'
    ],
    objective: 'Aborder chaque audit avec confiance et sérénité.'
  },
  {
    img: service4Img,
    title: 'Gestion des risques & conseil stratégique',
    shortDescription: 'Identification et hiérarchisation des risques, plans de remédiation et rédaction de politiques.',
    fullDescription: 'Nous transformons la gestion des risques en un véritable levier de performance. Nous identifions les risques clés, élaborons des plans d\'action et rédigeons des politiques internes adaptées à votre organisation.',
    details: [
      'Identification des risques organisationnels',
      'Analyse de l\'exposition financière',
      'Élaboration de plans de remédiation',
      'Rédaction de politiques internes'
    ],
    objective: 'Transformer la gestion des risques en véritable levier de performance.'
  }
])

// Service sélectionné pour le modal
const selectedService = ref<ServiceCard | null>(null)

// Fonction d'ouverture du modal
const openServiceCard = (card: ServiceCard) => {
  selectedService.value = card
}

// ==============================================================
// 4. AUTRES DONNÉES (inchangées)
// ==============================================================

const operationalPoints: string[] = [
  'Évaluations indépendantes et objectives.',
  'Approche basée sur les résultats.',
  'Analyse documentaire assistée par les technologies.',
  'Rapports clairs et adaptés au public concerné.',
  'Exécution des projets rapide, efficace et réactive.'
]

const contractTypes: string[] = [
  'Marchés en dessous du seuil de micro-achat',
  'Contrats selon les procédures d\'acquisition simplifiées',
  'Contrats de gré à gré ou à concurrence limitée',
  'Bons de commande (Task Orders) et accords-cadres (BPA)'
]

const missionSteps: string[] = [
  'Un périmètre clairement défini',
  'Des livrables convenus',
  'Un calendrier d\'exécution précis'
]

interface NaicsCode {
  code: string
  label: string
  color: string
}

const naicsCodes: NaicsCode[] = [
  { code: '541611', label: 'Conseil en gestion administrative et management', color: '#47B06E' },
  { code: '541618', label: 'Autres services de conseil en gestion', color: '#292D6C' },
  { code: '561990', label: 'Autres services de soutien', color: '#7B7FA1' },
  { code: '518210', label: 'Services de traitement des données', color: '#ABD9BC' }
]
</script>

<style scoped>
/* ============================================================
   ANIMATIONS DE LA PAGE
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

.services-page section {
  animation: fade-in-up 0.8s ease-out forwards;
}

/* ============================================================
   TRANSITIONS POUR LE MODAL
   ============================================================ */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

.animate-scaleIn {
  animation: scaleIn 0.3s ease forwards;
}
@keyframes scaleIn {
  from {
    opacity: 0;
    transform: scale(0.9);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

/* ============================================================
   RESPONSIVE
   ============================================================ */
@media (max-width: 640px) {
  .services-page .hero-title {
    font-size: 2rem;
  }
}
</style>
