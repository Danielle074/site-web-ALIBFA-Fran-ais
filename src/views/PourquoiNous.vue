<template>
  <div class="why-page">

    <!-- ========================================================= -->
    <!--  HERO – AVEC PHOTO IMPORTÉE                               -->
    <!-- ========================================================= -->
    <section
      class="relative text-white px-4 overflow-hidden min-h-[70vh] md:min-h-[80vh] flex items-center bg-primary/10"
    >
      <div class="absolute inset-0 w-full h-full">
        <img
          :src="heroImage"
          alt="Alibfa Solutions - Pourquoi nous"
          class="w-full h-full object-cover object-center"
        />
      </div>

      <div class="absolute inset-0 bg-linear-to-t from-primary/40 via-primary/20 to-transparent"></div>
      <div class="absolute inset-0 bg-linear-to-b from-black/40 to-transparent"></div>

      <div class="absolute -top-20 -right-20 w-80 h-80 bg-secondary/5 rounded-full blur-3xl"></div>
      <div class="absolute -bottom-20 -left-20 w-80 h-80 bg-tertiary/5 rounded-full blur-3xl"></div>

      <div class="container mx-auto max-w-5xl relative z-10 py-12">
        <div class="text-center">
          <span class="inline-block px-4 py-1.5 rounded-full bg-secondary/40 text-white text-sm font-medium tracking-wider uppercase mt-8 backdrop-blur-sm border border-white/20">
            Pourquoi Alibfa ?
          </span>
          <h1 class="text-4xl md:text-6xl lg:text-7xl font-bold leading-tight drop-shadow-lg">
            Des résultats <br class="hidden sm:block" />
            <span class="text-tertiary">avant tout</span>
          </h1>
          <p class="mt-6 text-lg md:text-xl text-white/95 max-w-3xl mx-auto leading-relaxed drop-shadow-md">
            Découvrez ce qui fait la force d'Alibfa Solutions : une expertise reconnue,
            une approche centrée sur les résultats et un accompagnement sur mesure.
          </p>
          <div class="mt-8 flex flex-wrap justify-center gap-3">
            <span class="px-4 py-2 rounded-full bg-white/15 backdrop-blur-sm border border-white/20 text-sm drop-shadow-md">
              <i class="bx bx-check-circle mr-1 text-secondary"></i> 10+ ans d'expertise
            </span>
            <span class="px-4 py-2 rounded-full bg-white/15 backdrop-blur-sm border border-white/20 text-sm drop-shadow-md">
              <i class="bx bx-check-circle mr-1 text-secondary"></i> Résultats concrets
            </span>
            <span class="px-4 py-2 rounded-full bg-white/15 backdrop-blur-sm border border-white/20 text-sm drop-shadow-md">
              <i class="bx bx-check-circle mr-1 text-secondary"></i> Accompagnement complet
            </span>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  INTRODUCTION                                             -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-white">
      <div class="container mx-auto max-w-5xl text-center">
        <span class="inline-block px-4 py-1.5 rounded-full bg-primary/10 text-primary text-sm font-medium tracking-wider uppercase mb-4">
          Notre engagement
        </span>
        <h2 class="text-3xl md:text-5xl font-bold text-primary">
          Pourquoi <span class="text-secondary">choisir Alibfa Solutions</span> ?
        </h2>
        <p class="mt-4 text-lg text-gray-600 max-w-3xl mx-auto leading-relaxed">
          Nous ne sommes pas un simple prestataire. Nous sommes un partenaire stratégique
          qui vous aide à transformer vos contraintes en opportunités.
        </p>
        <div class="mt-8 flex flex-wrap justify-center gap-4">
          <div class="bg-senary p-4 rounded-xl flex items-center gap-3">
            <i class="bx bx-award text-2xl text-secondary"></i>
            <span class="text-sm font-medium text-gray-700">Minority &amp; Woman-owned</span>
          </div>
          <div class="bg-senary p-4 rounded-xl flex items-center gap-3">
            <i class="bx bx-time-five text-2xl text-secondary"></i>
            <span class="text-sm font-medium text-gray-700">10+ ans d'expérience</span>
          </div>
          <div class="bg-senary p-4 rounded-xl flex items-center gap-3">
            <i class="bx bx-check-circle text-2xl text-secondary"></i>
            <span class="text-sm font-medium text-gray-700">100% satisfaction client</span>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  RAISONS DE CHOISIR ALIBFA – 6 cartes                    -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-senary">
      <div class="container mx-auto max-w-6xl">
        <div class="text-center mb-12">
          <span class="inline-block px-4 py-1.5 rounded-full bg-primary/10 text-primary text-sm font-medium tracking-wider uppercase mb-4">
            Nos atouts
          </span>
          <h2 class="text-3xl md:text-5xl font-bold text-primary">
            6 raisons de <span class="text-secondary">nous faire confiance</span>
          </h2>
          <p class="mt-4 text-lg text-gray-600 max-w-2xl mx-auto">
            Des principes solides qui guident chacune de nos interventions.
          </p>
        </div>

        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div
            v-for="(reason, index) in reasons"
            :key="index"
            class="bg-white p-8 rounded-2xl shadow-md hover:shadow-2xl transition-all duration-500 hover:-translate-y-2 group border-t-4"
            :style="{ borderTopColor: reason.color }"
          >
            <div class="flex items-center gap-3 mb-3">
              <i :class="reason.icon" class="text-3xl" :style="{ color: reason.color }"></i>
              <span class="text-sm font-bold text-primary group-hover:text-secondary transition-colors duration-300">
                {{ index + 1 }}
              </span>
            </div>
            <h3 class="text-lg font-bold text-primary group-hover:text-secondary transition-colors duration-300">
              {{ reason.title }}
            </h3>
            <p class="text-sm text-gray-600 mt-2 leading-relaxed">
              {{ reason.description }}
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  TÉMOIGNAGES / CHIFFRES CLÉS                             -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-white">
      <div class="container mx-auto max-w-6xl">
        <div class="text-center mb-12">
          <span class="inline-block px-4 py-1.5 rounded-full bg-secondary/10 text-secondary text-sm font-medium tracking-wider uppercase mb-4">
            Chiffres clés
          </span>
          <h2 class="text-3xl md:text-5xl font-bold text-primary">
            Alibfa en <span class="text-secondary">quelques données</span>
          </h2>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
          <div
            v-for="(stat, index) in stats"
            :key="index"
            class="text-center p-6 rounded-2xl bg-primary/5 hover:bg-primary/10 transition-all duration-300 hover:-translate-y-1"
          >
            <div class="text-4xl md:text-5xl font-bold text-secondary">{{ stat.value }}</div>
            <div class="text-sm text-gray-600 mt-1">{{ stat.label }}</div>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  POINTS FORTS OPÉRATIONNELS                              -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-primary/5">
      <div class="container mx-auto max-w-6xl">
        <div class="grid lg:grid-cols-2 gap-12 items-center">
          <div>
            <span class="inline-block px-4 py-1.5 rounded-full bg-primary/10 text-primary text-sm font-medium tracking-wider uppercase mb-4">
              Opérationnels
            </span>
            <h2 class="text-3xl md:text-4xl font-bold text-primary leading-tight">
              Des points forts <span class="text-secondary">opérationnels</span>
            </h2>
            <p class="mt-4 text-gray-600 leading-relaxed">
              Notre approche est guidée par des principes solides qui garantissent
              l'efficacité et la qualité de nos prestations.
            </p>
            <ul class="mt-6 space-y-3">
              <li
                v-for="(point, index) in operationalPoints"
                :key="index"
                class="flex items-start gap-3 bg-white p-4 rounded-xl shadow-sm hover:shadow-md transition-all duration-300"
              >
                <i class="bx bx-check-circle text-secondary text-xl mt-0.5"></i>
                <span class="text-gray-700">{{ point }}</span>
              </li>
            </ul>
          </div>
          <div class="bg-white p-8 rounded-3xl shadow-xl border border-gray-100">
            <div class="flex items-center gap-3 mb-6">
              <i class="bx bx-rocket text-3xl text-secondary"></i>
              <h3 class="text-2xl font-bold text-primary">Notre différence</h3>
            </div>
            <ul class="space-y-4">
              <li class="flex items-start gap-3">
                <span class="w-6 h-6 rounded-full bg-secondary/20 flex items-center justify-center shrink-0 mt-0.5">
                  <i class="bx bx-check text-secondary text-sm"></i>
                </span>
                <span class="text-gray-700"><strong>Résultats avant tout</strong> – Pas de facturation à l'heure</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="w-6 h-6 rounded-full bg-secondary/20 flex items-center justify-center shrink-0 mt-0.5">
                  <i class="bx bx-check text-secondary text-sm"></i>
                </span>
                <span class="text-gray-700"><strong>Expertise de haut niveau</strong> – Sur chaque projet</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="w-6 h-6 rounded-full bg-secondary/20 flex items-center justify-center shrink-0 mt-0.5">
                  <i class="bx bx-check text-secondary text-sm"></i>
                </span>
                <span class="text-gray-700"><strong>Livrables clairs</strong> – Adaptés aux dirigeants</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="w-6 h-6 rounded-full bg-secondary/20 flex items-center justify-center shrink-0 mt-0.5">
                  <i class="bx bx-check text-secondary text-sm"></i>
                </span>
                <span class="text-gray-700"><strong>Accompagnement pratique</strong> – Du début à la fin</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="w-6 h-6 rounded-full bg-secondary/20 flex items-center justify-center shrink-0 mt-0.5">
                  <i class="bx bx-check text-secondary text-sm"></i>
                </span>
                <span class="text-gray-700"><strong>Connaissance du secteur public</strong> – Et des ONG</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="w-6 h-6 rounded-full bg-secondary/20 flex items-center justify-center shrink-0 mt-0.5">
                  <i class="bx bx-check text-secondary text-sm"></i>
                </span>
                <span class="text-gray-700"><strong>10+ ans d'expérience</strong> – Reconnue dans l'audit</span>
              </li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  TEMOIGNAGE / PAROLE DE LA CONSULTANTE                   -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-white">
      <div class="container mx-auto max-w-4xl">
        <div class="bg-linear-to-br from-primary/5 to-tertiary/10 p-8 md:p-12 rounded-3xl border border-primary/10">
          <div class="flex flex-col md:flex-row items-center gap-8">
            <div class="w-24 h-24 md:w-32 md:h-32 rounded-full bg-linear-to-br from-secondary/30 to-secondary/10 flex items-center justify-center border-4 border-secondary/30 shrink-0">
              <span class="text-4xl md:text-5xl font-bold text-primary">FC</span>
            </div>
            <div class="text-center md:text-left">
              <div class="flex items-center gap-2 text-secondary mb-2">
                <i class="bx bxs-quote-left text-2xl"></i>
                <i class="bx bxs-quote-right text-2xl"></i>
              </div>
              <p class="text-gray-700 leading-relaxed text-lg italic">
                "Chez Alibfa Solutions, nous croyons que chaque organisation mérite
                des solutions adaptées, pas des réponses génériques. Notre engagement
                est d'apporter une expertise de haut niveau, orientée vers des résultats
                concrets et mesurables."
              </p>
              <p class="mt-4 font-semibold text-primary">Fanta Cisse</p>
              <p class="text-sm text-gray-500">Consultante principale, Alibfa Solutions LLC</p>
            </div>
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
          Conquis par <span class="text-tertiary">notre approche</span> ?
        </h2>
        <p class="text-lg text-white/70 max-w-2xl mx-auto mb-8">
          Discutons de vos besoins et voyons comment nous pouvons vous accompagner
          vers la conformité et la performance.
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
            Découvrir nos services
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
import heroImage from '@/assets/images/seancedetravail.jpg' // ← remplace par ton chemin

