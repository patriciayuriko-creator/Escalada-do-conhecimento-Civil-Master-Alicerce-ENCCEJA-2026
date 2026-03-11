# Escalada-do-conhecimento-Civil-Master-Alicerce-ENCCEJA-2026
Página com conteúdos e curiosidades para estudantes do curso Alicerce e Civil Master que irão realizar o ENCCEJA em 2026
<!doctype html>
<html lang="pt-BR" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ENCCEJA – Informação, Estudo e Apoio ao Estudante</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800&amp;family=Quicksand:wght@500;600;700&amp;display=swap" rel="stylesheet">
  <style>
    * { box-sizing: border-box; }
    html, body { height: 100%; margin: 0; }
    
    .nav-item {
      transition: all 0.3s ease;
    }
    .nav-item:hover {
      transform: translateY(-2px);
    }
    .nav-item.active {
      background: linear-gradient(135deg, #10b981, #059669);
      color: white;
      box-shadow: 0 4px 15px rgba(16, 185, 129, 0.4);
    }
    .card {
      transition: all 0.3s ease;
    }
    .card:hover {
      transform: translateY(-5px);
      box-shadow: 0 20px 40px rgba(0,0,0,0.1);
    }
    .subject-card {
      cursor: pointer;
      transition: all 0.3s ease;
    }
    .subject-card:hover {
      transform: scale(1.02);
    }
    .accordion-content {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.3s ease;
    }
    .accordion-content.open {
      max-height: 2000px;
    }
    .fade-in {
      animation: fadeIn 0.5s ease forwards;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .pulse-icon {
      animation: pulse 2s infinite;
    }
    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.1); }
    }
    .gradient-text {
      background: linear-gradient(135deg, #10b981, #0ea5e9);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }
    .hero-pattern {
      background-color: #ecfdf5;
      background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%2310b981' fill-opacity='0.08'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
    }
  </style>
  <style>body { box-sizing: border-box; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
 </head>
 <body class="h-full bg-gray-50" style="font-family: 'Nunito', sans-serif;">
  <div id="app" class="h-full overflow-auto"><!-- Header -->
   <header class="bg-white shadow-sm sticky top-0 z-50">
    <div class="max-w-6xl mx-auto px-4 py-3">
     <div class="flex items-center justify-between">
      <div class="flex items-center gap-3">
       <div class="w-12 h-12 rounded-xl bg-gradient-to-br from-emerald-500 to-teal-600 flex items-center justify-center shadow-lg"><span class="text-2xl">📚</span>
       </div>
       <div>
        <h1 id="site-title" class="text-lg font-bold text-gray-800" style="font-family: 'Quicksand', sans-serif;">ENCCEJA</h1>
        <p class="text-xs text-emerald-600 font-medium">Informação, Estudo e Apoio</p>
       </div>
      </div><button id="mobile-menu-btn" class="md:hidden p-2 rounded-lg hover:bg-gray-100">
       <svg class="w-6 h-6 text-gray-600" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
       </svg></button>
     </div>
    </div><!-- Navigation -->
    <nav id="main-nav" class="bg-gradient-to-r from-emerald-50 to-teal-50 border-t border-emerald-100">
     <div class="max-w-6xl mx-auto px-4 py-2">
      <div class="flex flex-wrap gap-2 justify-center"><button onclick="showSection('home')" class="nav-item active px-4 py-2 rounded-full text-sm font-semibold text-emerald-700 bg-white shadow-sm" data-section="home"> 🏠 Início </button> <button onclick="showSection('about')" class="nav-item px-4 py-2 rounded-full text-sm font-semibold text-emerald-700 bg-white shadow-sm" data-section="about"> 📝 O que é </button> <button onclick="showSection('dates')" class="nav-item px-4 py-2 rounded-full text-sm font-semibold text-emerald-700 bg-white shadow-sm" data-section="dates"> 📅 Datas </button> <button onclick="showSection('subjects')" class="nav-item px-4 py-2 rounded-full text-sm font-semibold text-emerald-700 bg-white shadow-sm" data-section="subjects"> 📚 Áreas </button> <button onclick="showSection('essay')" class="nav-item px-4 py-2 rounded-full text-sm font-semibold text-emerald-700 bg-white shadow-sm" data-section="essay"> ✍️ Redação </button> <button onclick="showSection('tips')" class="nav-item px-4 py-2 rounded-full text-sm font-semibold text-emerald-700 bg-white shadow-sm" data-section="tips"> 🧠 Dicas </button>
      </div>
     </div>
    </nav>
   </header><!-- Main Content -->
   <main class="max-w-6xl mx-auto px-4 py-8"><!-- HOME SECTION -->
    <section id="section-home" class="section fade-in">
     <div class="hero-pattern rounded-3xl p-8 md:p-12 mb-8">
      <div class="text-center max-w-3xl mx-auto">
       <div class="pulse-icon text-6xl mb-6">
        🎓
       </div>
       <h2 class="text-3xl md:text-4xl font-extrabold gradient-text mb-6" style="font-family: 'Quicksand', sans-serif;">Bem-vindo ao seu espaço de estudos!</h2>
       <p id="welcome-text" class="text-lg text-gray-600 mb-6 leading-relaxed">Este espaço foi criado para ajudar estudantes que farão o ENCCEJA. Aqui você encontra informações, dicas de estudo e conteúdos organizados para facilitar sua preparação.</p>
       <div class="bg-white rounded-2xl p-6 shadow-lg border-l-4 border-emerald-500">
        <p class="text-emerald-700 font-bold text-xl mb-2">💪 Use no seu tempo e no seu ritmo.</p>
        <p id="motivational-text" class="text-2xl font-extrabold text-emerald-600">Você é capaz!</p>
       </div>
      </div>
     </div><!-- Quick Access Cards -->
     <h3 class="text-xl font-bold text-gray-800 mb-4 text-center">Acesso Rápido</h3>
     <div class="grid grid-cols-2 md:grid-cols-4 gap-4"><button onclick="showSection('about')" class="card bg-white rounded-2xl p-6 text-center shadow-md hover:shadow-xl"> <span class="text-4xl mb-3 block">📝</span> <span class="font-bold text-gray-700">O que é o ENCCEJA</span> </button> <button onclick="showSection('dates')" class="card bg-white rounded-2xl p-6 text-center shadow-md hover:shadow-xl"> <span class="text-4xl mb-3 block">📅</span> <span class="font-bold text-gray-700">Datas Importantes</span> </button> <button onclick="showSection('subjects')" class="card bg-white rounded-2xl p-6 text-center shadow-md hover:shadow-xl"> <span class="text-4xl mb-3 block">📚</span> <span class="font-bold text-gray-700">Áreas de Estudo</span> </button> <button onclick="showSection('tips')" class="card bg-white rounded-2xl p-6 text-center shadow-md hover:shadow-xl"> <span class="text-4xl mb-3 block">🧠</span> <span class="font-bold text-gray-700">Dicas de Estudo</span> </button>
     </div>
    </section><!-- ABOUT SECTION -->
    <section id="section-about" class="section hidden">
     <div class="bg-white rounded-3xl p-8 shadow-lg fade-in">
      <div class="flex items-center gap-4 mb-6">
       <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-blue-500 to-indigo-600 flex items-center justify-center"><span class="text-3xl">📝</span>
       </div>
       <h2 class="text-2xl md:text-3xl font-extrabold text-gray-800" style="font-family: 'Quicksand', sans-serif;">O que é o ENCCEJA?</h2>
      </div>
      <div class="grid md:grid-cols-2 gap-6">
       <div class="bg-blue-50 rounded-2xl p-6">
        <h3 class="font-bold text-blue-800 text-lg mb-3">📌 Explicação Simples</h3>
        <p class="text-gray-700 leading-relaxed">O <strong>ENCCEJA</strong> (Exame Nacional para Certificação de Competências de Jovens e Adultos) é uma prova gratuita aplicada pelo INEP que permite obter o certificado de conclusão do Ensino Fundamental ou Médio.</p>
       </div>
       <div class="bg-purple-50 rounded-2xl p-6">
        <h3 class="font-bold text-purple-800 text-lg mb-3">👥 Para quem é a prova?</h3>
        <ul class="text-gray-700 space-y-2">
         <li>• Jovens e adultos que não concluíram os estudos na idade adequada</li>
         <li>• Pessoas que estão fora da escola</li>
         <li>• Brasileiros que moram no exterior</li>
         <li>• Pessoas privadas de liberdade</li>
        </ul>
       </div>
       <div class="bg-emerald-50 rounded-2xl p-6 md:col-span-2">
        <h3 class="font-bold text-emerald-800 text-lg mb-3">🎯 Para que serve?</h3>
        <div class="grid md:grid-cols-3 gap-4">
         <div class="bg-white rounded-xl p-4 text-center"><span class="text-3xl block mb-2">📜</span>
          <p class="text-sm text-gray-700">Obter certificado de conclusão</p>
         </div>
         <div class="bg-white rounded-xl p-4 text-center"><span class="text-3xl block mb-2">💼</span>
          <p class="text-sm text-gray-700">Conseguir melhores empregos</p>
         </div>
         <div class="bg-white rounded-xl p-4 text-center"><span class="text-3xl block mb-2">🎓</span>
          <p class="text-sm text-gray-700">Continuar os estudos</p>
         </div>
        </div>
       </div>
      </div><!-- Modelo de Texto -->
      <div class="mt-8 bg-yellow-50 rounded-2xl p-6 border-2 border-dashed border-yellow-300">
       <h4 class="font-bold text-yellow-800 mb-4">📝 Modelo para Completar - O que é o ENCCEJA</h4>
       <div class="space-y-3 text-gray-700">
        <p>O ENCCEJA é <input type="text" class="border-b-2 border-yellow-400 bg-transparent px-2 py-1 w-full md:w-96 focus:outline-none focus:border-yellow-600" placeholder="_______________________________">.</p>
        <p>Ele serve para <input type="text" class="border-b-2 border-yellow-400 bg-transparent px-2 py-1 w-full md:w-96 focus:outline-none focus:border-yellow-600" placeholder="_______________________________">.</p>
        <p>Podem fazer o ENCCEJA pessoas que <input type="text" class="border-b-2 border-yellow-400 bg-transparent px-2 py-1 w-full md:w-96 focus:outline-none focus:border-yellow-600" placeholder="_______________________________">.</p>
        <p>Fazer essa prova é importante porque <input type="text" class="border-b-2 border-yellow-400 bg-transparent px-2 py-1 w-full md:w-96 focus:outline-none focus:border-yellow-600" placeholder="_______________________________">.</p>
       </div>
      </div>
     </div>
    </section><!-- DATES SECTION -->
    <section id="section-dates" class="section hidden">
     <div class="bg-white rounded-3xl p-8 shadow-lg fade-in">
      <div class="flex items-center gap-4 mb-6">
       <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-orange-500 to-red-500 flex items-center justify-center"><span class="text-3xl">📅</span>
       </div>
       <h2 class="text-2xl md:text-3xl font-extrabold text-gray-800" style="font-family: 'Quicksand', sans-serif;">Datas e Avisos Importantes</h2>
      </div>
      <div class="bg-red-50 border-l-4 border-red-500 rounded-r-2xl p-4 mb-6">
       <p class="text-red-700 font-semibold">⚠️ Observação Importante: Sempre confira as datas oficiais no site do INEP!</p>
      </div>
      <div class="grid md:grid-cols-2 gap-6">
       <div class="bg-gradient-to-br from-blue-500 to-blue-600 rounded-2xl p-6 text-white">
        <div class="flex items-center gap-3 mb-4"><span class="text-4xl">📝</span>
         <div>
          <h3 class="font-bold text-xl">Inscrições</h3>
          <p class="text-blue-100">Período de inscrição</p>
         </div>
        </div>
        <div class="bg-white/20 rounded-xl p-4">
         <p class="text-lg">Geralmente entre <strong>maio e junho</strong></p>
         <p class="text-sm text-blue-100 mt-2">Inscrição gratuita pelo site do INEP</p>
        </div>
       </div>
       <div class="bg-gradient-to-br from-emerald-500 to-emerald-600 rounded-2xl p-6 text-white">
        <div class="flex items-center gap-3 mb-4"><span class="text-4xl">📆</span>
         <div>
          <h3 class="font-bold text-xl">Data da Prova</h3>
          <p class="text-emerald-100">Aplicação do exame</p>
         </div>
        </div>
        <div class="bg-white/20 rounded-xl p-4">
         <p class="text-lg">Geralmente em <strong>agosto ou setembro</strong></p>
         <p class="text-sm text-emerald-100 mt-2">Domingo, em dois turnos</p>
        </div>
       </div>
       <div class="bg-gradient-to-br from-purple-500 to-purple-600 rounded-2xl p-6 text-white">
        <div class="flex items-center gap-3 mb-4"><span class="text-4xl">📍</span>
         <div>
          <h3 class="font-bold text-xl">Local da Prova</h3>
          <p class="text-purple-100">Onde será aplicada</p>
         </div>
        </div>
        <div class="bg-white/20 rounded-xl p-4">
         <p class="text-lg">Divulgado no <strong>Cartão de Confirmação</strong></p>
         <p class="text-sm text-purple-100 mt-2">Acesse pelo site do INEP</p>
        </div>
       </div>
       <div class="bg-gradient-to-br from-amber-500 to-orange-500 rounded-2xl p-6 text-white">
        <div class="flex items-center gap-3 mb-4"><span class="text-4xl">📢</span>
         <div>
          <h3 class="font-bold text-xl">Avisos</h3>
          <p class="text-amber-100">Não esqueça!</p>
         </div>
        </div>
        <div class="bg-white/20 rounded-xl p-4 space-y-2">
         <p>✓ Levar documento com foto</p>
         <p>✓ Caneta preta de tubo transparente</p>
         <p>✓ Chegar com antecedência</p>
        </div>
       </div>
      </div>
     </div>
    </section><!-- SUBJECTS SECTION -->
    <section id="section-subjects" class="section hidden">
     <div class="fade-in">
      <div class="bg-white rounded-3xl p-8 shadow-lg mb-6">
       <div class="flex items-center gap-4 mb-6">
        <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-emerald-500 to-teal-600 flex items-center justify-center"><span class="text-3xl">📚</span>
        </div>
        <h2 class="text-2xl md:text-3xl font-extrabold text-gray-800" style="font-family: 'Quicksand', sans-serif;">Áreas de Conhecimento</h2>
       </div>
       <p class="text-gray-600">Clique em cada área para ver os conteúdos e dicas de estudo:</p>
      </div><!-- Linguagens -->
      <div class="bg-white rounded-2xl shadow-md mb-4 overflow-hidden"><button onclick="toggleAccordion('lang')" class="subject-card w-full p-6 flex items-center justify-between bg-gradient-to-r from-pink-50 to-rose-50 hover:from-pink-100 hover:to-rose-100">
        <div class="flex items-center gap-4">
         <div class="w-14 h-14 rounded-xl bg-gradient-to-br from-pink-500 to-rose-500 flex items-center justify-center"><span class="text-2xl">📖</span>
         </div>
         <div class="text-left">
          <h3 class="font-bold text-lg text-gray-800">Linguagens</h3>
          <p class="text-sm text-gray-600">Português, Literatura, Artes, Ed. Física</p>
         </div>
        </div>
        <svg id="arrow-lang" class="w-6 h-6 text-gray-400 transition-transform" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
        </svg></button>
       <div id="content-lang" class="accordion-content">
        <div class="p-6 border-t border-gray-100">
         <div class="grid md:grid-cols-2 gap-4 mb-6">
          <div class="bg-pink-50 rounded-xl p-4">
           <h4 class="font-bold text-pink-800 mb-2">📌 O que mais cai:</h4>
           <ul class="text-gray-700 space-y-1 text-sm">
            <li>• Interpretação de texto</li>
            <li>• Gêneros textuais</li>
            <li>• Variação linguística</li>
            <li>• Figuras de linguagem</li>
            <li>• Coesão e coerência</li>
           </ul>
          </div>
          <div class="bg-rose-50 rounded-xl p-4">
           <h4 class="font-bold text-rose-800 mb-2">💡 Dicas de estudo:</h4>
           <ul class="text-gray-700 space-y-1 text-sm">
            <li>• Leia o texto com atenção antes das questões</li>
            <li>• Identifique palavras-chave</li>
            <li>• Pratique com textos variados</li>
            <li>• Atenção aos conectivos</li>
           </ul>
          </div>
         </div><!-- Modelo -->
         <div class="bg-yellow-50 rounded-xl p-4 border-2 border-dashed border-yellow-300">
          <h4 class="font-bold text-yellow-800 mb-3">📝 Modelo - Linguagens</h4>
          <div class="space-y-2 text-sm text-gray-700">
           <p>Na prova de Português, é importante prestar atenção em: <input type="text" class="border-b-2 border-yellow-400 bg-transparent px-2 py-1 w-full focus:outline-none" placeholder="..."></p>
           <p>Uma dica para entender melhor os textos é: <input type="text" class="border-b-2 border-yellow-400 bg-transparent px-2 py-1 w-full focus:outline-none" placeholder="..."></p>
           <p>Um erro que deve ser evitado é: <input type="text" class="border-b-2 border-yellow-400 bg-transparent px-2 py-1 w-full focus:outline-none" placeholder="..."></p>
          </div>
         </div>
        </div>
       </div>
      </div><!-- Matemática -->
      <div class="bg-white rounded-2xl shadow-md mb-4 overflow-hidden"><button onclick="toggleAccordion('math')" class="subject-card w-full p-6 flex items-center justify-between bg-gradient-to-r from-blue-50 to-indigo-50 hover:from-blue-100 hover:to-indigo-100">
        <div class="flex items-center gap-4">
         <div class="w-14 h-14 rounded-xl bg-gradient-to-br from-blue-500 to-indigo-500 flex items-center justify-center"><span class="text-2xl">🧮</span>
         </div>
         <div class="text-left">
          <h3 class="font-bold text-lg text-gray-800">Matemática</h3>
          <p class="text-sm text-gray-600">Números, Geometria, Estatística</p>
         </div>
        </div>
        <svg id="arrow-math" class="w-6 h-6 text-gray-400 transition-transform" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
        </svg></button>
       <div id="content-math" class="accordion-content">
        <div class="p-6 border-t border-gray-100">
         <div class="grid md:grid-cols-2 gap-4 mb-6">
          <div class="bg-blue-50 rounded-xl p-4">
           <h4 class="font-bold text-blue-800 mb-2">📌 O que mais cai:</h4>
           <ul class="text-gray-700 space-y-1 text-sm">
            <li>• Porcentagem</li>
            <li>• Regra de três</li>
            <li>• Leitura de gráficos e tabelas</li>
            <li>• Geometria básica</li>
            <li>• Operações fundamentais</li>
           </ul>
          </div>
          <div class="bg-indigo-50 rounded-xl p-4">
           <h4 class="font-bold text-indigo-800 mb-2">💡 Dicas de estudo:</h4>
           <ul class="text-gray-700 space-y-1 text-sm">
            <li>• Pratique cálculos do dia a dia</li>
            <li>• Use desenhos para geometria</li>
            <li>• Leia os enunciados com calma</li>
            <li>• Faça muitos exercícios</li>
           </ul>
          </div>
         </div><!-- Modelo -->
         <div class="bg-yellow-50 rounded-xl p-4 border-2 border-dashed border-yellow-300">
          <h4 class="font-bold text-yellow-800 mb-3">📝 Modelo - Matemática</h4>
          <div class="space-y-2 text-sm text-gray-700">
           <p>Na prova de Matemática do ENCCEJA, costumam aparecer conteúdos como: <input type="text" class="border-b-2 border-yellow-400 bg-transparent px-2 py-1 w-full focus:outline-none" placeholder="..."></p>
           <p>Uma dica importante para resolver as questões é: <input type="text" class="border-b-2 border-yellow-400 bg-transparent px-2 py-1 w-full focus:outline-none" placeholder="..."></p>
           <p>O que mais dificulta para mim em Matemática é: <input type="text" class="border-b-2 border-yellow-400 bg-transparent px-2 py-1 w-full focus:outline-none" placeholder="..."></p>
          </div>
         </div>
        </div>
       </div>
      </div><!-- Ciências da Natureza -->
      <div class="bg-white rounded-2xl shadow-md mb-4 overflow-hidden"><button onclick="toggleAccordion('nature')" class="subject-card w-full p-6 flex items-center justify-between bg-gradient-to-r from-green-50 to-emerald-50 hover:from-green-100 hover:to-emerald-100">
        <div class="flex items-center gap-4">
         <div class="w-14 h-14 rounded-xl bg-gradient-to-br from-green-500 to-emerald-500 flex items-center justify-center"><span class="text-2xl">🌱</span>
         </div>
         <div class="text-left">
          <h3 class="font-bold text-lg text-gray-800">Ciências da Natureza</h3>
          <p class="text-sm text-gray-600">Biologia, Física, Química</p>
         </div>
        </div>
        <svg id="arrow-nature" class="w-6 h-6 text-gray-400 transition-transform" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
        </svg></button>
       <div id="content-nature" class="accordion-content">
        <div class="p-6 border-t border-gray-100">
         <div class="grid md:grid-cols-2 gap-4 mb-6">
          <div class="bg-green-50 rounded-xl p-4">
           <h4 class="font-bold text-green-800 mb-2">📌 O que mais cai:</h4>
           <ul class="text-gray-700 space-y-1 text-sm">
            <li>• Meio ambiente e ecologia</li>
            <li>• Corpo humano e saúde</li>
            <li>• Energia e sustentabilidade</li>
            <li>• Transformações químicas</li>
            <li>• Seres vivos</li>
           </ul>
          </div>
          <div class="bg-emerald-50 rounded-xl p-4">
           <h4 class="font-bold text-emerald-800 mb-2">💡 Dicas de estudo:</h4>
           <ul class="text-gray-700 space-y-1 text-sm">
            <li>• Relacione com o cotidiano</li>
            <li>• Assista documentários</li>
            <li>• Foque em temas atuais</li>
            <li>• Use imagens e esquemas</li>
           </ul>
          </div>
         </div>
        </div>
       </div>
      </div><!-- Ciências Humanas -->
      <div class="bg-white rounded-2xl shadow-md mb-4 overflow-hidden"><button onclick="toggleAccordion('human')" class="subject-card w-full p-6 flex items-center justify-between bg-gradient-to-r from-amber-50 to-orange-50 hover:from-amber-100 hover:to-orange-100">
        <div class="flex items-center gap-4">
         <div class="w-14 h-14 rounded-xl bg-gradient-to-br from-amber-500 to-orange-500 flex items-center justify-center"><span class="text-2xl">🌍</span>
         </div>
         <div class="text-left">
          <h3 class="font-bold text-lg text-gray-800">Ciências Humanas</h3>
          <p class="text-sm text-gray-600">História, Geografia, Filosofia, Sociologia</p>
         </div>
        </div>
        <svg id="arrow-human" class="w-6 h-6 text-gray-400 transition-transform" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
        </svg></button>
       <div id="content-human" class="accordion-content">
        <div class="p-6 border-t border-gray-100">
         <div class="grid md:grid-cols-2 gap-4 mb-6">
          <div class="bg-amber-50 rounded-xl p-4">
           <h4 class="font-bold text-amber-800 mb-2">📌 O que mais cai:</h4>
           <ul class="text-gray-700 space-y-1 text-sm">
            <li>• Cidadania e direitos</li>
            <li>• História do Brasil</li>
            <li>• Globalização</li>
            <li>• Urbanização</li>
            <li>• Diversidade cultural</li>
           </ul>
          </div>
          <div class="bg-orange-50 rounded-xl p-4">
           <h4 class="font-bold text-orange-800 mb-2">💡 Dicas de estudo:</h4>
           <ul class="text-gray-700 space-y-1 text-sm">
            <li>• Acompanhe notícias</li>
            <li>• Faça linhas do tempo</li>
            <li>• Estude mapas</li>
            <li>• Conecte passado e presente</li>
           </ul>
          </div>
         </div>
        </div>
       </div>
      </div>
     </div>
    </section><!-- ESSAY SECTION -->
    <section id="section-essay" class="section hidden">
     <div class="bg-white rounded-3xl p-8 shadow-lg fade-in">
      <div class="flex items-center gap-4 mb-6">
       <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-violet-500 to-purple-600 flex items-center justify-center"><span class="text-3xl">✍️</span>
       </div>
       <h2 class="text-2xl md:text-3xl font-extrabold text-gray-800" style="font-family: 'Quicksand', sans-serif;">Redação do ENCCEJA</h2>
      </div>
      <div class="grid md:grid-cols-2 gap-6 mb-8">
       <div class="bg-violet-50 rounded-2xl p-6">
        <h3 class="font-bold text-violet-800 text-lg mb-3">📌 O que é a redação?</h3>
        <p class="text-gray-700 leading-relaxed">A redação do ENCCEJA é um texto dissertativo-argumentativo sobre um tema atual. Você deve apresentar seu ponto de vista e defendê-lo com argumentos.</p>
       </div>
       <div class="bg-purple-50 rounded-2xl p-6">
        <h3 class="font-bold text-purple-800 text-lg mb-3">📝 Estrutura básica</h3>
        <div class="space-y-3">
         <div class="flex items-center gap-3 bg-white rounded-lg p-3"><span class="w-8 h-8 rounded-full bg-violet-500 text-white flex items-center justify-center font-bold">1</span> <span class="text-gray-700"><strong>Introdução:</strong> Apresente o tema</span>
         </div>
         <div class="flex items-center gap-3 bg-white rounded-lg p-3"><span class="w-8 h-8 rounded-full bg-purple-500 text-white flex items-center justify-center font-bold">2</span> <span class="text-gray-700"><strong>Desenvolvimento:</strong> Argumente</span>
         </div>
         <div class="flex items-center gap-3 bg-white rounded-lg p-3"><span class="w-8 h-8 rounded-full bg-fuchsia-500 text-white flex items-center justify-center font-bold">3</span> <span class="text-gray-700"><strong>Conclusão:</strong> Finalize e proponha</span>
         </div>
        </div>
       </div>
      </div>
      <div class="bg-gradient-to-r from-violet-100 to-purple-100 rounded-2xl p-6 mb-6">
       <h3 class="font-bold text-violet-800 text-lg mb-4">💡 Dicas Importantes</h3>
       <div class="grid md:grid-cols-2 gap-4">
        <div class="flex items-start gap-3"><span class="text-2xl">✅</span>
         <p class="text-gray-700">Leia o tema com atenção antes de escrever</p>
        </div>
        <div class="flex items-start gap-3"><span class="text-2xl">✅</span>
         <p class="text-gray-700">Faça um rascunho antes de passar a limpo</p>
        </div>
        <div class="flex items-start gap-3"><span class="text-2xl">✅</span>
         <p class="text-gray-700">Use parágrafos bem organizados</p>
        </div>
        <div class="flex items-start gap-3"><span class="text-2xl">✅</span>
         <p class="text-gray-700">Evite gírias e abreviações</p>
        </div>
        <div class="flex items-start gap-3"><span class="text-2xl">✅</span>
         <p class="text-gray-700">Escreva de forma clara e objetiva</p>
        </div>
        <div class="flex items-start gap-3"><span class="text-2xl">✅</span>
         <p class="text-gray-700">Revise antes de entregar</p>
        </div>
       </div>
      </div>
      <div class="bg-emerald-50 rounded-2xl p-6 border-2 border-emerald-200 mb-6">
       <div class="flex items-center gap-3 mb-3"><span class="text-3xl">💪</span>
        <h3 class="font-bold text-emerald-800 text-lg">Mensagem de Incentivo</h3>
       </div>
       <p class="text-emerald-700 text-lg italic">"Não tenha medo da redação! Escrever é uma habilidade que melhora com a prática. Comece escrevendo sobre temas do seu dia a dia e vá evoluindo. Você consegue!"</p>
      </div><!-- Modelo Redação -->
      <div class="bg-yellow-50 rounded-2xl p-6 border-2 border-dashed border-yellow-300">
       <h4 class="font-bold text-yellow-800 mb-4">📝 Modelo para Completar - Redação</h4>
       <div class="space-y-3 text-gray-700">
        <p>A redação do ENCCEJA serve para avaliar: <input type="text" class="border-b-2 border-yellow-400 bg-transparent px-2 py-1 w-full focus:outline-none" placeholder="..."></p>
        <p>Um bom texto precisa ter:</p>
        <div class="pl-4 space-y-2">
         <p><strong>Início:</strong> <input type="text" class="border-b-2 border-yellow-400 bg-transparent px-2 py-1 w-full focus:outline-none" placeholder="..."></p>
         <p><strong>Meio:</strong> <input type="text" class="border-b-2 border-yellow-400 bg-transparent px-2 py-1 w-full focus:outline-none" placeholder="..."></p>
         <p><strong>Fim:</strong> <input type="text" class="border-b-2 border-yellow-400 bg-transparent px-2 py-1 w-full focus:outline-none" placeholder="..."></p>
        </div>
        <p>Uma dica para quem tem medo da redação é: <input type="text" class="border-b-2 border-yellow-400 bg-transparent px-2 py-1 w-full focus:outline-none" placeholder="..."></p>
       </div>
      </div>
     </div>
    </section><!-- TIPS SECTION -->
    <section id="section-tips" class="section hidden">
     <div class="bg-white rounded-3xl p-8 shadow-lg fade-in">
      <div class="flex items-center gap-4 mb-6">
       <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-cyan-500 to-blue-600 flex items-center justify-center"><span class="text-3xl">🧠</span>
       </div>
       <h2 class="text-2xl md:text-3xl font-extrabold text-gray-800" style="font-family: 'Quicksand', sans-serif;">Dicas de Estudo e Motivação</h2>
      </div>
      <div class="grid md:grid-cols-2 gap-6 mb-8">
       <div class="bg-cyan-50 rounded-2xl p-6">
        <h3 class="font-bold text-cyan-800 text-lg mb-4">⏰ Como estudar com pouco tempo</h3>
        <ul class="space-y-3">
         <li class="flex items-start gap-3"><span class="w-6 h-6 rounded-full bg-cyan-500 text-white flex items-center justify-center text-sm font-bold shrink-0">1</span> <span class="text-gray-700">Estude 30 minutos por dia - consistência vale mais que quantidade</span></li>
         <li class="flex items-start gap-3"><span class="w-6 h-6 rounded-full bg-cyan-500 text-white flex items-center justify-center text-sm font-bold shrink-0">2</span> <span class="text-gray-700">Use momentos livres (ônibus, intervalo) para revisar</span></li>
         <li class="flex items-start gap-3"><span class="w-6 h-6 rounded-full bg-cyan-500 text-white flex items-center justify-center text-sm font-bold shrink-0">3</span> <span class="text-gray-700">Foque nos conteúdos que mais caem</span></li>
         <li class="flex items-start gap-3"><span class="w-6 h-6 rounded-full bg-cyan-500 text-white flex items-center justify-center text-sm font-bold shrink-0">4</span> <span class="text-gray-700">Faça resumos e use cores para memorizar</span></li>
        </ul>
       </div>
       <div class="bg-blue-50 rounded-2xl p-6">
        <h3 class="font-bold text-blue-800 text-lg mb-4">📋 Organização Simples</h3>
        <ul class="space-y-3">
         <li class="flex items-start gap-3"><span class="text-xl">📅</span> <span class="text-gray-700">Defina dias e horários fixos para estudar</span></li>
         <li class="flex items-start gap-3"><span class="text-xl">📝</span> <span class="text-gray-700">Faça uma lista do que precisa estudar</span></li>
         <li class="flex items-start gap-3"><span class="text-xl">🎯</span> <span class="text-gray-700">Estabeleça metas pequenas e possíveis</span></li>
         <li class="flex items-start gap-3"><span class="text-xl">🏆</span> <span class="text-gray-700">Comemore cada conquista!</span></li>
        </ul>
       </div>
      </div>
      <div class="bg-gradient-to-r from-yellow-100 to-amber-100 rounded-2xl p-6 mb-6">
       <h3 class="font-bold text-amber-800 text-lg mb-4 text-center">✨ Frases Motivadoras</h3>
       <div class="grid md:grid-cols-2 gap-4">
        <div class="bg-white rounded-xl p-4 text-center shadow-sm">
         <p class="text-gray-700 italic">"Nunca é tarde para recomeçar."</p>
        </div>
        <div class="bg-white rounded-xl p-4 text-center shadow-sm">
         <p class="text-gray-700 italic">"Cada passo conta, por menor que seja."</p>
        </div>
        <div class="bg-white rounded-xl p-4 text-center shadow-sm">
         <p class="text-gray-700 italic">"Você já venceu muita coisa na vida. Vai vencer essa também!"</p>
        </div>
        <div class="bg-white rounded-xl p-4 text-center shadow-sm">
         <p class="text-gray-700 italic">"O conhecimento é a única coisa que ninguém pode tirar de você."</p>
        </div>
       </div>
      </div>
      <div class="bg-emerald-50 rounded-2xl p-6 mb-6">
       <h3 class="font-bold text-emerald-800 text-lg mb-4">💬 Conselhos de Estudantes</h3>
       <div class="space-y-4">
        <div class="bg-white rounded-xl p-4 border-l-4 border-emerald-500">
         <p class="text-gray-700">"Não desista! Eu trabalhava o dia todo e estudava à noite. Foi difícil, mas consegui!"</p>
         <p class="text-sm text-emerald-600 mt-2">- Estudante que foi aprovado</p>
        </div>
        <div class="bg-white rounded-xl p-4 border-l-4 border-teal-500">
         <p class="text-gray-700">"Faça muitas questões antigas. Elas ajudam muito a entender como é a prova."</p>
         <p class="text-sm text-teal-600 mt-2">- Dica de quem passou</p>
        </div>
       </div>
      </div><!-- Modelo Motivação -->
      <div class="bg-yellow-50 rounded-2xl p-6 border-2 border-dashed border-yellow-300">
       <h4 class="font-bold text-yellow-800 mb-4">📝 Modelo para Completar - Dicas e Motivação</h4>
       <div class="space-y-3 text-gray-700">
        <p>Para conseguir estudar, mesmo com pouco tempo, eu sugiro: <input type="text" class="border-b-2 border-yellow-400 bg-transparent px-2 py-1 w-full focus:outline-none" placeholder="..."></p>
        <p>Quando dá vontade de desistir, é importante lembrar que: <input type="text" class="border-b-2 border-yellow-400 bg-transparent px-2 py-1 w-full focus:outline-none" placeholder="..."></p>
        <p>Uma mensagem para quem vai fazer o ENCCEJA: <input type="text" class="border-b-2 border-yellow-400 bg-transparent px-2 py-1 w-full focus:outline-none" placeholder="..."></p>
       </div>
      </div>
     </div>
    </section>
   </main><!-- Footer -->
   <footer class="bg-gray-800 text-white py-8 mt-8">
    <div class="max-w-6xl mx-auto px-4">
     <div class="grid md:grid-cols-2 gap-8 mb-6 pb-6 border-b border-gray-700">
      <div class="text-center">
       <p class="text-sm text-gray-400 mb-3">Desenvolvido em parceria com:</p>
       <div class="bg-white rounded-lg p-3 inline-block"><img src="https://civilmaster.com.br/pb/images/logo.png" alt="Civil Master" class="h-12 w-auto" loading="lazy" onerror="console.error('Civil Master logo failed'); this.style.display='none'; this.parentElement.textContent='Civil Master';">
       </div>
      </div>
      <div class="text-center">
       <p class="text-sm text-gray-400 mb-3">Apoio educacional:</p>
       <div class="bg-white rounded-lg p-3 inline-block"><img src="https://www.alicerceedu.com.br/images/logo.png" alt="Alicerce Educação" class="h-12 w-auto" loading="lazy" onerror="console.error('Alicerce logo failed'); this.style.display='none'; this.parentElement.textContent='Alicerce Educação';">
       </div>
      </div>
     </div>
     <div class="text-center">
      <div class="flex justify-center items-center gap-3 mb-4"><span class="text-3xl">📚</span> <span class="font-bold text-xl" style="font-family: 'Quicksand', sans-serif;">ENCCEJA - Informação, Estudo e Apoio</span>
      </div>
      <p class="text-gray-400 mb-4">Página colaborativa criada para ajudar estudantes</p>
      <p class="text-sm text-gray-500">💛 Acreditamos no seu potencial!</p>
     </div>
    </div>
   </footer>
  </div>
  <script>
    // Default configuration
    const defaultConfig = {
      site_title: 'ENCCEJA',
      welcome_message: 'Este espaço foi criado para ajudar estudantes que farão o ENCCEJA. Aqui você encontra informações, dicas de estudo e conteúdos organizados para facilitar sua preparação.',
      motivational_phrase: 'Você é capaz!',
      background_color: '#f9fafb',
      surface_color: '#ffffff',
      text_color: '#1f2937',
      primary_color: '#10b981',
      secondary_color: '#0ea5e9'
    };

    // Initialize Element SDK
    if (window.elementSdk) {
      window.elementSdk.init({
        defaultConfig,
        onConfigChange: async (config) => {
          const siteTitle = document.getElementById('site-title');
          const welcomeText = document.getElementById('welcome-text');
          const motivationalText = document.getElementById('motivational-text');
          
          if (siteTitle) siteTitle.textContent = config.site_title || defaultConfig.site_title;
          if (welcomeText) welcomeText.textContent = config.welcome_message || defaultConfig.welcome_message;
          if (motivationalText) motivationalText.textContent = config.motivational_phrase || defaultConfig.motivational_phrase;
        },
        mapToCapabilities: (config) => ({
          recolorables: [
            {
              get: () => config.background_color || defaultConfig.background_color,
              set: (value) => window.elementSdk.setConfig({ background_color: value })
            },
            {
              get: () => config.surface_color || defaultConfig.surface_color,
              set: (value) => window.elementSdk.setConfig({ surface_color: value })
            },
            {
              get: () => config.text_color || defaultConfig.text_color,
              set: (value) => window.elementSdk.setConfig({ text_color: value })
            },
            {
              get: () => config.primary_color || defaultConfig.primary_color,
              set: (value) => window.elementSdk.setConfig({ primary_color: value })
            },
            {
              get: () => config.secondary_color || defaultConfig.secondary_color,
              set: (value) => window.elementSdk.setConfig({ secondary_color: value })
            }
          ],
          borderables: [],
          fontEditable: {
            get: () => config.font_family || 'Nunito',
            set: (value) => window.elementSdk.setConfig({ font_family: value })
          },
          fontSizeable: {
            get: () => config.font_size || 16,
            set: (value) => window.elementSdk.setConfig({ font_size: value })
          }
        }),
        mapToEditPanelValues: (config) => new Map([
          ['site_title', config.site_title || defaultConfig.site_title],
          ['welcome_message', config.welcome_message || defaultConfig.welcome_message],
          ['motivational_phrase', config.motivational_phrase || defaultConfig.motivational_phrase]
        ])
      });
    }

    // Navigation functions
    function showSection(sectionId) {
      // Hide all sections
      document.querySelectorAll('.section').forEach(section => {
        section.classList.add('hidden');
      });
      
      // Show selected section
      const targetSection = document.getElementById('section-' + sectionId);
      if (targetSection) {
        targetSection.classList.remove('hidden');
        targetSection.classList.add('fade-in');
      }
      
      // Update navigation active state
      document.querySelectorAll('.nav-item').forEach(item => {
        item.classList.remove('active');
        if (item.dataset.section === sectionId) {
          item.classList.add('active');
        }
      });
      
      // Scroll to top
      document.getElementById('app').scrollTo({ top: 0, behavior: 'smooth' });
    }

    // Accordion functions
    function toggleAccordion(id) {
      const content = document.getElementById('content-' + id);
      const arrow = document.getElementById('arrow-' + id);
      
      if (content.classList.contains('open')) {
        content.classList.remove('open');
        arrow.style.transform = 'rotate(0deg)';
      } else {
        // Close other accordions
        document.querySelectorAll('.accordion-content').forEach(acc => {
          acc.classList.remove('open');
        });
        document.querySelectorAll('[id^="arrow-"]').forEach(arr => {
          arr.style.transform = 'rotate(0deg)';
        });
        
        content.classList.add('open');
        arrow.style.transform = 'rotate(180deg)';
      }
    }

    
    document.getElementById('mobile-menu-btn').addEventListener('click', function() {
      const nav = document.getElementById('main-nav');
      nav.classList.toggle('hidden');
      nav.classList.toggle('md:block');
    });
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9dae0d554525a6c6',t:'MTc3MzI2ODczNC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
