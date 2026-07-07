<template>
  <div class="home-page">

    <!-- ========================================================= -->
    <!--  HERO CARROUSEL – 3 images qui défilent automatiquement   -->
    <!-- ========================================================= -->
    <section class="relative h-[70vh] md:h-[80vh] lg:h-[90vh] overflow-hidden">
      <!-- Images du carrousel -->
      <div
        v-for="(slide, index) in slides"
        :key="index"
        class="absolute inset-0 w-full h-full transition-all duration-1000 ease-in-out"
        :class="[
          currentSlide === index ? 'opacity-100 scale-100' : 'opacity-0 scale-105',
        ]"
      >
        <img
          :src="slide.image"
          :alt="slide.title"
          class="w-full h-full object-cover"
        />
        <!-- Overlay sombre avec dégradé -->
        <div class="absolute inset-0 bg-linear-to-t from-primary/90 via-primary/40 to-transparent"></div>

        <!-- Contenu overlay -->
        <div class="absolute inset-0 flex items-center justify-center px-4 sm:px-6 lg:px-8">
          <div class="text-center text-white max-w-4xl mx-auto">
            <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-secondary/30 backdrop-blur-sm border border-white/20 text-sm font-medium tracking-wider uppercase mb-4 animate-fade-in-down">
              <i :class="slide.badgeIcon" class="text-base"></i>
              {{ slide.badge }}
            </div>
            <h1 class="text-3xl sm:text-5xl lg:text-7xl font-bold leading-tight animate-fade-in-down animation-delay-200">
              {{ slide.title }}
            </h1>
            <p class="mt-4 text-base sm:text-xl lg:text-2xl text-white/80 animate-fade-in-down animation-delay-400">
              {{ slide.description }}
            </p>
            <div class="mt-8 flex flex-wrap justify-center gap-4 animate-fade-in-down animation-delay-600">
              <router-link
                to="/services"
                class="px-6 py-3 rounded-full bg-secondary hover:bg-secondary/80 text-white font-medium transition-all duration-300 shadow-lg hover:shadow-xl hover:scale-105"
              >
                Découvrir nos services
              </router-link>
              <router-link
                to="/contact"
                class="px-6 py-3 rounded-full bg-white/10 backdrop-blur-sm hover:bg-white/20 text-white font-medium transition-all duration-300 border border-white/20 hover:border-white/40 hover:scale-105"
              >
                Nous contacter
              </router-link>
            </div>
          </div>
        </div>
      </div>

      <!-- Indicateurs de progression (dots) -->
      <div class="absolute bottom-6 left-1/2 -translate-x-1/2 flex gap-2 z-20">
        <button
          v-for="(_, index) in slides"
          :key="index"
          @click="goToSlide(index)"
          class="w-3 h-3 rounded-full transition-all duration-300"
          :class="[
            currentSlide === index
              ? 'w-10 bg-secondary'
              : 'bg-white/40 hover:bg-white/60'
          ]"
          :aria-label="`Aller à la slide ${index + 1}`"
        ></button>
      </div>

      <!-- Flèches de navigation -->
      <button
        @click="prevSlide"
        class="absolute left-4 top-1/2 -translate-y-1/2 z-20 w-12 h-12 rounded-full bg-white/10 backdrop-blur-sm hover:bg-white/20 text-white text-2xl transition-all duration-300 hover:scale-110 border border-white/20 hidden md:flex items-center justify-center"
        aria-label="Slide précédente"
      >
        <i class="bx bx-chevron-left"></i>
      </button>
      <button
        @click="nextSlide"
        class="absolute right-4 top-1/2 -translate-y-1/2 z-20 w-12 h-12 rounded-full bg-white/10 backdrop-blur-sm hover:bg-white/20 text-white text-2xl transition-all duration-300 hover:scale-110 border border-white/20 hidden md:flex items-center justify-center"
        aria-label="Slide suivante"
      >
        <i class="bx bx-chevron-right"></i>
      </button>
    </section>

    <!-- ========================================================= -->
    <!--  BANDE D'ACCROCHE – "Plus de 10 ans d'expérience"        -->
    <!-- ========================================================= -->
    <section class="bg-primary text-white py-12 px-4 border-t border-white/5">
      <div class="container mx-auto max-w-6xl">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 text-center">
          <div class="animate-fade-in-up">
            <div class="text-4xl font-bold text-secondary flex items-center justify-center gap-2">
              <i class="bx bx-time-five text-4xl"></i> 10+
            </div>
            <div class="text-sm uppercase tracking-wider text-white/60 mt-1">Années d'expérience</div>
          </div>
          <div class="animate-fade-in-up animation-delay-200">
            <div class="text-4xl font-bold text-secondary flex items-center justify-center gap-2">
              <i class="bx bx-smile text-4xl"></i> 100%
            </div>
            <div class="text-sm uppercase tracking-wider text-white/60 mt-1">Satisfaction client</div>
          </div>
          <div class="animate-fade-in-up animation-delay-400">
            <div class="text-4xl font-bold text-secondary flex items-center justify-center gap-2">
              <i class="bx bx-category text-4xl"></i> 4
            </div>
            <div class="text-sm uppercase tracking-wider text-white/60 mt-1">Domaines d'expertise</div>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  PRÉSENTATION – Alibfa en quelques mots                  -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-white">
      <div class="container mx-auto max-w-5xl">
        <div class="text-center mb-12">
          <span class="inline-block px-4 py-1.5 rounded-full bg-tertiary/20 text-secondary text-sm font-medium tracking-wider uppercase mb-4">
            Notre philosophie
          </span>
          <h2 class="text-3xl md:text-5xl font-bold text-primary">
            Des solutions, <span class="text-secondary">pas du personnel</span>
          </h2>
          <p class="mt-4 text-lg text-gray-600 max-w-2xl mx-auto">
            Alibfa Solutions LLC fournit des services ciblés de correction d'audit
            et de renforcement de la conformité.
          </p>
        </div>

        <div class="grid md:grid-cols-2 gap-8 items-center">
          <div>
            <p class="text-gray-700 leading-relaxed">
              Nous accompagnons les <strong class="text-primary">organismes gouvernementaux</strong>,
              les <strong class="text-primary">organisations à but non lucratif</strong> et
              les <strong class="text-primary">institutions financières</strong> confrontés à :
            </p>
            <ul class="mt-4 space-y-2 text-gray-700">
              <li class="flex items-start gap-3">
                <i class="bx bx-error-circle text-secondary text-xl mt-0.5"></i>
                <span>des problèmes de conformité réglementaire</span>
              </li>
              <li class="flex items-start gap-3">
                <i class="bx bx-error-circle text-secondary text-xl mt-0.5"></i>
                <span>des insuffisances dans la tenue des dossiers</span>
              </li>
              <li class="flex items-start gap-3">
                <i class="bx bx-error-circle text-secondary text-xl mt-0.5"></i>
                <span>des lacunes dans les rapports financiers</span>
              </li>
            </ul>
            <p class="mt-6 text-gray-700 leading-relaxed bg-tertiary/10 p-6 rounded-2xl border border-tertiary/20">
              <i class="bx bx-check-circle text-secondary mr-2"></i>
              <strong>Alibfa Solutions</strong> met en œuvre des missions de remédiation
              clairement définies et orientées vers les résultats afin de rétablir la conformité
              et réduire les risques organisationnels et financiers dans les délais convenus.
            </p>
          </div>
          <div class="grid grid-cols-2 gap-4">
            <div class="bg-linear-to-br from-primary/5 to-tertiary/10 p-6 rounded-2xl text-center border border-primary/5 group hover:shadow-lg transition-all duration-300 hover:-translate-y-1">
              <i class="bx bx-building text-5xl text-primary/70 group-hover:text-secondary transition-colors duration-300"></i>
              <div class="text-sm font-semibold text-primary mt-2">Gouvernement</div>
            </div>
            <div class="bg-linear-to-br from-primary/5 to-tertiary/10 p-6 rounded-2xl text-center border border-primary/5 group hover:shadow-lg transition-all duration-300 hover:-translate-y-1">
              <i class="bx bx-heart text-5xl text-primary/70 group-hover:text-secondary transition-colors duration-300"></i>
              <div class="text-sm font-semibold text-primary mt-2">ONG / Associations</div>
            </div>
            <div class="bg-linear-to-br from-primary/5 to-tertiary/10 p-6 rounded-2xl text-center border border-primary/5 group hover:shadow-lg transition-all duration-300 hover:-translate-y-1">
              <i class="bx bx-coin-stack text-5xl text-primary/70 group-hover:text-secondary transition-colors duration-300"></i>
              <div class="text-sm font-semibold text-primary mt-2">Services financiers</div>
            </div>
            <div class="bg-linear-to-br from-primary/5 to-tertiary/10 p-6 rounded-2xl text-center border border-primary/5 group hover:shadow-lg transition-all duration-300 hover:-translate-y-1">
              <i class="bx bx-globe text-5xl text-primary/70 group-hover:text-secondary transition-colors duration-300"></i>
              <div class="text-sm font-semibold text-primary mt-2">À distance / Sur site</div>
            </div>
          </div>
        </div>
      </div>
    </section>

