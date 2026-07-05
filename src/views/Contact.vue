<template>
  <div class="contact-page">

    <!-- ========================================================= -->
    <!--  HERO – AVEC PHOTO IMPORTÉE                               -->
    <!-- ========================================================= -->
    <section
      class="relative text-white px-4 overflow-hidden min-h-[70vh] md:min-h-[80vh] flex items-center bg-primary/10"
    >
      <div class="absolute inset-0 w-full h-full">
        <img
          :src="heroImage"
          alt="Alibfa Solutions - Contact"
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
            Contactez-nous
          </span>
          <h1 class="text-4xl md:text-6xl lg:text-7xl font-bold leading-tight drop-shadow-lg">
            Parlons de <br class="hidden sm:block" />
            <span class="text-tertiary">votre projet</span>
          </h1>
          <p class="mt-6 text-lg md:text-xl text-white/95 max-w-3xl mx-auto leading-relaxed drop-shadow-md">
            Nous sommes à votre écoute pour répondre à vos besoins spécifiques
            et vous accompagner vers la conformité et la performance.
          </p>
          <div class="mt-8 flex flex-wrap justify-center gap-3">
            <span class="px-4 py-2 rounded-full bg-white/15 backdrop-blur-sm border border-white/20 text-sm drop-shadow-md">
              <i class="bx bx-check-circle mr-1 text-secondary"></i> Réponse rapide
            </span>
            <span class="px-4 py-2 rounded-full bg-white/15 backdrop-blur-sm border border-white/20 text-sm drop-shadow-md">
              <i class="bx bx-check-circle mr-1 text-secondary"></i> Expertise reconnue
            </span>
            <span class="px-4 py-2 rounded-full bg-white/15 backdrop-blur-sm border border-white/20 text-sm drop-shadow-md">
              <i class="bx bx-check-circle mr-1 text-secondary"></i> Accompagnement sur mesure
            </span>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  INFORMATIONS DE CONTACT – CARTE PRINCIPALE              -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-white">
      <div class="container mx-auto max-w-6xl">
        <div class="text-center mb-12">
          <span class="inline-block px-4 py-1.5 rounded-full bg-primary/10 text-primary text-sm font-medium tracking-wider uppercase mb-4">
            Nos coordonnées
          </span>
          <h2 class="text-3xl md:text-5xl font-bold text-primary">
            Entrons en <span class="text-secondary">contact</span>
          </h2>
          <p class="mt-4 text-lg text-gray-600 max-w-2xl mx-auto">
            Une question ? Un projet ? N'hésitez pas à nous contacter.
          </p>
        </div>

        <div class="grid md:grid-cols-3 gap-6">
          <!-- Téléphone -->
          <div class="bg-primary/5 p-8 rounded-2xl text-center hover:bg-primary/10 transition-all duration-300 hover:-translate-y-1 group border border-primary/10">
            <div class="w-16 h-16 mx-auto rounded-full bg-secondary/20 flex items-center justify-center group-hover:bg-secondary/40 transition-all duration-300">
              <i class="bx bx-phone text-3xl text-secondary"></i>
            </div>
            <h3 class="text-lg font-bold text-primary mt-4">Téléphone</h3>
            <a href="tel:+12404770564" class="text-gray-600 hover:text-secondary transition-colors text-lg font-medium">
              240-477-0564
            </a>
          </div>

          <!-- Email -->
          <div class="bg-primary/5 p-8 rounded-2xl text-center hover:bg-primary/10 transition-all duration-300 hover:-translate-y-1 group border border-primary/10">
            <div class="w-16 h-16 mx-auto rounded-full bg-secondary/20 flex items-center justify-center group-hover:bg-secondary/40 transition-all duration-300">
              <i class="bx bx-envelope text-3xl text-secondary"></i>
            </div>
            <h3 class="text-lg font-bold text-primary mt-4">Email</h3>
            <a href="mailto:fanta@alibfasolutions.com" class="text-gray-600 hover:text-secondary transition-colors text-lg font-medium break-all">
              fanta@alibfasolutions.com
            </a>
          </div>

          <!-- Localisation -->
          <div class="bg-primary/5 p-8 rounded-2xl text-center hover:bg-primary/10 transition-all duration-300 hover:-translate-y-1 group border border-primary/10">
            <div class="w-16 h-16 mx-auto rounded-full bg-secondary/20 flex items-center justify-center group-hover:bg-secondary/40 transition-all duration-300">
              <i class="bx bx-map text-3xl text-secondary"></i>
            </div>
            <h3 class="text-lg font-bold text-primary mt-4">Localisation</h3>
            <p class="text-gray-600 text-lg font-medium">
              Burtonsville, Maryland, USA
            </p>
          </div>
        </div>

        <!-- Badges -->
        <div class="mt-8 flex flex-wrap justify-center gap-3">
          <span class="px-4 py-2 rounded-full bg-primary/5 border border-primary/10 text-sm text-gray-700">
            <i class="bx bx-barcode mr-1 text-secondary"></i> UEI : E36TBCQKQ4J6
          </span>
          <span class="px-4 py-2 rounded-full bg-primary/5 border border-primary/10 text-sm text-gray-700">
            <i class="bx bx-barcode mr-1 text-secondary"></i> CAGE : 18YF4
          </span>
          <span class="px-4 py-2 rounded-full bg-secondary/10 border border-secondary/20 text-sm text-gray-700">
            <i class="bx bx-check-circle mr-1 text-secondary"></i> Minority &amp; Woman‑owned
          </span>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  CONTACT – FANTA CISSE                                    -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-senary">
      <div class="container mx-auto max-w-4xl">
        <div class="bg-white p-8 md:p-12 rounded-3xl shadow-xl border border-gray-100">
          <div class="flex flex-col md:flex-row items-center gap-8">
            <!-- Avatar -->
            <div class="w-32 h-32 md:w-40 md:h-40 rounded-full bg-linear-to-br from-secondary/30 to-secondary/10 flex items-center justify-center border-4 border-secondary/30 shrink-0">
              <span class="text-5xl font-bold text-primary">FC</span>
            </div>
            <!-- Infos -->
            <div class="flex-1 text-center md:text-left">
              <h3 class="text-2xl md:text-3xl font-bold text-primary">Fanta Cisse</h3>
              <p class="text-secondary font-medium">Consultante principale (Managing Consultant)</p>
              <p class="text-gray-600 mt-2 leading-relaxed">
                Forte de plus de 10 ans d'expérience dans le domaine de l'audit et de la conformité,
                Fanta accompagne les organisations vers l'excellence opérationnelle.
              </p>
              <div class="mt-4 flex flex-wrap justify-center md:justify-start gap-4 text-sm">
                <div class="flex items-center gap-2 text-gray-600">
                  <i class="bx bx-map text-secondary"></i>
                  Burtonsville, Maryland
                </div>
                <div class="flex items-center gap-2 text-gray-600">
                  <i class="bx bx-envelope text-secondary"></i>
                  <a href="mailto:fanta@alibfasolutions.com" class="hover:text-primary transition">fanta@alibfasolutions.com</a>
                </div>
                <div class="flex items-center gap-2 text-gray-600">
                  <i class="bx bx-phone text-secondary"></i>
                  <a href="tel:2404770564" class="hover:text-primary transition">240-477-0564</a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  FORMULAIRE DE CONTACT                                    -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-white">
      <div class="container mx-auto max-w-4xl">
        <div class="text-center mb-12">
          <span class="inline-block px-4 py-1.5 rounded-full bg-secondary/10 text-secondary text-sm font-medium tracking-wider uppercase mb-4">
            Écrivez-nous
          </span>
          <h2 class="text-3xl md:text-5xl font-bold text-primary">
            Envoyez-nous un <span class="text-secondary">message</span>
          </h2>
          <p class="mt-4 text-lg text-gray-600 max-w-2xl mx-auto">
            Nous vous répondrons dans les meilleurs délais.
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
              Téléphone
            </label>
            <input
              id="phone"
              v-model="form.phone"
              type="tel"
              class="w-full px-4 py-3 rounded-xl bg-white border border-gray-200 focus:border-secondary focus:ring-2 focus:ring-secondary/20 transition-all duration-300 outline-none"
              placeholder="+1 240-477-0564"
            />
          </div>

          <!-- Sujet -->
          <div class="mt-6">
            <label for="subject" class="block text-sm font-medium text-gray-700 mb-2">
              Sujet <span class="text-red-500">*</span>
            </label>
            <select
              id="subject"
              v-model="form.subject"
              required
              class="w-full px-4 py-3 rounded-xl bg-white border border-gray-200 focus:border-secondary focus:ring-2 focus:ring-secondary/20 transition-all duration-300 outline-none"
            >
              <option value="">Sélectionnez un sujet</option>
              <option value="consultation">Demande de consultation</option>
              <option value="audit">Service d'audit</option>
              <option value="conformite">Suivi de conformité</option>
              <option value="risques">Gestion des risques</option>
              <option value="autre">Autre</option>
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
              placeholder="Décrivez votre projet ou votre demande..."
            ></textarea>
          </div>

          <!-- Bouton d'envoi -->
          <div class="mt-8 text-center">
            <button
              type="submit"
              class="px-10 py-4 rounded-full bg-secondary hover:bg-secondary/80 text-white font-semibold transition-all duration-300 shadow-lg hover:shadow-xl hover:scale-105"
              :disabled="isSubmitting"
            >
              <span v-if="!isSubmitting">
                <i class="bx bx-send mr-2"></i> Envoyer le message
              </span>
              <span v-else>
                <i class="bx bx-loader-alt bx-spin mr-2"></i> Envoi en cours...
              </span>
            </button>
            <p class="mt-3 text-xs text-gray-500">
              <i class="bx bx-lock-alt mr-1"></i> Vos informations sont confidentielles.
            </p>
          </div>
        </form>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  LOCALISATION – CARTE                                   -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-senary">
      <div class="container mx-auto max-w-6xl">
        <div class="text-center mb-12">
          <span class="inline-block px-4 py-1.5 rounded-full bg-primary/10 text-primary text-sm font-medium tracking-wider uppercase mb-4">
            Où nous trouver
          </span>
          <h2 class="text-3xl md:text-5xl font-bold text-primary">
            Notre <span class="text-secondary">localisation</span>
          </h2>
          <p class="mt-4 text-lg text-gray-600 max-w-2xl mx-auto">
            Basés à Burtonsville, Maryland, nous intervenons à distance et sur site.
          </p>
        </div>

     <!-- Carte intégrée Google Maps -->
