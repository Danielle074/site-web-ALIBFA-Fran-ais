<template>
  <div class="consultation-page">

    <!-- ========================================================= -->
    <!--  HERO – AVEC PHOTO IMPORTÉE                               -->
    <!-- ========================================================= -->
    <section
      class="relative text-white px-4 overflow-hidden min-h-[70vh] md:min-h-[80vh] flex items-center bg-primary/10"
    >
      <div class="absolute inset-0 w-full h-full">
        <img
          :src="heroImage"
          alt="Alibfa Solutions - Consultation"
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
            Consultation
          </span>
          <h1 class="text-4xl md:text-6xl lg:text-7xl font-bold leading-tight drop-shadow-lg">
            Une <span class="text-tertiary">consultation</span> <br class="hidden sm:block" />
            sur mesure
          </h1>
          <p class="mt-6 text-lg md:text-xl text-white/95 max-w-3xl mx-auto leading-relaxed drop-shadow-md">
            Prenez rendez-vous avec notre experte pour évaluer vos besoins,
            identifier les opportunités et définir ensemble la meilleure stratégie.
          </p>
          <div class="mt-8 flex flex-wrap justify-center gap-3">
            <span class="px-4 py-2 rounded-full bg-white/15 backdrop-blur-sm border border-white/20 text-sm drop-shadow-md">
              <i class="bx bx-check-circle mr-1 text-secondary"></i> 30 min offertes
            </span>
            <span class="px-4 py-2 rounded-full bg-white/15 backdrop-blur-sm border border-white/20 text-sm drop-shadow-md">
              <i class="bx bx-check-circle mr-1 text-secondary"></i> Audit flash
            </span>
            <span class="px-4 py-2 rounded-full bg-white/15 backdrop-blur-sm border border-white/20 text-sm drop-shadow-md">
              <i class="bx bx-check-circle mr-1 text-secondary"></i> Sans engagement
            </span>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  POURQUOI DEMANDER UNE CONSULTATION ?                    -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-white">
      <div class="container mx-auto max-w-6xl">
        <div class="text-center mb-12">
          <span class="inline-block px-4 py-1.5 rounded-full bg-primary/10 text-primary text-sm font-medium tracking-wider uppercase mb-4">
            Pourquoi consulter ?
          </span>
          <h2 class="text-3xl md:text-5xl font-bold text-primary">
            Les bénéfices d'une <span class="text-secondary">consultation Alibfa</span>
          </h2>
          <p class="mt-4 text-lg text-gray-600 max-w-2xl mx-auto">
            Une première rencontre pour poser les bases d'une collaboration réussie.
          </p>
        </div>

        <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
          <div
            v-for="(benefit, index) in benefits"
            :key="index"
            class="bg-primary/5 p-6 rounded-2xl hover:bg-primary/10 transition-all duration-300 hover:-translate-y-1 border border-primary/5 text-center group"
          >
            <div class="w-16 h-16 mx-auto rounded-full bg-secondary/20 flex items-center justify-center group-hover:bg-secondary/40 transition-all duration-300">
              <i :class="benefit.icon" class="text-3xl text-secondary"></i>
            </div>
            <h3 class="text-lg font-bold text-primary mt-4 group-hover:text-secondary transition-colors duration-300">
              {{ benefit.title }}
            </h3>
            <p class="text-sm text-gray-600 mt-2 leading-relaxed">
              {{ benefit.description }}
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  COMMENT ÇA SE PASSE ? – 3 ÉTAPES                        -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-senary">
      <div class="container mx-auto max-w-6xl">
        <div class="text-center mb-12">
          <span class="inline-block px-4 py-1.5 rounded-full bg-primary/10 text-primary text-sm font-medium tracking-wider uppercase mb-4">
            Le processus
          </span>
          <h2 class="text-3xl md:text-5xl font-bold text-primary">
            Comment ça <span class="text-secondary">se passe</span> ?
          </h2>
          <p class="mt-4 text-lg text-gray-600 max-w-2xl mx-auto">
            Trois étapes simples pour démarrer votre projet.
          </p>
        </div>

        <div class="grid md:grid-cols-3 gap-8">
          <div
            v-for="(step, index) in steps"
            :key="index"
            class="bg-white p-8 rounded-3xl shadow-md hover:shadow-2xl transition-all duration-500 hover:-translate-y-2 group relative"
          >
            <div class="flex items-center gap-4 mb-4">
              <span class="w-12 h-12 rounded-full bg-secondary/20 flex items-center justify-center text-secondary font-bold text-xl group-hover:bg-secondary/40 transition-all duration-300 shrink-0">
                {{ index + 1 }}
              </span>
              <h3 class="text-xl font-bold text-primary group-hover:text-secondary transition-colors duration-300">
                {{ step.title }}
              </h3>
            </div>
            <p class="text-gray-600 leading-relaxed">
              {{ step.description }}
            </p>
            <div class="mt-4 p-3 bg-primary/5 rounded-xl border border-primary/10">
              <p class="text-xs text-primary font-medium">
                <i class="bx bx-time-five text-secondary mr-1"></i>
                {{ step.duration }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  FORMULAIRE DE DEMANDE DE CONSULTATION                   -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-white">
      <div class="container mx-auto max-w-4xl">
        <div class="text-center mb-12">
          <span class="inline-block px-4 py-1.5 rounded-full bg-secondary/10 text-secondary text-sm font-medium tracking-wider uppercase mb-4">
            Demandez votre consultation
          </span>
          <h2 class="text-3xl md:text-5xl font-bold text-primary">
            Prenons <span class="text-secondary">rendez-vous</span>
          </h2>
          <p class="mt-4 text-lg text-gray-600 max-w-2xl mx-auto">
            Remplissez le formulaire ci-dessous et nous vous recontacterons rapidement.
          </p>
        </div>

        <form @submit.prevent="submitForm" class="bg-senary p-8 md:p-12 rounded-3xl border border-primary/10">
          <div class="grid md:grid-cols-2 gap-6">
            <!-- Nom -->
            <div>
              <label for="name" class="block text-sm font-medium text-gray-700 mb-2">
                Nom complet <span class="text-red-500">*</span>
              </label>
              <input
                id="name"
                v-model="form.name"
                type="text"
                required
                class="w-full px-4 py-3 rounded-xl bg-white border border-gray-200 focus:border-secondary focus:ring-2 focus:ring-secondary/20 transition-all duration-300 outline-none"
                placeholder="Votre nom"
              />
            </div>

            <!-- Email -->
            <div>
              <label for="email" class="block text-sm font-medium text-gray-700 mb-2">
                Email <span class="text-red-500">*</span>
              </label>
              <input
                id="email"
                v-model="form.email"
                type="email"
                required
                class="w-full px-4 py-3 rounded-xl bg-white border border-gray-200 focus:border-secondary focus:ring-2 focus:ring-secondary/20 transition-all duration-300 outline-none"
                placeholder="votre@email.com"
              />
            </div>
          </div>

          <!-- Téléphone -->
          <div class="mt-6">
            <label for="phone" class="block text-sm font-medium text-gray-700 mb-2">
              Téléphone <span class="text-red-500">*</span>
            </label>
            <input
              id="phone"
              v-model="form.phone"
              type="tel"
              required
              class="w-full px-4 py-3 rounded-xl bg-white border border-gray-200 focus:border-secondary focus:ring-2 focus:ring-secondary/20 transition-all duration-300 outline-none"
              placeholder="+1 240-477-0564"
            />
          </div>

          <!-- Organisation -->
          <div class="mt-6">
            <label for="organization" class="block text-sm font-medium text-gray-700 mb-2">
              Organisation / Entreprise <span class="text-red-500">*</span>
            </label>
            <input
              id="organization"
              v-model="form.organization"
              type="text"
              required
              class="w-full px-4 py-3 rounded-xl bg-white border border-gray-200 focus:border-secondary focus:ring-2 focus:ring-secondary/20 transition-all duration-300 outline-none"
              placeholder="Nom de votre organisation"
            />
          </div>

          <!-- Type de structure -->
          <div class="mt-6">
            <label for="sector" class="block text-sm font-medium text-gray-700 mb-2">
              Type de structure <span class="text-red-500">*</span>
            </label>
            <select
              id="sector"
              v-model="form.sector"
              required
              class="w-full px-4 py-3 rounded-xl bg-white border border-gray-200 focus:border-secondary focus:ring-2 focus:ring-secondary/20 transition-all duration-300 outline-none"
            >
              <option value="">Sélectionnez votre secteur</option>
              <option value="gouvernement">Gouvernement / Organisme public</option>
              <option value="ong">ONG / Association</option>
              <option value="financier">Services financiers</option>
              <option value="autre">Autre</option>
            </select>
          </div>

          <!-- Sujet de la consultation -->
          <div class="mt-6">
            <label for="consultationSubject" class="block text-sm font-medium text-gray-700 mb-2">
              Sujet de la consultation <span class="text-red-500">*</span>
            </label>
            <select
              id="consultationSubject"
              v-model="form.consultationSubject"
              required
              class="w-full px-4 py-3 rounded-xl bg-white border border-gray-200 focus:border-secondary focus:ring-2 focus:ring-secondary/20 transition-all duration-300 outline-none"
            >
              <option value="">Sélectionnez un sujet</option>
              <option value="audit">Audit interne & revue financière</option>
              <option value="conformite">Suivi de la conformité</option>
              <option value="preparation">Préparation aux audits</option>
              <option value="risques">Gestion des risques & conseil</option>
              <option value="general">Consultation générale</option>
            </select>
          </div>

          <!-- Message -->
          <div class="mt-6">
            <label for="message" class="block text-sm font-medium text-gray-700 mb-2">
              Message <span class="text-red-500">*</span>
            </label>
            <textarea
              id="message"
              v-model="form.message"
              required
              rows="5"
              class="w-full px-4 py-3 rounded-xl bg-white border border-gray-200 focus:border-secondary focus:ring-2 focus:ring-secondary/20 transition-all duration-300 outline-none resize-none"
              placeholder="Décrivez votre projet, vos enjeux et vos attentes..."
            ></textarea>
          </div>

          <!-- Préférences de date -->
          <div class="mt-6">
            <label class="block text-sm font-medium text-gray-700 mb-2">
              Préférences de date
            </label>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label for="preferredDate" class="text-xs text-gray-500">Date préférée</label>
                <input
                  id="preferredDate"
                  v-model="form.preferredDate"
                  type="date"
                  class="w-full px-4 py-3 rounded-xl bg-white border border-gray-200 focus:border-secondary focus:ring-2 focus:ring-secondary/20 transition-all duration-300 outline-none"
                />
              </div>
              <div>
                <label for="preferredTime" class="text-xs text-gray-500">Horaire préféré</label>
                <select
                  id="preferredTime"
                  v-model="form.preferredTime"
                  class="w-full px-4 py-3 rounded-xl bg-white border border-gray-200 focus:border-secondary focus:ring-2 focus:ring-secondary/20 transition-all duration-300 outline-none"
                >
                  <option value="">Sélectionnez</option>
                  <option value="matin">Matin (9h - 12h)</option>
                  <option value="apres-midi">Après-midi (14h - 17h)</option>
                  <option value="soir">Soirée (18h - 20h)</option>
                  <option value="flexible">Flexible</option>
                </select>
              </div>
            </div>
          </div>

          <!-- Bouton d'envoi -->
          <div class="mt-8 text-center">
            <button
              type="submit"
              class="px-10 py-4 rounded-full bg-secondary hover:bg-secondary/80 text-white font-semibold transition-all duration-300 shadow-lg hover:shadow-xl hover:scale-105"
              :disabled="isSubmitting"
            >
              <span v-if="!isSubmitting">
                <i class="bx bx-calendar-check mr-2"></i> Demander ma consultation
              </span>
              <span v-else>
                <i class="bx bx-loader-alt bx-spin mr-2"></i> Envoi en cours...
              </span>
            </button>
            <p class="mt-3 text-xs text-gray-500">
              <i class="bx bx-lock-alt mr-1"></i> Vos informations sont confidentielles.
              <i class="bx bx-time-five ml-2 mr-1"></i> Réponse sous 24h.
            </p>
          </div>
        </form>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  POURQUOI ALIBFA EN QUELQUES MOTS                        -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-primary/5">
      <div class="container mx-auto max-w-6xl">
        <div class="text-center mb-12">
          <span class="inline-block px-4 py-1.5 rounded-full bg-primary/10 text-primary text-sm font-medium tracking-wider uppercase mb-4">
            La différence Alibfa
          </span>
          <h2 class="text-3xl md:text-5xl font-bold text-primary">
            Pourquoi <span class="text-secondary">nous choisir</span> ?
          </h2>
        </div>

        <div class="grid sm:grid-cols-2 gap-6">
          <div
            v-for="(reason, index) in consultReasons"
            :key="index"
            class="flex items-start gap-4 bg-white p-5 rounded-2xl hover:bg-primary/5 transition-all duration-300 hover:-translate-y-0.5 shadow-sm hover:shadow-md"
          >
            <span class="w-10 h-10 rounded-full bg-secondary/20 flex items-center justify-center shrink-0">
              <i class="bx bx-check text-secondary text-xl"></i>
            </span>
            <p class="text-gray-700 leading-relaxed">{{ reason }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  TEMOIGNAGE                                                -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-white">
      <div class="container mx-auto max-w-4xl">
        <div class="text-center mb-12">
          <span class="inline-block px-4 py-1.5 rounded-full bg-secondary/10 text-secondary text-sm font-medium tracking-wider uppercase mb-4">
            Ils nous font confiance
          </span>
          <h2 class="text-3xl md:text-5xl font-bold text-primary">
            Ce qu'ils disent <span class="text-secondary">de nous</span>
          </h2>
        </div>

        <div class="bg-linear-to-br from-primary/5 to-tertiary/10 p-8 md:p-12 rounded-3xl border border-primary/10">
          <div class="flex flex-col md:flex-row items-center gap-8">
            <div class="w-20 h-20 rounded-full bg-secondary/20 flex items-center justify-center shrink-0 border-2 border-secondary/30">
              <i class="bx bx-buildings text-3xl text-secondary"></i>
            </div>
            <div class="flex-1 text-center md:text-left">
              <div class="flex items-center justify-center md:justify-start gap-1 text-secondary mb-2">
                <i class="bx bxs-star"></i>
                <i class="bx bxs-star"></i>
                <i class="bx bxs-star"></i>
                <i class="bx bxs-star"></i>
                <i class="bx bxs-star"></i>
              </div>
              <p class="text-gray-700 leading-relaxed italic">
                "La consultation avec Fanta a été un véritable tournant pour notre organisation.
                En une heure, elle a identifié des axes d'amélioration que nous n'avions pas vus.
                Une approche professionnelle et humaine."
              </p>
              <p class="mt-3 font-semibold text-primary">— Directeur financier, ONG Internationale</p>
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
          Prêt à <span class="text-tertiary">décoller</span> ?
        </h2>
        <p class="text-lg text-white/70 max-w-2xl mx-auto mb-8">
          Une consultation, c'est le premier pas vers une conformité renforcée
          et une performance optimisée. Contactez-nous dès maintenant.
        </p>
        <div class="flex flex-wrap justify-center gap-4">
          <a
            href="tel:+12404770564"
            class="px-8 py-3 rounded-full bg-secondary hover:bg-secondary/80 text-white font-medium transition-all duration-300 shadow-lg hover:shadow-xl hover:scale-105"
          >
            <i class="bx bx-phone mr-2"></i> Appeler maintenant
          </a>
          <a
            href="mailto:fanta@alibfasolutions.com"
            class="px-8 py-3 rounded-full bg-white/10 backdrop-blur-sm hover:bg-white/20 text-white font-medium transition-all duration-300 border border-white/20 hover:border-white/40"
          >
            <i class="bx bx-envelope mr-2"></i> Nous écrire
          </a>
        </div>
      </div>
    </section>

  </div>
</template>

<script setup lang="ts">
// ==============================================================
// 1. IMPORT DE L'IMAGE DU HERO
// ==============================================================
import heroImage from '@/assets/images/header3.jpg' // ← remplace par ton chemin

// ==============================================================
// 2. DONNÉES
// ==============================================================
import { ref } from 'vue'

interface Benefit {
  icon: string
  title: string
  description: string
}

const benefits: Benefit[] = [
  {
    icon: 'bx bx-search-alt',
    title: 'Audit flash',
    description: 'Un diagnostic rapide de votre situation pour identifier les axes d\'amélioration.'
  },
  {
    icon: 'bx bx-bullseye',
    title: 'Stratégie ciblée',
    description: 'Des recommandations concrètes et adaptées à vos enjeux spécifiques.'
  },
  {
    icon: 'bx bx-time-five',
    title: 'Gain de temps',
    description: 'Une expertise immédiate pour accélérer vos projets et éviter les erreurs.'
  },
  {
    icon: 'bx bx-shield-quarter',
    title: 'Conformité renforcée',
    description: 'Une évaluation de vos risques pour anticiper et sécuriser vos processus.'
  },
  {
    icon: 'bx bx-star',
    title: 'Sans engagement',
    description: 'Une première rencontre pour évaluer notre capacité à vous accompagner.'
  },
  {
    icon: 'bx bx-rocket',
    title: 'Performance durable',
    description: 'Des solutions qui produisent des résultats sur le long terme.'
  }
]

interface Step {
  title: string
  description: string
  duration: string
}

const steps: Step[] = [
  {
    title: 'Prise de contact',
    description: 'Vous remplissez le formulaire ou nous appelez. Nous prenons connaissance de vos besoins et de votre contexte.',
    duration: '~ 5 min'
  },
  {
    title: 'Audit flash (30 min)',
    description: 'Échange avec Fanta Cisse pour analyser votre situation, identifier les opportunités et définir les prochaines étapes.',
    duration: '~ 30 min'
  },
  {
    title: 'Proposition sur mesure',
    description: 'Vous recevez une proposition détaillée avec un périmètre défini, des livrables convenus et un calendrier précis.',
    duration: '~ 48h'
  }
]

const consultReasons: string[] = [
  '10+ ans d\'expérience dans l\'audit et la conformité.',
  'Une approche orientée résultats, pas de facturation à l\'heure.',
  'Des livrables clairs et adaptés aux dirigeants.',
  'Un accompagnement pratique du début à la fin.',
  'Une solide connaissance du secteur public et des ONG.',
  'Des solutions concrètes, pas des généralités.'
]

// ==============================================================
// 3. FORMULAIRE
// ==============================================================

interface ConsultationForm {
  name: string
  email: string
  phone: string
  organization: string
  sector: string
  consultationSubject: string
  message: string
  preferredDate: string
  preferredTime: string
}

const form = ref<ConsultationForm>({
  name: '',
  email: '',
  phone: '',
  organization: '',
  sector: '',
  consultationSubject: '',
  message: '',
  preferredDate: '',
  preferredTime: ''
})

const isSubmitting = ref(false)

const submitForm = () => {
  isSubmitting.value = true

  // Simulation d'envoi
  setTimeout(() => {
    console.log('Formulaire de consultation soumis :', form.value)
    alert('✅ Votre demande de consultation a été envoyée avec succès ! Nous vous recontacterons sous 24h pour fixer un rendez-vous.')

    // Réinitialiser le formulaire
    form.value = {
      name: '',
      email: '',
      phone: '',
      organization: '',
      sector: '',
      consultationSubject: '',
      message: '',
      preferredDate: '',
      preferredTime: ''
    }
    isSubmitting.value = false
  }, 1500)
}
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

.consultation-page section {
  animation: fade-in-up 0.8s ease-out forwards;
}

/* ============================================================
   RESPONSIVE
   ============================================================ */
@media (max-width: 640px) {
  .consultation-page .hero-title {
    font-size: 2rem;
  }
}

/* ============================================================
   ANIMATION SPIN POUR BOXICONS
   ============================================================ */
.bx-spin {
  animation: spin 1s linear infinite;
}

@keyframes spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}
</style>