<!-- ========================================================= -->
<!--  SERVICES – version améliorée avec tes couleurs           -->
<!-- ========================================================= -->
<section class="py-24 px-6 md:px-12 relative overflow-hidden" style="background: linear-gradient(135deg, var(--color-senary) 0%, var(--color-quinary) 100%);">
  <!-- Effets décoratifs -->
  <div class="absolute top-0 right-0 w-96 h-96 rounded-full opacity-5" style="background-color: var(--color-primary);"></div>
  <div class="absolute bottom-0 left-0 w-80 h-80 rounded-full opacity-5" style="background-color: var(--color-primary);"></div>

  <div class="max-w-7xl mx-auto text-center relative z-10">
    <div class="mb-12">
      <span class="inline-block px-4 py-1 rounded-full text-xs font-semibold tracking-wider mb-4" style="background-color: rgba(41, 45, 108, 0.1); color: var(--color-primary);">
        NOS SERVICES
      </span>
      <h2 class="text-4xl md:text-5xl font-extrabold mb-4" style="color: var(--color-primary);">
        Principaux domaines de services
      </h2>
      <div class="w-20 h-1 mx-auto rounded-full" style="background-color: var(--color-primary);"></div>
      <p class="text-gray-600 mt-6 max-w-2xl mx-auto">
        Des prestations sur mesure pour rétablir la conformité et réduire les risques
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
        </div>
      </div>
    </div>
  </transition>