// ==============================================================
// 2. DONNÉES TYPÉES
// ==============================================================

interface Reason {
  icon: string
  title: string
  description: string
  color: string
}

const reasons: Reason[] = [
  {
    icon: 'bx bx-target-lock',
    title: 'Des résultats avant tout',
    description: 'Nous ne facturons pas à l\'heure. Nous nous engageons sur des résultats concrets et mesurables.',
    color: '#47B06E'
  },
  {
    icon: 'bx bx-star',
    title: 'Une expertise de haut niveau',
    description: 'Chaque projet bénéficie d\'une expertise pointue, avec des consultants expérimentés et spécialisés.',
    color: '#292D6C'
  },
  {
    icon: 'bx bx-file',
    title: 'Des livrables clairs et adaptés',
    description: 'Nos rapports et préconisations sont conçus pour les dirigeants, clairs, concis et actionnables.',
    color: '#7B7FA1'
  },
  {
    icon: 'bx bx-handshake',
    title: 'Un accompagnement pratique',
    description: 'Nous sommes à vos côtés du début à la fin, pour une mise en œuvre efficace et sans faille.',
    color: '#ABD9BC'
  },
  {
    icon: 'bx bx-briefcase',
    title: 'Une connaissance du secteur public',
    description: 'Nous maîtrisons les spécificités des organismes publics et des organisations à but non lucratif.',
    color: '#47B06E'
  },
  {
    icon: 'bx bx-history',
    title: 'Plus de 10 ans d\'expérience',
    description: 'Une reconnaissance solide dans le domaine de l\'audit, de la conformité et du conseil.',
    color: '#292D6C'
  }
]

interface Stat {
  value: string
  label: string
}

const stats: Stat[] = [
  { value: '10+', label: 'Années d\'expérience' },
  { value: '3', label: 'Secteurs d\'intervention' },
  { value: '4', label: 'Domaines d\'expertise' },
  { value: '100%', label: 'Satisfaction client' }
]

const operationalPoints: string[] = [
  'Évaluations indépendantes et objectives.',
  'Approche basée sur les résultats.',
  'Analyse documentaire assistée par les technologies.',
  'Rapports clairs et adaptés au public concerné.',
  'Exécution des projets rapide, efficace et réactive.'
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

.why-page section {
  animation: fade-in-up 0.8s ease-out forwards;
}

/* ============================================================
   RESPONSIVE
   ============================================================ */
@media (max-width: 640px) {
  .why-page .hero-title {
    font-size: 2rem;
  }
}
</style>
