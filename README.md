# -para-ti-
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <meta name="robots" content="noindex, nofollow" />
  <title>para ti🩷</title>
  <meta name="description" content="Un calendario de adviento mágico de veinticuatro noches de invierno, cartas selladas y recuerdos." />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>

  <!-- Tipografías Medievales, Caligráficas y de Fantasía -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel+Decorative:wght@700;900&family=Cinzel:wght@500;600;700;800&family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500;1,600&family=Great+Vibes&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">

  <style>
    :root {
      --gold: #d4af37;
      --gold-bright: #f3e5ab;
      --gold-dim: rgba(212, 175, 55, 0.38);
      --gold-glow: rgba(212, 175, 55, 0.45);
    }

    * { box-sizing: border-box; }
    :root { padding-top: env(safe-area-inset-top, 0px); padding-bottom: env(safe-area-inset-bottom, 0px); }

    body {
      font-family: 'Cormorant Garamond', serif;
      min-height: 100vh;
      overflow-x: hidden;
      transition: background 0.9s ease, color 0.5s ease;
    }

    .font-decorative { font-family: 'Cinzel Decorative', serif; }
    .font-cinzel { font-family: 'Cinzel', serif; }
    .font-cormorant { font-family: 'Cormorant Garamond', serif; }
    .font-script { font-family: 'Great Vibes', cursive; }
    .font-ui { font-family: 'Inter', sans-serif; }

    /* ============================================================
       REINOS TEMÁTICOS DE INVIERNO Y NAVIDAD
       ============================================================ */
    body.theme-hogwarts {
      background:
        radial-gradient(circle at 50% 0%, rgba(122, 24, 48, 0.65) 0%, transparent 55%),
        radial-gradient(circle at 15% 85%, rgba(20, 68, 46, 0.45) 0%, transparent 50%),
        linear-gradient(180deg, #1b0c18 0%, #120814 55%, #09040b 100%);
    }

    body.theme-narnia {
      background:
        radial-gradient(circle at 50% 0%, rgba(36, 78, 128, 0.65) 0%, transparent 58%),
        radial-gradient(circle at 85% 80%, rgba(176, 212, 232, 0.18) 0%, transparent 45%),
        linear-gradient(180deg, #0c1b30 0%, #081222 55%, #040912 100%);
    }

    body.theme-medieval {
      background:
        radial-gradient(circle at 50% 0%, rgba(105, 22, 39, 0.7) 0%, transparent 58%),
        radial-gradient(circle at 50% 100%, rgba(138, 96, 36, 0.25) 0%, transparent 50%),
        linear-gradient(180deg, #210a12 0%, #14060c 55%, #0a0306 100%);
    }

    /* ============================================================
       MARCO ARQUITECTÓNICO EXTERIOR DEL CALENDARIO
       ============================================================ */
    .manuscript-outer-frame {
      position: relative;
      border: 1px solid rgba(212, 175, 55, 0.42);
      box-shadow:
        0 25px 70px rgba(0, 0, 0, 0.75),
        inset 0 0 40px rgba(212, 175, 55, 0.08);
      background: rgba(12, 8, 18, 0.42);
      backdrop-filter: blur(6px);
    }

    .manuscript-inner-border {
      position: relative;
      border: 1px solid rgba(212, 175, 55, 0.25);
    }

    /* ============================================================
       TARJETAS DE PUERTAS DEL CALENDARIO (1 AL 24)
       ============================================================ */
    .door-tile {
      aspect-ratio: 1 / 1.18;
      position: relative;
      border-radius: 14px;
      transition: transform 0.38s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.38s ease, border-color 0.38s ease;
      overflow: hidden;
    }

    body.theme-hogwarts .door-tile {
      background: linear-gradient(155deg, rgba(46, 20, 38, 0.9) 0%, rgba(19, 10, 22, 0.96) 100%);
      border: 1.5px solid rgba(212, 175, 55, 0.48);
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.55), inset 0 0 18px rgba(212, 175, 55, 0.12);
    }

    body.theme-narnia .door-tile {
      background: linear-gradient(155deg, rgba(20, 44, 74, 0.9) 0%, rgba(9, 20, 36, 0.96) 100%);
      border: 1.5px solid rgba(186, 224, 242, 0.5);
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.55), inset 0 0 18px rgba(186, 224, 242, 0.14);
    }

    body.theme-medieval .door-tile {
      background: linear-gradient(155deg, rgba(58, 17, 28, 0.9) 0%, rgba(22, 7, 12, 0.96) 100%);
      border: 1.5px solid rgba(212, 175, 55, 0.52);
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.55), inset 0 0 18px rgba(212, 175, 55, 0.14);
    }

    .door-tile:hover {
      transform: translateY(-6px) scale(1.025);
      border-color: var(--gold);
      box-shadow: 0 18px 34px rgba(212, 175, 55, 0.28), inset 0 0 24px rgba(212, 175, 55, 0.22);
    }

    .door-tile.is-locked {
      opacity: 0.72;
      filter: saturate(0.6);
    }

    .door-tile.is-opened {
      border-color: var(--gold);
      background: linear-gradient(155deg, rgba(74, 48, 22, 0.88) 0%, rgba(28, 16, 11, 0.96) 100%);
    }

    /* Estilos de marco individual en el Pergamino Abierto */
    .scroll-frame-royal {
      border: 3px double #d4af37;
      box-shadow: 0 0 55px rgba(212, 175, 55, 0.35), inset 0 0 25px rgba(212, 175, 55, 0.18);
    }
    .scroll-frame-holly {
      border: 3px solid #2d6a4f;
      outline: 2px solid #d4af37;
      outline-offset: -7px;
      box-shadow: 0 0 55px rgba(45, 106, 79, 0.45), inset 0 0 25px rgba(212, 175, 55, 0.18);
    }
    .scroll-frame-frost {
      border: 3px solid #bae6fd;
      outline: 1.5px solid rgba(255, 255, 255, 0.65);
      outline-offset: -7px;
      box-shadow: 0 0 55px rgba(125, 211, 252, 0.4), inset 0 0 30px rgba(186, 230, 253, 0.2);
    }
    .scroll-frame-wax {
      border: 3px solid #8b1e24;
      outline: 2px dashed #d4af37;
      outline-offset: -8px;
      box-shadow: 0 0 55px rgba(139, 30, 36, 0.45), inset 0 0 25px rgba(139, 30, 36, 0.15);
    }
    .scroll-frame-gothic {
      border: 4px ridge #d4af37;
      box-shadow: 0 0 60px rgba(0, 0, 0, 0.85), inset 0 0 35px rgba(212, 175, 55, 0.24);
    }

    /* Marcos para fotografías dentro del pergamino */
    .photo-frame-gold {
      border: 2px solid #d4af37;
      padding: 6px;
      background: rgba(212, 175, 55, 0.12);
      border-radius: 12px;
    }
    .photo-frame-cameo {
      border: 3px double #d4af37;
      padding: 8px;
      background: rgba(212, 175, 55, 0.14);
      border-radius: 9999px;
      max-width: 290px;
      aspect-ratio: 1 / 1;
      margin-left: auto;
      margin-right: auto;
    }
    .photo-frame-cameo img {
      border-radius: 9999px;
      height: 100%;
    }
    .photo-frame-polaroid {
      background: #fdfbf7;
      color: #2c1810;
      padding: 12px 12px 28px 12px;
      border-radius: 6px;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.45);
      border: 1px solid #e6dcc8;
    }

    /* Animación de despliegue de pergamino */
    @keyframes scrollUnfurl {
      0% { opacity: 0; transform: scale(0.92) translateY(18px); }
      100% { opacity: 1; transform: scale(1) translateY(0); }
    }
    .animate-unfurl {
      animation: scrollUnfurl 0.42s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    /* Scrollbar refinado */
    ::-webkit-scrollbar { width: 7px; height: 7px; }
    ::-webkit-scrollbar-track { background: rgba(12, 8, 18, 0.6); }
    ::-webkit-scrollbar-thumb { background: rgba(212, 175, 55, 0.45); border-radius: 999px; }
    ::-webkit-scrollbar-thumb:hover { background: rgba(212, 175, 55, 0.8); }
  </style>
</head>
<body class="theme-hogwarts text-[#f8f1e5] selection:bg-[#d4af37] selection:text-[#140f1d]">

  <!-- Lienzo de nieve invernal y brasas doradas -->
  <canvas id="atmosphereCanvas" class="fixed inset-0 pointer-events-none z-0"></canvas>

  <!-- Barra superior minimalista: estado de sincronización y llave de acceso al Taller -->
  <div class="fixed top-3 left-3 right-3 z-30 flex items-center justify-between pointer-events-none">
    <div id="syncStatusPill" style="display:none" class="pointer-events-auto flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-black/45 backdrop-blur-md border border-[#d4af37]/30 text-[11px] font-cinzel tracking-wider text-[#f3e5ab]/85 shadow-lg">
      <span id="syncLed" class="w-2 h-2 rounded-full bg-amber-400 animate-pulse"></span>
      <span id="syncLabel">Enlace Mágico Listo</span>
    </div>

    <button id="workshopTriggerBtn" type="button" style="display:none" title="Taller del Creador"
      class="pointer-events-auto w-10 h-10 rounded-full bg-black/45 hover:bg-[#d4af37]/25 backdrop-blur-md border border-[#d4af37]/40 hover:border-[#d4af37] text-[#d4af37] flex items-center justify-center transition-all duration-300 shadow-lg">
      <!-- Icono SVG Llave Antigua -->
      <svg id="workshopKeySvg" class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
        <circle cx="7.5" cy="15.5" r="4.5"></circle>
        <path d="M10.8 12.2L20 3"></path>
        <path d="M17 6l3 3"></path>
        <path d="M14.5 8.5l2.5 2.5"></path>
      </svg>
    </button>
  </div>

  <!-- =====================================================================
       VISTA 1: CALENDARIO PARA ELLA (MODO SOLO LECTURA INMERSIVO)
       ===================================================================== -->
  <main id="readerView" class="relative z-10 max-w-6xl mx-auto px-3 sm:px-6 pt-16 pb-20">
    <div class="manuscript-outer-frame rounded-3xl p-2 sm:p-3">
      <div class="manuscript-inner-border rounded-2xl px-4 sm:px-8 md:px-12 py-8 sm:py-12">

        <!-- Filigranas SVG en las 4 esquinas del marco exterior -->
        <svg class="w-12 h-12 sm:w-16 sm:h-16 text-[#d4af37]/75 absolute top-2 left-2 pointer-events-none" viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="1.4">
          <path d="M4 60V16C4 9.373 9.373 4 16 4H60"/>
          <path d="M10 48V20C10 14.477 14.477 10 20 10H48"/>
          <circle cx="16" cy="16" r="3" fill="currentColor"/>
          <path d="M16 16C24 16 28 10 28 4M16 16C16 24 10 28 4 28"/>
        </svg>
        <svg class="w-12 h-12 sm:w-16 sm:h-16 text-[#d4af37]/75 absolute top-2 right-2 pointer-events-none scale-x-[-1]" viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="1.4">
          <path d="M4 60V16C4 9.373 9.373 4 16 4H60"/>
          <path d="M10 48V20C10 14.477 14.477 10 20 10H48"/>
          <circle cx="16" cy="16" r="3" fill="currentColor"/>
          <path d="M16 16C24 16 28 10 28 4M16 16C16 24 10 28 4 28"/>
        </svg>
        <svg class="w-12 h-12 sm:w-16 sm:h-16 text-[#d4af37]/75 absolute bottom-2 left-2 pointer-events-none scale-y-[-1]" viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="1.4">
          <path d="M4 60V16C4 9.373 9.373 4 16 4H60"/>
          <path d="M10 48V20C10 14.477 14.477 10 20 10H48"/>
          <circle cx="16" cy="16" r="3" fill="currentColor"/>
          <path d="M16 16C24 16 28 10 28 4M16 16C16 24 10 28 4 28"/>
        </svg>
        <svg class="w-12 h-12 sm:w-16 sm:h-16 text-[#d4af37]/75 absolute bottom-2 right-2 pointer-events-none scale-[-1]" viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="1.4">
          <path d="M4 60V16C4 9.373 9.373 4 16 4H60"/>
          <path d="M10 48V20C10 14.477 14.477 10 20 10H48"/>
          <circle cx="16" cy="16" r="3" fill="currentColor"/>
          <path d="M16 16C24 16 28 10 28 4M16 16C16 24 10 28 4 28"/>
        </svg>

        <!-- Cabecera Heráldica Navideña -->
        <header class="text-center mb-10">
          <!-- Emblema SVG Dinámico según Reino -->
          <div id="realmCrestContainer" class="flex justify-center mb-4 text-[#d4af37] drop-shadow-[0_0_16px_rgba(212,175,55,0.5)]">
            <!-- Se inyecta SVG ornamental -->
          </div>

          <div class="inline-flex items-center gap-3 px-4 py-1 rounded-full border border-[#d4af37]/35 bg-[#d4af37]/10 mb-3">
            <span class="w-1.5 h-1.5 rotate-45 bg-[#d4af37]"></span>
            <span id="christmasCountdownText" class="font-cinzel text-xs sm:text-sm tracking-[0.18em] uppercase text-[#f3e5ab]">
              Adviento de Invierno
            </span>
            <span class="w-1.5 h-1.5 rotate-45 bg-[#d4af37]"></span>
          </div>

          <h1 id="calMainTitle" class="font-decorative text-3xl sm:text-4xl md:text-5xl font-bold text-[#d4af37] tracking-wide leading-tight drop-shadow-[0_2px_20px_rgba(212,175,55,0.45)]">
            Crónicas de Adviento
          </h1>

          <p id="calMainSubtitle" class="font-cormorant text-xl sm:text-2xl italic text-[#f3e5ab]/95 mt-3 max-w-2xl mx-auto leading-relaxed">
            Veinticuatro noches de invierno selladas con encantamientos, música y recuerdos para ti
          </p>

          <!-- Divisor ornamental navideño -->
          <div class="flex items-center justify-center gap-3 mt-6 text-[#d4af37]/70">
            <span class="h-[1px] w-16 sm:w-28 bg-gradient-to-r from-transparent to-[#d4af37]"></span>
            <svg class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor">
              <path d="M12 2L14.2 9.8L22 12L14.2 14.2L12 22L9.8 14.2L2 12L9.8 9.8L12 2Z"/>
            </svg>
            <span class="h-[1px] w-16 sm:w-28 bg-gradient-to-l from-transparent to-[#d4af37]"></span>
          </div>
        </header>

        <!-- Cuadrícula de las 24 Puertas -->
        <section id="doorsGrid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-6 gap-4 sm:gap-5">
          <!-- Generado por JS -->
        </section>

      </div>
    </div>
  </main>

  <!-- =====================================================================
       VISTA 2: TALLER DEL CREADOR (EDITOR PRIVADO EN TIEMPO REAL)
       ===================================================================== -->
  <section id="workshopView" class="hidden relative z-10 max-w-6xl mx-auto px-4 pt-16 pb-24 font-ui">
    <div class="bg-[#181024]/95 border-2 border-[#d4af37] rounded-3xl p-6 md:p-8 mb-8 shadow-2xl backdrop-blur-md">
      <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4 border-b border-[#d4af37]/30 pb-5 mb-6">
        <div>
          <span class="text-xs font-cinzel uppercase tracking-[0.2em] text-[#d4af37]">Edición Sincronizada en Tiempo Real</span>
          <h2 class="font-decorative text-2xl sm:text-3xl text-[#f3e5ab] mt-1">Taller del Creador</h2>
          <p class="text-sm text-[#cbbbd9] mt-1">
            Personaliza cada noche de diciembre. Todos tus cambios se guardan en la nube y aparecen al instante en el enlace de ella.
          </p>
        </div>

        <div class="flex flex-wrap gap-2.5">
          <button id="copyCleanLinkBtn" type="button"
            class="px-4 py-2.5 rounded-xl bg-[#d4af37]/15 hover:bg-[#d4af37]/30 border border-[#d4af37] text-[#f3e5ab] text-xs sm:text-sm font-semibold flex items-center gap-2 transition">
            <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"/>
              <path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"/>
            </svg>
            Copiar Enlace Limpio para Ella
          </button>

          <button id="shareHelpBtn" type="button"
            class="px-3.5 py-2.5 rounded-xl bg-white/5 hover:bg-white/15 border border-[#d4af37]/40 text-[#f3e5ab] text-xs sm:text-sm font-medium flex items-center gap-2 transition">
            <svg class="w-4 h-4 text-[#d4af37]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <circle cx="12" cy="12" r="10"/><path d="M12 16v-4"/><path d="M12 8h.01"/>
            </svg>
            Cómo Compartir sin Errores
          </button>

          <button id="returnReaderBtn" type="button"
            class="px-4 py-2.5 rounded-xl bg-gradient-to-r from-[#b8860b] to-[#d4af37] text-[#140f1d] text-xs sm:text-sm font-bold flex items-center gap-2 shadow-lg hover:brightness-110 transition">
            <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
              <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/><circle cx="12" cy="12" r="3"/>
            </svg>
            Ver Vista de Ella
          </button>
        </div>
      </div>

      <!-- Ajustes Generales del Reino -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4 items-end">
        <div>
          <label class="block text-xs font-cinzel text-[#f3e5ab] mb-1.5">Título Principal</label>
          <input type="text" id="cfgTitle" placeholder="Crónicas de Adviento"
            class="w-full px-3.5 py-2.5 rounded-xl bg-[#0e0916] border border-[#d4af37]/45 text-white text-sm focus:outline-none focus:border-[#d4af37]" />
        </div>

        <div>
          <label class="block text-xs font-cinzel text-[#f3e5ab] mb-1.5">Subtítulo Dedicatoria</label>
          <input type="text" id="cfgSubtitle" placeholder="Veinticuatro noches de invierno para ti"
            class="w-full px-3.5 py-2.5 rounded-xl bg-[#0e0916] border border-[#d4af37]/45 text-white text-sm focus:outline-none focus:border-[#d4af37]" />
        </div>

        <div>
          <label class="block text-xs font-cinzel text-[#f3e5ab] mb-1.5">Reino Navideño</label>
          <select id="cfgTheme"
            class="w-full px-3.5 py-2.5 rounded-xl bg-[#0e0916] border border-[#d4af37]/45 text-white text-sm focus:outline-none focus:border-[#d4af37]">
            <option value="hogwarts">Gran Comedor en Navidad (Hogwarts)</option>
            <option value="narnia">Invierno Eterno y Farol (Narnia)</option>
            <option value="medieval">Corte Real de Invierno (Medieval)</option>
          </select>
        </div>

        <div>
          <label class="block text-xs font-cinzel text-[#f3e5ab] mb-1.5">Regla de Apertura</label>
          <select id="cfgUnlockMode"
            class="w-full px-3.5 py-2.5 rounded-xl bg-[#0e0916] border border-[#d4af37]/45 text-white text-sm focus:outline-none focus:border-[#d4af37]">
            <option value="december">Calendario Real (1 al 24 de Dic)</option>
            <option value="all">Modo Libre (Todas abiertas)</option>
          </select>
        </div>
      </div>

      <div class="flex flex-wrap items-center justify-between gap-3 mt-5 pt-4 border-t border-[#d4af37]/20">
        <button id="updatePinTriggerBtn" type="button"
          class="text-xs text-[#d4af37] hover:text-[#f3e5ab] underline underline-offset-4 flex items-center gap-1.5">
          Quitar mi llave de edición de este dispositivo
        </button>

        <button id="saveGeneralSettingsBtn" type="button"
          class="px-5 py-2.5 rounded-xl bg-emerald-700 hover:bg-emerald-600 border border-emerald-400/50 text-white text-xs sm:text-sm font-semibold transition flex items-center gap-2 shadow-md">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
            <path d="M19 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11l5 5v11a2 2 0 0 1-2 2z"/><polyline points="17 21 17 13 7 13 7 21"/><polyline points="7 3 7 8 15 8"/>
          </svg>
          Guardar Ajustes del Reino
        </button>
      </div>
    </div>

    <!-- Cuadrícula de edición de los 24 días -->
    <div class="flex items-center justify-between mb-4 px-1">
      <h3 class="font-cinzel text-base sm:text-lg text-[#f3e5ab]">Selecciona una puerta para personalizar su pergamino:</h3>
      <span id="readyDaysBadge" class="text-xs font-cinzel px-3.5 py-1 rounded-full bg-[#d4af37]/20 text-[#f3e5ab] border border-[#d4af37]/40">
        0 / 24 preparados
      </span>
    </div>

    <div id="workshopDaysGrid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-6 gap-4">
      <!-- Generado por JS -->
    </div>
  </section>

  <!-- =====================================================================
       MODAL 1: PERGAMINO ABIERTO (EXPERIENCIA DE LECTURA PARA ELLA)
       ===================================================================== -->
  <div id="scrollReaderModal" class="hidden fixed inset-0 z-50 bg-black/85 backdrop-blur-md flex items-center justify-center p-3 sm:p-5 overflow-y-auto">
    <div id="scrollPaperCard" class="animate-unfurl scroll-frame-royal relative w-full max-w-2xl max-h-[90vh] overflow-y-auto rounded-2xl p-6 sm:p-10 transition-all">

      <!-- Filigranas internas del pergamino -->
      <svg class="w-9 h-9 opacity-45 absolute top-3 left-3 pointer-events-none" viewBox="0 0 40 40" fill="none" stroke="currentColor" stroke-width="1.5">
        <path d="M2 38V10C2 5.58 5.58 2 10 2H38"/><circle cx="10" cy="10" r="2" fill="currentColor"/>
      </svg>
      <svg class="w-9 h-9 opacity-45 absolute bottom-3 right-3 pointer-events-none scale-[-1]" viewBox="0 0 40 40" fill="none" stroke="currentColor" stroke-width="1.5">
        <path d="M2 38V10C2 5.58 5.58 2 10 2H38"/><circle cx="10" cy="10" r="2" fill="currentColor"/>
      </svg>

      <button id="closeScrollModalBtn" type="button" aria-label="Cerrar pergamino"
        class="absolute top-4 right-4 w-9 h-9 rounded-full border border-current/35 bg-black/15 hover:bg-black/30 flex items-center justify-center transition">
        <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
          <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
        </svg>
      </button>

      <!-- Encabezado del Pergamino -->
      <div class="text-center mb-6">
        <div id="scrollOrnamentTop" class="flex justify-center mb-2 opacity-85"></div>
        <span id="scrollDateSub" class="font-cinzel text-xs tracking-[0.22em] uppercase opacity-80 block">
          Noche Primera — 1 de Diciembre
        </span>
        <h2 id="scrollHeading" class="font-decorative text-2xl sm:text-3xl mt-2 leading-snug">
          Título del Pergamino
        </h2>
        <p id="scrollDedication" class="font-cormorant italic text-base sm:text-lg opacity-85 mt-1"></p>
      </div>

      <!-- Fotografía con marco seleccionable -->
      <div id="scrollPhotoContainer" class="hidden mb-6">
        <div id="scrollPhotoFrame" class="photo-frame-gold">
          <img id="scrollPhotoImg" src="" alt="Recuerdo de invierno" class="w-full max-h-80 object-cover rounded-lg" />
        </div>
      </div>

      <!-- Carta o Mensaje Principal -->
      <div id="scrollBodyText" class="text-xl sm:text-2xl leading-relaxed whitespace-pre-line text-center mb-7 px-1">
      </div>

      <!-- Boleto Dorado / Cupón Navideño -->
      <div id="scrollCouponTicket" class="hidden my-6 relative rounded-xl border-2 border-dashed border-[#d4af37] bg-[#d4af37]/15 p-5 text-center">
        <span class="block font-cinzel text-[10px] tracking-[0.25em] uppercase opacity-75 mb-1">
          Vale Real de Invierno
        </span>
        <p id="scrollCouponText" class="font-cinzel font-bold text-base sm:text-lg"></p>
      </div>

      <!-- Reproductores de Música y Video -->
      <div id="scrollMediaContainer" class="space-y-4 mt-6"></div>

      <!-- Sello de Lacre Inferior -->
      <div id="scrollWaxSealWrap" class="mt-8 pt-4 border-t border-current/15 flex flex-col items-center justify-center">
        <div class="w-14 h-14 rounded-full bg-gradient-to-br from-[#9e1b24] via-[#7a1118] to-[#4d080d] border-2 border-[#d4af37]/70 shadow-lg flex items-center justify-center text-[#f3e5ab]">
          <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6">
            <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
          </svg>
        </div>
        <span id="scrollWaxLabel" class="font-script text-2xl mt-1.5 opacity-90">Con Amor Eterno</span>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       MODAL 2: EDITOR DETALLADO DE DÍA INDIVIDUAL (TALLER DEL CREADOR)
       ===================================================================== -->
  <div id="dayEditorModal" class="hidden fixed inset-0 z-50 bg-black/85 backdrop-blur-md flex items-center justify-center p-3 sm:p-5 overflow-y-auto font-ui">
    <div class="w-full max-w-3xl max-h-[92vh] overflow-y-auto rounded-2xl bg-[#181024] border-2 border-[#d4af37] p-6 sm:p-7 shadow-2xl text-white">

      <div class="flex items-center justify-between border-b border-[#d4af37]/30 pb-3.5 mb-5">
        <div>
          <span class="text-[11px] font-cinzel uppercase tracking-widest text-[#d4af37]">Personalización del Pergamino</span>
          <h3 id="dayEditorTitle" class="font-decorative text-xl sm:text-2xl text-[#f3e5ab]">Día 1 de Diciembre</h3>
        </div>
        <button id="closeDayEditorBtn" type="button" class="w-9 h-9 rounded-full bg-white/5 hover:bg-white/15 flex items-center justify-center text-[#f3e5ab]">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
            <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
          </svg>
        </button>
      </div>

      <div class="space-y-5">
        <!-- Fila 1: Título y Subtítulo -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-cinzel text-[#f3e5ab] mb-1">Título del Pergamino</label>
            <input type="text" id="edTitle" placeholder="Ej. Bajo el Muérdago del Gran Comedor"
              class="w-full px-3.5 py-2.5 rounded-xl bg-[#0e0916] border border-[#d4af37]/45 text-sm focus:outline-none focus:border-[#d4af37]" />
          </div>
          <div>
            <label class="block text-xs font-cinzel text-[#f3e5ab] mb-1">Subtítulo o Dedicatoria Breve</label>
            <input type="text" id="edDedication" placeholder="Ej. Para la luz de mis inviernos"
              class="w-full px-3.5 py-2.5 rounded-xl bg-[#0e0916] border border-[#d4af37]/45 text-sm focus:outline-none focus:border-[#d4af37]" />
          </div>
        </div>

        <!-- Fila 2: Acertijo o pista en la puerta cerrada -->
        <div>
          <label class="block text-xs font-cinzel text-[#f3e5ab] mb-1">Pista Misteriosa en la Puerta (Opcional — visible antes de abrir)</label>
          <input type="text" id="edHint" placeholder="Ej. Donde el farol ilumina la nieve eterna..."
            class="w-full px-3.5 py-2.5 rounded-xl bg-[#0e0916] border border-[#d4af37]/45 text-sm focus:outline-none focus:border-[#d4af37]" />
        </div>

        <!-- Fila 3: Carta / Mensaje -->
        <div>
          <label class="block text-xs font-cinzel text-[#f3e5ab] mb-1">Carta Romántica o Mensaje Navideño</label>
          <textarea id="edText" rows="4" placeholder="Escribe aquí tu carta, poema o mensaje especial para este día..."
            class="w-full px-3.5 py-2.5 rounded-xl bg-[#0e0916] border border-[#d4af37]/45 text-sm leading-relaxed focus:outline-none focus:border-[#d4af37]"></textarea>
        </div>

        <!-- Fila 4: Marcos, Tipografía y Adorno SVG -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 p-4 rounded-xl bg-[#0e0916]/85 border border-[#d4af37]/25">
          <div>
            <label class="block text-xs font-cinzel text-[#f3e5ab] mb-1.5">Marco del Pergamino</label>
            <select id="edFrameStyle" class="w-full px-3 py-2 rounded-lg bg-[#181024] border border-[#d4af37]/45 text-xs focus:outline-none focus:border-[#d4af37]">
              <option value="royal">Filigrana Real Dorada</option>
              <option value="holly">Guirnalda de Muérdago y Acebo</option>
              <option value="frost">Escarcha Cristalina de Narnia</option>
              <option value="wax">Pergamino con Sello de Lacre</option>
              <option value="gothic">Vitral Gótico de Invierno</option>
            </select>
          </div>

          <div>
            <label class="block text-xs font-cinzel text-[#f3e5ab] mb-1.5">Tipografía de la Carta</label>
            <select id="edFontStyle" class="w-full px-3 py-2 rounded-lg bg-[#181024] border border-[#d4af37]/45 text-xs focus:outline-none focus:border-[#d4af37]">
              <option value="cormorant">Manuscrito Romántico (Cormorant)</option>
              <option value="cinzel">Caligrafía Real (Cinzel)</option>
              <option value="script">Cursiva Elegante (Great Vibes)</option>
            </select>
          </div>

          <div>
            <label class="block text-xs font-cinzel text-[#f3e5ab] mb-1.5">Emblema de la Puerta</label>
            <select id="edIconType" class="w-full px-3 py-2 rounded-lg bg-[#181024] border border-[#d4af37]/45 text-xs focus:outline-none focus:border-[#d4af37]">
              <option value="auto">Automático según el día</option>
              <option value="lantern">Farol de Narnia</option>
              <option value="candle">Vela Flotante</option>
              <option value="snowflake">Copo de Nieve</option>
              <option value="holly">Rama de Acebo Navideño</option>
              <option value="bell">Campana de Invierno</option>
              <option value="crown">Corona Real</option>
              <option value="gift">Cofre de Regalo</option>
              <option value="key">Llave Encantada</option>
            </select>
          </div>
        </div>

        <!-- Fila 5: Paleta de Colores -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-cinzel text-[#f3e5ab] mb-1.5">Color de Fondo del Pergamino</label>
            <div class="flex items-center gap-2.5">
              <input type="color" id="edBgColor" value="#f4e8d1" class="w-11 h-9 rounded-lg border border-[#d4af37] bg-transparent cursor-pointer" />
              <div class="flex gap-1.5">
                <button type="button" data-bg="#f4e8d1" data-txt="#2c1810" class="palette-swatch w-7 h-7 rounded-full border border-white/70 bg-[#f4e8d1]" title="Pergamino Marfil"></button>
                <button type="button" data-bg="#2d0a12" data-txt="#f3e5ab" class="palette-swatch w-7 h-7 rounded-full border border-white/70 bg-[#2d0a12]" title="Terciopelo Carmesí"></button>
                <button type="button" data-bg="#0d2818" data-txt="#f3e5ab" class="palette-swatch w-7 h-7 rounded-full border border-white/70 bg-[#0d2818]" title="Bosque de Pino"></button>
                <button type="button" data-bg="#12233d" data-txt="#e0f2fe" class="palette-swatch w-7 h-7 rounded-full border border-white/70 bg-[#12233d]" title="Noche de Narnia"></button>
                <button type="button" data-bg="#1c1624" data-txt="#f3e5ab" class="palette-swatch w-7 h-7 rounded-full border border-white/70 bg-[#1c1624]" title="Obsidiana y Oro"></button>
              </div>
            </div>
          </div>

          <div>
            <label class="block text-xs font-cinzel text-[#f3e5ab] mb-1.5">Color de Tinta</label>
            <div class="flex items-center gap-2.5">
              <input type="color" id="edTextColor" value="#2c1810" class="w-11 h-9 rounded-lg border border-[#d4af37] bg-transparent cursor-pointer" />
              <div class="flex gap-1.5">
                <button type="button" data-ink="#2c1810" class="ink-swatch w-7 h-7 rounded-full border border-white/70 bg-[#2c1810]" title="Tinta Sepia"></button>
                <button type="button" data-ink="#f3e5ab" class="ink-swatch w-7 h-7 rounded-full border border-white/70 bg-[#f3e5ab]" title="Oro Antiguo"></button>
                <button type="button" data-ink="#ffffff" class="ink-swatch w-7 h-7 rounded-full border border-white/70 bg-[#ffffff]" title="Blanco Nieve"></button>
                <button type="button" data-ink="#bae6fd" class="ink-swatch w-7 h-7 rounded-full border border-white/70 bg-[#bae6fd]" title="Hielo Cristalino"></button>
              </div>
            </div>
          </div>
        </div>

        <!-- Fila 6: Fotografía y Marco de Foto -->
        <div class="p-4 rounded-xl bg-[#0e0916]/85 border border-[#d4af37]/25 space-y-3">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
            <label class="text-xs font-cinzel text-[#f3e5ab]">Fotografía o Ilustración</label>
            <select id="edPhotoFrame" class="px-2.5 py-1.5 rounded-lg bg-[#181024] border border-[#d4af37]/40 text-xs">
              <option value="gold">Marco Dorado Clásico</option>
              <option value="cameo">Óvalo Camafeo Victoriano</option>
              <option value="polaroid">Recuerdo Polaroid de Invierno</option>
            </select>
          </div>

          <input type="text" id="edImgUrl" placeholder="Pega URL directa de imagen o selecciona un archivo desde tu galería..."
            class="w-full px-3 py-2 rounded-lg bg-[#181024] border border-[#d4af37]/40 text-xs focus:outline-none focus:border-[#d4af37]" />

          <div class="flex items-center justify-between gap-2">
            <label class="px-3.5 py-2 rounded-lg bg-[#d4af37]/20 hover:bg-[#d4af37]/30 border border-[#d4af37]/50 text-xs text-[#f3e5ab] cursor-pointer transition inline-flex items-center gap-2">
              <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/>
              </svg>
              Subir foto desde dispositivo
              <input type="file" id="edImgFile" accept="image/*" class="hidden" />
            </label>
            <button type="button" id="edClearImgBtn" class="text-xs text-rose-300 hover:underline">Quitar foto</button>
          </div>

          <img id="edImgPreview" src="" alt="Vista previa" class="hidden max-h-40 rounded-lg border border-[#d4af37] object-cover" />
        </div>

        <!-- Fila 7: Música y Video -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-cinzel text-[#f3e5ab] mb-1">Melodía / Canción (Spotify, YouTube o MP3)</label>
            <input type="text" id="edMusicUrl" placeholder="https://open.spotify.com/track/..."
              class="w-full px-3.5 py-2.5 rounded-xl bg-[#0e0916] border border-[#d4af37]/45 text-xs focus:outline-none focus:border-[#d4af37]" />
          </div>
          <div>
            <label class="block text-xs font-cinzel text-[#f3e5ab] mb-1">Video Especial (YouTube o Enlace)</label>
            <input type="text" id="edVideoUrl" placeholder="https://youtu.be/..."
              class="w-full px-3.5 py-2.5 rounded-xl bg-[#0e0916] border border-[#d4af37]/45 text-xs focus:outline-none focus:border-[#d4af37]" />
          </div>
        </div>

        <!-- Fila 8: Vale Navideño, Firma del Sello y Desbloqueo Individual -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-cinzel text-[#f3e5ab] mb-1">Vale o Regalo Navideño (Opcional)</label>
            <input type="text" id="edCoupon" placeholder="Ej. Vale por chocolate caliente y maratón navideño"
              class="w-full px-3.5 py-2.5 rounded-xl bg-[#0e0916] border border-[#d4af37]/45 text-sm focus:outline-none focus:border-[#d4af37]" />
          </div>
          <div>
            <label class="block text-xs font-cinzel text-[#f3e5ab] mb-1">Firma Caligráfica del Sello de Lacre</label>
            <input type="text" id="edWaxLabel" placeholder="Con Amor Eterno"
              class="w-full px-3.5 py-2.5 rounded-xl bg-[#0e0916] border border-[#d4af37]/45 text-sm focus:outline-none focus:border-[#d4af37]" />
          </div>
        </div>

        <label class="flex items-center gap-2.5 cursor-pointer pt-1">
          <input type="checkbox" id="edForceUnlock" class="w-4 h-4 accent-[#d4af37] rounded" />
          <span class="text-xs text-[#e5d5b5]">Forzar apertura inmediata de este día (ignorar bloqueo por fecha de diciembre)</span>
        </label>
      </div>

      <div class="flex flex-wrap items-center justify-between gap-3 mt-7 pt-4 border-t border-[#d4af37]/30">
        <button type="button" id="resetDayBtn" class="px-4 py-2 rounded-xl bg-rose-950/70 hover:bg-rose-900 border border-rose-500/40 text-rose-200 text-xs font-semibold transition">
          Restaurar Día Vacío
        </button>
        <div class="flex gap-2.5">
          <button type="button" id="cancelDayEdBtn" class="px-4 py-2 rounded-xl bg-white/10 hover:bg-white/20 text-xs sm:text-sm transition">
            Cancelar
          </button>
          <button type="button" id="saveDayEdBtn" class="px-5 py-2.5 rounded-xl bg-gradient-to-r from-[#b8860b] to-[#d4af37] text-[#140f1d] font-bold text-xs sm:text-sm shadow-lg hover:brightness-110 transition">
            Guardar y Sincronizar Día
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       MODAL 3: PIN SECRETO DEL TALLER DEL CREADOR
       ===================================================================== -->
  <div id="pinAccessModal" class="hidden fixed inset-0 z-50 bg-black/85 backdrop-blur-md flex items-center justify-center p-4 font-ui">
    <div class="w-full max-w-md rounded-2xl bg-[#181024] border-2 border-[#d4af37] p-7 shadow-2xl text-center">
      <div class="w-14 h-14 mx-auto mb-3 rounded-full bg-[#d4af37]/15 border border-[#d4af37] flex items-center justify-center text-[#d4af37]">
        <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
          <rect x="3" y="11" width="18" height="11" rx="2" ry="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/>
        </svg>
      </div>
      <h3 id="pinTitle" class="font-decorative text-xl text-[#d4af37]">Taller del Creador</h3>
      <p id="pinDesc" class="text-sm text-[#d8c8e8] mt-1.5 mb-5">
        Introduce tu clave secreta para editar las veinticuatro noches.
      </p>

      <input type="password" id="pinField" placeholder="Token (github_pat_...)" autocomplete="off"
        class="w-full text-center tracking-[0.25em] text-base px-4 py-3 rounded-xl bg-[#0e0916] border border-[#d4af37]/55 text-white mb-5 focus:outline-none focus:border-[#d4af37]" />

      <div class="flex gap-2.5 justify-center">
        <button id="pinCancelBtn" type="button" class="px-4 py-2.5 rounded-xl bg-white/10 hover:bg-white/20 text-xs sm:text-sm transition">
          Cancelar
        </button>
        <button id="pinConfirmBtn" type="button" class="px-6 py-2.5 rounded-xl bg-gradient-to-r from-[#b8860b] to-[#d4af37] text-[#140f1d] font-bold text-xs sm:text-sm shadow-lg hover:brightness-110 transition">
          Acceder
        </button>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       MODAL 4: GUÍA DE COMPARTIR SIN ERRORES NI INTERMEDIARIOS
       ===================================================================== -->
  <div id="shareGuideModal" class="hidden fixed inset-0 z-50 bg-black/85 backdrop-blur-md flex items-center justify-center p-4 font-ui">
    <div class="w-full max-w-lg rounded-2xl bg-[#181024] border-2 border-[#d4af37] p-6 sm:p-7 shadow-2xl text-white">
      <div class="flex items-center justify-between border-b border-[#d4af37]/30 pb-3 mb-4">
        <h3 class="font-decorative text-lg sm:text-xl text-[#d4af37]">Cómo Compartir el Enlace con Ella</h3>
        <button id="closeShareGuideBtn" type="button" class="text-[#f3e5ab] hover:text-white">
          <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
          </svg>
        </button>
      </div>
      <div class="space-y-3 text-sm text-[#e5d5b5] leading-relaxed">
        <p>
          <strong class="text-[#f3e5ab]">1. Apertura Directa sin Iniciar Sesión:</strong> Este calendario está configurado para que cuando tu novia abra el enlace desde su celular o computadora, entre directamente a ver sus puertas sin pedirle cuentas de Google ni contraseñas.
        </p>
        <p>
          <strong class="text-[#f3e5ab]">2. Enlace Limpio:</strong> Usa el botón <em>"Copiar Enlace Limpio para Ella"</em>. Si estás viendo esto desde un entorno de vista previa privado, recuerda que los enlaces temporales de vista previa solo funcionan en tu sesión; para que ella lo abra desde cualquier lugar, publícalo gratis en <strong>GitHub Pages</strong>, <strong>Netlify Drop</strong> o <strong>Vercel</strong> subiendo este único archivo <code class="text-[#d4af37]">index.html</code>.
        </p>
        <p>
          <strong class="text-[#f3e5ab]">3. Edición Nocturna:</strong> Cada noche abre tu enlace terminado en <code class="text-[#d4af37]">#editar</code>, pulsa el icono de la llave y guarda el día siguiente. Unos 30 a 60 segundos después de guardar, ella lo verá actualizado.
        </p>
      </div>
      <div class="mt-6 text-right">
        <button id="okShareGuideBtn" type="button" class="px-5 py-2 rounded-xl bg-gradient-to-r from-[#b8860b] to-[#d4af37] text-[#140f1d] font-bold text-xs sm:text-sm">
          Entendido
        </button>
      </div>
    </div>
  </div>

  <!-- Notificación Flotante Elegante -->
  <div id="toastBanner" class="hidden fixed bottom-5 left-1/2 -translate-x-1/2 z-50 px-6 py-3 rounded-full bg-[#160e22]/95 border border-[#d4af37] text-[#f3e5ab] font-cinzel text-xs sm:text-sm shadow-2xl text-center max-w-[92vw]">
  </div>

  <!-- =====================================================================
       SCRIPT PRINCIPAL: ICONOS SVG ORNAMENTALES, ATMÓSFERA Y FIREBASE
       ===================================================================== -->
  <script type="module">

    // ===================================================================
    // 1. BIBLIOTECA DE ICONOS SVG ORNAMENTALES (100% LIBRE DE EMOJIS)
    // ===================================================================
    const SVG_ICONS = {
      lantern: `<svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M9 2h6"/><path d="M12 2v3"/><path d="M7 8l2-3h6l2 3"/><rect x="7" y="8" width="10" height="11" rx="2"/><path d="M12 11v5"/><circle cx="12" cy="13.5" r="1.5" fill="currentColor"/><path d="M6 19h12"/><path d="M8 22h8"/></svg>`,
      candle: `<svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2c1.5 2 2.5 3.5 2.5 5a2.5 2.5 0 0 1-5 0c0-1.5 1-3 2.5-5z" fill="currentColor" fill-opacity="0.25"/><rect x="9" y="10" width="6" height="11" rx="1"/><path d="M7 21h10"/><path d="M9 14c2 1 4-1 6 0"/></svg>`,
      snowflake: `<svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="2" x2="12" y2="22"/><line x1="2" y1="12" x2="22" y2="12"/><line x1="4.93" y1="4.93" x2="19.07" y2="19.07"/><line x1="19.07" y1="4.93" x2="4.93" y2="19.07"/><polyline points="9 4 12 7 15 4"/><polyline points="9 20 12 17 15 20"/><polyline points="4 9 7 12 4 15"/><polyline points="20 9 17 12 20 15"/></svg>`,
      holly: `<svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M12 12C9 7 4 7 3 11c2 1 2 3 1 5 4 0 6-2 8-4z"/><path d="M12 12c3-5 8-5 9-1-2 1-2 3-1 5-4 0-6-2-8-4z"/><circle cx="12" cy="14" r="1.5" fill="currentColor"/><circle cx="10" cy="16.5" r="1.3" fill="currentColor"/><circle cx="14" cy="16.5" r="1.3" fill="currentColor"/></svg>`,
      bell: `<svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 0 1-3.46 0"/><path d="M12 2v1"/></svg>`,
      crown: `<svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M3 18h18"/><path d="M4 15l2-9 6 5 6-5 2 9H4z"/><circle cx="12" cy="4" r="1" fill="currentColor"/></svg>`,
      gift: `<svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 12 20 22 4 22 4 12"/><rect x="2" y="7" width="20" height="5" rx="1"/><line x1="12" y1="22" x2="12" y2="7"/><path d="M12 7H7.5a2.5 2.5 0 0 1 0-5C11 2 12 7 12 7z"/><path d="M12 7h4.5a2.5 2.5 0 0 0 0-5C13 2 12 7 12 7z"/></svg>`,
      key: `<svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><circle cx="7.5" cy="15.5" r="4.5"/><path d="M10.8 12.2L20 3"/><path d="M17 6l3 3"/><path d="M14.5 8.5l2.5 2.5"/></svg>`,
      lock: `<svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><rect x="4" y="11" width="16" height="10" rx="2"/><path d="M8 11V7a4 4 0 0 1 8 0v4"/><circle cx="12" cy="16" r="1" fill="currentColor"/></svg>`,
      scrollOpen: `<svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M8 21h12a2 2 0 0 0 2-2v-2H10v2a2 2 0 1 1-4 0V5a2 2 0 1 0-4 0v3h4"/><path d="M19 17V5a2 2 0 0 0-2-2H4"/></svg>`
    };

    const AUTO_ICON_CYCLE = ['lantern', 'candle', 'snowflake', 'holly', 'bell', 'crown', 'gift', 'key'];

    const REALM_CRESTS = {
      hogwarts: `<svg class="w-16 h-16" viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M32 6L52 14V30C52 44 43 53 32 58C21 53 12 44 12 30V14L32 6Z"/><path d="M32 12L46 18V30C46 40 39 47 32 51C25 47 18 40 18 30V18L32 12Z"/><path d="M32 18L35 27L44 30L35 33L32 42L29 33L20 30L29 27L32 18Z" fill="currentColor" fill-opacity="0.25"/></svg>`,
      narnia: `<svg class="w-16 h-16" viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M24 10H40"/><path d="M32 6V14"/><path d="M22 20L26 14H38L42 20"/><rect x="22" y="20" width="20" height="26" rx="3"/><path d="M32 26V40"/><circle cx="32" cy="33" r="4" fill="currentColor" fill-opacity="0.35"/><path d="M18 46H46"/><path d="M22 52H42"/><path d="M10 32H16M48 32H54M14 18L18 22M50 18L46 22"/></svg>`,
      medieval: `<svg class="w-16 h-16" viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M12 46H52"/><path d="M14 40L19 20L32 32L45 20L50 40H14Z"/><circle cx="19" cy="16" r="2.5" fill="currentColor"/><circle cx="32" cy="12" r="3" fill="currentColor"/><circle cx="45" cy="16" r="2.5" fill="currentColor"/><path d="M22 52H42"/></svg>`
    };

    // ===================================================================
    // 2. CONFIGURACIÓN DE FIREBASE Y ESTADO INICIAL SEGURO
    // ===================================================================
    // Repositorio de GitHub donde vive esta página (se deduce de la dirección usuario.github.io/repositorio)
    const REPO_OVERRIDE = '';
    const REPO = REPO_OVERRIDE || (() => {
      const owner = location.hostname.split('.')[0];
      const repo = location.pathname.split('/')[1];
      return (location.hostname.endsWith('github.io') && owner && repo) ? `${owner}/${repo}` : '';
    })();
    const TOKEN_KEY = 'adviento_gh_token_v1';
    const getToken = () => { try { return localStorage.getItem(TOKEN_KEY) || ''; } catch (e) { return ''; } };

    const LOCAL_BACKUP_KEY = 'cronicas_adviento_cache_v2';
    const OPENED_DOORS_KEY = 'cronicas_adviento_opened_v2';

    const BLANK_DAY = (day) => ({
      day, title: "", dedication: "", hint: "", text: "",
      frameStyle: "royal", fontStyle: "cormorant", iconType: "auto",
      bgColor: "#f4e8d1", textColor: "#2c1810",
      imgUrl: "", photoFrame: "gold", musicUrl: "", videoUrl: "",
      coupon: "", waxLabel: "Con Amor Eterno", forceUnlock: false
    });
    const DEFAULT_DAYS = Array.from({ length: 24 }, (_, idx) => BLANK_DAY(idx + 1));

    let state = {
      title: "Crónicas de Adviento",
      subtitle: "Veinticuatro noches de invierno selladas con encantamientos, música y recuerdos para ti",
      theme: "hogwarts",
      unlockMode: "december",
      pinCode: "",
      days: DEFAULT_DAYS
    };

    let openedDoors = new Set();
    try {
      const savedOpened = JSON.parse(localStorage.getItem(OPENED_DOORS_KEY) || "[]");
      openedDoors = new Set(savedOpened);
    } catch (e) {}

    let db = null;
    let auth = null;
    let calendarDocRef = null;
    let currentUser = null;
    let isWorkshopOpen = false;
    let editingIndex = 0;
    let pinAction = "login";

    const syncLed = document.getElementById('syncLed');
    const syncLabel = document.getElementById('syncLabel');

    // ===================================================================
    // 3. CONEXIÓN SILENCIOSA Y ROBUSTA A FIREBASE (SIN ERRORES AL ABRIR)
    // ===================================================================
    function showEditorControls() {
      document.getElementById('workshopTriggerBtn').style.display = '';
      document.getElementById('syncStatusPill').style.display = '';
      syncLed.className = "w-2 h-2 rounded-full bg-emerald-400";
      syncLabel.textContent = "Modo creador";
    }

    async function initCloudConnection() {
      try {
        const r = await fetch('datos.json?v=' + Date.now(), { cache: 'no-store' });
        if (r.ok) {
          const remote = await r.json();
          if (remote && Array.isArray(remote.days) && remote.days.length === 24) {
            state = { ...state, ...remote };
          }
        }
      } catch (e) {}
      if (getToken() || location.hash === '#editar') showEditorControls();
      renderAll();
    }

    function toBase64Utf8(str) {
      const bytes = new TextEncoder().encode(str);
      let bin = '';
      for (let i = 0; i < bytes.length; i += 0x8000) {
        bin += String.fromCharCode.apply(null, bytes.subarray(i, i + 0x8000));
      }
      return btoa(bin);
    }

    async function saveStateEverywhere() {
      const token = getToken();
      if (!REPO) { showNotification('Para guardar abre el enlace publicado (github.io), no el archivo local.'); return false; }
      if (!token) { showNotification('Falta la llave de edición.'); return false; }

      syncLed.className = "w-2 h-2 rounded-full bg-amber-400 animate-ping";
      syncLabel.textContent = "Guardando...";

      const base = { Authorization: `Bearer ${token}`, 'X-GitHub-Api-Version': '2022-11-28', Accept: 'application/vnd.github+json' };
      const api = `https://api.github.com/repos/${REPO}/contents/`;
      const payload = { title: state.title, subtitle: state.subtitle, theme: state.theme, unlockMode: state.unlockMode, days: state.days };
      const content = toBase64Utf8(JSON.stringify(payload));
      let status = 0;

      for (let attempt = 0; attempt < 2; attempt++) {
        try {
          const list = await fetch(api, { headers: base, cache: 'no-store' });
          if (!list.ok) { status = list.status; break; }
          const files = await list.json();
          const found = Array.isArray(files) ? files.find((f) => f.name === 'datos.json') : null;

          const put = await fetch(api + 'datos.json', {
            method: 'PUT',
            headers: { ...base, 'Content-Type': 'application/json' },
            body: JSON.stringify({ message: 'actualizar calendario', content, ...(found ? { sha: found.sha } : {}) })
          });
          if (put.ok) {
            syncLed.className = "w-2 h-2 rounded-full bg-emerald-400";
            syncLabel.textContent = "Guardado";
            showNotification('Guardado. Ella lo verá en aproximadamente un minuto.');
            return true;
          }
          status = put.status;
          if (put.status !== 409 && put.status !== 422) break;
        } catch (e) { status = -1; break; }
      }

      syncLed.className = "w-2 h-2 rounded-full bg-amber-400";
      syncLabel.textContent = "No se pudo guardar";
      if (status === 401 || status === 403 || status === 404) {
        showNotification(`GitHub rechazó el guardado (${status}). Revisa que el token tenga permiso Contents: lectura y escritura en este repositorio.`);
      } else {
        showNotification(`No se pudo guardar (${status === -1 ? 'sin conexión' : status}). Intenta de nuevo.`);
      }
      return false;
    }

    // ===================================================================
    // 4. RENDERIZADO DE LA VISTA PARA ELLA Y DEL TALLER DEL CREADOR
    // ===================================================================
    function renderAll() {
      applyRealmAesthetics();
      updateChristmasCountdown();
      renderReaderGrid();
      if (isWorkshopOpen) {
        populateWorkshopSettings();
        renderWorkshopGrid();
      }
    }

    function applyRealmAesthetics() {
      document.body.className = `theme-${state.theme} text-[#f8f1e5] selection:bg-[#d4af37] selection:text-[#140f1d]`;
      document.getElementById('calMainTitle').textContent = state.title;
      document.getElementById('calMainSubtitle').textContent = state.subtitle;
      document.getElementById('realmCrestContainer').innerHTML = REALM_CRESTS[state.theme] || REALM_CRESTS.hogwarts;
    }

    function updateChristmasCountdown() {
      const now = new Date();
      const month = now.getMonth(); // 11 = Diciembre
      const date = now.getDate();
      const el = document.getElementById('christmasCountdownText');

      if (month === 11) {
        if (date < 24) {
          const left = 24 - date;
          el.textContent = left === 1 ? "Falta 1 noche para Nochebuena" : `Faltan ${left} noches para Nochebuena`;
        } else if (date === 24) {
          el.textContent = "Víspera de Navidad — Noche Vigésimo Cuarta";
        } else {
          el.textContent = "Feliz Navidad — Crónicas de Invierno";
        }
      } else {
        el.textContent = "Veinticuatro Noches de Adviento";
      }
    }

    function checkDoorUnlocked(dayObj) {
      if (state.unlockMode === 'all' || dayObj.forceUnlock) return true;
      const now = new Date();
      if (now.getMonth() === 11) {
        return now.getDate() >= dayObj.day;
      }
      return false;
    }

    function getDoorOrnamentSvg(dayObj, unlocked, isOpened) {
      if (!unlocked) return SVG_ICONS.lock;
      if (dayObj.iconType && dayObj.iconType !== 'auto' && SVG_ICONS[dayObj.iconType]) {
        return SVG_ICONS[dayObj.iconType];
      }
      const autoKey = AUTO_ICON_CYCLE[(dayObj.day - 1) % AUTO_ICON_CYCLE.length];
      return SVG_ICONS[autoKey];
    }

    function renderReaderGrid() {
      const grid = document.getElementById('doorsGrid');
      grid.innerHTML = '';

      state.days.forEach((d) => {
        const unlocked = checkDoorUnlocked(d);
        const isOpened = openedDoors.has(d.day);
        const ornament = getDoorOrnamentSvg(d, unlocked, isOpened);

        const card = document.createElement('button');
        card.type = 'button';
        card.className = `door-tile group flex flex-col items-center justify-between p-3.5 text-center cursor-pointer ${unlocked ? '' : 'is-locked'} ${isOpened ? 'is-opened' : ''}`;

        card.innerHTML = `
          <!-- Filigrana superior sutil -->
          <div class="w-full flex items-center justify-between text-[#d4af37]/50 text-[10px] font-cinzel">
            <span>I</span>
            <span class="h-[1px] flex-1 mx-2 bg-[#d4af37]/25"></span>
            <span>XII</span>
          </div>

          <!-- Número y Emblema SVG -->
          <div class="my-auto flex flex-col items-center">
            <span class="font-decorative text-3xl sm:text-4xl font-black text-[#d4af37] drop-shadow-[0_0_12px_rgba(212,175,55,0.4)] group-hover:scale-110 transition-transform">
              ${d.day}
            </span>
            <div class="mt-2 text-[#f3e5ab]/90 group-hover:text-[#d4af37] transition-colors">
              ${ornament}
            </div>
          </div>

          <!-- Pista o Estado -->
          <div class="w-full">
            ${d.hint && !isOpened ? `<p class="font-cormorant italic text-xs text-[#f3e5ab]/75 line-clamp-1 mb-1">${escapeHtml(d.hint)}</p>` : ''}
            <span class="block font-cinzel text-[10px] uppercase tracking-[0.16em] text-[#e5d5b5]/85">
              ${!unlocked ? `Abre el ${d.day} Dic` : (isOpened ? 'Pergamino Leído' : 'Abrir Pergamino')}
            </span>
          </div>
        `;

        card.addEventListener('click', () => handleOpenPergamino(d, unlocked));
        grid.appendChild(card);
      });
    }

    // ===================================================================
    // 5. APERTURA DEL PERGAMINO Y REPRODUCTORES MULTIMEDIA
    // ===================================================================
    function handleOpenPergamino(d, unlocked) {
      if (!unlocked) {
        showNotification(`Este pergamino permanece sellado hasta el ${d.day} de diciembre.`);
        return;
      }

      openedDoors.add(d.day);
      try {
        localStorage.setItem(OPENED_DOORS_KEY, JSON.stringify([...openedDoors]));
      } catch (e) {}
      renderReaderGrid();

      const paper = document.getElementById('scrollPaperCard');
      paper.style.backgroundColor = d.bgColor || '#f4e8d1';
      paper.style.color = d.textColor || '#2c1810';

      // Aplicar clase de marco seleccionado
      paper.classList.remove('scroll-frame-royal', 'scroll-frame-holly', 'scroll-frame-frost', 'scroll-frame-wax', 'scroll-frame-gothic');
      const frameMap = {
        royal: 'scroll-frame-royal',
        holly: 'scroll-frame-holly',
        frost: 'scroll-frame-frost',
        wax: 'scroll-frame-wax',
        gothic: 'scroll-frame-gothic'
      };
      paper.classList.add(frameMap[d.frameStyle] || 'scroll-frame-royal');

      // Aplicar tipografía seleccionada
      const bodyTextEl = document.getElementById('scrollBodyText');
      bodyTextEl.classList.remove('font-cormorant', 'font-cinzel', 'font-script', 'text-xl', 'sm:text-2xl', 'text-2xl', 'sm:text-3xl', 'text-base', 'sm:text-lg');
      if (d.fontStyle === 'script') {
        bodyTextEl.classList.add('font-script', 'text-2xl', 'sm:text-3xl');
      } else if (d.fontStyle === 'cinzel') {
        bodyTextEl.classList.add('font-cinzel', 'text-base', 'sm:text-lg');
      } else {
        bodyTextEl.classList.add('font-cormorant', 'text-xl', 'sm:text-2xl');
      }

      document.getElementById('scrollOrnamentTop').innerHTML = getDoorOrnamentSvg(d, true, true);
      document.getElementById('scrollDateSub').textContent = `Noche ${d.day} — ${d.day} de Diciembre`;
      document.getElementById('scrollHeading').textContent = d.title || `Crónica de la Noche ${d.day}`;

      const dedEl = document.getElementById('scrollDedication');
      if (d.dedication) {
        dedEl.textContent = d.dedication;
        dedEl.classList.remove('hidden');
      } else {
        dedEl.classList.add('hidden');
      }

      // Imagen y su marco
      const photoCont = document.getElementById('scrollPhotoContainer');
      const photoFrame = document.getElementById('scrollPhotoFrame');
      const photoImg = document.getElementById('scrollPhotoImg');
      if (d.imgUrl && d.imgUrl.trim()) {
        photoFrame.className = d.photoFrame === 'cameo'
          ? 'photo-frame-cameo'
          : (d.photoFrame === 'polaroid' ? 'photo-frame-polaroid' : 'photo-frame-gold');
        photoImg.src = d.imgUrl.trim();
        photoImg.onerror = () => photoCont.classList.add('hidden');
        photoCont.classList.remove('hidden');
      } else {
        photoCont.classList.add('hidden');
      }

      bodyTextEl.textContent = d.text || 'Un recuerdo mágico guardado especialmente para ti en esta noche de invierno.';

      // Vale / Cupón navideño
      const couponBox = document.getElementById('scrollCouponTicket');
      if (d.coupon && d.coupon.trim()) {
        document.getElementById('scrollCouponText').textContent = d.coupon.trim();
        couponBox.classList.remove('hidden');
      } else {
        couponBox.classList.add('hidden');
      }

      // Sello de lacre
      document.getElementById('scrollWaxLabel').textContent = d.waxLabel || 'Con Amor Eterno';

      // Multimedia (Música y Video)
      const mediaCont = document.getElementById('scrollMediaContainer');
      mediaCont.innerHTML = '';
      if (d.musicUrl) mediaCont.innerHTML += createMediaEmbed(d.musicUrl, false);
      if (d.videoUrl) mediaCont.innerHTML += createMediaEmbed(d.videoUrl, true);

      document.getElementById('scrollReaderModal').classList.remove('hidden');
    }

    function createMediaEmbed(rawUrl, isVideo) {
      const url = rawUrl.trim();
      if (!url) return '';

      // YouTube
      const ytMatch = url.match(/(?:youtu\.be\/|youtube\.com\/(?:watch\?v=|embed\/|shorts\/))([a-zA-Z0-9_-]{11})/);
      if (ytMatch) {
        const h = isVideo ? '260' : '152';
        return `<iframe class="w-full rounded-xl border border-[#d4af37]" height="${h}" src="https://www.youtube.com/embed/${ytMatch[1]}" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>`;
      }

      // Spotify
      const spMatch = url.match(/open\.spotify\.com\/(track|playlist|album)\/([a-zA-Z0-9]+)/);
      if (spMatch) {
        return `<iframe class="w-full rounded-xl border border-[#d4af37]" src="https://open.spotify.com/embed/${spMatch[1]}/${spMatch[2]}?utm_source=generator" height="152" frameborder="0" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>`;
      }

      // Audio directo
      if (url.match(/\.(mp3|wav|ogg)(\?.*)?$/i)) {
        return `<audio controls class="w-full rounded-lg"><source src="${escapeHtml(url)}"></audio>`;
      }

      // Enlace externo ornamental
      const btnText = isVideo ? 'Reproducir Video Especial' : 'Escuchar Melodía Dedicada';
      return `<a href="${escapeHtml(url)}" target="_blank" rel="noopener noreferrer" class="block w-full text-center py-3 px-5 rounded-xl bg-gradient-to-r from-[#b8860b] to-[#d4af37] text-[#140f1d] font-cinzel font-bold text-sm shadow-lg hover:brightness-110 transition">${btnText}</a>`;
    }

    function closePergamino() {
      document.getElementById('scrollReaderModal').classList.add('hidden');
      document.getElementById('scrollMediaContainer').innerHTML = '';
    }

    document.getElementById('closeScrollModalBtn').addEventListener('click', closePergamino);
    document.getElementById('scrollReaderModal').addEventListener('click', (e) => {
      if (e.target.id === 'scrollReaderModal') closePergamino();
    });

    // ===================================================================
    // 6. TALLER DEL CREADOR (EDICIÓN Y CONTROL DE PIN)
    // ===================================================================
    const pinModal = document.getElementById('pinAccessModal');
    const pinField = document.getElementById('pinField');

    document.getElementById('workshopTriggerBtn').addEventListener('click', () => {
      if (isWorkshopOpen) { switchWorkshopView(false); return; }
      if (getToken()) { switchWorkshopView(true); return; }
      pinField.value = '';
      document.getElementById('pinTitle').textContent = 'Llave de edición';
      document.getElementById('pinDesc').textContent = 'Pega aquí tu token de GitHub. Se guarda solo en este dispositivo.';
      document.getElementById('pinConfirmBtn').textContent = 'Verificar y entrar';
      pinModal.classList.remove('hidden');
      setTimeout(() => pinField.focus(), 80);
    });

    document.getElementById('updatePinTriggerBtn').addEventListener('click', () => {
      try { localStorage.removeItem(TOKEN_KEY); } catch (e) {}
      switchWorkshopView(false);
      document.getElementById('workshopTriggerBtn').style.display = 'none';
      document.getElementById('syncStatusPill').style.display = 'none';
      showNotification('Llave quitada de este dispositivo.');
    });

    document.getElementById('pinCancelBtn').addEventListener('click', () => pinModal.classList.add('hidden'));

    async function submitToken() {
      const t = pinField.value.trim();
      if (t.length < 20) { showNotification('Ese token parece incompleto.'); return; }
      if (!REPO) { showNotification('Abre el enlace publicado (github.io) para activar la edición.'); return; }
      try {
        const r = await fetch(`https://api.github.com/repos/${REPO}`, { headers: { Authorization: `Bearer ${t}`, Accept: 'application/vnd.github+json' } });
        if (!r.ok) { showNotification(`GitHub no aceptó el token (${r.status}).`); return; }
      } catch (e) { showNotification('No se pudo conectar con GitHub.'); return; }
      try { localStorage.setItem(TOKEN_KEY, t); } catch (e) {}
      pinModal.classList.add('hidden');
      showEditorControls();
      switchWorkshopView(true);
      showNotification('Listo. Ya puedes editar el calendario.');
    }

    document.getElementById('pinConfirmBtn').addEventListener('click', submitToken);
    pinField.addEventListener('keydown', (e) => { if (e.key === 'Enter') submitToken(); });

    function switchWorkshopView(open) {
      isWorkshopOpen = open;
      const reader = document.getElementById('readerView');
      const workshop = document.getElementById('workshopView');
      if (open) {
        reader.classList.add('hidden');
        workshop.classList.remove('hidden');
        populateWorkshopSettings();
        renderWorkshopGrid();
      } else {
        workshop.classList.add('hidden');
        reader.classList.remove('hidden');
      }
    }

    document.getElementById('returnReaderBtn').addEventListener('click', () => switchWorkshopView(false));

    // Copiar enlace limpio sin parámetros ni referencias extra
    document.getElementById('copyCleanLinkBtn').addEventListener('click', () => {
      const cleanUrl = window.location.origin + window.location.pathname;
      const temp = document.createElement('input');
      temp.value = cleanUrl;
      document.body.appendChild(temp);
      temp.select();
      document.execCommand('copy');
      document.body.removeChild(temp);
      showNotification('Enlace limpio copiado al portapapeles.');
    });

    // Guía de compartir
    const shareGuideModal = document.getElementById('shareGuideModal');
    document.getElementById('shareHelpBtn').addEventListener('click', () => shareGuideModal.classList.remove('hidden'));
    document.getElementById('closeShareGuideBtn').addEventListener('click', () => shareGuideModal.classList.add('hidden'));
    document.getElementById('okShareGuideBtn').addEventListener('click', () => shareGuideModal.classList.add('hidden'));

    function populateWorkshopSettings() {
      document.getElementById('cfgTitle').value = state.title;
      document.getElementById('cfgSubtitle').value = state.subtitle;
      document.getElementById('cfgTheme').value = state.theme;
      document.getElementById('cfgUnlockMode').value = state.unlockMode;
    }

    document.getElementById('saveGeneralSettingsBtn').addEventListener('click', async () => {
      state.title = document.getElementById('cfgTitle').value.trim() || "Crónicas de Adviento";
      state.subtitle = document.getElementById('cfgSubtitle').value.trim() || "Veinticuatro noches de invierno para ti";
      state.theme = document.getElementById('cfgTheme').value;
      state.unlockMode = document.getElementById('cfgUnlockMode').value;
      await saveStateEverywhere();
      renderAll();
    });

    function renderWorkshopGrid() {
      const grid = document.getElementById('workshopDaysGrid');
      grid.innerHTML = '';
      let count = 0;

      state.days.forEach((d, idx) => {
        const isReady = Boolean(
          (d.title && d.title.trim()) ||
          (d.text && d.text.trim()) ||
          (d.imgUrl && d.imgUrl.trim()) ||
          (d.musicUrl && d.musicUrl.trim()) ||
          (d.videoUrl && d.videoUrl.trim()) ||
          (d.coupon && d.coupon.trim())
        );
        if (isReady) count++;

        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = `p-4 rounded-2xl border text-center transition hover:-translate-y-1 flex flex-col items-center justify-between ${
          isReady
            ? 'bg-[#261a3b] border-[#d4af37] shadow-[0_4px_16px_rgba(212,175,55,0.2)]'
            : 'bg-[#120b1d] border-[#d4af37]/30 opacity-80 hover:opacity-100'
        }`;
        btn.innerHTML = `
          <span class="font-decorative text-2xl font-bold text-[#d4af37]">${d.day}</span>
          <span class="text-xs text-[#e5d5b5] line-clamp-1 my-1.5 w-full">${escapeHtml(d.title || 'Sin título aún')}</span>
          <span class="text-[10px] font-cinzel uppercase tracking-wider px-2.5 py-0.5 rounded-full ${
            isReady ? 'bg-emerald-900/75 text-emerald-200 border border-emerald-500/40' : 'bg-white/10 text-gray-300'
          }">
            ${isReady ? 'Preparado' : 'Editar'}
          </span>
        `;
        btn.addEventListener('click', () => openDayEditor(idx));
        grid.appendChild(btn);
      });

      document.getElementById('readyDaysBadge').textContent = `${count} / 24 preparados`;
    }

    // ===================================================================
    // 7. EDITOR DETALLADO DE CADA DÍA
    // ===================================================================
    const dayEditorModal = document.getElementById('dayEditorModal');
    const edImgPreview = document.getElementById('edImgPreview');

    function openDayEditor(idx) {
      editingIndex = idx;
      const d = state.days[idx];

      document.getElementById('dayEditorTitle').textContent = `Noche ${d.day} — ${d.day} de Diciembre`;
      document.getElementById('edTitle').value = d.title || '';
      document.getElementById('edDedication').value = d.dedication || '';
      document.getElementById('edHint').value = d.hint || '';
      document.getElementById('edText').value = d.text || '';
      document.getElementById('edFrameStyle').value = d.frameStyle || 'royal';
      document.getElementById('edFontStyle').value = d.fontStyle || 'cormorant';
      document.getElementById('edIconType').value = d.iconType || 'auto';
      document.getElementById('edBgColor').value = d.bgColor || '#f4e8d1';
      document.getElementById('edTextColor').value = d.textColor || '#2c1810';
      document.getElementById('edPhotoFrame').value = d.photoFrame || 'gold';
      document.getElementById('edImgUrl').value = d.imgUrl || '';
      document.getElementById('edMusicUrl').value = d.musicUrl || '';
      document.getElementById('edVideoUrl').value = d.videoUrl || '';
      document.getElementById('edCoupon').value = d.coupon || '';
      document.getElementById('edWaxLabel').value = d.waxLabel || 'Con Amor Eterno';
      document.getElementById('edForceUnlock').checked = Boolean(d.forceUnlock);
      document.getElementById('edImgFile').value = '';

      if (d.imgUrl) {
        edImgPreview.src = d.imgUrl;
        edImgPreview.classList.remove('hidden');
      } else {
        edImgPreview.classList.add('hidden');
      }

      dayEditorModal.classList.remove('hidden');
    }

    // Paletas rápidas
    document.querySelectorAll('.palette-swatch').forEach(btn => {
      btn.addEventListener('click', () => {
        document.getElementById('edBgColor').value = btn.dataset.bg;
        document.getElementById('edTextColor').value = btn.dataset.txt;
      });
    });
    document.querySelectorAll('.ink-swatch').forEach(btn => {
      btn.addEventListener('click', () => {
        document.getElementById('edTextColor').value = btn.dataset.ink;
      });
    });

    // Compresión automática de imagen subida
    document.getElementById('edImgFile').addEventListener('change', (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => {
        const img = new Image();
        img.onload = () => {
          const canvas = document.createElement('canvas');
          const maxSize = 680;
          const ratio = Math.min(1, maxSize / Math.max(img.width, img.height));
          canvas.width = img.width * ratio;
          canvas.height = img.height * ratio;
          const ctx = canvas.getContext('2d');
          ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
          const dataUrl = canvas.toDataURL('image/jpeg', 0.74);
          document.getElementById('edImgUrl').value = dataUrl;
          edImgPreview.src = dataUrl;
          edImgPreview.classList.remove('hidden');
          showNotification('Fotografía optimizada y lista para guardar.');
        };
        img.src = ev.target.result;
      };
      reader.readAsDataURL(file);
    });

    document.getElementById('edImgUrl').addEventListener('input', (e) => {
      const val = e.target.value.trim();
      if (val) {
        edImgPreview.src = val;
        edImgPreview.classList.remove('hidden');
      } else {
        edImgPreview.classList.add('hidden');
      }
    });

    document.getElementById('edClearImgBtn').addEventListener('click', () => {
      document.getElementById('edImgUrl').value = '';
      document.getElementById('edImgFile').value = '';
      edImgPreview.classList.add('hidden');
    });

    document.getElementById('saveDayEdBtn').addEventListener('click', async () => {
      state.days[editingIndex] = {
        day: editingIndex + 1,
        title: document.getElementById('edTitle').value.trim(),
        dedication: document.getElementById('edDedication').value.trim(),
        hint: document.getElementById('edHint').value.trim(),
        text: document.getElementById('edText').value.trim(),
        frameStyle: document.getElementById('edFrameStyle').value,
        fontStyle: document.getElementById('edFontStyle').value,
        iconType: document.getElementById('edIconType').value,
        bgColor: document.getElementById('edBgColor').value,
        textColor: document.getElementById('edTextColor').value,
        photoFrame: document.getElementById('edPhotoFrame').value,
        imgUrl: document.getElementById('edImgUrl').value.trim(),
        musicUrl: document.getElementById('edMusicUrl').value.trim(),
        videoUrl: document.getElementById('edVideoUrl').value.trim(),
        coupon: document.getElementById('edCoupon').value.trim(),
        waxLabel: document.getElementById('edWaxLabel').value.trim() || 'Con Amor Eterno',
        forceUnlock: document.getElementById('edForceUnlock').checked
      };
      dayEditorModal.classList.add('hidden');
      await saveStateEverywhere();
      renderAll();
    });

    document.getElementById('resetDayBtn').addEventListener('click', async () => {
      state.days[editingIndex] = {
        day: editingIndex + 1,
        title: "", dedication: "", hint: "", text: "",
        frameStyle: "royal", fontStyle: "cormorant", iconType: "auto",
        bgColor: "#f4e8d1", textColor: "#2c1810",
        imgUrl: "", photoFrame: "gold", musicUrl: "", videoUrl: "",
        coupon: "", waxLabel: "Con Amor Eterno", forceUnlock: false
      };
      dayEditorModal.classList.add('hidden');
      await saveStateEverywhere();
      renderAll();
    });

    document.getElementById('closeDayEditorBtn').addEventListener('click', () => dayEditorModal.classList.add('hidden'));
    document.getElementById('cancelDayEdBtn').addEventListener('click', () => dayEditorModal.classList.add('hidden'));

    // ===================================================================
    // 8. UTILIDADES Y ATMÓSFERA INVERNAL EN CANVAS
    // ===================================================================
    let notifTimeout;
    function showNotification(msg) {
      const banner = document.getElementById('toastBanner');
      banner.textContent = msg;
      banner.classList.remove('hidden');
      clearTimeout(notifTimeout);
      notifTimeout = setTimeout(() => banner.classList.add('hidden'), 3500);
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    const canvas = document.getElementById('atmosphereCanvas');
    const ctx = canvas.getContext('2d');
    let cw, ch, flakes = [];

    function resizeAtmosphere() {
      cw = canvas.width = window.innerWidth;
      ch = canvas.height = window.innerHeight;
    }
    window.addEventListener('resize', resizeAtmosphere);
    resizeAtmosphere();

    function initAtmosphere() {
      flakes = Array.from({ length: 75 }, (_, i) => ({
        x: Math.random() * cw,
        y: Math.random() * ch,
        r: Math.random() * 2.4 + 0.7,
        vx: (Math.random() - 0.5) * 0.4,
        vy: Math.random() * 0.75 + 0.2,
        alpha: Math.random() * 0.7 + 0.2,
        isSnow: i % 2 === 0
      }));
    }

    function drawAtmosphere() {
      ctx.clearRect(0, 0, cw, ch);
      const isNarnia = state.theme === 'narnia';

      flakes.forEach(f => {
        ctx.beginPath();
        ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);

        if (isNarnia || f.isSnow) {
          ctx.fillStyle = `rgba(240, 248, 255, ${f.alpha * 0.75})`;
          f.y += f.vy;
        } else {
          ctx.fillStyle = `rgba(243, 229, 171, ${f.alpha})`;
          f.y -= f.vy * 0.65;
        }
        ctx.fill();

        f.x += f.vx;
        if (f.y > ch) f.y = 0;
        if (f.y < 0) f.y = ch;
        if (f.x > cw) f.x = 0;
        if (f.x < 0) f.x = cw;
      });

      requestAnimationFrame(drawAtmosphere);
    }

    window.onload = () => {
      initAtmosphere();
      drawAtmosphere();
      renderAll();
      initCloudConnection();
    };
  </script>
</body>
</html>