</section>

    <!-- ========================================================= -->
    <!--  POURQUOI ALIBFA                                         -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-white">
      <div class="container mx-auto max-w-6xl">
        <div class="grid lg:grid-cols-2 gap-12 items-center">
          <div>
            <span class="inline-block px-4 py-1.5 rounded-full bg-secondary/10 text-secondary text-sm font-medium tracking-wider uppercase mb-4">
              Pourquoi Alibfa Solutions ?
            </span>
            <h2 class="text-3xl md:text-5xl font-bold text-primary mb-6">
              Des résultats avant tout
            </h2>
            <ul class="space-y-4">
              <li
                v-for="(item, index) in pourquoi"
                :key="index"
                class="flex items-start gap-3 group cursor-default"
              >
                <span class="w-6 h-6 rounded-full bg-secondary/20 flex items-center justify-center shrink-0 mt-0.5 group-hover:bg-secondary/40 transition-colors duration-300">
                  <i class="bx bx-check text-secondary text-sm"></i>
                </span>
                <span class="text-gray-700 group-hover:text-primary transition-colors duration-300">
                  {{ item }}
                </span>
              </li>
            </ul>
          </div>
          <div class="bg-linear-to-br from-primary/5 to-tertiary/10 p-8 rounded-3xl border border-primary/10">
            <h3 class="text-2xl font-bold text-primary mb-4">Fonctionnement d'Alibfa</h3>
            <p class="text-gray-600 text-sm mb-4">Types de contrats pris en charge :</p>
            <ul class="space-y-2 text-sm text-gray-700">
              <li class="flex items-center gap-2">
                <i class="bx bx-check-circle text-secondary"></i>
                Marchés en dessous du seuil de micro-achat
              </li>
              <li class="flex items-center gap-2">
                <i class="bx bx-check-circle text-secondary"></i>
                Contrats selon les procédures d'acquisition simplifiées
              </li>
              <li class="flex items-center gap-2">
                <i class="bx bx-check-circle text-secondary"></i>
                Contrats de gré à gré ou à concurrence limitée
              </li>
              <li class="flex items-center gap-2">
                <i class="bx bx-check-circle text-secondary"></i>
                Bons de commande (Task Orders) et accords-cadres (BPA)
              </li>
            </ul>
            <div class="mt-6 p-4 bg-primary/5 rounded-xl border border-primary/10">
              <p class="text-sm text-gray-600 font-medium">Chaque mission débute par :</p>
              <ul class="mt-2 flex flex-wrap gap-2">
                <span class="px-3 py-1 text-xs rounded-full bg-primary/10 text-primary">
                  <i class="bx bx-target-lock mr-1"></i> Périmètre défini
                </span>
                <span class="px-3 py-1 text-xs rounded-full bg-primary/10 text-primary">
                  <i class="bx bx-list-check mr-1"></i> Livrables convenus
                </span>
                <span class="px-3 py-1 text-xs rounded-full bg-primary/10 text-primary">
                  <i class="bx bx-calendar mr-1"></i> Calendrier précis
                </span>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  POINTS FORTS OPÉRATIONNELS + NAICS                      -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-primary/5">
      <div class="container mx-auto max-w-6xl">
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <span class="inline-block px-4 py-1.5 rounded-full bg-primary/10 text-primary text-sm font-medium tracking-wider uppercase mb-4">
              Points forts
            </span>
            <h3 class="text-2xl font-bold text-primary mb-4">
              Opérationnels
            </h3>
            <ul class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <li
                v-for="(point, index) in pointsForts"
                :key="index"
                class="flex items-center gap-2 bg-white p-3 rounded-xl shadow-sm hover:shadow-md transition-all duration-300 hover:-translate-y-0.5"
              >
                <i class="bx bx-check-circle text-secondary text-lg"></i>
                <span class="text-sm text-gray-700">{{ point }}</span>
              </li>
            </ul>
          </div>
          <div>
            <span class="inline-block px-4 py-1.5 rounded-full bg-primary/10 text-primary text-sm font-medium tracking-wider uppercase mb-4">
              Codes NAICS
            </span>
            <h3 class="text-2xl font-bold text-primary mb-4">
              Classification
            </h3>
            <div class="space-y-3">
              <div
                v-for="(code, index) in naicsCodes"
                :key="index"
                class="bg-white p-4 rounded-xl shadow-sm hover:shadow-md transition-all duration-300 hover:-translate-y-0.5 border-l-4"
                :style="{ borderLeftColor: code.color }"
              >
                <div class="font-mono text-sm font-bold text-primary">{{ code.code }}</div>
                <div class="text-sm text-gray-600">{{ code.label }}</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  CONTACT – Carte avec Fanta Cisse                        -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-primary text-white">
      <div class="container mx-auto max-w-4xl text-center">
        <span class="inline-block px-4 py-1.5 rounded-full bg-secondary/20 text-secondary text-sm font-medium tracking-wider uppercase mb-4">
          Contactez-nous
        </span>
        <h2 class="text-3xl md:text-5xl font-bold mb-6">
          Parlons de votre projet
        </h2>
        <p class="text-lg text-white/70 max-w-2xl mx-auto mb-8">
          Nous sommes à votre écoute pour répondre à vos besoins spécifiques.
        </p>

        <div class="bg-white/10 backdrop-blur-sm p-8 rounded-3xl border border-white/20 max-w-2xl mx-auto">
          <div class="flex flex-col md:flex-row items-center gap-6">
            <div class="w-24 h-24 rounded-full bg-secondary/30 flex items-center justify-center border-4 border-secondary/50 shrink-0">
              <span class="text-4xl font-bold">FC</span>
            </div>
            <div class="text-left">
              <h3 class="text-xl font-semibold">Fanta Cisse</h3>
              <p class="text-sm text-white/60">Consultante principale (Managing Consultant)</p>
              <div class="mt-3 space-y-2 text-sm">
                <div class="flex items-center gap-3">
                  <i class="bx bx-map text-secondary text-lg"></i>
                  <span class="text-white/70">Burtonsville, Maryland, USA</span>
                </div>
                <div class="flex items-center gap-3">
                  <i class="bx bx-envelope text-secondary text-lg"></i>
                  <a href="mailto:fanta@alibfasolutions.com" class="text-white/70 hover:text-white transition-colors">
                    fanta@alibfasolutions.com
                  </a>
                </div>
                <div class="flex items-center gap-3">
                  <i class="bx bx-phone text-secondary text-lg"></i>
                  <a href="tel:2404770564" class="text-white/70 hover:text-white transition-colors">
                    240-477-0564
                  </a>
                </div>
              </div>
            </div>
          </div>
          <div class="mt-6 flex flex-wrap justify-center gap-3 text-xs">
            <span class="px-4 py-2 rounded-full bg-white/10 border border-white/10">
              <i class="bx bx-barcode mr-1"></i> UEI : E36TBCQKQ4J6
            </span>
            <span class="px-4 py-2 rounded-full bg-white/10 border border-white/10">
              <i class="bx bx-barcode mr-1"></i> CAGE : 18YF4
            </span>
            <span class="px-4 py-2 rounded-full bg-secondary/20 border border-secondary/30">
              <i class="bx bx-check-circle mr-1"></i> Minority &amp; Woman‑owned
            </span>
          </div>
        </div>
      </div>
    </section>

  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue'

