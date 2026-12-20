[Uploading hardy_lingerie_loja_virtual_interativa.html…]()
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>HARDY LINGERIE — Catálogo Interativo</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400&family=Inter:wght@300;400;500;600;700&family=Montserrat:wght@200;300;400;500;600&display=swap" rel="stylesheet" />
  <style>
    :root {
      --hardy-wine: #73131E;
      --hardy-deep: #520B13;
      --hardy-bg: #FAF6F4;
      --hardy-nude: #EDE4DF;
      --hardy-gold: #C89B7B;
      --hardy-ink: #1A1415;
    }

    html { scroll-behavior: smooth; }
    body {
      font-family: 'Inter', sans-serif;
      background-color: var(--hardy-bg);
      color: var(--hardy-ink);
      overflow-x: hidden;
    }
    .font-serif-editorial { font-family: 'Cormorant Garamond', serif; }

    /* Marquee em linha única sem cortes */
    .marquee-wrap {
      overflow: hidden;
      white-space: nowrap;
      display: flex;
      align-items: center;
      height: 36px;
      background-color: var(--hardy-wine);
      color: #fff;
    }
    .marquee-track {
      display: inline-flex;
      align-items: center;
      line-height: 1;
      white-space: nowrap;
      animation: marqueeScroll 28s linear infinite;
    }
    @keyframes marqueeScroll {
      0% { transform: translateX(0); }
      100% { transform: translateX(-50%); }
    }

    /* Splash Screen e Animação da Logo */
    .splash-screen {
      position: fixed;
      inset: 0;
      z-index: 100;
      background: radial-gradient(circle at center, #FFFFFF 0%, #FAF6F4 65%, #F2E7E2 100%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      transition: opacity 0.8s ease, visibility 0.8s ease;
    }
    .splash-screen.hidden-splash {
      opacity: 0;
      visibility: hidden;
      pointer-events: none;
    }
    .lotus-center {
      opacity: 0;
      transform-origin: 416px 86px;
      animation: petalPopCenter 0.8s cubic-bezier(0.22, 1, 0.36, 1) 0.15s forwards;
    }
    .lotus-inner {
      opacity: 0;
      transform-origin: 416px 86px;
      animation: petalPop 0.8s cubic-bezier(0.22, 1, 0.36, 1) 0.35s forwards;
    }
    .lotus-outer {
      opacity: 0;
      transform-origin: 416px 86px;
      animation: petalPop 0.85s cubic-bezier(0.22, 1, 0.36, 1) 0.55s forwards;
    }
    .logo-lingerie-anim {
      opacity: 0;
      animation: fadeUpSoft 0.7s ease 0.6s forwards;
    }
    .logo-hardy-anim {
      opacity: 0;
      animation: fadeUpSoft 0.9s ease 0.75s forwards;
    }
    @keyframes petalPopCenter {
      0% { opacity: 0; transform: scale(0.5) translateY(14px); }
      100% { opacity: 1; transform: scale(1) translateY(0); }
    }
    @keyframes petalPop {
      0% { opacity: 0; transform: scale(0.65) translateY(10px); }
      100% { opacity: 1; transform: scale(1) translateY(0); }
    }
    @keyframes fadeUpSoft {
      0% { opacity: 0; transform: translateY(8px); }
      100% { opacity: 1; transform: translateY(0); }
    }

    /* Moldura Oval do Hero */
    .hero-oval {
      border-radius: 999px;
      box-shadow: 0 25px 60px -15px rgba(82, 11, 19, 0.25);
    }

    /* Cards em Arco */
    .arch-card {
      border-top-left-radius: 999px;
      border-top-right-radius: 999px;
    }

    /* Scrollbar sutil */
    ::-webkit-scrollbar { width: 8px; height: 8px; }
    ::-webkit-scrollbar-track { background: #FAF6F4; }
    ::-webkit-scrollbar-thumb { background: #C89B7B; border-radius: 999px; }
    ::-webkit-scrollbar-thumb:hover { background: #73131E; }
  </style>
</head>
<body>

  <!-- TOAST DE NOTIFICAÇÃO -->
  <div id="toastBox" class="fixed bottom-5 right-5 z-[120] hidden bg-[#520B13] text-white px-5 py-3 rounded-2xl shadow-xl border border-[#C89B7B]/40 text-xs font-medium tracking-wide max-w-sm transition-all"></div>

  <!-- SPLASH SCREEN -->
  <div id="splashScreen" class="splash-screen">
    <div id="splashLogo" class="w-[320px] sm:w-[430px] px-4"></div>
    <p class="mt-4 text-xs tracking-[0.35em] uppercase text-[#73131E]/80 font-medium">Sua elegância começa aqui</p>
    <div class="mt-8 w-44 h-[2px] bg-[#EDE4DF] overflow-hidden rounded-full">
      <div class="h-full bg-[#73131E] animate-pulse w-full"></div>
    </div>
    <button onclick="closeSplash()" class="mt-8 text-xs tracking-[0.2em] uppercase text-[#1A1415]/60 hover:text-[#73131E] transition">
      Pular entrada
    </button>
  </div>

  <!-- BARRA SUPERIOR (MARQUEE) -->
  <div class="fixed top-0 left-0 right-0 z-40 marquee-wrap">
    <div id="marqueeTrack" class="marquee-track text-[11px] font-medium tracking-[0.18em] uppercase"></div>
  </div>

  <!-- CABEÇALHO -->
  <header class="fixed top-9 left-0 right-0 z-30 bg-[#FAF6F4]/95 backdrop-blur-md border-b border-[#EDE4DF]">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between gap-4">
      <div class="flex items-center gap-3">
        <button onclick="toggleFullMenu(true)" class="p-2 -ml-2 rounded-full hover:bg-[#EDE4DF] transition" aria-label="Abrir menu">
          <svg class="w-6 h-6 text-[#1A1415]" fill="none" stroke="currentColor" stroke-width="1.6" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h10"/>
          </svg>
        </button>
        <a href="#inicio" id="headerLogo" class="h-12 sm:h-14 md:h-16 flex items-center"></a>
      </div>

      <nav class="hidden lg:flex items-center gap-7 text-xs uppercase tracking-[0.18em] font-medium text-[#1A1415]/80">
        <a href="#inicio" class="hover:text-[#73131E] transition">Início</a>
        <a href="#momentos" class="hover:text-[#73131E] transition">Categorias</a>
        <a href="#destaques" class="hover:text-[#73131E] transition">Destaques</a>
        <a href="#catalogo" class="hover:text-[#73131E] transition">Catálogo</a>
      </nav>

      <div class="flex items-center gap-2 sm:gap-3">
        <button onclick="openAuthModal()" class="inline-flex items-center gap-2 px-3 sm:px-4 py-2 rounded-full border border-[#C89B7B]/60 text-xs font-medium text-[#520B13] hover:bg-[#73131E] hover:text-white hover:border-[#73131E] transition">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/>
          </svg>
          <span class="hidden sm:inline">Área Restrita</span>
        </button>

        <button onclick="toggleBag(true)" class="relative inline-flex items-center gap-2 px-3.5 sm:px-4 py-2 rounded-full bg-[#73131E] text-white text-xs font-medium hover:bg-[#520B13] transition shadow-sm">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z"/>
          </svg>
          <span class="hidden sm:inline">Sacola</span>
          <span id="bagCount" class="inline-flex items-center justify-center min-w-[18px] h-[18px] px-1 text-[10px] font-bold rounded-full bg-[#C89B7B] text-[#1A1415]">0</span>
        </button>
      </div>
    </div>
  </header>

  <!-- MENU TELA CHEIA -->
  <div id="fullMenu" class="fixed inset-0 z-50 bg-[#520B13] text-white hidden flex-col justify-between p-6 sm:p-10 overflow-y-auto">
    <div class="flex items-center justify-between">
      <div id="menuLogo" class="h-14 sm:h-16 flex items-center"></div>
      <button onclick="toggleFullMenu(false)" class="p-2 rounded-full border border-white/25 hover:bg-white/10 transition" aria-label="Fechar menu">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.6" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
        </svg>
      </button>
    </div>

    <div class="my-10 grid md:grid-cols-2 gap-10 max-w-5xl">
      <div>
        <p class="text-[11px] uppercase tracking-[0.28em] text-[#C89B7B] mb-5">Categorias</p>
        <div id="fullMenuCategories" class="flex flex-col gap-3 font-serif-editorial text-3xl sm:text-4xl"></div>
      </div>
      <div class="flex flex-col justify-end gap-4 text-sm text-white/80">
        <p class="text-[11px] uppercase tracking-[0.28em] text-[#C89B7B]">Atendimento Personalizado</p>
        <p id="menuPhone"></p>
        <p id="menuEmail"></p>
        <p id="menuInsta"></p>
        <p id="menuHours" class="text-white/60 text-xs"></p>
        <div class="pt-4 flex flex-wrap gap-3">
          <button onclick="toggleFullMenu(false); openAuthModal();" class="px-5 py-2.5 rounded-full border border-[#C89B7B] text-[#C89B7B] hover:bg-[#C89B7B] hover:text-[#1A1415] transition text-xs uppercase tracking-[0.15em]">
            Acessar Área Restrita
          </button>
        </div>
      </div>
    </div>

    <p class="text-xs text-white/40">© <span id="menuYear"></span> HARDY LINGERIE — Todos os direitos reservados.</p>
  </div>

  <!-- CONTEÚDO PRINCIPAL -->
  <main id="inicio" class="pt-[116px]">
    <!-- HERO SPLIT -->
    <section class="max-w-7xl mx-auto px-4 sm:px-6 py-10 md:py-16 grid lg:grid-cols-12 gap-10 items-center">
      <div class="lg:col-span-6 space-y-6">
        <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-[#EDE4DF] text-[#73131E] text-[11px] font-semibold uppercase tracking-[0.2em]">
          <span class="w-1.5 h-1.5 rounded-full bg-[#73131E]"></span>
          Nova Coleção 2026
        </div>
        <h1 class="font-serif-editorial text-5xl sm:text-6xl lg:text-7xl leading-[0.98] text-[#1A1415]">
          Delicadeza que <span class="italic text-[#73131E]">valoriza</span> a sua essência.
        </h1>
        <p class="text-[#1A1415]/75 text-base sm:text-lg max-w-xl leading-relaxed">
          Explore nosso catálogo interativo, escolha suas cores e tamanhos favoritos e envie seu pedido diretamente para atendimento personalizado das nossas vendedoras.
        </p>
        <div class="flex flex-wrap gap-3 pt-2">
          <a href="#catalogo" class="px-7 py-3.5 rounded-full bg-[#73131E] text-white text-xs font-semibold uppercase tracking-[0.18em] hover:bg-[#520B13] transition shadow-md">
            Explorar Catálogo
          </a>
          <a href="#destaques" class="px-7 py-3.5 rounded-full border border-[#73131E]/30 text-[#73131E] text-xs font-semibold uppercase tracking-[0.18em] hover:bg-[#EDE4DF] transition">
            Ver Destaques
          </a>
        </div>
      </div>

      <div class="lg:col-span-6 flex justify-center">
        <div class="relative p-3 sm:p-4 rounded-[999px] border border-[#C89B7B]/70">
          <div class="hero-oval overflow-hidden w-[290px] sm:w-[370px] h-[390px] sm:h-[490px] bg-[#EDE4DF]">
            <img src="https://images.unsplash.com/photo-1515372039744-b8f02a3ae446?auto=format&fit=crop&w=900&q=80" alt="Coleção Hardy Lingerie" class="w-full h-full object-cover" onerror="this.src='https://placehold.co/600x800/EDE4DF/73131E?text=HARDY+LINGERIE'" />
          </div>
          <div class="absolute -bottom-3 -left-4 sm:left-0 bg-white/95 backdrop-blur px-5 py-3 rounded-2xl shadow-lg border border-[#EDE4DF]">
            <p class="text-[10px] uppercase tracking-[0.2em] text-[#73131E] font-semibold">Atendimento Exclusivo</p>
            <p class="font-serif-editorial text-lg text-[#1A1415]">Escolha online, finalize no WhatsApp</p>
          </div>
        </div>
      </div>
    </section>

    <!-- CARDS EM ARCO (CATEGORIAS) -->
    <section id="momentos" class="max-w-7xl mx-auto px-4 sm:px-6 py-12">
      <div class="text-center max-w-2xl mx-auto mb-10">
        <p class="text-[11px] uppercase tracking-[0.25em] text-[#73131E] font-semibold">Para cada momento</p>
        <h2 class="font-serif-editorial text-4xl sm:text-5xl text-[#1A1415] mt-2">Navegue por Categorias</h2>
      </div>
      <div id="archCategoriesGrid" class="grid grid-cols-2 md:grid-cols-4 gap-5 sm:gap-7"></div>
    </section>

    <!-- FAIXA DESTAQUES (VINHO PROFUNDO) -->
    <section id="destaques" class="bg-[#520B13] text-white py-16 my-8">
      <div class="max-w-7xl mx-auto px-4 sm:px-6">
        <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-10">
          <div>
            <p class="text-[11px] uppercase tracking-[0.25em] text-[#C89B7B]">Seleção da Semana</p>
            <h2 class="font-serif-editorial text-4xl sm:text-5xl mt-1">Destaques HARDY</h2>
          </div>
          <p class="text-sm text-white/70 max-w-md">Clique nas cores abaixo de cada peça para visualizar instantaneamente a variação correspondente.</p>
        </div>
        <div id="featuredGrid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-7"></div>
      </div>
    </section>

    <!-- CATÁLOGO COMPLETO -->
    <section id="catalogo" class="max-w-7xl mx-auto px-4 sm:px-6 py-14">
      <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-6 mb-8">
        <div>
          <p class="text-[11px] uppercase tracking-[0.25em] text-[#73131E] font-semibold">Coleção Completa</p>
          <h2 class="font-serif-editorial text-4xl sm:text-5xl text-[#1A1415] mt-1">Nosso Catálogo</h2>
        </div>

        <div class="flex flex-col sm:flex-row gap-3 w-full lg:w-auto">
          <input id="searchInput" type="text" oninput="renderCatalog()" placeholder="Buscar produto..." class="px-4 py-2.5 rounded-full bg-white border border-[#EDE4DF] text-sm focus:outline-none focus:border-[#73131E] sm:w-64" />
          <select id="sizeFilter" onchange="renderCatalog()" class="px-4 py-2.5 rounded-full bg-white border border-[#EDE4DF] text-sm focus:outline-none focus:border-[#73131E]">
            <option value="">Todos os tamanhos</option>
            <option value="P">Tamanho P</option>
            <option value="M">Tamanho M</option>
            <option value="G">Tamanho G</option>
            <option value="GG">Tamanho GG</option>
            <option value="XG">Tamanho XG</option>
          </select>
        </div>
      </div>

      <!-- Filtros de Categoria -->
      <div id="categoryFilters" class="flex flex-wrap gap-2 mb-9"></div>

      <!-- Grade de Produtos -->
      <div id="catalogGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6"></div>
    </section>
  </main>

  <!-- RODAPÉ -->
  <footer class="bg-[#520B13] text-white mt-14">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-14 grid md:grid-cols-3 gap-10">
      <div>
        <div id="footerLogo" class="h-12 sm:h-14 mb-4 flex items-center"></div>
        <p class="text-sm text-white/70 leading-relaxed max-w-xs">Elegância, conforto e sofisticação em cada detalhe. Atendimento personalizado direto com nossas vendedoras.</p>
      </div>

      <div>
        <p class="text-[11px] uppercase tracking-[0.22em] text-[#C89B7B] font-semibold mb-4">Categorias</p>
        <div id="footerCategories" class="flex flex-col gap-2 text-sm text-white/80"></div>
      </div>

      <div>
        <p class="text-[11px] uppercase tracking-[0.22em] text-[#C89B7B] font-semibold mb-4">Contato &amp; Loja</p>
        <div class="space-y-2 text-sm text-white/80">
          <p>WhatsApp: <span id="footerPhone"></span></p>
          <p>E-mail: <span id="footerEmail"></span></p>
          <p>Instagram: <span id="footerInsta"></span></p>
          <p>Local: <span id="footerAddress"></span></p>
          <p class="text-white/60 text-xs pt-1" id="footerHours"></p>
        </div>
      </div>
    </div>
    <div class="border-t border-white/10 py-5 text-center text-xs text-white/50">
      © <span id="footerYear"></span> HARDY LINGERIE. Todos os direitos reservados.
    </div>
  </footer>

  <!-- MODAL DETALHES DO PRODUTO -->
  <div id="productModal" class="fixed inset-0 z-50 bg-black/60 backdrop-blur-sm hidden items-center justify-center p-4">
    <div class="bg-[#FAF6F4] rounded-3xl max-w-4xl w-full max-h-[90vh] overflow-y-auto shadow-2xl grid md:grid-cols-2 relative">
      <button onclick="closeProductModal()" class="absolute top-4 right-4 z-10 w-9 h-9 rounded-full bg-white/90 text-[#1A1415] flex items-center justify-center shadow hover:bg-[#73131E] hover:text-white transition" aria-label="Fechar">✕</button>
      <div class="bg-[#EDE4DF] relative min-h-[320px] flex items-center justify-center overflow-hidden">
        <img id="modalImg" src="" alt="" class="w-full h-full object-cover max-h-[520px]" onerror="this.src='https://placehold.co/600x800/EDE4DF/73131E?text=HARDY'" />
      </div>
      <div class="p-6 sm:p-8 flex flex-col justify-between gap-6">
        <div>
          <span id="modalCategory" class="text-[11px] uppercase tracking-[0.2em] text-[#73131E] font-semibold"></span>
          <h3 id="modalTitle" class="font-serif-editorial text-3xl sm:text-4xl text-[#1A1415] mt-1"></h3>
          <p id="modalPrice" class="text-2xl font-semibold text-[#73131E] mt-2"></p>
          <p id="modalDesc" class="text-sm text-[#1A1415]/75 mt-4 leading-relaxed"></p>

          <div class="mt-6">
            <p class="text-xs font-semibold uppercase tracking-[0.15em] text-[#1A1415]/70 mb-2">
              Cor: <span id="modalColorName" class="text-[#73131E]"></span>
            </p>
            <div id="modalColors" class="grid grid-cols-2 sm:grid-cols-3 gap-2"></div>
          </div>

          <div class="mt-6">
            <p class="text-xs font-semibold uppercase tracking-[0.15em] text-[#1A1415]/70 mb-2">Tamanho</p>
            <div id="modalSizes" class="flex flex-wrap gap-2"></div>
          </div>
        </div>

        <button onclick="addSelectedToBag()" class="w-full py-3.5 rounded-full bg-[#73131E] text-white text-xs font-semibold uppercase tracking-[0.18em] hover:bg-[#520B13] transition shadow">
          Adicionar à Sacola
        </button>
      </div>
    </div>
  </div>

  <!-- SACOLA DESLIZANTE -->
  <div id="bagDrawer" class="fixed inset-0 z-50 bg-black/50 backdrop-blur-sm hidden justify-end">
    <div class="bg-[#FAF6F4] w-full max-w-md h-full flex flex-col shadow-2xl">
      <div class="px-6 py-5 border-b border-[#EDE4DF] flex items-center justify-between">
        <div>
          <h3 class="font-serif-editorial text-2xl text-[#1A1415]">Sua Sacola</h3>
          <p class="text-xs text-[#1A1415]/60">Finalize enviando seu pedido para atendimento</p>
        </div>
        <button onclick="toggleBag(false)" class="p-2 rounded-full hover:bg-[#EDE4DF]" aria-label="Fechar sacola">✕</button>
      </div>

      <div id="bagItems" class="flex-1 overflow-y-auto p-6 space-y-4"></div>

      <div class="p-6 border-t border-[#EDE4DF] bg-white space-y-3">
        <div class="flex items-center justify-between text-base font-semibold">
          <span>Total estimado</span>
          <span id="bagTotal" class="text-[#73131E]">R$ 0,00</span>
        </div>

        <form onsubmit="submitOrder(event)" class="space-y-2.5 pt-2">
          <input id="custName" required placeholder="Seu nome completo" class="w-full px-3.5 py-2.5 rounded-xl border border-[#EDE4DF] text-sm focus:outline-none focus:border-[#73131E]" />
          <input id="custPhone" required placeholder="Seu WhatsApp (ex: 88 99999-9999)" class="w-full px-3.5 py-2.5 rounded-xl border border-[#EDE4DF] text-sm focus:outline-none focus:border-[#73131E]" />
          <input id="custEmail" type="email" required placeholder="Seu e-mail" class="w-full px-3.5 py-2.5 rounded-xl border border-[#EDE4DF] text-sm focus:outline-none focus:border-[#73131E]" />
          <button type="submit" class="w-full py-3.5 rounded-full bg-[#73131E] text-white text-xs font-semibold uppercase tracking-[0.18em] hover:bg-[#520B13] transition">
            Confirmar Pedido &amp; Enviar WhatsApp
          </button>
        </form>
      </div>
    </div>
  </div>

  <!-- MODAL DE LOGIN / ÁREA RESTRITA -->
  <div id="authModal" class="fixed inset-0 z-50 bg-black/60 backdrop-blur-sm hidden items-center justify-center p-4">
    <div class="bg-[#FAF6F4] rounded-3xl max-w-md w-full p-7 sm:p-8 shadow-2xl relative">
      <button onclick="closeAuthModal()" class="absolute top-4 right-4 p-2 rounded-full hover:bg-[#EDE4DF]" aria-label="Fechar login">✕</button>
      <div id="loginLogo" class="h-12 flex justify-center mb-5"></div>
      <h3 class="font-serif-editorial text-3xl text-center text-[#1A1415]">Área Restrita</h3>
      <p class="text-xs text-center text-[#1A1415]/60 mb-6">Acesso exclusivo para Vendedoras e Administração Geral</p>

      <form onsubmit="handleLogin(event)" class="space-y-3.5">
        <div>
          <label class="text-xs font-medium text-[#1A1415]/70">E-mail</label>
          <input id="loginEmail" type="email" required class="mt-1 w-full px-4 py-2.5 rounded-xl border border-[#EDE4DF] bg-white text-sm focus:outline-none focus:border-[#73131E]" placeholder="seu@email.com" />
        </div>
        <div>
          <label class="text-xs font-medium text-[#1A1415]/70">Senha</label>
          <input id="loginPassword" type="password" required class="mt-1 w-full px-4 py-2.5 rounded-xl border border-[#EDE4DF] bg-white text-sm focus:outline-none focus:border-[#73131E]" placeholder="••••••" />
        </div>
        <p id="loginError" class="text-xs text-red-700 font-medium hidden"></p>
        <button type="submit" class="w-full py-3 rounded-full bg-[#73131E] text-white text-xs font-semibold uppercase tracking-[0.18em] hover:bg-[#520B13] transition">
          Entrar no Painel
        </button>
      </form>
    </div>
  </div>

  <!-- PAINEL ADMINISTRATIVO (TELA CHEIA) -->
  <div id="adminPanel" class="fixed inset-0 z-50 bg-[#F4F0EE] hidden flex-col">
    <header class="bg-[#520B13] text-white px-4 sm:px-8 h-16 flex items-center justify-between shadow">
      <div class="flex items-center gap-4">
        <div id="adminLogo" class="h-11 sm:h-12 flex items-center"></div>
        <div class="hidden sm:block border-l border-white/20 pl-4">
          <p class="text-xs font-semibold" id="adminUserName"></p>
          <p class="text-[10px] uppercase tracking-[0.15em] text-[#C89B7B]" id="adminUserRole"></p>
        </div>
      </div>
      <div class="flex items-center gap-2">
        <button onclick="closeAdminPanel()" class="px-4 py-1.5 rounded-full bg-white/10 hover:bg-white/20 text-xs transition">Ver Loja</button>
        <button onclick="logout()" class="px-4 py-1.5 rounded-full bg-[#C89B7B] text-[#1A1415] font-semibold text-xs hover:opacity-90 transition">Sair</button>
      </div>
    </header>

    <div class="bg-white border-b border-[#EDE4DF] px-4 sm:px-8 overflow-x-auto">
      <div id="adminTabs" class="flex gap-2 py-2.5 whitespace-nowrap"></div>
    </div>

    <div id="adminContent" class="flex-1 overflow-y-auto p-4 sm:p-8 max-w-6xl w-full mx-auto"></div>
  </div>

  <script>
    // ---------- TOAST (sem alert/confirm) ----------
    let toastTimer = null;
    function showToast(msg) {
      const box = document.getElementById('toastBox');
      box.textContent = msg;
      box.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => box.classList.add('hidden'), 3200);
    }

    // ---------- LOGO OFICIAL HARDY (SVG INLINE FIEL & LEGÍVEL) ----------
    function renderHardyLogo(color = '#1A1415', className = 'w-full h-full', animated = false) {
      const cCenter = animated ? 'lotus-center' : '';
      const cInner = animated ? 'lotus-inner' : '';
      const cOuter = animated ? 'lotus-outer' : '';
      const cLing = animated ? 'logo-lingerie-anim' : '';
      const cHardy = animated ? 'logo-hardy-anim' : '';
      return `
        <svg viewBox="0 0 540 220" class="${className}" fill="none" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="HARDY LINGERIE">
          <text x="12" y="74" fill="${color}" font-family="'Montserrat', 'Inter', sans-serif" font-size="34" font-weight="500" letter-spacing="10" class="${cLing}">LINGERIE</text>
          <g fill="${color}">
            <!-- Pétala central maior -->
            <path class="${cCenter}" fill="${color}" d="M416 14 C429 31 446 47 446 66 C446 77 439 87 432 95 C426 88 421 82 416 78 C411 82 406 88 400 95 C393 87 386 77 386 66 C386 47 403 31 416 14 Z" />
            <!-- Pétalas internas -->
            <path class="${cInner}" fill="${color}" d="M369 25 C382 28 395 37 401 47 C393 55 385 64 381 74 C374 67 366 60 356 56 C355 44 360 32 369 25 Z" />
            <path class="${cInner}" fill="${color}" d="M463 25 C450 28 437 37 431 47 C439 55 447 64 451 74 C458 67 466 60 476 56 C477 44 472 32 463 25 Z" />
            <!-- Pétalas externas -->
            <path class="${cOuter}" fill="${color}" d="M326 60 C340 53 356 54 369 62 C377 67 383 74 389 83 C377 82 364 81 352 79 C355 84 358 88 361 92 C345 90 330 85 322 77 C319 72 320 65 326 60 Z" />
            <path class="${cOuter}" fill="${color}" d="M506 60 C492 53 476 54 463 62 C455 67 449 74 443 83 C455 82 468 81 480 79 C477 84 474 88 471 92 C487 90 502 85 510 77 C513 72 512 65 506 60 Z" />
          </g>
          <text x="8" y="198" fill="${color}" font-family="'Montserrat', 'Inter', sans-serif" font-size="132" font-weight="200" letter-spacing="14" class="${cHardy}">HARDY</text>
        </svg>
      `;
    }

    // ---------- CHAVES LOCALSTORAGE ----------
    const KEYS = {
      settings: 'hardy_settings_v1',
      categories: 'hardy_categories_v1',
      products: 'hardy_products_v1',
      orders: 'hardy_orders_v1',
      users: 'hardy_users_v1',
      logs: 'hardy_logs_v1'
    };

    const load = (k, fallback) => {
      try {
        const raw = localStorage.getItem(k);
        return raw ? JSON.parse(raw) : fallback;
      } catch { return fallback; }
    };
    const save = (k, v) => {
      try {
        localStorage.setItem(k, JSON.stringify(v));
      } catch {
        showToast('Armazenamento local cheio! Exclua imagens antigas ou use links (URL).');
      }
    };

    // ---------- UPLOAD E COMPRESSÃO AUTOMÁTICA DE IMAGEM ----------
    function handleImageUpload(fileInputId, targetUrlInputId, previewImgId) {
      const input = document.getElementById(fileInputId);
      const file = input && input.files && input.files[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = function (e) {
        const img = new Image();
        img.onload = function () {
          const canvas = document.createElement('canvas');
          const MAX_WIDTH = 900;
          let w = img.width;
          let h = img.height;

          if (w > MAX_WIDTH) {
            h = Math.round((h * MAX_WIDTH) / w);
            w = MAX_WIDTH;
          }

          canvas.width = w;
          canvas.height = h;
          const ctx = canvas.getContext('2d');
          ctx.drawImage(img, 0, 0, w, h);

          const compressedDataUrl = canvas.toDataURL('image/jpeg', 0.75);
          const urlInput = document.getElementById(targetUrlInputId);
          if (urlInput) urlInput.value = compressedDataUrl;

          if (previewImgId) {
            const prev = document.getElementById(previewImgId);
            if (prev) {
              prev.src = compressedDataUrl;
              prev.classList.remove('hidden');
            }
          }
          showToast('Imagem otimizada e pronta para salvar!');
        };
        img.onerror = function () {
          showToast('Não foi possível ler esta imagem.');
        };
        img.src = e.target.result;
      };
      reader.readAsDataURL(file);
    }

    function updateUrlPreview(url, previewImgId) {
      const prev = document.getElementById(previewImgId);
      if (!prev) return;
      if (url && url.trim()) {
        prev.src = url.trim();
        prev.classList.remove('hidden');
      } else {
        prev.src = '';
        prev.classList.add('hidden');
      }
    }

    // ---------- DADOS INICIAIS ----------
    const COLOR_PALETTE = [
      { name: 'Vinho Bordô', hex: '#73131E' },
      { name: 'Rubi Profundo', hex: '#520B13' },
      { name: 'Preto Clássico', hex: '#1A1415' },
      { name: 'Branco', hex: '#FFFFFF' },
      { name: 'Off-White', hex: '#F3ECE7' },
      { name: 'Champagne', hex: '#E3CFC3' },
      { name: 'Nude Rose', hex: '#C89B7B' },
      { name: 'Terracota', hex: '#A05245' },
      { name: 'Rosa Antigo', hex: '#C98B8B' },
      { name: 'Vermelho Paixão', hex: '#9E1B24' },
      { name: 'Azul Marinho', hex: '#1B2A4A' },
      { name: 'Verde Esmeralda', hex: '#1D4D3E' },
      { name: 'Lilás Suave', hex: '#B39EB5' },
      { name: 'Cinza Mescla', hex: '#8C8C8C' }
    ];

    let settings = load(KEYS.settings, {
      whatsapp: '5588999999999',
      email: 'contato@hardylingerie.com.br',
      instagram: '@hardylingerie',
      address: 'Carnaubal, CE',
      hours: 'Seg a Sáb • 08h às 19h',
      marquee: '• FORMAS DE PAGAMENTO • PIX E CARTÃO - atendimento personalizado'
    });

    let categories = load(KEYS.categories, [
      { id: 'cat-1', name: 'Conjuntos', image: 'https://images.unsplash.com/photo-1515372039744-b8f02a3ae446?auto=format&fit=crop&w=600&q=80' },
      { id: 'cat-2', name: 'Sutiãs', image: 'https://images.unsplash.com/photo-1509631179647-0177331693ae?auto=format&fit=crop&w=600&q=80' },
      { id: 'cat-3', name: 'Calcinhas', image: 'https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?auto=format&fit=crop&w=600&q=80' },
      { id: 'cat-4', name: 'Pijamas & Robes', image: 'https://images.unsplash.com/photo-1496747611176-843222e1e57c?auto=format&fit=crop&w=600&q=80' }
    ]);

    let products = load(KEYS.products, [
      {
        id: 'p-1',
        name: 'Conjunto Floral Renda',
        category: 'Conjuntos',
        price: 89.90,
        featured: true,
        available: true,
        sizes: ['P', 'M', 'G', 'GG'],
        description: 'Conjunto em renda antialérgica com forro 100% algodão, alças reguláveis e toque macio para o dia a dia ou ocasiões especiais.',
        colors: [
          { name: 'Vinho Bordô', hex: '#73131E', image: 'https://images.unsplash.com/photo-1515372039744-b8f02a3ae446?auto=format&fit=crop&w=800&q=80' },
          { name: 'Preto Clássico', hex: '#1A1415', image: 'https://images.unsplash.com/photo-1509631179647-0177331693ae?auto=format&fit=crop&w=800&q=80' },
          { name: 'Nude Rose', hex: '#C89B7B', image: 'https://images.unsplash.com/photo-1496747611176-843222e1e57c?auto=format&fit=crop&w=800&q=80' }
        ]
      },
      {
        id: 'p-2',
        name: 'Sutiã Bralette Imperial',
        category: 'Sutiãs',
        price: 59.90,
        featured: true,
        available: true,
        sizes: ['P', 'M', 'G'],
        description: 'Modelagem anatômica sem bojo rígido, proporcionando sustentação natural e acabamento sofisticado.',
        colors: [
          { name: 'Champagne', hex: '#E3CFC3', image: 'https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?auto=format&fit=crop&w=800&q=80' },
          { name: 'Rubi Profundo', hex: '#520B13', image: 'https://images.unsplash.com/photo-1515372039744-b8f02a3ae446?auto=format&fit=crop&w=800&q=80' }
        ]
      },
      {
        id: 'p-3',
        name: 'Robe Cetim Seda',
        category: 'Pijamas & Robes',
        price: 119.90,
        featured: true,
        available: true,
        sizes: ['M', 'G', 'GG', 'XG'],
        description: 'Caimento fluido em cetim premium com faixa para amarração na cintura e brilho acetinado discreto.',
        colors: [
          { name: 'Off-White', hex: '#F3ECE7', image: 'https://images.unsplash.com/photo-1496747611176-843222e1e57c?auto=format&fit=crop&w=800&q=80' },
          { name: 'Preto', hex: '#1A1415', image: 'https://images.unsplash.com/photo-1509631179647-0177331693ae?auto=format&fit=crop&w=800&q=80' }
        ]
      },
      {
        id: 'p-4',
        name: 'Kit 3 Calcinhas Confort',
        category: 'Calcinhas',
        price: 49.90,
        featured: false,
        available: true,
        sizes: ['P', 'M', 'G', 'GG'],
        description: 'Microfibra respirável com corte a laser que não marca sob a roupa.',
        colors: [
          { name: 'Mix Nude', hex: '#C89B7B', image: 'https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?auto=format&fit=crop&w=800&q=80' },
          { name: 'Preto / Vinho', hex: '#73131E', image: 'https://images.unsplash.com/photo-1515372039744-b8f02a3ae446?auto=format&fit=crop&w=800&q=80' }
        ]
      }
    ]);

    let users = load(KEYS.users, [
      { id: 'u-1', name: 'Administrador Geral', email: 'admin@hardy.com', password: 'admin123', role: 'admin', status: 'Ativo', lastLogin: 'Nunca' },
      { id: 'u-2', name: 'Ana Paula (Vendedora)', email: 'vendedora@hardy.com', password: '123456', role: 'vendedora', status: 'Ativo', lastLogin: 'Nunca' }
    ]);

    let orders = load(KEYS.orders, []);
    let logs = load(KEYS.logs, []);

    let bag = [];
    let activeCategory = 'Todas';
    let currentModalProduct = null;
    let selectedColorIdx = 0;
    let selectedSize = '';
    let currentUser = null;
    let currentAdminTab = 'orders';

    const formatBRL = v => Number(v).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });

    function addLog(action) {
      logs.unshift({
        id: 'log-' + Date.now(),
        at: new Date().toLocaleString('pt-BR'),
        by: currentUser ? currentUser.name : 'Sistema',
        action
      });
      if (logs.length > 80) logs.pop();
      save(KEYS.logs, logs);
    }

    // ---------- SPLASH & INIT ----------
    function closeSplash() {
      document.getElementById('splashScreen').classList.add('hidden-splash');
    }

    function applySettingsUI() {
      const mText = (settings.marquee || '• FORMAS DE PAGAMENTO • PIX E CARTÃO - atendimento personalizado');
      const m = `${mText} \u00A0\u00A0\u00A0\u00A0 `;
      document.getElementById('marqueeTrack').textContent = m.repeat(8);
      document.getElementById('footerPhone').textContent = settings.whatsapp;
      document.getElementById('footerEmail').textContent = settings.email;
      document.getElementById('footerInsta').textContent = settings.instagram;
      document.getElementById('footerAddress').textContent = settings.address;
      document.getElementById('footerHours').textContent = settings.hours;
      document.getElementById('menuPhone').textContent = 'WhatsApp: ' + settings.whatsapp;
      document.getElementById('menuEmail').textContent = settings.email;
      document.getElementById('menuInsta').textContent = settings.instagram;
      document.getElementById('menuHours').textContent = settings.hours;
    }

    function initLogos() {
      document.getElementById('splashLogo').innerHTML = renderHardyLogo('#1A1415', 'w-full h-auto', true);
      document.getElementById('headerLogo').innerHTML = renderHardyLogo('#1A1415', 'h-full w-auto', false);
      document.getElementById('menuLogo').innerHTML = renderHardyLogo('#FFFFFF', 'h-full w-auto', false);
      document.getElementById('footerLogo').innerHTML = renderHardyLogo('#FFFFFF', 'h-full w-auto', false);
      document.getElementById('loginLogo').innerHTML = renderHardyLogo('#1A1415', 'h-full w-auto', false);
      document.getElementById('adminLogo').innerHTML = renderHardyLogo('#FFFFFF', 'h-full w-auto', false);
      const y = new Date().getFullYear();
      document.getElementById('menuYear').textContent = y;
      document.getElementById('footerYear').textContent = y;
    }

    // ---------- LOJA PÚBLICA ----------
    function toggleFullMenu(open) {
      const el = document.getElementById('fullMenu');
      el.classList.toggle('hidden', !open);
      el.classList.toggle('flex', open);
    }

    function filterByCategory(catName) {
      activeCategory = catName;
      renderCategoryFilters();
      renderCatalog();
      toggleFullMenu(false);
      document.getElementById('catalogo').scrollIntoView({ behavior: 'smooth' });
    }

    function renderCategoriesUI() {
      document.getElementById('fullMenuCategories').innerHTML =
        `<button onclick="filterByCategory('Todas')" class="text-left hover:text-[#C89B7B] transition">Todas as Peças</button>` +
        categories.map(c => `<button onclick="filterByCategory('${c.name}')" class="text-left hover:text-[#C89B7B] transition">${c.name}</button>`).join('');

      document.getElementById('footerCategories').innerHTML =
        categories.map(c => `<button onclick="filterByCategory('${c.name}')" class="text-left hover:text-[#C89B7B] transition">${c.name}</button>`).join('');

      document.getElementById('archCategoriesGrid').innerHTML = categories.map(c => `
        <button onclick="filterByCategory('${c.name}')" class="group text-center">
          <div class="arch-card overflow-hidden aspect-[3/4] bg-[#EDE4DF] border border-[#C89B7B]/40 shadow-sm">
            <img src="${c.image || 'https://placehold.co/600x800/EDE4DF/73131E?text=' + encodeURIComponent(c.name)}" alt="${c.name}" class="w-full h-full object-cover group-hover:scale-105 transition duration-500" onerror="this.src='https://placehold.co/600x800/EDE4DF/73131E?text=HARDY'" />
          </div>
          <p class="mt-3 font-serif-editorial text-xl text-[#1A1415] group-hover:text-[#73131E] transition">${c.name}</p>
        </button>
      `).join('');

      renderCategoryFilters();
    }

    function renderCategoryFilters() {
      const all = ['Todas', ...categories.map(c => c.name)];
      document.getElementById('categoryFilters').innerHTML = all.map(name => `
        <button onclick="activeCategory='${name}'; renderCategoryFilters(); renderCatalog();"
          class="px-4 py-2 rounded-full text-xs font-medium uppercase tracking-[0.14em] transition border ${activeCategory === name ? 'bg-[#73131E] text-white border-[#73131E]' : 'bg-white text-[#1A1415]/80 border-[#EDE4DF] hover:border-[#73131E]'}">
          ${name}
        </button>
      `).join('');
    }

    function renderFeatured() {
      const list = products.filter(p => p.featured && p.available);
      document.getElementById('featuredGrid').innerHTML = list.map(p => {
        const firstImg = (p.colors[0] && p.colors[0].image) || '';
        return `
          <div class="bg-white/5 border border-white/10 rounded-3xl overflow-hidden flex flex-col">
            <div class="aspect-[4/5] bg-black/20 overflow-hidden cursor-pointer" onclick="openProductModal('${p.id}')">
              <img id="feat-img-${p.id}" src="${firstImg}" alt="${p.name}" class="w-full h-full object-cover hover:scale-105 transition duration-500" onerror="this.src='https://placehold.co/600x750/520B13/FFFFFF?text=HARDY'" />
            </div>
            <div class="p-5 flex-1 flex flex-col justify-between gap-3">
              <div>
                <p class="text-[10px] uppercase tracking-[0.2em] text-[#C89B7B]">${p.category}</p>
                <h3 class="font-serif-editorial text-2xl mt-0.5">${p.name}</h3>
                <p class="text-lg font-medium text-white mt-1">${formatBRL(p.price)}</p>
              </div>
              <div class="flex items-center justify-between pt-2">
                <div class="flex gap-2">
                  ${p.colors.map(c => `
                    <button title="${c.name}" onclick="document.getElementById('feat-img-${p.id}').src='${c.image}'"
                      class="w-5 h-5 rounded-full border-2 border-white/70 hover:scale-110 transition" style="background:${c.hex}"></button>
                  `).join('')}
                </div>
                <button onclick="openProductModal('${p.id}')" class="text-xs uppercase tracking-[0.15em] text-[#C89B7B] hover:text-white transition">Detalhes →</button>
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    function renderCatalog() {
      const q = (document.getElementById('searchInput').value || '').toLowerCase();
      const sz = document.getElementById('sizeFilter').value;
      const filtered = products.filter(p => {
        if (activeCategory !== 'Todas' && p.category !== activeCategory) return false;
        if (q && !p.name.toLowerCase().includes(q) && !p.description.toLowerCase().includes(q)) return false;
        if (sz && !p.sizes.includes(sz)) return false;
        return true;
      });

      const grid = document.getElementById('catalogGrid');
      if (!filtered.length) {
        grid.innerHTML = `<div class="col-span-full text-center py-12 text-[#1A1415]/60">Nenhum produto encontrado para este filtro.</div>`;
        return;
      }

      grid.innerHTML = filtered.map(p => {
        const firstImg = (p.colors[0] && p.colors[0].image) || '';
        return `
          <div class="bg-white rounded-3xl overflow-hidden border border-[#EDE4DF] shadow-sm hover:shadow-md transition flex flex-col">
            <div class="relative aspect-[3/4] bg-[#EDE4DF] overflow-hidden cursor-pointer" onclick="openProductModal('${p.id}')">
              <img src="${firstImg}" alt="${p.name}" class="w-full h-full object-cover hover:scale-105 transition duration-500" onerror="this.src='https://placehold.co/600x800/EDE4DF/73131E?text=HARDY'" />
              ${!p.available ? `<span class="absolute top-3 left-3 bg-[#1A1415]/85 text-white text-[10px] uppercase tracking-[0.15em] px-3 py-1 rounded-full">Esgotado</span>` : ''}
            </div>
            <div class="p-5 flex-1 flex flex-col justify-between gap-3">
              <div>
                <p class="text-[10px] uppercase tracking-[0.18em] text-[#73131E] font-semibold">${p.category}</p>
                <h3 class="font-serif-editorial text-2xl text-[#1A1415]">${p.name}</h3>
                <p class="text-base font-semibold text-[#73131E] mt-1">${formatBRL(p.price)}</p>
              </div>
              <button onclick="openProductModal('${p.id}')" class="w-full py-2.5 rounded-full border border-[#73131E]/30 text-[#73131E] text-xs font-semibold uppercase tracking-[0.15em] hover:bg-[#73131E] hover:text-white transition">
                Escolher Cor &amp; Tamanho
              </button>
            </div>
          </div>
        `;
      }).join('');
    }

    // ---------- MODAL PRODUTO ----------
    function openProductModal(id) {
      const p = products.find(x => x.id === id);
      if (!p) return;
      currentModalProduct = p;
      selectedColorIdx = 0;
      selectedSize = p.sizes[0] || '';
      document.getElementById('modalCategory').textContent = p.category;
      document.getElementById('modalTitle').textContent = p.name;
      document.getElementById('modalPrice').textContent = formatBRL(p.price);
      document.getElementById('modalDesc').textContent = p.description;
      updateModalSelection();
      const m = document.getElementById('productModal');
      m.classList.remove('hidden');
      m.classList.add('flex');
    }

    function closeProductModal() {
      const m = document.getElementById('productModal');
      m.classList.add('hidden');
      m.classList.remove('flex');
    }

    function updateModalSelection() {
      const p = currentModalProduct;
      const color = p.colors[selectedColorIdx] || { name: 'Padrão', hex: '#73131E', image: '' };
      document.getElementById('modalImg').src = color.image;
      document.getElementById('modalColorName').textContent = color.name;

      document.getElementById('modalColors').innerHTML = p.colors.map((c, i) => `
        <button onclick="selectedColorIdx=${i}; updateModalSelection();" title="${c.name}"
          class="flex items-center gap-2 px-3 py-2 rounded-xl border text-left transition ${i === selectedColorIdx ? 'border-[#73131E] bg-[#EDE4DF]/60 ring-2 ring-[#73131E]/20' : 'border-[#EDE4DF] bg-white hover:border-[#C89B7B]'}">
          <span class="w-5 h-5 rounded-full shrink-0 border border-black/15 shadow-sm" style="background:${c.hex}"></span>
          <span class="text-xs font-medium text-[#1A1415] truncate">${c.name}</span>
        </button>
      `).join('');

      document.getElementById('modalSizes').innerHTML = p.sizes.map(s => `
        <button onclick="selectedSize='${s}'; updateModalSelection();"
          class="px-4 py-2 rounded-full text-xs font-semibold border transition ${s === selectedSize ? 'bg-[#73131E] text-white border-[#73131E]' : 'bg-white text-[#1A1415] border-[#EDE4DF] hover:border-[#73131E]'}">
          ${s}
        </button>
      `).join('');
    }

    function addSelectedToBag() {
      if (!currentModalProduct || !currentModalProduct.available) {
        showToast('Este produto está indisponível no momento.');
        return;
      }
      const c = currentModalProduct.colors[selectedColorIdx] || { name: 'Padrão', image: '' };
      bag.push({
        uid: Date.now() + Math.random(),
        productId: currentModalProduct.id,
        name: currentModalProduct.name,
        price: currentModalProduct.price,
        color: c.name,
        image: c.image,
        size: selectedSize
      });
      renderBag();
      closeProductModal();
      toggleBag(true);
      showToast('Peça adicionada à sacola!');
    }

    // ---------- SACOLA & PEDIDOS ----------
    function toggleBag(open) {
      const el = document.getElementById('bagDrawer');
      el.classList.toggle('hidden', !open);
      el.classList.toggle('flex', open);
    }

    function removeBagItem(uid) {
      bag = bag.filter(i => i.uid !== uid);
      renderBag();
    }

    function renderBag() {
      document.getElementById('bagCount').textContent = bag.length;
      const total = bag.reduce((s, i) => s + Number(i.price), 0);
      document.getElementById('bagTotal').textContent = formatBRL(total);
      const wrap = document.getElementById('bagItems');
      if (!bag.length) {
        wrap.innerHTML = `<p class="text-sm text-center text-[#1A1415]/50 py-12">Sua sacola está vazia.</p>`;
        return;
      }
      wrap.innerHTML = bag.map(i => `
        <div class="flex gap-3.5 bg-white p-3 rounded-2xl border border-[#EDE4DF]">
          <img src="${i.image}" class="w-16 h-20 object-cover rounded-xl bg-[#EDE4DF]" onerror="this.src='https://placehold.co/100x120/EDE4DF/73131E?text=HARDY'" />
          <div class="flex-1 min-w-0">
            <h4 class="text-sm font-semibold truncate">${i.name}</h4>
            <p class="text-xs text-[#1A1415]/60">${i.color} • Tam ${i.size}</p>
            <p class="text-sm font-semibold text-[#73131E] mt-1">${formatBRL(i.price)}</p>
          </div>
          <button onclick="removeBagItem(${i.uid})" class="text-xs text-[#1A1415]/40 hover:text-red-700 self-start">✕</button>
        </div>
      `).join('');
    }

    function submitOrder(e) {
      e.preventDefault();
      if (!bag.length) return showToast('Adicione pelo menos um produto à sacola.');
      const name = document.getElementById('custName').value.trim();
      const phone = document.getElementById('custPhone').value.trim();
      const email = document.getElementById('custEmail').value.trim();
      const total = bag.reduce((s, i) => s + Number(i.price), 0);
      const orderNum = String(orders.length + 1).padStart(6, '0');
      const order = {
        id: '#' + orderNum,
        date: new Date().toLocaleString('pt-BR'),
        customer: { name, phone, email },
        items: [...bag],
        total,
        status: 'Novo pedido',
        responsible: 'Aguardando'
      };
      orders.unshift(order);
      save(KEYS.orders, orders);

      const cleanPhone = (settings.whatsapp || '').replace(/\D/g, '');
      const itemsText = bag.map(i => `• ${i.name} (${i.color} / ${i.size}) - ${formatBRL(i.price)}`).join('%0A');
      const msg = `Olá! Novo pedido *${order.id}* na *HARDY LINGERIE*%0A%0A*Cliente:* ${name}%0A*Tel:* ${phone}%0A*E-mail:* ${email}%0A%0A*Itens:*%0A${itemsText}%0A%0A*Total:* ${formatBRL(total)}`;

      bag = [];
      renderBag();
      e.target.reset();
      toggleBag(false);
      showToast(`Pedido ${order.id} registrado com sucesso!`);
      if (cleanPhone) window.open(`https://wa.me/${cleanPhone}?text=${msg}`, '_blank');
    }

    // ---------- LOGIN & ÁREA RESTRITA ----------
    function openAuthModal() {
      if (currentUser) return openAdminPanel();
      document.getElementById('loginError').classList.add('hidden');
      const m = document.getElementById('authModal');
      m.classList.remove('hidden');
      m.classList.add('flex');
    }

    function closeAuthModal() {
      const m = document.getElementById('authModal');
      m.classList.add('hidden');
      m.classList.remove('flex');
    }

    function handleLogin(e) {
      e.preventDefault();
      const email = document.getElementById('loginEmail').value.trim().toLowerCase();
      const pass = document.getElementById('loginPassword').value;
      const err = document.getElementById('loginError');
      const found = users.find(u => u.email.toLowerCase() === email && u.password === pass);
      if (!found) {
        err.textContent = 'E-mail ou senha inválidos.';
        err.classList.remove('hidden');
        return;
      }
      if (found.status === 'Bloqueado') {
        err.textContent = 'Acesso bloqueado pelo Administrador Geral.';
        err.classList.remove('hidden');
        return;
      }
      found.lastLogin = new Date().toLocaleString('pt-BR');
      save(KEYS.users, users);
      currentUser = found;
      addLog(`Login realizado por ${found.name}`);
      closeAuthModal();
      openAdminPanel();
    }

    function logout() {
      currentUser = null;
      closeAdminPanel();
    }

    function openAdminPanel() {
      document.getElementById('adminUserName').textContent = currentUser.name;
      document.getElementById('adminUserRole').textContent = currentUser.role === 'admin' ? 'Administrador Geral' : 'Vendedora';
      const p = document.getElementById('adminPanel');
      p.classList.remove('hidden');
      p.classList.add('flex');
      renderAdminTabs();
      renderAdminContent();
    }

    function closeAdminPanel() {
      const p = document.getElementById('adminPanel');
      p.classList.add('hidden');
      p.classList.remove('flex');
    }

    function renderAdminTabs() {
      const tabs = [
        { id: 'orders', label: `Pedidos (${orders.length})` },
        { id: 'products', label: `Produtos (${products.length})` },
        { id: 'categories', label: `Categorias (${categories.length})` },
        { id: 'users', label: `Usuários / Equipe (${users.length})` },
        { id: 'settings', label: 'Contato & Loja' }
      ];
      document.getElementById('adminTabs').innerHTML = tabs.map(t => `
        <button onclick="currentAdminTab='${t.id}'; renderAdminTabs(); renderAdminContent();"
          class="px-4 py-2 rounded-full text-xs font-semibold transition ${currentAdminTab === t.id ? 'bg-[#73131E] text-white' : 'text-[#1A1415]/70 hover:bg-[#EDE4DF]'}">
          ${t.label}
        </button>
      `).join('');
    }

    function renderAdminContent() {
      const el = document.getElementById('adminContent');
      const isAdmin = currentUser.role === 'admin';

      // ABA PEDIDOS
      if (currentAdminTab === 'orders') {
        if (!orders.length) {
          el.innerHTML = `<div class="bg-white rounded-3xl p-10 text-center text-[#1A1415]/60 border border-[#EDE4DF]">Nenhum pedido recebido ainda. Faça um pedido pela sacola para testar!</div>`;
          return;
        }
        el.innerHTML = `<div class="space-y-4">${orders.map((o, idx) => `
          <div class="bg-white rounded-2xl p-5 border border-[#EDE4DF] shadow-sm">
            <div class="flex flex-wrap justify-between gap-2 pb-3 border-b border-[#EDE4DF]">
              <div>
                <p class="font-semibold text-[#73131E]">${o.id} • ${o.customer.name}</p>
                <p class="text-xs text-[#1A1415]/60">${o.date} • ${o.customer.phone} • ${o.customer.email}</p>
              </div>
              <select onchange="updateOrderStatus(${idx}, this.value)" class="px-3 py-1.5 rounded-full text-xs border border-[#EDE4DF] bg-[#FAF6F4]">
                ${['Novo pedido', 'Em atendimento', 'Aguardando confirmação', 'Confirmado', 'Separando produtos', 'Finalizado', 'Cancelado'].map(s => `<option ${o.status === s ? 'selected' : ''}>${s}</option>`).join('')}
              </select>
            </div>
            <div class="py-3 text-sm space-y-1">
              ${o.items.map(i => `<p>• ${i.name} (${i.color} / ${i.size}) — <strong>${formatBRL(i.price)}</strong></p>`).join('')}
            </div>
            <div class="flex justify-between items-center pt-2 text-xs text-[#1A1415]/60">
              <span>Responsável: <strong>${o.responsible}</strong></span>
              <span class="text-base font-bold text-[#73131E]">${formatBRL(o.total)}</span>
            </div>
          </div>
        `).join('')}</div>`;
      }

      // ABA PRODUTOS
      if (currentAdminTab === 'products') {
        el.innerHTML = `
          <div class="grid lg:grid-cols-3 gap-6">
            <form onsubmit="saveNewProduct(event)" class="bg-white p-5 rounded-2xl border border-[#EDE4DF] space-y-3 h-fit">
              <h4 class="font-serif-editorial text-2xl">Cadastrar Produto</h4>
              <input id="pName" required placeholder="Nome do produto" class="w-full px-3 py-2 rounded-xl border border-[#EDE4DF] text-sm" />
              <select id="pCat" class="w-full px-3 py-2 rounded-xl border border-[#EDE4DF] text-sm">
                ${categories.map(c => `<option>${c.name}</option>`).join('')}
              </select>
              <input id="pPrice" type="number" step="0.01" required placeholder="Preço (ex: 89.90)" class="w-full px-3 py-2 rounded-xl border border-[#EDE4DF] text-sm" />
              <input id="pSizes" value="P, M, G, GG" placeholder="Tamanhos separados por vírgula" class="w-full px-3 py-2 rounded-xl border border-[#EDE4DF] text-sm" />
              <input id="pColorName" value="Vinho Bordô" placeholder="Cor principal" class="w-full px-3 py-2 rounded-xl border border-[#EDE4DF] text-sm" />
              <input id="pColorHex" value="#73131E" placeholder="Hex da cor (ex: #73131E)" oninput="highlightAdminSwatch(this.value)" class="w-full px-3 py-2 rounded-xl border border-[#EDE4DF] text-sm" />

              <!-- GRADE VISUAL DE CORES (14 TONS) -->
              <div class="p-3 rounded-xl bg-[#FAF6F4] border border-[#EDE4DF]">
                <p class="text-[11px] font-semibold uppercase tracking-[0.12em] text-[#73131E] mb-2">Grade de Cores</p>
                <div id="adminColorGrid" class="grid grid-cols-7 gap-2">
                  ${COLOR_PALETTE.map(c => `
                    <button type="button" title="${c.name} (${c.hex})" data-hex="${c.hex}"
                      onclick="selectAdminColor('${c.name}', '${c.hex}')"
                      class="w-7 h-7 rounded-full border border-black/15 shadow-sm transition hover:scale-110 ${c.hex === '#73131E' ? 'ring-2 ring-offset-2 ring-[#73131E] scale-110' : ''}"
                      style="background:${c.hex}"></button>
                  `).join('')}
                </div>
              </div>

              <!-- UPLOAD DE ARQUIVO OU URL COM PRÉVIA -->
              <div class="space-y-2 p-3 rounded-xl border border-dashed border-[#C89B7B] bg-[#FAF6F4]">
                <label class="block text-xs font-semibold text-[#73131E]">Foto do produto (Arquivo ou URL)</label>
                <input
                  id="pImgFile"
                  type="file"
                  accept="image/*"
                  onchange="handleImageUpload('pImgFile', 'pImg', 'pImgPreview')"
                  class="block w-full text-xs text-[#1A1415]/70 file:mr-3 file:py-1.5 file:px-3 file:rounded-full file:border-0 file:text-xs file:font-semibold file:bg-[#73131E] file:text-white hover:file:bg-[#520B13] cursor-pointer"
                />
                <input
                  id="pImg"
                  required
                  placeholder="Ou cole a URL da imagem aqui..."
                  oninput="updateUrlPreview(this.value, 'pImgPreview')"
                  class="w-full px-3 py-2 rounded-xl border border-[#EDE4DF] bg-white text-xs"
                />
                <img id="pImgPreview" src="" alt="Prévia do produto" class="hidden w-full h-36 object-cover rounded-xl border border-[#EDE4DF]" />
              </div>

              <textarea id="pDesc" placeholder="Descrição do produto" class="w-full px-3 py-2 rounded-xl border border-[#EDE4DF] text-sm"></textarea>
              <button type="submit" class="w-full py-2.5 rounded-full bg-[#73131E] text-white text-xs font-semibold uppercase tracking-[0.15em] hover:bg-[#520B13] transition">Salvar Produto</button>
            </form>
            <div class="lg:col-span-2 space-y-3">
              ${products.map((p, idx) => `
                <div class="bg-white p-4 rounded-2xl border border-[#EDE4DF] flex items-center justify-between gap-4">
                  <div class="flex items-center gap-3">
                    <img src="${(p.colors[0] && p.colors[0].image) || ''}" class="w-14 h-16 rounded-xl object-cover bg-[#EDE4DF]" onerror="this.src='https://placehold.co/100x120/EDE4DF/73131E?text=HARDY'" />
                    <div>
                      <p class="font-semibold text-sm">${p.name}</p>
                      <p class="text-xs text-[#1A1415]/60">${p.category} • ${formatBRL(p.price)} • ${p.sizes.join(', ')}</p>
                    </div>
                  </div>
                  <button onclick="deleteProduct(${idx})" class="text-xs text-red-700 hover:underline">Excluir</button>
                </div>
              `).join('')}
            </div>
          </div>
        `;
      }

      // ABA CATEGORIAS
      if (currentAdminTab === 'categories') {
        el.innerHTML = `
          <div class="space-y-4">
            ${!isAdmin ? `<div class="bg-amber-50 border border-amber-200 text-amber-900 px-4 py-3 rounded-2xl text-xs">Apenas o <strong>Administrador Geral</strong> pode adicionar ou excluir categorias. Você está em modo leitura.</div>` : ''}
            <div class="grid md:grid-cols-2 gap-6">
              ${isAdmin ? `
                <form onsubmit="saveNewCategory(event)" class="bg-white p-5 rounded-2xl border border-[#EDE4DF] space-y-3 h-fit">
                  <h4 class="font-serif-editorial text-2xl">Nova Categoria</h4>
                  <input id="catName" required placeholder="Nome da categoria (ex: Bodies)" class="w-full px-3 py-2 rounded-xl border border-[#EDE4DF] text-sm" />

                  <!-- UPLOAD DE ARQUIVO OU URL PARA CATEGORIA COM PRÉVIA -->
                  <div class="space-y-2 p-3 rounded-xl border border-dashed border-[#C89B7B] bg-[#FAF6F4]">
                    <label class="block text-xs font-semibold text-[#73131E]">Imagem de capa (Arquivo ou URL)</label>
                    <input
                      id="catImgFile"
                      type="file"
                      accept="image/*"
                      onchange="handleImageUpload('catImgFile', 'catImg', 'catImgPreview')"
                      class="block w-full text-xs text-[#1A1415]/70 file:mr-3 file:py-1.5 file:px-3 file:rounded-full file:border-0 file:text-xs file:font-semibold file:bg-[#73131E] file:text-white hover:file:bg-[#520B13] cursor-pointer"
                    />
                    <input
                      id="catImg"
                      placeholder="Ou cole a URL da imagem (opcional)..."
                      oninput="updateUrlPreview(this.value, 'catImgPreview')"
                      class="w-full px-3 py-2 rounded-xl border border-[#EDE4DF] bg-white text-xs"
                    />
                    <img id="catImgPreview" src="" alt="Prévia da categoria" class="hidden w-full h-36 object-cover rounded-xl border border-[#EDE4DF]" />
                  </div>

                  <button type="submit" class="w-full py-2.5 rounded-full bg-[#73131E] text-white text-xs font-semibold uppercase tracking-[0.15em] hover:bg-[#520B13] transition">Adicionar Categoria</button>
                </form>
              ` : ''}
              <div class="space-y-2 ${isAdmin ? '' : 'md:col-span-2'}">
                ${categories.map((c, idx) => `
                  <div class="bg-white p-4 rounded-2xl border border-[#EDE4DF] flex items-center justify-between gap-3">
                    <div class="flex items-center gap-3">
                      <img src="${c.image || 'https://placehold.co/80x100/EDE4DF/73131E?text=' + encodeURIComponent(c.name)}" class="w-10 h-12 rounded-lg object-cover bg-[#EDE4DF]" onerror="this.src='https://placehold.co/80x100/EDE4DF/73131E?text=HARDY'" />
                      <span class="font-medium text-sm">${c.name}</span>
                    </div>
                    ${isAdmin ? `<button onclick="deleteCategory(${idx})" class="text-xs text-red-700 hover:underline">Excluir</button>` : `<span class="text-xs text-[#1A1415]/40">Somente leitura</span>`}
                  </div>
                `).join('')}
              </div>
            </div>
          </div>
        `;
      }

      // ABA USUÁRIOS / EQUIPE
      if (currentAdminTab === 'users') {
        if (!isAdmin) {
          el.innerHTML = `<div class="bg-amber-50 border border-amber-200 text-amber-900 p-6 rounded-2xl text-sm">Acesso restrito ao Administrador Geral.</div>`;
          return;
        }
        el.innerHTML = `
          <div class="grid lg:grid-cols-3 gap-6">
            <form onsubmit="createUser(event)" class="bg-white p-5 rounded-2xl border border-[#EDE4DF] space-y-3 h-fit">
              <h4 class="font-serif-editorial text-2xl">Criar Novo Login</h4>
              <input id="uName" required placeholder="Nome completo" class="w-full px-3 py-2 rounded-xl border border-[#EDE4DF] text-sm" />
              <input id="uEmail" type="email" required placeholder="E-mail de acesso" class="w-full px-3 py-2 rounded-xl border border-[#EDE4DF] text-sm" />
              <input id="uPass" required placeholder="Senha inicial" class="w-full px-3 py-2 rounded-xl border border-[#EDE4DF] text-sm" />
              <select id="uRole" class="w-full px-3 py-2 rounded-xl border border-[#EDE4DF] text-sm">
                <option value="vendedora">Vendedora</option>
                <option value="admin">Administrador Geral</option>
              </select>
              <button type="submit" class="w-full py-2.5 rounded-full bg-[#73131E] text-white text-xs font-semibold uppercase tracking-[0.15em]">Criar Usuário</button>
            </form>
            <div class="lg:col-span-2 space-y-3">
              ${users.map((u, idx) => `
                <div class="bg-white p-4 rounded-2xl border border-[#EDE4DF] flex flex-wrap items-center justify-between gap-3">
                  <div>
                    <p class="font-semibold text-sm">${u.name} <span class="text-[10px] px-2 py-0.5 rounded-full ml-1 ${u.status === 'Ativo' ? 'bg-emerald-100 text-emerald-800' : 'bg-red-100 text-red-800'}">${u.status}</span></p>
                    <p class="text-xs text-[#1A1415]/60">${u.email} • ${u.role === 'admin' ? 'Admin' : 'Vendedora'} • Último acesso: ${u.lastLogin}</p>
                  </div>
                  <div class="flex gap-2">
                    <button onclick="toggleUserStatus(${idx})" class="text-xs px-3 py-1 rounded-full border border-[#EDE4DF] hover:bg-[#EDE4DF]">${u.status === 'Ativo' ? 'Bloquear' : 'Reativar'}</button>
                    ${u.id !== currentUser.id ? `<button onclick="deleteUser(${idx})" class="text-xs px-3 py-1 rounded-full border border-red-200 text-red-700 hover:bg-red-50">Excluir</button>` : ''}
                  </div>
                </div>
              `).join('')}
            </div>
          </div>
        `;
      }

      // ABA CONTATO & LOJA (exclusiva Admin)
      if (currentAdminTab === 'settings') {
        if (!isAdmin) {
          el.innerHTML = `<div class="bg-amber-50 border border-amber-200 text-amber-900 p-6 rounded-2xl text-sm">Acesso restrito ao Administrador Geral.</div>`;
          return;
        }
        el.innerHTML = `
          <form onsubmit="saveSettingsForm(event)" class="bg-white p-6 rounded-2xl border border-[#EDE4DF] max-w-xl space-y-4">
            <h4 class="font-serif-editorial text-3xl text-[#1A1415]">Contato &amp; Loja</h4>
            <p class="text-xs text-[#1A1415]/60">Alterações aqui atualizam imediatamente a barra vermelha superior, o rodapé, o menu tela cheia e o link do WhatsApp da sacola.</p>
            <div>
              <label class="text-xs font-medium text-[#1A1415]/70">Texto da barra vermelha superior (marquee)</label>
              <input id="sMarquee" value="${settings.marquee || ''}" required class="mt-1 w-full px-3.5 py-2.5 rounded-xl border border-[#EDE4DF] text-sm" />
            </div>
            <div>
              <label class="text-xs font-medium text-[#1A1415]/70">WhatsApp (com DDD e DDI 55)</label>
              <input id="sWa" value="${settings.whatsapp}" required class="mt-1 w-full px-3.5 py-2.5 rounded-xl border border-[#EDE4DF] text-sm" />
            </div>
            <div>
              <label class="text-xs font-medium text-[#1A1415]/70">E-mail de contato</label>
              <input id="sEmail" value="${settings.email}" required class="mt-1 w-full px-3.5 py-2.5 rounded-xl border border-[#EDE4DF] text-sm" />
            </div>
            <div>
              <label class="text-xs font-medium text-[#1A1415]/70">Instagram</label>
              <input id="sInsta" value="${settings.instagram}" required class="mt-1 w-full px-3.5 py-2.5 rounded-xl border border-[#EDE4DF] text-sm" />
            </div>
            <div>
              <label class="text-xs font-medium text-[#1A1415]/70">Endereço / Cidade</label>
              <input id="sAddr" value="${settings.address}" required class="mt-1 w-full px-3.5 py-2.5 rounded-xl border border-[#EDE4DF] text-sm" />
            </div>
            <div>
              <label class="text-xs font-medium text-[#1A1415]/70">Horário de atendimento</label>
              <input id="sHours" value="${settings.hours}" required class="mt-1 w-full px-3.5 py-2.5 rounded-xl border border-[#EDE4DF] text-sm" />
            </div>
            <button type="submit" class="px-7 py-3 rounded-full bg-[#73131E] text-white text-xs font-semibold uppercase tracking-[0.18em] hover:bg-[#520B13] transition">
              Salvar Configurações
            </button>
          </form>
        `;
      }
    }

    // ---------- AÇÕES DO PAINEL ----------
    function selectAdminColor(name, hex) {
      document.getElementById('pColorName').value = name;
      document.getElementById('pColorHex').value = hex;
      highlightAdminSwatch(hex);
    }

    function highlightAdminSwatch(hex) {
      const normalized = (hex || '').trim().toUpperCase();
      document.querySelectorAll('#adminColorGrid button').forEach(btn => {
        const isSelected = (btn.getAttribute('data-hex') || '').toUpperCase() === normalized;
        btn.classList.toggle('ring-2', isSelected);
        btn.classList.toggle('ring-offset-2', isSelected);
        btn.classList.toggle('ring-[#73131E]', isSelected);
        btn.classList.toggle('scale-110', isSelected);
      });
    }

    function updateOrderStatus(idx, status) {
      orders[idx].status = status;
      orders[idx].responsible = currentUser.name;
      save(KEYS.orders, orders);
      addLog(`Alterou pedido ${orders[idx].id} para "${status}"`);
      renderAdminContent();
      showToast('Status do pedido atualizado.');
    }

    function saveNewProduct(e) {
      e.preventDefault();
      const prod = {
        id: 'p-' + Date.now(),
        name: document.getElementById('pName').value.trim(),
        category: document.getElementById('pCat').value,
        price: parseFloat(document.getElementById('pPrice').value),
        featured: true,
        available: true,
        sizes: document.getElementById('pSizes').value.split(',').map(s => s.trim()).filter(Boolean),
        description: document.getElementById('pDesc').value.trim() || 'Peça exclusiva HARDY LINGERIE.',
        colors: [{
          name: document.getElementById('pColorName').value.trim() || 'Padrão',
          hex: document.getElementById('pColorHex').value.trim() || '#73131E',
          image: document.getElementById('pImg').value.trim()
        }]
      };
      products.unshift(prod);
      save(KEYS.products, products);
      addLog(`Cadastrou o produto "${prod.name}"`);
      renderFeatured();
      renderCatalog();
      renderAdminTabs();
      renderAdminContent();
      showToast('Produto cadastrado com sucesso!');
    }

    function deleteProduct(idx) {
      const removed = products.splice(idx, 1)[0];
      save(KEYS.products, products);
      addLog(`Excluiu o produto "${removed.name}"`);
      renderFeatured();
      renderCatalog();
      renderAdminTabs();
      renderAdminContent();
      showToast('Produto removido.');
    }

    function saveNewCategory(e) {
      e.preventDefault();
      const cat = {
        id: 'cat-' + Date.now(),
        name: document.getElementById('catName').value.trim(),
        image: document.getElementById('catImg').value.trim()
      };
      categories.push(cat);
      save(KEYS.categories, categories);
      addLog(`Adicionou a categoria "${cat.name}"`);
      renderCategoriesUI();
      renderAdminTabs();
      renderAdminContent();
      showToast('Categoria adicionada!');
    }

    function deleteCategory(idx) {
      const removed = categories.splice(idx, 1)[0];
      save(KEYS.categories, categories);
      addLog(`Excluiu a categoria "${removed.name}"`);
      renderCategoriesUI();
      renderAdminTabs();
      renderAdminContent();
      showToast('Categoria excluída.');
    }

    function createUser(e) {
      e.preventDefault();
      const u = {
        id: 'u-' + Date.now(),
        name: document.getElementById('uName').value.trim(),
        email: document.getElementById('uEmail').value.trim(),
        password: document.getElementById('uPass').value,
        role: document.getElementById('uRole').value,
        status: 'Ativo',
        lastLogin: 'Nunca'
      };
      users.push(u);
      save(KEYS.users, users);
      addLog(`Criou login para "${u.name}" (${u.role})`);
      renderAdminTabs();
      renderAdminContent();
      showToast('Novo login criado!');
    }

    function toggleUserStatus(idx) {
      users[idx].status = users[idx].status === 'Ativo' ? 'Bloqueado' : 'Ativo';
      save(KEYS.users, users);
      addLog(`Alterou status de "${users[idx].name}" para ${users[idx].status}`);
      renderAdminContent();
      showToast(`Usuário ${users[idx].status.toLowerCase()}.`);
    }

    function deleteUser(idx) {
      const removed = users.splice(idx, 1)[0];
      save(KEYS.users, users);
      addLog(`Excluiu o login "${removed.name}"`);
      renderAdminTabs();
      renderAdminContent();
      showToast('Login excluído.');
    }

    function saveSettingsForm(e) {
      e.preventDefault();
      settings = {
        whatsapp: document.getElementById('sWa').value.trim(),
        email: document.getElementById('sEmail').value.trim(),
        instagram: document.getElementById('sInsta').value.trim(),
        address: document.getElementById('sAddr').value.trim(),
        hours: document.getElementById('sHours').value.trim(),
        marquee: document.getElementById('sMarquee').value.trim()
      };
      save(KEYS.settings, settings);
      addLog('Atualizou as informações de contato da loja');
      applySettingsUI();
      showToast('Configurações salvas e aplicadas na loja!');
    }

    // ---------- START ----------
    window.addEventListener('DOMContentLoaded', () => {
      initLogos();
      applySettingsUI();
      renderCategoriesUI();
      renderFeatured();
      renderCatalog();
      renderBag();
      setTimeout(closeSplash, 2600);
    });
  </script>
</body>
</html>
