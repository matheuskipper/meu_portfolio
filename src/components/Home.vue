<script setup>
import { ref, onMounted, watch } from 'vue'
import { useI18n } from 'vue-i18n'
import About from './About.vue'
import Experience from './Experience.vue'
import Projects from './Projects.vue'
import Contact from './Contact.vue'

const { t, locale } = useI18n();
const menuItems = [
  { id: 'about', label: 'nav.about', component: About },
  { id: 'experience', label: 'nav.experience', component: Experience },
  { id: 'projects', label: 'nav.projects', component: Projects },
  { id: 'contact', label: 'nav.contact', component: Contact },
]

const activeItem = ref('about');

const fraseBoasVindas = 'Bem-vindo ao meu portfólio!';
const textoExibido = ref('');
const mostrarCursor = ref(true);
const velocidade = 100

let intervalo = null;

const digitar = () => {
  if (intervalo) clearInterval(intervalo);
  
  textoExibido.value = '';
  mostrarCursor.value = true;
  let i = 0;
  
  // Pega a frase traduzida (certifique-se de ter 'hero.welcome' nos seus arquivos JSON)
  const fraseBoasVindas = t('greeting.message');

  intervalo = setInterval(() => {
    if (i < fraseBoasVindas.length) {
      textoExibido.value += fraseBoasVindas.charAt(i)
      i++
    } else {
      clearInterval(intervalo);
      mostrarCursor.value = false;
    }
  }, velocidade)
}

watch(locale, () => {
  digitar();
});

onMounted(() => {
  digitar();
})



</script>

<template>
  <div class="mt-9 mb-4 text-center text-4xl font-tech font-bold text-gray-800 cursor-default">
    <span class="text-gray-300">{{ textoExibido }}</span>
    <span v-if="mostrarCursor" class="text-[#2E7AFF]">|</span>
  </div>
  <main class="mx-auto max-w-6xl px-4 py-6 text-gray-300 sm:px-6 lg:px-8">
    
    <nav
      aria-label="Portfolio sections"
      class="border-b border-slate-800"
    >
      <ul class="flex flex-wrap gap-x-8 justify-center">
        <li
          v-for="item in menuItems"
          :key="item.id"
        >
          <button
            type="button"
            :aria-current="activeItem === item.id ? 'page' : undefined"
            class="cursor-pointer relative px-2 pb-4 font-code text-sm tracking-wide transition-colors duration-200"
            :class="activeItem === item.id
              ? 'text-[#2E7AFF]'
              : 'text-slate-600 hover:text-slate-300'"
            @click="activeItem = item.id"
          >
            <{{ t(item.label) }}/>
            <span
              v-if="activeItem === item.id"
              class="absolute inset-x-0 bottom-0 h-px bg-[#2E7AFF]"
            />
          </button>
        </li>
      </ul>
    </nav>

    <section class="mt-8 border border-slate-800 p-6 sm:p-8">
      <component
        :is="menuItems.find((item) => item.id === activeItem).component"
      />
    </section>
  </main>
</template>

<style>
/* .btn-copiar {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 10px 16px;
  font-family: sans-serif;
  font-size: 14px;
  font-weight: 500;
  color: #ffffff;
  background-color: #2563eb;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: background-color 0.2s ease;
}
.btn-copiar:hover {
  background-color: #1d4ed8;
} */
</style>