// ==============================================================
// 1. IMAGES DU CARROUSEL – à adapter avec tes propres images
// ==============================================================
import hero1 from '@/assets/images/header1.jpg'
import hero2 from '@/assets/images/header2.jpg'
import hero3 from '@/assets/images/header3.jpg'

// ==============================================================
// 2. DONNÉES
// ==============================================================

// Slides du carrousel
interface Slide {
  image: string
  title: string
  description: string
  badge: string
  badgeIcon: string
}

const slides = ref<Slide[]>([
  {
    image: hero1,
    title: 'Audit & Conformité',
    description: 'Des solutions sur-mesure pour vos besoins réglementaires',
    badge: 'Expertise',
    badgeIcon: 'bx bx-search-alt'
  },
  {
    image: hero2,
    title: 'Conseil Stratégique',
    description: 'Réduisez les risques et améliorez votre performance',
    badge: 'Performance',
    badgeIcon: 'bx bx-bar-chart-alt-2'
  },
  {
    image: hero3,
    title: 'Préparation aux Audits',
    description: 'Abordez chaque audit avec confiance et sérénité',
    badge: 'Assurance',
    badgeIcon: 'bx bx-check-circle'
  }
])

// ==============================================================
// SERVICES – DONNÉES POUR LES CARTES STYLE KM360
// ==============================================================
// Import des images (à adapter selon tes fichiers)
// Si tu n'as pas encore d'images, tu peux utiliser des placeholders ou des couleurs unies.
// Je mets des imports vides pour l'exemple ; remplace par tes propres images.
import service1 from '@/assets/images/apropos.jpg'
import service2 from '@/assets/images/contrat.jpg'
import service3 from '@/assets/images/decouverte.jpg'
import service4 from '@/assets/images/illustration.jpg'