<div class="rounded-3xl overflow-hidden shadow-xl border border-gray-200">
  <iframe
    src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3097.0!2d-76.9324!3d39.1109!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x89b7d5e8c5a5d5e5%3A0x5b5c5d5e5f5g5h5!2sBurtonsville%2C%20Maryland!5e0!3m2!1sfr!2sus!4v1700000000000!5m2!1sfr!2sus"
    width="100%"
    height="400"
    style="border:0;"
    allowfullscreen
    loading="lazy"
    referrerpolicy="no-referrer-when-downgrade"
    class="w-full"
    title="Carte Alibfa Solutions"
  ></iframe>
</div>

        <div class="mt-6 grid grid-cols-1 sm:grid-cols-3 gap-4 text-center max-w-3xl mx-auto">
          <div class="bg-white p-4 rounded-xl shadow-sm border border-gray-100">
            <i class="bx bx-map text-secondary text-2xl"></i>
            <p class="text-sm text-gray-600 mt-1">Burtonsville, Maryland</p>
          </div>
          <div class="bg-white p-4 rounded-xl shadow-sm border border-gray-100">
            <i class="bx bx-laptop text-secondary text-2xl"></i>
            <p class="text-sm text-gray-600 mt-1">Interventions à distance</p>
          </div>
          <div class="bg-white p-4 rounded-xl shadow-sm border border-gray-100">
            <i class="bx bx-building text-secondary text-2xl"></i>
            <p class="text-sm text-gray-600 mt-1">Disponible sur site</p>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!--  HORAIRES ET DISPONIBILITÉ                               -->
    <!-- ========================================================= -->
    <section class="py-16 px-4 bg-white">
      <div class="container mx-auto max-w-4xl">
        <div class="grid md:grid-cols-2 gap-8">
          <div class="text-center md:text-left">
            <span class="inline-block px-4 py-1.5 rounded-full bg-secondary/10 text-secondary text-sm font-medium tracking-wider uppercase mb-4">
              Disponibilité
            </span>
            <h3 class="text-2xl font-bold text-primary">Nos horaires</h3>
            <ul class="mt-4 space-y-2 text-gray-600">
              <li class="flex justify-between border-b border-gray-100 pb-2">
                <span>Lundi - Vendredi</span>
                <span class="font-medium text-primary">9h00 - 18h00 EST</span>
              </li>
              <li class="flex justify-between border-b border-gray-100 pb-2">
                <span>Samedi</span>
                <span class="font-medium text-gray-400">Fermé</span>
              </li>
              <li class="flex justify-between">
                <span>Dimanche</span>
                <span class="font-medium text-gray-400">Fermé</span>
              </li>
            </ul>
            <p class="mt-4 text-sm text-gray-500">
              <i class="bx bx-time-five text-secondary mr-1"></i>
              Nous nous adaptons à vos contraintes horaires.
            </p>
          </div>
          <div class="bg-senary p-8 rounded-2xl border border-primary/10 text-center">
            <i class="bx bx-phone-call text-4xl text-secondary"></i>
            <h3 class="text-xl font-bold text-primary mt-3">Urgence ?</h3>
            <p class="text-gray-600 mt-2">
              Pour une demande urgente, contactez-nous directement par téléphone.
            </p>
            <a
              href="tel:+12404770564"
              class="inline-block mt-4 px-6 py-3 rounded-full bg-secondary text-white font-medium hover:bg-secondary/80 transition-all duration-300 shadow-md hover:shadow-lg"
            >
              <i class="bx bx-phone mr-2"></i> Appeler maintenant
            </a>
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
          Prêt à <span class="text-tertiary">avancer</span> ?
        </h2>
        <p class="text-lg text-white/70 max-w-2xl mx-auto mb-8">
          Contactez-nous dès aujourd'hui pour échanger sur vos besoins et découvrir
          comment Alibfa Solutions peut vous accompagner vers la conformité et la performance.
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
import heroImage from '@/assets/images/contrat.jpg' // ← remplace par ton chemin

// ==============================================================
// 2. DONNÉES DU FORMULAIRE
// ==============================================================
import { ref } from 'vue'

interface ContactForm {
  name: string
  email: string
  phone: string
  subject: string
  message: string
}

const form = ref<ContactForm>({
  name: '',
  email: '',
  phone: '',
  subject: '',
  message: ''
})

const isSubmitting = ref(false)

// ==============================================================
// 3. LOGIQUE DE SOUMISSION
// ==============================================================
const submitForm = () => {
  isSubmitting.value = true

  // Simulation d'envoi
  setTimeout(() => {
    console.log('Formulaire soumis :', form.value)
    alert('✅ Votre message a été envoyé avec succès ! Nous vous répondrons dans les plus brefs délais.')

    // Réinitialiser le formulaire
    form.value = {
      name: '',
      email: '',
      phone: '',
      subject: '',
      message: ''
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

.contact-page section {
  animation: fade-in-up 0.8s ease-out forwards;
}

/* ============================================================
   RESPONSIVE
   ============================================================ */
@media (max-width: 640px) {
  .contact-page .hero-title {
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
