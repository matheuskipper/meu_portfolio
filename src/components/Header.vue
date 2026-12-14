<script setup>
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'
import { ref } from 'vue'

const { locale } = useI18n()

const currentLocale = computed(() => locale.value)

const toggleLanguage = () => {
  const newLocale = locale.value === 'pt' ? 'en' : 'pt'
  locale.value = newLocale
  localStorage.setItem('user-locale', newLocale)
}

const copiarEmail = () => {
  const email = document.getElementById('btn-copiar').dataset.email;
  const emailElement = document.getElementById('btn-copiar'); 
  navigator.clipboard.writeText(email).then(() => {
    const textoBtn = document.getElementById('texto-btn');
    emailElement.style.backgroundColor = '#2E7AFF';
    emailElement.style.borderColor = '#2E7AFF';
    setTimeout(() => {
      emailElement.style.backgroundColor = '';
      emailElement.style.borderColor = '';
    }, 2000);
    emailCopiado.value = true;
    setTimeout(() => {
      emailCopiado.value = false;
    }, 2000);
  });
}
const emailCopiado = ref(false);

const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' });
}
</script>

<template>
    <header class="relative border-b border-[#2E7AFF] px-6 py-14 text-slate-400 sm:px-10 lg:px-12">
      <div class="fixed inset-x-0 top-0 z-50 flex items-center border-b border-slate-800 bg-[#16171d] px-6 py-3 sm:px-10 lg:px-12">
      <img 
      src="/src/assets/logo_portfolio.png" 
      width="30" 
      v-on:click="scrollToTop"
      class="cursor-pointer">
        <button
        @click="toggleLanguage"
        class="ml-auto rounded bg-gray-800 px-4 py-1
             text-sm text-white transition border border-gray-600 cursor-pointer
             hover:border-[#2E7AFF] hover:text-[#2E7AFF] hover:border"
      >
        {{ currentLocale === 'pt' ? 'EN 🇺🇸' : 'PT 🇧🇷' }}
      </button>
      </div>
      <div class="mx-auto grid max-w-6xl items-center gap-10 md:grid-cols-[minmax(0,1fr)_20rem] md:gap-16 lg:grid-cols-[minmax(0,1fr)_22rem] mt-5">
        <div class="order-2 text-center md:order-1 md:text-left">
          <h1 class="font-tech text-4xl font-bold text-slate-200 sm:text-5xl lg:text-6xl">
            <span class="font-geist text-[#2E7AFF]">&lt;</span>{{ $t('header.name') }}
            <span class="font-geist text-[#2E7AFF]">/&gt;</span>
            <span class="animate-blink font-code font-bold text-[#2E7AFF]">_</span>
          </h1>
          <h2 class="mt-5 font-code text-base text-slate-300 sm:text-lg">
            <span class="font-geist text-sm text-[#2E7AFF]">{{ '</> ' }}</span>{{ $t('header.ocupation') }}
          </h2>
          <div class="mt-5 flex flex-wrap justify-center gap-2 md:justify-start cursor-default">
            <span class="border border-slate-700 px-2 py-1 font-code text-xs text-slate-400">Vue.js</span>
            <span class="border border-slate-700 px-2 py-1 font-code text-xs text-slate-400">React</span>
            <span class="border border-slate-700 px-2 py-1 font-code text-xs text-slate-400">Tailwind CSS</span>
            <span class="border border-slate-700 px-2 py-1 font-code text-xs text-slate-400">TypeScript</span>
            <span class="border border-slate-700 px-2 py-1 font-code text-xs text-slate-400">Node.js</span>
          </div>
          <p class="mt-7 max-w-2xl text-pretty font-geist text-base leading-7 text-slate-400">
            {{ $t('header.description') }}
          </p>
          <p class="mt-6 font-code text-xs text-slate-500">
            <i class="bi bi-geo-alt-fill"></i> {{ $t('header.location') }}
          </p>


    <div class="flex gap-6 mt-8 text-gray-300 flex-wrap">
      <a 
      href="/arquivos/cv-ptbr-matheusipper.pdf"  
      target="_blank" 
      class="p-3 font-code text-md border rounded-xs border-[#2E7AFF] hover:bg-[#2E7AFF] transition duration-300">
        Resumo • PT
      </a>
      <a 
      href="/arquivos/cv-en-matheuskipper.pdf" 
      target="_blank" 
      class="p-3 font-code text-md rounded-xs border border-[#2E7AFF] hover:bg-[#2E7AFF] transition duration-300">
        Resume • EN
      </a>
      <button type="button" id="btn-copiar" class="inline-flex items-center gap-2 p-3 text-md cursor-pointer rounded-xs border border-gray-300 hover:border-[#2E7AFF] transition duration-300" data-email="matheuskipper9@gmail.com" @click="copiarEmail">
        <svg v-if="!emailCopiado" xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect>
        <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path>
        </svg>
        <svg v-else xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M20 6 9 17l-5-5"></path>
        </svg>
      <span id="texto-btn" class="font-code">{{ emailCopiado ? $t('header.copiedEmail') : $t('header.copyEmail') }}</span>
    </button>
    </div>
        </div>
        

        <div class="order-1 w-full max-w-md justify-self-center border border-[#2E7AFF] bg-[#101117] md:order-2 transition-shadow duration-300 ease-in-out hover:shadow-[0_0_35px_rgba(46,122,255,0.4)] cursor-default">
          <div class="flex items-center justify-between border-b border-slate-700 px-4 py-3">
            <div class="flex gap-1.5" aria-hidden="true">
              <span class="h-2.5 w-2.5 rounded-full bg-red-400"></span>
              <span class="h-2.5 w-2.5 rounded-full bg-yellow-400"></span>
              <span class="h-2.5 w-2.5 rounded-full bg-green-400"></span>
            </div>
            <span class="font-code text-[10px] text-slate-500">Portfolio.vue</span>
          </div>
          <div class="min-h-80 overflow-x-auto p-5 font-code text-[11px] leading-6 text-slate-400 sm:p-6">
            <p><span class="mr-4 text-slate-600">1</span><span class="text-[#2E7AFF]">&lt;template&gt;</span></p>
            <p><span class="mr-4 text-slate-600">2</span>  <span class="text-[#2E7AFF]">&lt;section</span> <span class="text-emerald-400">class</span>=<span class="text-amber-300">"portfolio"</span><span class="text-[#2E7AFF]">&gt;</span></p>
            <p><span class="mr-4 text-slate-600">3</span>    <span class="text-[#2E7AFF]">&lt;h1&gt;</span>{{ $t('header.codeBlockH1') }}<span class="text-[#2E7AFF]">&lt;/h1&gt;</span></p>
            <p><span class="mr-4 text-slate-600">4</span>    <span class="text-[#2E7AFF]">&lt;p&gt;</span>{{ $t('header.codeBlockP') }}<span class="text-[#2E7AFF]">&lt;/p&gt;</span></p>
            <p><span class="mr-4 text-slate-600">5</span>  <span class="text-[#2E7AFF]">&lt;/section&gt;</span></p>
            <p><span class="mr-4 text-slate-600">6</span><span class="text-[#2E7AFF]">&lt;/template&gt;</span></p>
            <p><span class="mr-4 text-slate-600">7</span></p>
            <p><span class="mr-4 text-slate-600">8</span><span class="text-[#2E7AFF]">&lt;script setup&gt;</span></p>
            <p><span class="mr-4 text-slate-600">9</span>  <span class="text-violet-400">const</span> stack = [<span class="text-amber-300">'Vue'</span>, <span class="text-amber-300">'React'</span>]</p>
            <p><span class="mr-4 text-slate-600">10</span><span class="text-[#2E7AFF]">&lt;/script&gt;</span></p>
            <p class="mt-3"><span class="mr-4 text-slate-600">11</span></p>
          </div>
        </div>
      </div>
    </header>
</template>

<style scoped>
@keyframes blink {
  50% {
    opacity: 0;
  }
}

.animate-blink {
  animation: blink 1s step-end infinite;
}
</style>