interface ServiceCard {
  img: string
  title: string
  shortDescription: string
  fullDescription: string
  details: string[]
}

const serviceCards = ref<ServiceCard[]>([
  {
    img: service1,
    title: 'Audit interne & revue financière',
    shortDescription: 'Planification complète, tests des transactions, identification des faiblesses et rapports concrets.',
    fullDescription: 'Nous réalisons des audits internes complets, en examinant vos processus financiers et opérationnels. Nous identifions les lacunes, proposons des corrections et vous aidons à mettre en place des contrôles robustes.',
    details: [
      'Planification détaillée des missions d\'audit',
      'Tests de transactions et évaluation des contrôles',
      'Rapports clairs avec recommandations concrètes',
      'Accompagnement dans la mise en œuvre des correctifs'
    ]
  },
  {
    img: service2,
    title: 'Suivi de la conformité',
    shortDescription: 'Cartographie des exigences, évaluation des contrôles et vérification des dossiers.',
    fullDescription: 'Nous vous aidons à naviguer dans le labyrinthe des exigences réglementaires. Nous cartographions les obligations, évaluons l\'efficacité de vos contrôles internes et renforçons votre dispositif de conformité.',
    details: [
      'Identification des référentiels applicables',
      'Évaluation des contrôles existants',
      'Proposition de mesures correctives',
      'Veille réglementaire continue'
    ]
  },
  {
    img: service3,
    title: 'Préparation aux audits',
    shortDescription: 'Évaluation de l\'état de préparation, organisation des pièces justificatives et formation.',
    fullDescription: 'Nous vous préparons à affronter les audits externes avec sérénité. Nous évaluons votre état de préparation, organisons vos dossiers justificatifs et formons vos équipes aux bonnes pratiques.',
    details: [
      'Audit de préparation (gap analysis)',
      'Organisation et numérisation des pièces justificatives',
      'Formation des équipes aux procédures d\'audit',
      'Simulation d\'audit pour tester votre résilience'
    ]
  },
  {
    img: service4,
    title: 'Gestion des risques & conseil',
    shortDescription: 'Identification des risques, plans de remédiation et rédaction de politiques internes.',
    fullDescription: 'Nous transformons la gestion des risques en un véritable levier de performance. Nous identifions les risques clés, élaborons des plans d\'action et rédigeons des politiques internes adaptées à votre organisation.',
    details: [
      'Cartographie des risques opérationnels et financiers',
      'Élaboration de plans de remédiation',
      'Rédaction de politiques et procédures',
      'Accompagnement dans la mise en œuvre'
    ]
  }
])

// ==============================================================
// LOGIQUE DU MODAL
// ==============================================================
const selectedService = ref<ServiceCard | null>(null)

const openServiceCard = (card: ServiceCard) => {
  selectedService.value = card
}

// ==============================================================
// AUTRES DONNÉES (inchangées)
// ==============================================================

// Pourquoi Alibfa
const pourquoi = ref([
  'Des résultats avant tout, et non une facturation à l\'heure.',
  'Une expertise de haut niveau sur chaque projet.',
  'Des livrables clairs et adaptés aux dirigeants.',
  'Un accompagnement pratique du début à la fin.',
  'Une solide connaissance du secteur public et des organisations à but non lucratif.',
  'Plus de 10 ans d\'expérience reconnue dans le domaine de l\'audit.'
])

// Points forts opérationnels
const pointsForts = ref([
  'Évaluations indépendantes et objectives.',
  'Approche basée sur les résultats.',
  'Analyse documentaire assistée par les technologies.',
  'Rapports clairs et adaptés au public concerné.',
  'Exécution des projets rapide, efficace et réactive.'
])

// Codes NAICS
const naicsCodes = ref([
  { code: '541611', label: 'Conseil en gestion administrative et management', color: '#47B06E' },
  { code: '541618', label: 'Autres services de conseil en gestion', color: '#292D6C' },
  { code: '561990', label: 'Autres services de soutien', color: '#7B7FA1' },
  { code: '518210', label: 'Services de traitement des données', color: '#ABD9BC' }
])

// ==============================================================
// 3. LOGIQUE DU CARROUSEL
// ==============================================================

const currentSlide = ref<number>(0)
let intervalId: ReturnType<typeof setInterval> | null = null

const nextSlide = () => {
  currentSlide.value = (currentSlide.value + 1) % slides.value.length
}

const prevSlide = () => {
  currentSlide.value = (currentSlide.value - 1 + slides.value.length) % slides.value.length
}

const goToSlide = (index: number) => {
  currentSlide.value = index
  resetAutoPlay()
}

const startAutoPlay = () => {
  if (intervalId) clearInterval(intervalId)
  intervalId = setInterval(nextSlide, 5000)
}

const resetAutoPlay = () => {
  if (intervalId) {
    clearInterval(intervalId)
    startAutoPlay()
  }
}

onMounted(() => {
  startAutoPlay()
})

onBeforeUnmount(() => {
  if (intervalId) clearInterval(intervalId)
})
</script>

<style scoped>
/* ============================================================
   ANIMATIONS PERSONNALISÉES
   ============================================================ */

/* Fade in down */
@keyframes fade-in-down {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in-down {
  animation: fade-in-down 0.8s ease-out forwards;
  opacity: 0;
}

.animate-fade-in-up {
  animation: fade-in-down 0.8s ease-out forwards;
  opacity: 0;
}

/* Delais */
.animation-delay-200 {
  animation-delay: 0.2s;
}
.animation-delay-400 {
  animation-delay: 0.4s;
}
.animation-delay-600 {
  animation-delay: 0.6s;
}

/* ============================================================
   TRANSITION DU CARROUSEL
   ============================================================ */
.carousel-transition {
  transition: all 1s cubic-bezier(0.4, 0, 0.2, 1);
}

/* ============================================================
   TRANSITIONS POUR LE MODAL
   ============================================================ */
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from, .fade-leave-to {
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
   PETITS AJUSTEMENTS RESPONSIVE
   ============================================================ */
@media (max-width: 640px) {
  .home-page .hero-title {
    font-size: 2rem;
  }
}
</style>
