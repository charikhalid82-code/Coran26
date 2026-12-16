<!DOCTYPE html>
<html lang="fr" dir="ltr" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Al-Mushaf Al-Sharif | Lecture & Écoute du Saint Coran</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts: Amiri & Scheherazade New (Arabe), Cinzel & Inter (Français) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=Cinzel:wght@500;600;700&family=Inter:wght@300;400;500;600;700&family=Scheherazade+New:wght@400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- Phosphor Icons -->
    <script src="https://unpkg.com/@phosphor-icons/web"></script>

    <!-- Tailwind Configuration -->
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        emerald: {
                            850: '#064e3b',
                            900: '#043927',
                            950: '#022418',
                        },
                        gold: {
                            300: '#f3d98f',
                            400: '#e5be53',
                            500: '#c59b27',
                            600: '#9e7816',
                        },
                        parchment: {
                            50: '#fdfbf7',
                            100: '#f8f4ea',
                            200: '#efe6d5',
                            800: '#1c2421',
                            900: '#111715',
                            950: '#0b0f0e',
                        }
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        serif: ['Cinzel', 'serif'],
                        arabic: ['Scheherazade New', 'Amiri', 'serif'],
                        amiri: ['Amiri', 'serif'],
                    }
                }
            }
        }
    </script>

    <style>
        /* Motif géométrique islamique subtil en arrière-plan */
        .islamic-pattern {
            background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23c59b27' fill-opacity='0.07'%3E%3Cpath d='M30 0l7.5 12.99L52.5 15l-7.5 12.99L52.5 41l-15 2.01L30 56l-7.5-12.99L7.5 41l7.5-13.01L7.5 15l15-2.01L30 0zm0 8.5l-5.2 9-10.4 1.4 5.2 9-5.2 9 10.4 1.4 5.2 9 5.2-9 10.4-1.4-5.2-9 5.2-9-10.4-1.4-5.2-9z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }
        .dark .islamic-pattern {
            background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23e5be53' fill-opacity='0.04'%3E%3Cpath d='M30 0l7.5 12.99L52.5 15l-7.5 12.99L52.5 41l-15 2.01L30 56l-7.5-12.99L7.5 41l7.5-13.01L7.5 15l15-2.01L30 0zm0 8.5l-5.2 9-10.4 1.4 5.2 9-5.2 9 10.4 1.4 5.2 9 5.2-9 10.4-1.4-5.2-9 5.2-9-10.4-1.4-5.2-9z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }

        /* Ornements calligraphiques et bordures */
        .ornate-border {
            border: 1px solid rgba(197, 155, 39, 0.35);
            box-shadow: inset 0 0 0 3px rgba(197, 155, 39, 0.08);
        }

        /* Ajustement fin du texte arabe */
        .quran-text {
            line-height: 2.35;
            word-spacing: 3px;
        }

        /* Scrollbar personnalisée */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(197, 155, 39, 0.35);
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(197, 155, 39, 0.6);
        }

        /* Animation douce pour le verset actif */
        @keyframes pulseGlow {
            0%, 100% { box-shadow: 0 0 0 0 rgba(197, 155, 39, 0.25); }
            50% { box-shadow: 0 0 0 6px rgba(197, 155, 39, 0); }
        }
        .active-ayah {
            animation: pulseGlow 2.5s infinite;
        }
    </style>
</head>
<body class="bg-parchment-50 text-slate-800 dark:bg-parchment-950 dark:text-parchment-100 islamic-pattern min-h-screen flex flex-col transition-colors duration-300 selection:bg-gold-500 selection:text-white">

    <!-- ==================== HEADER / NAVIGATION ==================== -->
    <header class="sticky top-0 z-40 bg-emerald-900/95 dark:bg-parchment-900/95 backdrop-blur-md text-parchment-50 border-b border-gold-500/30 shadow-lg">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16 sm:h-20 gap-3">
                
                <!-- Logo & Titre -->
                <button onclick="navigateTo('home')" class="flex items-center gap-3 text-left group focus:outline-none">
                    <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-xl bg-gradient-to-br from-gold-400 to-gold-600 flex items-center justify-center text-emerald-950 shadow-md group-hover:scale-105 transition-transform">
                        <!-- Étoile octogonale islamique (Rub el Hizb) en SVG -->
                        <svg class="w-7 h-7" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M12 1l3.09 3.09H19.5v4.41L22.59 12l-3.09 3.09v4.41h-4.41L12 22.59l-3.09-3.09H4.5v-4.41L1.41 12 4.5 8.91V4.5h4.41L12 1zm0 3.2L9.8 6.4H6.4v3.4L4.2 12l2.2 2.2v3.4h3.4L12 19.8l2.2-2.2h3.4v-3.4l2.2-2.2-2.2-2.2V6.4h-3.4L12 4.2zM12 8a4 4 0 110 8 4 4 0 010-8z"/>
                        </svg>
                    </div>
                    <div>
                        <div class="flex items-center gap-2">
                            <span class="font-serif font-bold text-base sm:text-lg tracking-wide text-gold-300">AL-MUSHAF</span>
                            <span class="font-arabic text-xl sm:text-2xl text-white leading-none">المصحف الشريف</span>
                        </div>
                        <p class="text-[11px] sm:text-xs text-emerald-200/80 hidden sm:block">Lecture & Écoute du Saint Coran</p>
                    </div>
                </button>

                <!-- Barre de recherche rapide globale -->
                <div class="flex-1 max-w-md mx-2">
                    <div class="relative">
                        <i class="ph ph-magnifying-glass absolute left-3 top-1/2 -translate-y-1/2 text-gold-400 text-lg"></i>
                        <input 
                            type="text" 
                            id="globalSearchInput"
                            placeholder="Sourate, mot-clé ou 2:255..." 
                            class="w-full pl-10 pr-9 py-2 rounded-xl bg-emerald-950/70 dark:bg-parchment-950/80 border border-gold-500/30 text-sm text-white placeholder-emerald-200/50 focus:outline-none focus:border-gold-400 focus:ring-1 focus:ring-gold-400 transition-all"
                        >
                        <button id="clearSearchBtn" onclick="clearGlobalSearch()" class="hidden absolute right-2.5 top-1/2 -translate-y-1/2 text-emerald-300 hover:text-white">
                            <i class="ph ph-x-circle text-lg"></i>
                        </button>
                    </div>
                </div>

                <!-- Actions droite : Favoris & Thème -->
                <div class="flex items-center gap-2">
                    <button onclick="toggleBookmarksModal()" class="relative p-2.5 rounded-xl bg-emerald-850/80 dark:bg-parchment-800 hover:bg-emerald-800 border border-gold-500/25 text-gold-300 transition-colors" title="Mes Favoris">
                        <i class="ph-fill ph-bookmark-simple text-xl"></i>
                        <span id="bookmarkBadge" class="hidden absolute -top-1.5 -right-1.5 w-5 h-5 rounded-full bg-gold-500 text-emerald-950 text-[11px] font-bold flex items-center justify-center shadow">0</span>
                    </button>

                    <button onclick="toggleDarkMode()" id="themeToggleBtn" class="p-2.5 rounded-xl bg-emerald-850/80 dark:bg-parchment-800 hover:bg-emerald-800 border border-gold-500/25 text-gold-300 transition-colors" title="Changer le thème">
                        <i id="themeIcon" class="ph ph-moon text-xl"></i>
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- ==================== CONTENU PRINCIPAL ==================== -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8 pb-32">

        <!-- VUE 1 : ACCUEIL & LISTE DES SOURATES -->
        <section id="homeView" class="space-y-8">
            
            <!-- Bannière Héro & Verset du Jour -->
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                
                <!-- Carte d'accueil & Dernière lecture -->
                <div class="lg:col-span-1 rounded-2xl bg-gradient-to-br from-emerald-900 via-emerald-850 to-emerald-950 text-parchment-50 p-6 ornate-border shadow-xl flex flex-col justify-between relative overflow-hidden">
                    <div class="absolute -right-8 -bottom-8 opacity-10 pointer-events-none">
                        <svg class="w-44 h-44 text-gold-400" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M12 1l3.09 3.09H19.5v4.41L22.59 12l-3.09 3.09v4.41h-4.41L12 22.59l-3.09-3.09H4.5v-4.41L1.41 12 4.5 8.91V4.5h4.41L12 1z"/>
                        </svg>
                    </div>
                    
                    <div>
                        <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-gold-500/20 border border-gold-400/30 text-gold-300 text-xs font-medium mb-4">
                            <i class="ph-fill ph-sparkle"></i> Paix et Bénédictions
                        </span>
                        <h1 class="font-serif text-2xl sm:text-3xl font-bold text-white leading-snug mb-2">
                            Explorez la Parole d'Allah
                        </h1>
                        <p class="text-sm text-emerald-100/80 leading-relaxed">
                            Lisez, méditez et écoutez les 114 sourates du Saint Coran avec traduction française certifiée et récitation audio verset par verset.
                        </p>
                    </div>

                    <!-- Encart Dernière Lecture -->
                    <div id="lastReadCard" class="mt-6 pt-5 border-t border-gold-500/25">
                        <p class="text-xs uppercase tracking-wider text-gold-300/90 font-semibold mb-2 flex items-center gap-1.5">
                            <i class="ph ph-clock-counter-clockwise"></i> Dernière lecture
                        </p>
                        <div id="lastReadContent">
                            <button onclick="openSurah(1)" class="w-full flex items-center justify-between p-3 rounded-xl bg-white/10 hover:bg-white/15 border border-gold-400/30 transition-all group">
                                <div class="text-left">
                                    <p class="font-semibold text-white text-sm">1. Al-Fatiha (L'Ouverture)</p>
                                    <p class="text-xs text-emerald-200">Commencer la lecture</p>
                                </div>
                                <span class="w-8 h-8 rounded-lg bg-gold-500 text-emerald-950 flex items-center justify-center group-hover:translate-x-1 transition-transform">
                                    <i class="ph-bold ph-arrow-right"></i>
                                </span>
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Carte Verset du Jour -->
                <div class="lg:col-span-2 rounded-2xl bg-parchment-100/90 dark:bg-parchment-900/90 p-6 sm:p-7 ornate-border shadow-md flex flex-col justify-between relative">
                    <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
                        <div class="flex items-center gap-2">
                            <span class="w-8 h-8 rounded-lg bg-emerald-900 dark:bg-gold-500/20 text-gold-400 flex items-center justify-center">
                                <i class="ph-fill ph-sun-horizon text-lg"></i>
                            </span>
                            <h2 class="font-serif font-bold text-emerald-900 dark:text-gold-300 text-base sm:text-lg">Verset du Jour</h2>
                        </div>
                        <div class="flex items-center gap-2">
                            <span id="votdReference" class="text-xs font-semibold px-3 py-1 rounded-full bg-emerald-900/10 dark:bg-gold-500/15 text-emerald-900 dark:text-gold-300">
                                Chargement...
                            </span>
                            <button onclick="loadVerseOfTheDay(true)" class="p-1.5 rounded-lg hover:bg-emerald-900/10 dark:hover:bg-white/10 text-emerald-800 dark:text-gold-300 transition-colors" title="Autre verset inspirant">
                                <i class="ph ph-arrows-clockwise text-lg"></i>
                            </button>
                        </div>
                    </div>

                    <div id="votdContainer" class="space-y-4 my-auto">
                        <p id="votdArabic" dir="rtl" class="font-arabic text-2xl sm:text-3xl text-right text-emerald-950 dark:text-parchment-50 leading-loose">
                            بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ
                        </p>
                        <p id="votdFrench" class="text-sm sm:text-base text-slate-700 dark:text-parchment-200 italic leading-relaxed border-l-2 border-gold-500 pl-3.5">
                            « Au nom d'Allah, le Tout Miséricordieux, le Très Miséricordieux. »
                        </p>
                    </div>

                    <div class="mt-5 pt-3 border-t border-gold-500/20 flex items-center justify-between">
                        <button id="votdPlayBtn" onclick="playVotdAudio()" class="inline-flex items-center gap-2 text-xs sm:text-sm font-medium text-emerald-800 dark:text-gold-400 hover:underline">
                            <i class="ph-fill ph-play-circle text-lg"></i> Écouter ce verset
                        </button>
                        <button id="votdGoBtn" onclick="openSurah(1, 1)" class="inline-flex items-center gap-1.5 text-xs sm:text-sm font-semibold text-gold-600 dark:text-gold-300 hover:underline">
                            Lire dans la sourate <i class="ph ph-arrow-right"></i>
                        </button>
                    </div>
                </div>
            </div>

            <!-- Résultats de recherche de versets (si recherche par mot-clé) -->
            <div id="keywordSearchResults" class="hidden rounded-2xl bg-white dark:bg-parchment-900 p-6 ornate-border shadow-lg space-y-4">
                <div class="flex items-center justify-between border-b border-gold-500/20 pb-3">
                    <h3 class="font-serif font-bold text-lg text-emerald-900 dark:text-gold-300 flex items-center gap-2">
                        <i class="ph ph-quotes"></i> <span id="searchResultsTitle">Résultats dans le Coran</span>
                    </h3>
                    <button onclick="clearGlobalSearch()" class="text-xs px-3 py-1.5 rounded-lg bg-slate-100 dark:bg-parchment-800 hover:bg-slate-200 text-slate-700 dark:text-parchment-200">
                        Fermer les résultats
                    </button>
                </div>
                <div id="searchResultsList" class="space-y-3 max-h-96 overflow-y-auto pr-1"></div>
            </div>

            <!-- Filtres et Liste des 114 Sourates -->
            <div class="space-y-5">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 bg-parchment-100/80 dark:bg-parchment-900/80 p-4 rounded-2xl border border-gold-500/25">
                    <div>
                        <h2 class="font-serif text-xl font-bold text-emerald-900 dark:text-gold-300">Les 114 Sourates</h2>
                        <p id="surahCountSubtitle" class="text-xs text-slate-600 dark:text-parchment-200/70">Index complet du Saint Coran</p>
                    </div>

                    <!-- Boutons de filtre par lieu de révélation -->
                    <div class="flex flex-wrap items-center gap-2">
                        <button onclick="setRevelationFilter('all')" data-filter="all" class="filter-btn active px-3.5 py-2 rounded-xl text-xs font-semibold transition-all bg-emerald-900 text-gold-300 shadow-sm">
                            Toutes (114)
                        </button>
                        <button onclick="setRevelationFilter('Meccan')" data-filter="Meccan" class="filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold transition-all bg-white dark:bg-parchment-800 text-slate-700 dark:text-parchment-200 hover:border-gold-500 border border-transparent">
                            Mecquoises (86)
                        </button>
                        <button onclick="setRevelationFilter('Medinan')" data-filter="Medinan" class="filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold transition-all bg-white dark:bg-parchment-800 text-slate-700 dark:text-parchment-200 hover:border-gold-500 border border-transparent">
                            Médinoises (28)
                        </button>
                        
                        <!-- Accès rapide Juz / Sourates populaires -->
                        <select id="quickJumpSelect" onchange="if(this.value) openSurah(parseInt(this.value))" class="px-3 py-2 rounded-xl text-xs font-medium bg-white dark:bg-parchment-800 border border-gold-500/30 text-slate-700 dark:text-parchment-100 focus:outline-none">
                            <option value="">Accès rapide...</option>
                            <option value="1">1. Al-Fatiha</option>
                            <option value="2">2. Al-Baqara</option>
                            <option value="18">18. Al-Kahf (La Caverne)</option>
                            <option value="36">36. Ya-Sin</option>
                            <option value="55">55. Ar-Rahman</option>
                            <option value="56">56. Al-Waqi'a</option>
                            <option value="67">67. Al-Mulk (La Royauté)</option>
                            <option value="112">112. Al-Ikhlas</option>
                        </select>
                    </div>
                </div>

                <!-- Loader Sourates -->
                <div id="surahsLoader" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
                    <!-- Skeletons injectés en JS -->
                </div>

                <!-- Grille des 114 Sourates -->
                <div id="surahsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
                    <!-- Cartes injectées dynamiquement -->
                </div>
            </div>
        </section>

        <!-- VUE 2 : LECTEUR DE SOURATE -->
        <section id="readerView" class="hidden space-y-6">
            
            <!-- Barre supérieure du lecteur : Retour & Navigation Sourate -->
            <div class="flex flex-wrap items-center justify-between gap-3 bg-parchment-100 dark:bg-parchment-900 p-3.5 sm:p-4 rounded-2xl ornate-border shadow-sm">
                <button onclick="navigateTo('home')" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-emerald-900 text-gold-300 hover:bg-emerald-800 text-xs sm:text-sm font-medium transition-colors">
                    <i class="ph-bold ph-arrow-left"></i> Toutes les sourates
                </button>

                <!-- Sélecteur de Sourate -->
                <div class="flex items-center gap-2">
                    <button id="prevSurahBtn" onclick="changeSurah(-1)" class="p-2 rounded-xl bg-white dark:bg-parchment-800 border border-gold-500/30 hover:bg-gold-500/10 text-emerald-900 dark:text-gold-300 disabled:opacity-40" title="Sourate précédente">
                        <i class="ph-bold ph-caret-left"></i>
                    </button>
                    <select id="readerSurahSelect" onchange="openSurah(parseInt(this.value))" class="px-3 py-2 rounded-xl bg-white dark:bg-parchment-800 border border-gold-500/40 text-xs sm:text-sm font-semibold text-emerald-950 dark:text-parchment-50 focus:outline-none max-w-[200px] sm:max-w-xs">
                        <!-- Options remplies dynamiquement -->
                    </select>
                    <button id="nextSurahBtn" onclick="changeSurah(1)" class="p-2 rounded-xl bg-white dark:bg-parchment-800 border border-gold-500/30 hover:bg-gold-500/10 text-emerald-900 dark:text-gold-300 disabled:opacity-40" title="Sourate suivante">
                        <i class="ph-bold ph-caret-right"></i>
                    </button>
                </div>

                <!-- Bouton Écouter toute la sourate -->
                <button onclick="playFullSurah()" id="playSurahHeaderBtn" class="inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-gradient-to-r from-gold-500 to-gold-600 text-emerald-950 font-semibold text-xs sm:text-sm shadow hover:brightness-105 transition-all">
                    <i class="ph-fill ph-play"></i> Écouter la sourate
                </button>
            </div>

            <!-- Barre d'outils de lecture (Polices, Mode Mushaf, Translittération, Récitateur) -->
            <div class="bg-white/90 dark:bg-parchment-900/95 backdrop-blur rounded-2xl p-4 border border-gold-500/30 shadow-sm flex flex-wrap items-center justify-between gap-4">
                
                <!-- Mode d'affichage : Parallèle vs Mushaf (Arabe seul) -->
                <div class="flex flex-wrap items-center gap-2">
                    <div class="inline-flex rounded-xl bg-parchment-100 dark:bg-parchment-800 p-1 border border-gold-500/20">
                        <button onclick="setReadingMode('parallel')" id="modeParallelBtn" class="px-3 py-1.5 rounded-lg text-xs font-semibold transition-all bg-emerald-900 text-gold-300 shadow-sm">
                            Arabe + Français
                        </button>
                        <button onclick="setReadingMode('mushaf')" id="modeMushafBtn" class="px-3 py-1.5 rounded-lg text-xs font-semibold transition-all text-slate-600 dark:text-parchment-200">
                            Mode Mushaf
                        </button>
                    </div>

                    <!-- Bouton Translittération -->
                    <button onclick="toggleTransliteration()" id="translitToggleBtn" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-medium border border-gold-500/30 bg-parchment-50 dark:bg-parchment-800 text-slate-700 dark:text-parchment-200 hover:border-gold-500 transition-all">
                        <i class="ph ph-text-aa text-base text-gold-600 dark:text-gold-400"></i>
                        <span>Phonétique : <strong id="translitStatus">OFF</strong></span>
                    </button>
                </div>

                <!-- Contrôles de taille de police & Récitateur -->
                <div class="flex flex-wrap items-center gap-3 sm:gap-4">
                    <!-- Taille Arabe -->
                    <div class="flex items-center gap-1.5 bg-parchment-50 dark:bg-parchment-800 px-2.5 py-1.5 rounded-xl border border-gold-500/20">
                        <span class="text-[11px] font-semibold text-slate-500 dark:text-parchment-200/70">Arabe</span>
                        <button onclick="adjustFontSize('arabic', -2)" class="w-6 h-6 rounded-lg hover:bg-gold-500/20 flex items-center justify-center font-bold text-sm">-</button>
                        <span id="arabicSizeLabel" class="text-xs font-mono w-6 text-center">32</span>
                        <button onclick="adjustFontSize('arabic', 2)" class="w-6 h-6 rounded-lg hover:bg-gold-500/20 flex items-center justify-center font-bold text-sm">+</button>
                    </div>

                    <!-- Taille Français -->
                    <div class="flex items-center gap-1.5 bg-parchment-50 dark:bg-parchment-800 px-2.5 py-1.5 rounded-xl border border-gold-500/20">
                        <span class="text-[11px] font-semibold text-slate-500 dark:text-parchment-200/70">Français</span>
                        <button onclick="adjustFontSize('french', -1)" class="w-6 h-6 rounded-lg hover:bg-gold-500/20 flex items-center justify-center font-bold text-sm">-</button>
                        <span id="frenchSizeLabel" class="text-xs font-mono w-6 text-center">16</span>
                        <button onclick="adjustFontSize('french', 1)" class="w-6 h-6 rounded-lg hover:bg-gold-500/20 flex items-center justify-center font-bold text-sm">+</button>
                    </div>

                    <!-- Choix du Récitateur -->
                    <div class="flex items-center gap-1.5">
                        <i class="ph-fill ph-microphone-stage text-gold-600 dark:text-gold-400"></i>
                        <select id="reciterSelect" onchange="changeReciter(this.value)" class="px-2.5 py-1.5 rounded-xl text-xs font-medium bg-parchment-50 dark:bg-parchment-800 border border-gold-500/30 text-slate-800 dark:text-parchment-100 focus:outline-none">
                            <option value="ar.alafasy">Mishary Rashid Alafasy</option>
                            <option value="ar.abdulbasitmurattal">Abdul Basit (Murattal)</option>
                            <option value="ar.mahermuaiqly">Maher Al Muaiqly</option>
                            <option value="ar.saoodshuraym">Saad Al Ghamdi / Shuraym</option>
                        </select>
                    </div>
                </div>
            </div>

            <!-- En-tête Calligraphique de la Sourate (Cartouche Andalou/Marocain) -->
            <div id="surahBanner" class="rounded-2xl bg-gradient-to-r from-emerald-950 via-emerald-900 to-emerald-950 text-white p-6 sm:p-8 ornate-border shadow-xl text-center relative overflow-hidden">
                <div class="max-w-2xl mx-auto space-y-2 relative z-10">
                    <div class="inline-flex items-center gap-3 px-4 py-1 rounded-full bg-gold-500/15 border border-gold-400/30 text-gold-300 text-xs font-medium">
                        <span id="bannerRevelation">Mecquoise</span>
                        <span>•</span>
                        <span id="bannerAyahCount">7 Versets</span>
                        <span>•</span>
                        <span id="bannerNumber">Sourate 1</span>
                    </div>
                    <h2 id="bannerArabicName" class="font-arabic text-4xl sm:text-5xl text-gold-300 py-1">سُورَةُ ٱلْفَاتِحَةِ</h2>
                    <h3 id="bannerFrenchName" class="font-serif text-xl sm:text-2xl font-bold text-white">Al-Fatiha — L'Ouverture</h3>
                </div>

                <!-- Bismillah (affiché pour toutes les sourates sauf Al-Fatiha qui l'a en verset 1 et At-Tawbah 9) -->
                <div id="bismillahContainer" class="mt-6 pt-5 border-t border-gold-500/25">
                    <p class="font-arabic text-2xl sm:text-3xl text-parchment-50 tracking-wide">
                        بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ
                    </p>
                </div>
            </div>

            <!-- Zone d'affichage des Versets -->
            <div id="versesLoader" class="hidden py-16 text-center space-y-3">
                <div class="w-12 h-12 border-4 border-gold-500/30 border-t-gold-500 rounded-full animate-spin mx-auto"></div>
                <p class="text-sm font-medium text-emerald-900 dark:text-gold-300">Chargement de la sourate depuis Al-Mushaf...</p>
            </div>

            <!-- Conteneur des versets (Mode Parallèle) -->
            <div id="versesContainer" class="space-y-4">
                <!-- Versets injectés dynamiquement -->
            </div>

            <!-- Conteneur Mode Mushaf (Page continue style Coran imprimé) -->
            <div id="mushafPageContainer" class="hidden rounded-2xl bg-parchment-100 dark:bg-parchment-900 p-6 sm:p-10 ornate-border shadow-inner">
                <div id="mushafContinuousText" dir="rtl" class="font-arabic text-right quran-text text-slate-900 dark:text-parchment-50">
                    <!-- Texte continu injecté dynamiquement -->
                </div>
            </div>

            <!-- Navigation bas de sourate -->
            <div class="flex items-center justify-between pt-4">
                <button id="bottomPrevSurah" onclick="changeSurah(-1)" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-white dark:bg-parchment-900 border border-gold-500/30 text-xs sm:text-sm font-semibold text-emerald-900 dark:text-gold-300 hover:bg-gold-500/10 disabled:opacity-40">
                    <i class="ph-bold ph-arrow-left"></i> Sourate précédente
                </button>
                <button onclick="window.scrollTo({top: 0, behavior: 'smooth'})" class="p-2.5 rounded-xl bg-emerald-900/10 dark:bg-white/10 text-emerald-900 dark:text-gold-300 hover:bg-emerald-900/20" title="Haut de page">
                    <i class="ph-bold ph-arrow-up"></i>
                </button>
                <button id="bottomNextSurah" onclick="changeSurah(1)" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-white dark:bg-parchment-900 border border-gold-500/30 text-xs sm:text-sm font-semibold text-emerald-900 dark:text-gold-300 hover:bg-gold-500/10 disabled:opacity-40">
                    Sourate suivante <i class="ph-bold ph-arrow-right"></i>
                </button>
            </div>
        </section>
    </main>

    <!-- ==================== LECTEUR AUDIO FLOTTANT ==================== -->
    <div id="audioPlayerBar" class="fixed bottom-0 inset-x-0 z-50 bg-emerald-950/95 dark:bg-parchment-900/95 backdrop-blur-lg text-white border-t border-gold-500/40 shadow-2xl transform translate-y-full transition-transform duration-300">
        <div class="max-w-7xl mx-auto px-4 py-3 flex flex-col sm:flex-row items-center justify-between gap-3">
            
            <!-- Info Verset en cours -->
            <div class="flex items-center gap-3 w-full sm:w-auto justify-between sm:justify-start">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-xl bg-gold-500/20 border border-gold-400/40 flex items-center justify-center text-gold-300 shrink-0">
                        <i class="ph-fill ph-waveform text-xl animate-pulse" id="audioWaveIcon"></i>
                    </div>
                    <div class="min-w-0">
                        <p id="audioTrackTitle" class="text-xs sm:text-sm font-bold text-gold-300 truncate">Al-Fatiha — Verset 1</p>
                        <p id="audioReciterName" class="text-[11px] text-emerald-200/80 truncate">Mishary Rashid Alafasy</p>
                    </div>
                </div>

                <!-- Fermer lecteur sur mobile -->
                <button onclick="stopAndHideAudio()" class="sm:hidden p-1.5 text-emerald-300 hover:text-white">
                    <i class="ph ph-x text-lg"></i>
                </button>
            </div>

            <!-- Contrôles de lecture -->
            <div class="flex items-center gap-4">
                <button onclick="playPreviousAyah()" class="p-2 text-emerald-200 hover:text-gold-300 transition-colors" title="Verset précédent">
                    <i class="ph-fill ph-skip-back text-xl"></i>
                </button>
                
                <button onclick="togglePlayPause()" id="mainPlayPauseBtn" class="w-11 h-11 rounded-full bg-gradient-to-br from-gold-400 to-gold-600 text-emerald-950 flex items-center justify-center shadow-lg hover:scale-105 transition-transform">
                    <i id="mainPlayPauseIcon" class="ph-fill ph-play text-xl ml-0.5"></i>
                </button>

                <button onclick="playNextAyah()" class="p-2 text-emerald-200 hover:text-gold-300 transition-colors" title="Verset suivant">
                    <i class="ph-fill ph-skip-forward text-xl"></i>
                </button>
            </div>

            <!-- Options : Lecture continue & Fermer -->
            <div class="hidden sm:flex items-center gap-3">
                <button onclick="toggleAutoContinue()" id="autoContinueBtn" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-medium bg-gold-500/20 text-gold-300 border border-gold-400/40" title="Enchaîner automatiquement les versets">
                    <i class="ph ph-repeat"></i> Continu : <span id="autoContinueLabel">ON</span>
                </button>
                <button onclick="stopAndHideAudio()" class="p-2 rounded-lg text-emerald-300 hover:text-white hover:bg-white/10 transition-colors" title="Fermer le lecteur">
                    <i class="ph ph-x text-lg"></i>
                </button>
            </div>
        </div>
        <!-- Barre de progression fine -->
        <div class="w-full h-1 bg-emerald-900">
            <div id="audioProgressBar" class="h-full bg-gold-400 w-0 transition-all duration-150"></div>
        </div>
    </div>

    <!-- ==================== MODALE DES FAVORIS (MARQUE-PAGES) ==================== -->
    <div id="bookmarksModal" class="fixed inset-0 z-50 hidden bg-black/60 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-parchment-50 dark:bg-parchment-900 w-full max-w-lg rounded-2xl ornate-border shadow-2xl overflow-hidden flex flex-col max-h-[85vh]">
            <div class="p-5 bg-emerald-900 text-white flex items-center justify-between border-b border-gold-500/30">
                <div class="flex items-center gap-2.5">
                    <i class="ph-fill ph-bookmark-simple text-gold-400 text-xl"></i>
                    <h3 class="font-serif font-bold text-lg">Mes Versets Favoris</h3>
                </div>
                <button onclick="toggleBookmarksModal()" class="p-1.5 rounded-lg hover:bg-white/10 text-emerald-200 hover:text-white">
                    <i class="ph ph-x text-xl"></i>
                </button>
            </div>
            
            <div id="bookmarksList" class="p-5 overflow-y-auto space-y-3 flex-1">
                <!-- Liste des favoris injectée en JS -->
            </div>
        </div>
    </div>

    <!-- ==================== NOTIFICATION TOAST ==================== -->
    <div id="toastNotification" class="fixed top-20 right-4 z-50 transform translate-x-full opacity-0 transition-all duration-300 pointer-events-none">
        <div class="bg-emerald-900 text-white px-4 py-3 rounded-xl border border-gold-400/50 shadow-xl flex items-center gap-2.5 text-sm font-medium">
            <i class="ph-fill ph-check-circle text-gold-400 text-lg"></i>
            <span id="toastMessage">Action effectuée</span>
        </div>
    </div>

    <!-- Balise Audio HTML5 cachée -->
    <audio id="quranAudio" preload="none"></audio>

    <!-- ==================== LOGIQUE JAVASCRIPT ==================== -->
    <script>
        // ==================== ÉTAT GLOBAL DE L'APPLICATION ====================
        const API_BASE = 'https://api.alquran.cloud/v1';

        const RECITERS = {
            'ar.alafasy': 'Mishary Rashid Alafasy',
            'ar.abdulbasitmurattal': 'Abdul Basit (Murattal)',
            'ar.mahermuaiqly': 'Maher Al Muaiqly',
            'ar.saoodshuraym': 'Saad Al Ghamdi / Shuraym'
        };

        // Noms français des sourates pour enrichir l'affichage
        const FRENCH_SURAH_NAMES = {
            1: "L'Ouverture", 2: "La Vache", 3: "La Famille d'Imran", 4: "Les Femmes", 5: "La Table Servie",
            6: "Les Bestiaux", 7: "Al-A'raf", 8: "Le Butin", 9: "Le Repentir", 10: "Jonas",
            11: "Houd", 12: "Joseph", 13: "Le Tonnerre", 14: "Abraham", 15: "Al-Hijr",
            16: "Les Abeilles", 17: "Le Voyage Nocturne", 18: "La Caverne", 19: "Marie", 20: "Ta-Ha",
            21: "Les Prophètes", 22: "Le Pèlerinage", 23: "Les Croyants", 24: "La Lumière", 25: "Le Discernement",
            26: "Les Poètes", 27: "Les Fourmis", 28: "Le Récit", 29: "L'Araignée", 30: "Les Romains",
            31: "Luqman", 32: "La Prosternation", 33: "Les Coalisés", 34: "Saba", 35: "Le Créateur",
            36: "Ya-Sin", 37: "Les Rangés", 38: "Sad", 39: "Les Groupes", 40: "Le Pardonneur",
            41: "Les Versets Détaillés", 42: "La Consultation", 43: "L'Ornement", 44: "La Fumée", 45: "L'Agenouillée",
            46: "Al-Ahqaf", 47: "Muhammad", 48: "La Victoire Éclatante", 49: "Les Appartements", 50: "Qaf",
            51: "Qui Éparpillent", 52: "At-Tur", 53: "L'Étoile", 54: "La Lune", 55: "Le Tout Miséricordieux",
            56: "L'Événement", 57: "Le Fer", 58: "La Discussion", 59: "L'Exode", 60: "L'Éprouvée",
            61: "Le Rang", 62: "Le Vendredi", 63: "Les Hypocrites", 64: "La Grande Perte", 65: "Le Divorce",
            66: "L'Interdiction", 67: "La Royauté", 68: "La Plume", 69: "Celle qui Montre la Vérité", 70: "Les Voies d'Ascension",
            71: "Noé", 72: "Les Djinns", 73: "L'Enveloppé", 74: "Le Revêtu d'un Manteau", 75: "La Résurrection",
            76: "L'Homme", 77: "Les Envoyés", 78: "La Nouvelle", 79: "Les Anges qui Arrachent", 80: "Il s'est Renfrogné",
            81: "L'Obscurcissement", 82: "La Rupture", 83: "Les Fraudeurs", 84: "La Déchirure", 85: "Les Constellations",
            86: "L'Astre Nocturne", 87: "Le Très-Haut", 88: "L'Enveloppante", 89: "L'Aube", 90: "La Cité",
            91: "Le Soleil", 92: "La Nuit", 93: "Le Jour Montant", 94: "L'Ouverture de la Poitrine", 95: "Le Figuier",
            96: "L'Adhérence", 97: "La Destinée", 98: "La Preuve", 99: "La Secousse", 100: "Les Coursiers",
            101: "Le Fracas", 102: "La Course aux Richesses", 103: "Le Temps", 104: "Les Calomniateurs", 105: "L'Éléphant",
            106: "Quraish", 107: "L'Ustensile", 108: "L'Abondance", 109: "Les Infidèles", 110: "Les Secours",
            111: "Les Fibres", 112: "Le Monothéisme Pur", 113: "L'Aube Naissante", 114: "Les Hommes"
        };

        // Sélection de versets inspirants pour le "Verset du Jour"
        const INSPIRING_VERSES = [
            { surah: 2, ayah: 286 },
            { surah: 94, ayah: 5 },
            { surah: 2, ayah: 152 },
            { surah: 13, ayah: 28 },
            { surah: 39, ayah: 53 },
            { surah: 65, ayah: 3 },
            { surah: 3, ayah: 139 },
            { surah: 55, ayah: 13 }
        ];

        const state = {
            surahs: [],
            currentFilter: 'all',
            searchQuery: '',
            currentSurahNumber: 1,
            currentSurahData: null, // { arabic, french, translit }
            readingMode: 'parallel', // 'parallel' | 'mushaf'
            showTransliteration: false,
            arabicFontSize: parseInt(localStorage.getItem('quran_arabic_size')) || 32,
            frenchFontSize: parseInt(localStorage.getItem('quran_french_size')) || 16,
            reciter: localStorage.getItem('quran_reciter') || 'ar.alafasy',
            bookmarks: JSON.parse(localStorage.getItem('quran_bookmarks') || '[]'),
            lastRead: JSON.parse(localStorage.getItem('quran_last_read') || 'null'),
            // État Audio
            audioPlaylist: [], // [{ number, numberInSurah, surahName, surahNumber }]
            currentAudioIndex: -1,
            isPlaying: false,
            autoContinue: true,
            votdData: null
        };

        // ==================== INITIALISATION ====================
        document.addEventListener('DOMContentLoaded', () => {
            initTheme();
            updateBookmarkBadge();
            renderLastReadCard();
            syncSettingsUI();
            fetchAllSurahs();
            loadVerseOfTheDay(false);
            setupSearchListeners();
            setupAudioListeners();
        });

        // ==================== THÈME SOMBRE / CLAIR ====================
        function initTheme() {
            const savedTheme = localStorage.getItem('quran_theme');
            const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
            if (savedTheme === 'dark' || (!savedTheme && prefersDark)) {
                document.documentElement.classList.add('dark');
                document.getElementById('themeIcon').className = 'ph ph-sun text-xl';
            } else {
                document.documentElement.classList.remove('dark');
                document.getElementById('themeIcon').className = 'ph ph-moon text-xl';
            }
        }

        function toggleDarkMode() {
            const isDark = document.documentElement.classList.toggle('dark');
            localStorage.setItem('quran_theme', isDark ? 'dark' : 'light');
            document.getElementById('themeIcon').className = isDark ? 'ph ph-sun text-xl' : 'ph ph-moon text-xl';
        }

        // ==================== CHARGEMENT DES 114 SOURATES ====================
        async function fetchAllSurahs() {
            const loader = document.getElementById('surahsLoader');
            // Afficher des squelettes de chargement
            loader.innerHTML = Array(9).fill(0).map(() => `
                <div class="h-24 rounded-2xl bg-parchment-100 dark:bg-parchment-900/60 animate-pulse border border-gold-500/15"></div>
            `).join('');

            try {
                const res = await fetch(`${API_BASE}/surah`);
                const json = await res.json();
                if (json.code === 200) {
                    state.surahs = json.data;
                    loader.classList.add('hidden');
                    populateSurahSelect();
                    renderSurahsGrid();
                }
            } catch (error) {
                console.error("Erreur lors du chargement des sourates:", error);
                loader.innerHTML = `
                    <div class="col-span-full p-6 text-center rounded-2xl bg-red-50 dark:bg-red-950/30 border border-red-300 text-red-700 dark:text-red-300">
                        Impossible de charger les sourates. Vérifiez votre connexion internet et rechargez la page.
                    </div>
                `;
            }
        }

        function populateSurahSelect() {
            const select = document.getElementById('readerSurahSelect');
            select.innerHTML = state.surahs.map(s => `
                <option value="${s.number}">${s.number}. ${s.englishName} (${FRENCH_SURAH_NAMES[s.number] || s.englishNameTranslation})</option>
            `).join('');
        }

        function renderSurahsGrid() {
            const grid = document.getElementById('surahsGrid');
            const query = state.searchQuery.toLowerCase().trim();

            const filtered = state.surahs.filter(surah => {
                const matchesFilter = state.currentFilter === 'all' || surah.revelationType === state.currentFilter;
                if (!matchesFilter) return false;
                if (!query) return true;

                const frName = (FRENCH_SURAH_NAMES[surah.number] || '').toLowerCase();
                return (
                    surah.number.toString() === query ||
                    surah.englishName.toLowerCase().includes(query) ||
                    frName.includes(query) ||
                    surah.name.includes(query)
                );
            });

            document.getElementById('surahCountSubtitle').textContent = 
                `${filtered.length} sourate${filtered.length > 1 ? 's' : ''} affichée${filtered.length > 1 ? 's' : ''}`;

            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-full text-center py-12 bg-parchment-100/50 dark:bg-parchment-900/50 rounded-2xl border border-gold-500/20">
                        <i class="ph ph-book-open text-4xl text-gold-500 mb-2"></i>
                        <p class="text-slate-600 dark:text-parchment-200 font-medium">Aucune sourate ne correspond à votre filtre.</p>
                    </div>
                `;
                return;
            }

            grid.innerHTML = filtered.map(surah => {
                const isMeccan = surah.revelationType === 'Meccan';
                const revLabel = isMeccan ? 'Mecquoise' : 'Médinoise';
                const frTitle = FRENCH_SURAH_NAMES[surah.number] || surah.englishNameTranslation;

                return `
                    <div onclick="openSurah(${surah.number})" 
                         class="group cursor-pointer rounded-2xl bg-white/90 dark:bg-parchment-900/90 hover:bg-parchment-100 dark:hover:bg-parchment-800 p-4 sm:p-5 border border-gold-500/25 hover:border-gold-500 shadow-sm hover:shadow-md transition-all flex items-center justify-between gap-3">
                        
                        <div class="flex items-center gap-3.5 min-w-0">
                            <!-- Numéro dans un losange islamique -->
                            <div class="relative w-11 h-11 flex items-center justify-center shrink-0">
                                <div class="absolute inset-1 rotate-45 rounded-lg bg-emerald-900/10 dark:bg-gold-500/15 border border-gold-500/40 group-hover:bg-emerald-900 group-hover:border-gold-400 transition-colors"></div>
                                <span class="relative z-10 font-serif font-bold text-sm text-emerald-900 dark:text-gold-300 group-hover:text-gold-300 transition-colors">
                                    ${surah.number}
                                </span>
                            </div>

                            <div class="min-w-0">
                                <h3 class="font-semibold text-slate-900 dark:text-parchment-50 group-hover:text-emerald-800 dark:group-hover:text-gold-300 truncate transition-colors">
                                    ${surah.englishName}
                                </h3>
                                <p class="text-xs text-slate-500 dark:text-parchment-200/70 truncate">
                                    ${frTitle}
                                </p>
                                <div class="flex items-center gap-2 mt-1.5">
                                    <span class="text-[10px] font-medium px-2 py-0.5 rounded-md ${isMeccan ? 'bg-amber-500/15 text-amber-800 dark:text-amber-300' : 'bg-emerald-500/15 text-emerald-800 dark:text-emerald-300'}">
                                        ${revLabel}
                                    </span>
                                    <span class="text-[11px] text-slate-400 dark:text-parchment-200/50">
                                        ${surah.numberOfAyahs} versets
                                    </span>
                                </div>
                            </div>
                        </div>

                        <!-- Nom Calligraphique Arabe -->
                        <div class="text-right shrink-0 pl-2">
                            <span class="font-arabic text-2xl sm:text-[26px] text-emerald-900 dark:text-gold-300 group-hover:scale-105 inline-block transition-transform">
                                ${surah.name.replace('سُورَةُ ', '')}
                            </span>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function setRevelationFilter(filter) {
            state.currentFilter = filter;
            document.querySelectorAll('.filter-btn').forEach(btn => {
                if (btn.dataset.filter === filter) {
                    btn.className = 'filter-btn active px-3.5 py-2 rounded-xl text-xs font-semibold transition-all bg-emerald-900 text-gold-300 shadow-sm';
                } else {
                    btn.className = 'filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold transition-all bg-white dark:bg-parchment-800 text-slate-700 dark:text-parchment-200 hover:border-gold-500 border border-transparent';
                }
            });
            renderSurahsGrid();
        }

        // ==================== VERSET DU JOUR ====================
        async function loadVerseOfTheDay(forceRandom = false) {
            const today = new Date();
            const dayIndex = forceRandom 
                ? Math.floor(Math.random() * INSPIRING_VERSES.length)
                : (today.getDate() + today.getMonth()) % INSPIRING_VERSES.length;
            
            const chosen = INSPIRING_VERSES[dayIndex];

            try {
                const res = await fetch(`${API_BASE}/ayah/${chosen.surah}:${chosen.ayah}/editions/quran-uthmani,fr.hamidullah`);
                const json = await res.json();
                if (json.code === 200 && json.data.length >= 2) {
                    const ar = json.data[0];
                    const fr = json.data[1];
                    state.votdData = {
                        surahNumber: ar.surah.number,
                        surahName: ar.surah.englishName,
                        numberInSurah: ar.numberInSurah,
                        globalNumber: ar.number
                    };

                    document.getElementById('votdArabic').textContent = ar.text;
                    document.getElementById('votdFrench').textContent = `« ${fr.text} »`;
                    document.getElementById('votdReference').textContent = 
                        `Sourate ${ar.surah.englishName} (${ar.surah.number}:${ar.numberInSurah})`;
                    
                    document.getElementById('votdGoBtn').onclick = () => openSurah(ar.surah.number, ar.numberInSurah);
                }
            } catch (e) {
                console.warn("Verset du jour par défaut conservé", e);
            }
        }

        function playVotdAudio() {
            if (!state.votdData) return;
            state.audioPlaylist = [{
                number: state.votdData.globalNumber,
                numberInSurah: state.votdData.numberInSurah,
                surahName: state.votdData.surahName,
                surahNumber: state.votdData.surahNumber
            }];
            playAyahAtIndex(0);
        }

        // ==================== RECHERCHE GLOBALE (SOURATE, RÉFÉRENCE OU MOT-CLÉ) ====================
        function setupSearchListeners() {
            const input = document.getElementById('globalSearchInput');
            const clearBtn = document.getElementById('clearSearchBtn');
            let debounceTimer;

            input.addEventListener('input', (e) => {
                const val = e.target.value;
                state.searchQuery = val;
                clearBtn.classList.toggle('hidden', !val);

                // Revenir à l'accueil si on est dans le lecteur
                if (!document.getElementById('homeView').classList.contains('hidden') === false && val.trim().length > 0) {
                    navigateTo('home');
                }

                renderSurahsGrid();

                clearTimeout(debounceTimer);
                const trimmed = val.trim();

                // Vérifier si format Sourate:Verset (ex: 2:255)
                const refMatch = trimmed.match(/^(\d{1,3})[:\s/-](\d{1,3})$/);
                if (refMatch) {
                    const sNum = parseInt(refMatch[1]);
                    const aNum = parseInt(refMatch[2]);
                    if (sNum >= 1 && sNum <= 114) {
                        showDirectReferenceResult(sNum, aNum);
                        return;
                    }
                }

                // Recherche par mot-clé dans la traduction française si >= 3 caractères
                if (trimmed.length >= 3 && isNaN(trimmed)) {
                    debounceTimer = setTimeout(() => searchKeywordInQuran(trimmed), 450);
                } else {
                    document.getElementById('keywordSearchResults').classList.add('hidden');
                }
            });
        }

        function showDirectReferenceResult(surahNum, ayahNum) {
            const box = document.getElementById('keywordSearchResults');
            const list = document.getElementById('searchResultsList');
            const surah = state.surahs.find(s => s.number === surahNum);
            const name = surah ? surah.englishName : `Sourate ${surahNum}`;

            document.getElementById('searchResultsTitle').textContent = `Accès direct au verset ${surahNum}:${ayahNum}`;
            list.innerHTML = `
                <div onclick="openSurah(${surahNum}, ${ayahNum})" class="cursor-pointer p-4 rounded-xl bg-emerald-900/10 dark:bg-gold-500/15 hover:bg-emerald-900/20 border border-gold-500/40 flex items-center justify-between">
                    <div>
                        <p class="font-bold text-emerald-950 dark:text-gold-300">Aller à ${name} — Verset ${ayahNum}</p>
                        <p class="text-xs text-slate-600 dark:text-parchment-200/80">Cliquez pour ouvrir directement ce verset dans le lecteur</p>
                    </div>
                    <i class="ph-bold ph-arrow-right text-xl text-gold-500"></i>
                </div>
            `;
            box.classList.remove('hidden');
        }

        async function searchKeywordInQuran(keyword) {
            const box = document.getElementById('keywordSearchResults');
            const list = document.getElementById('searchResultsList');
            const title = document.getElementById('searchResultsTitle');

            box.classList.remove('hidden');
            title.textContent = `Recherche de « ${keyword} » dans le Coran...`;
            list.innerHTML = `<p class="text-xs text-slate-500 py-4 text-center">Recherche en cours...</p>`;

            try {
                const res = await fetch(`${API_BASE}/search/${encodeURIComponent(keyword)}/all/fr.hamidullah`);
                const json = await res.json();

                if (json.code === 200 && json.data && json.data.matches.length > 0) {
                    const matches = json.data.matches.slice(0, 20); // Limiter à 20 meilleurs résultats
                    title.textContent = `${json.data.count} verset(s) trouvé(s) pour « ${keyword} »`;

                    list.innerHTML = matches.map(m => `
                        <div onclick="openSurah(${m.surah.number}, ${m.numberInSurah})" 
                             class="cursor-pointer p-3.5 rounded-xl bg-parchment-50 dark:bg-parchment-800/80 hover:border-gold-500 border border-gold-500/20 transition-all">
                            <div class="flex items-center justify-between mb-1">
                                <span class="text-xs font-bold text-emerald-800 dark:text-gold-300">
                                    ${m.surah.englishName} (${m.surah.number}:${m.numberInSurah})
                                </span>
                                <span class="text-[11px] text-gold-600 dark:text-gold-400 font-medium">Ouvrir →</span>
                            </div>
                            <p class="text-sm text-slate-700 dark:text-parchment-100 leading-relaxed">${m.text}</p>
                        </div>
                    `).join('');
                } else {
                    title.textContent = `Aucun verset trouvé pour « ${keyword} »`;
                    list.innerHTML = `<p class="text-xs text-slate-500 py-3 text-center">Essayez un autre mot-clé en français (ex: miséricorde, patience, lumière, paradis).</p>`;
                }
            } catch (e) {
                title.textContent = `Aucun résultat pour « ${keyword} »`;
                list.innerHTML = `<p class="text-xs text-slate-500 py-3 text-center">Aucun verset correspondant trouvé.</p>`;
            }
        }

        function clearGlobalSearch() {
            const input = document.getElementById('globalSearchInput');
            input.value = '';
            state.searchQuery = '';
            document.getElementById('clearSearchBtn').classList.add('hidden');
            document.getElementById('keywordSearchResults').classList.add('hidden');
            renderSurahsGrid();
        }

        // ==================== NAVIGATION & LECTEUR DE SOURATE ====================
        function navigateTo(view) {
            if (view === 'home') {
                document.getElementById('homeView').classList.remove('hidden');
                document.getElementById('readerView').classList.add('hidden');
                renderLastReadCard();
                window.scrollTo({ top: 0, behavior: 'smooth' });
            } else {
                document.getElementById('homeView').classList.add('hidden');
                document.getElementById('readerView').classList.remove('hidden');
            }
        }

        async function openSurah(surahNumber, targetAyah = null) {
            state.currentSurahNumber = surahNumber;
            navigateTo('reader');
            window.scrollTo({ top: 0, behavior: 'smooth' });

            // Mettre à jour le sélecteur et les boutons précédent/suivant
            document.getElementById('readerSurahSelect').value = surahNumber;
            const disablePrev = surahNumber <= 1;
            const disableNext = surahNumber >= 114;
            document.getElementById('prevSurahBtn').disabled = disablePrev;
            document.getElementById('bottomPrevSurah').disabled = disablePrev;
            document.getElementById('nextSurahBtn').disabled = disableNext;
            document.getElementById('bottomNextSurah').disabled = disableNext;

            // Afficher le loader
            document.getElementById('versesLoader').classList.remove('hidden');
            document.getElementById('versesContainer').innerHTML = '';
            document.getElementById('mushafContinuousText').innerHTML = '';

            try {
                // Récupérer simultanément : Texte Uthmani, Traduction Hamidullah, et Translittération
                const res = await fetch(`${API_BASE}/surah/${surahNumber}/editions/quran-uthmani,fr.hamidullah,en.transliteration`);
                const json = await res.json();

                if (json.code === 200 && json.data.length >= 3) {
                    const arabicEdition = json.data[0];
                    const frenchEdition = json.data[1];
                    const translitEdition = json.data[2];

                    state.currentSurahData = {
                        arabic: arabicEdition,
                        french: frenchEdition,
                        translit: translitEdition
                    };

                    // Sauvegarder la dernière lecture
                    saveLastRead(surahNumber, arabicEdition.englishName, targetAyah || 1);

                    // Mettre à jour l'en-tête calligraphique
                    const isMeccan = arabicEdition.revelationType === 'Meccan';
                    document.getElementById('bannerRevelation').textContent = isMeccan ? 'Mecquoise' : 'Médinoise';
                    document.getElementById('bannerAyahCount').textContent = `${arabicEdition.numberOfAyahs} Versets`;
                    document.getElementById('bannerNumber').textContent = `Sourate ${surahNumber}`;
                    document.getElementById('bannerArabicName').textContent = arabicEdition.name;
                    document.getElementById('bannerFrenchName').textContent = 
                        `${arabicEdition.englishName} — ${FRENCH_SURAH_NAMES[surahNumber] || arabicEdition.englishNameTranslation}`;

                    // Afficher ou masquer le Bismillah (masqué pour Sourate 1 car inclus, et Sourate 9)
                    const bismillahBox = document.getElementById('bismillahContainer');
                    bismillahBox.classList.toggle('hidden', surahNumber === 1 || surahNumber === 9);

                    // Préparer la playlist audio de la sourate
                    state.audioPlaylist = arabicEdition.ayahs.map(a => ({
                        number: a.number,
                        numberInSurah: a.numberInSurah,
                        surahName: arabicEdition.englishName,
                        surahNumber: surahNumber
                    }));

                    document.getElementById('versesLoader').classList.add('hidden');
                    renderSurahContent();

                    // Défiler vers un verset spécifique si demandé
                    if (targetAyah) {
                        setTimeout(() => scrollToAyah(targetAyah), 200);
                    }
                }
            } catch (error) {
                console.error("Erreur chargement sourate:", error);
                document.getElementById('versesLoader').innerHTML = `
                    <p class="text-red-600 dark:text-red-400 font-medium">Erreur lors du chargement de la sourate. Veuillez réessayer.</p>
                `;
            }
        }

        function changeSurah(delta) {
            const next = state.currentSurahNumber + delta;
            if (next >= 1 && next <= 114) {
                openSurah(next);
            }
        }

        function renderSurahContent() {
            if (!state.currentSurahData) return;
            const { arabic, french, translit } = state.currentSurahData;
            const surahNum = state.currentSurahNumber;

            // 1. Rendu Mode Parallèle (Verset par verset)
            const container = document.getElementById('versesContainer');
            container.innerHTML = arabic.ayahs.map((ayah, index) => {
                // Nettoyer la Bismillah au début du 1er verset pour les sourates != 1 et != 9
                let cleanArabic = ayah.text;
                if (surahNum !== 1 && surahNum !== 9 && ayah.numberInSurah === 1) {
                    cleanArabic = cleanArabic.replace('بِسْمِ ٱللَّهِ ٱلرَّحْمَٰنِ ٱلرَّحِيمِ ', '').replace('بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ ', '');
                }

                const frText = french.ayahs[index]?.text || '';
                const trText = translit.ayahs[index]?.text || '';
                const isBookmarked = checkIsBookmarked(surahNum, ayah.numberInSurah);
                const isCurrentlyPlaying = state.isPlaying && 
                    state.audioPlaylist[state.currentAudioIndex]?.number === ayah.number;

                return `
                    <article id="ayah-card-${ayah.numberInSurah}" 
                             class="rounded-2xl bg-white/95 dark:bg-parchment-900/95 p-5 sm:p-6 border transition-all duration-300 ${isCurrentlyPlaying ? 'border-gold-500 bg-gold-500/10 dark:bg-gold-500/10 active-ayah' : 'border-gold-500/20 hover:border-gold-500/45'} shadow-sm">
                        
                        <!-- Barre d'actions du verset -->
                        <div class="flex items-center justify-between gap-2 pb-3 mb-4 border-b border-gold-500/15">
                            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-lg bg-emerald-900/10 dark:bg-gold-500/15 text-emerald-900 dark:text-gold-300 text-xs font-bold">
                                ${surahNum}:${ayah.numberInSurah}
                            </span>

                            <div class="flex items-center gap-1.5">
                                <!-- Bouton Écouter ce verset -->
                                <button onclick="playSingleAyah(${index})" 
                                        class="p-2 rounded-lg hover:bg-emerald-900/10 dark:hover:bg-white/10 text-emerald-800 dark:text-gold-300 transition-colors" 
                                        title="Écouter ce verset">
                                    <i class="ph-fill ${isCurrentlyPlaying ? 'ph-speaker-high text-gold-500' : 'ph-play'} text-lg"></i>
                                </button>

                                <!-- Bouton Favori -->
                                <button onclick="toggleBookmark(${surahNum}, ${ayah.numberInSurah})" 
                                        class="p-2 rounded-lg hover:bg-emerald-900/10 dark:hover:bg-white/10 transition-colors ${isBookmarked ? 'text-gold-500' : 'text-slate-400 dark:text-parchment-200/60'}" 
                                        title="Ajouter aux favoris">
                                    <i class="${isBookmarked ? 'ph-fill' : 'ph'} ph-bookmark-simple text-lg"></i>
                                </button>

                                <!-- Bouton Copier / Partager -->
                                <button onclick="copyAyahText(${index})" 
                                        class="p-2 rounded-lg hover:bg-emerald-900/10 dark:hover:bg-white/10 text-slate-500 dark:text-parchment-200/70 hover:text-emerald-800 dark:hover:text-gold-300 transition-colors" 
                                        title="Copier le verset">
                                    <i class="ph ph-copy text-lg"></i>
                                </button>
                            </div>
                        </div>

                        <!-- Texte Arabe -->
                        <p dir="rtl" 
                           style="font-size: ${state.arabicFontSize}px;" 
                           class="font-arabic text-right quran-text text-slate-900 dark:text-parchment-50 mb-4">
                            ${cleanArabic}
                            <span class="inline-flex items-center justify-center text-gold-600 dark:text-gold-400 mx-1.5 text-[0.75em] select-none">
                                ﴿${toArabicDigits(ayah.numberInSurah)}﴾
                            </span>
                        </p>

                        <!-- Translittération Phonétique (si activée) -->
                        <p style="font-size: ${Math.max(13, state.frenchFontSize - 1)}px;" 
                           class="${state.showTransliteration ? 'block' : 'hidden'} text-gold-700 dark:text-gold-300/90 italic mb-3 leading-relaxed">
                            ${trText}
                        </p>

                        <!-- Traduction Française -->
                        <p style="font-size: ${state.frenchFontSize}px;" 
                           class="text-slate-700 dark:text-parchment-200 leading-relaxed">
                            ${frText}
                        </p>
                    </article>
                `;
            }).join('');

            // 2. Rendu Mode Mushaf (Page continue arabe uniquement)
            const mushafEl = document.getElementById('mushafContinuousText');
            mushafEl.style.fontSize = `${state.arabicFontSize}px`;
            mushafEl.innerHTML = arabic.ayahs.map((ayah, index) => {
                let cleanArabic = ayah.text;
                if (surahNum !== 1 && surahNum !== 9 && ayah.numberInSurah === 1) {
                    cleanArabic = cleanArabic.replace('بِسْمِ ٱللَّهِ ٱلرَّحْمَٰنِ ٱلرَّحِيمِ ', '').replace('بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ ', '');
                }
                const isCurrentlyPlaying = state.isPlaying && 
                    state.audioPlaylist[state.currentAudioIndex]?.number === ayah.number;

                return `
                    <span id="mushaf-ayah-${ayah.numberInSurah}" 
                          onclick="playSingleAyah(${index})"
                          class="cursor-pointer rounded-lg px-1 transition-colors hover:bg-gold-500/15 ${isCurrentlyPlaying ? 'bg-gold-500/25 text-emerald-950 dark:text-gold-200' : ''}">
                        ${cleanArabic}
                        <span class="text-gold-600 dark:text-gold-400 mx-1 text-[0.78em]">﴿${toArabicDigits(ayah.numberInSurah)}﴾</span>
                    </span>
                `;
            }).join(' ');
        }

        function toArabicDigits(num) {
            const arabicDigits = ['٠', '١', '٢', '٣', '٤', '٥', '٦', '٧', '٨', '٩'];
            return num.toString().split('').map(d => arabicDigits[parseInt(d)] || d).join('');
        }

        function scrollToAyah(ayahNumber) {
            const targetId = state.readingMode === 'mushaf' ? `mushaf-ayah-${ayahNumber}` : `ayah-card-${ayahNumber}`;
            const el = document.getElementById(targetId);
            if (el) {
                el.scrollIntoView({ behavior: 'smooth', block: 'center' });
            }
        }

        // ==================== OUTILS DE LECTURE ====================
        function setReadingMode(mode) {
            state.readingMode = mode;
            const parallelBtn = document.getElementById('modeParallelBtn');
            const mushafBtn = document.getElementById('modeMushafBtn');
            const versesContainer = document.getElementById('versesContainer');
            const mushafContainer = document.getElementById('mushafPageContainer');

            if (mode === 'parallel') {
                parallelBtn.className = 'px-3 py-1.5 rounded-lg text-xs font-semibold transition-all bg-emerald-900 text-gold-300 shadow-sm';
                mushafBtn.className = 'px-3 py-1.5 rounded-lg text-xs font-semibold transition-all text-slate-600 dark:text-parchment-200';
                versesContainer.classList.remove('hidden');
                mushafContainer.classList.add('hidden');
            } else {
                mushafBtn.className = 'px-3 py-1.5 rounded-lg text-xs font-semibold transition-all bg-emerald-900 text-gold-300 shadow-sm';
                parallelBtn.className = 'px-3 py-1.5 rounded-lg text-xs font-semibold transition-all text-slate-600 dark:text-parchment-200';
                versesContainer.classList.add('hidden');
                mushafContainer.classList.remove('hidden');
            }
        }

        function toggleTransliteration() {
            state.showTransliteration = !state.showTransliteration;
            document.getElementById('translitStatus').textContent = state.showTransliteration ? 'ON' : 'OFF';
            if (state.readingMode === 'mushaf' && state.showTransliteration) {
                setReadingMode('parallel');
            }
            renderSurahContent();
        }

        function adjustFontSize(lang, delta) {
            if (lang === 'arabic') {
                state.arabicFontSize = Math.min(54, Math.max(22, state.arabicFontSize + delta));
                localStorage.setItem('quran_arabic_size', state.arabicFontSize);
                document.getElementById('arabicSizeLabel').textContent = state.arabicFontSize;
            } else {
                state.frenchFontSize = Math.min(26, Math.max(13, state.frenchFontSize + delta));
                localStorage.setItem('quran_french_size', state.frenchFontSize);
                document.getElementById('frenchSizeLabel').textContent = state.frenchFontSize;
            }
            renderSurahContent();
        }

        function syncSettingsUI() {
            document.getElementById('arabicSizeLabel').textContent = state.arabicFontSize;
            document.getElementById('frenchSizeLabel').textContent = state.frenchFontSize;
            document.getElementById('reciterSelect').value = state.reciter;
        }

        function copyAyahText(index) {
            if (!state.currentSurahData) return;
            const ar = state.currentSurahData.arabic.ayahs[index];
            const fr = state.currentSurahData.french.ayahs[index];
            const surahName = state.currentSurahData.arabic.englishName;

            const textToCopy = `${ar.text}\n« ${fr.text} »\n— Coran, Sourate ${surahName} (${state.currentSurahNumber}:${ar.numberInSurah})`;

            // Méthode compatible iframe (document.execCommand)
            const tempTextArea = document.createElement('textarea');
            tempTextArea.value = textToCopy;
            document.body.appendChild(tempTextArea);
            tempTextArea.select();
            try {
                document.execCommand('copy');
                showToast('Verset copié dans le presse-papiers');
            } catch (err) {
                showToast('Impossible de copier le texte');
            }
            document.body.removeChild(tempTextArea);
        }

        // ==================== LECTEUR AUDIO INTÉGRÉ ====================
        function setupAudioListeners() {
            const audio = document.getElementById('quranAudio');

            audio.addEventListener('timeupdate', () => {
                if (audio.duration) {
                    const pct = (audio.currentTime / audio.duration) * 100;
                    document.getElementById('audioProgressBar').style.width = `${pct}%`;
                }
            });

            audio.addEventListener('ended', () => {
                if (state.autoContinue && state.currentAudioIndex + 1 < state.audioPlaylist.length) {
                    playAyahAtIndex(state.currentAudioIndex + 1);
                } else {
                    state.isPlaying = false;
                    updateAudioUI();
                    renderSurahContent();
                }
            });

            audio.addEventListener('error', () => {
                showToast("Erreur de chargement audio pour ce récitateur.");
                state.isPlaying = false;
                updateAudioUI();
            });
        }

        function playFullSurah() {
            if (state.audioPlaylist.length === 0) return;
            state.autoContinue = true;
            document.getElementById('autoContinueLabel').textContent = 'ON';
            playAyahAtIndex(0);
        }

        function playSingleAyah(index) {
            playAyahAtIndex(index);
        }

        function playAyahAtIndex(index) {
            if (index < 0 || index >= state.audioPlaylist.length) return;
            state.currentAudioIndex = index;
            const item = state.audioPlaylist[index];
            const audio = document.getElementById('quranAudio');

            // URL CDN officiel Islamic Network (bitrate 128kbps)
            const audioUrl = `https://cdn.islamic.network/quran/audio/128/${state.reciter}/${item.number}.mp3`;
            audio.src = audioUrl;
            audio.play().then(() => {
                state.isPlaying = true;
                updateAudioUI();
                renderSurahContent();
                scrollToAyah(item.numberInSurah);
                saveLastRead(item.surahNumber, item.surahName, item.numberInSurah);
            }).catch(err => {
                console.error("Lecture bloquée:", err);
                showToast("Cliquez sur Lecture pour démarrer l'audio");
            });

            // Afficher la barre audio flottante
            document.getElementById('audioPlayerBar').classList.remove('translate-y-full');
        }

        function togglePlayPause() {
            const audio = document.getElementById('quranAudio');
            if (!audio.src) return;

            if (state.isPlaying) {
                audio.pause();
                state.isPlaying = false;
            } else {
                audio.play();
                state.isPlaying = true;
            }
            updateAudioUI();
            renderSurahContent();
        }

        function playNextAyah() {
            if (state.currentAudioIndex + 1 < state.audioPlaylist.length) {
                playAyahAtIndex(state.currentAudioIndex + 1);
            }
        }

        function playPreviousAyah() {
            if (state.currentAudioIndex - 1 >= 0) {
                playAyahAtIndex(state.currentAudioIndex - 1);
            }
        }

        function toggleAutoContinue() {
            state.autoContinue = !state.autoContinue;
            document.getElementById('autoContinueLabel').textContent = state.autoContinue ? 'ON' : 'OFF';
        }

        function changeReciter(newReciter) {
            state.reciter = newReciter;
            localStorage.setItem('quran_reciter', newReciter);
            document.getElementById('audioReciterName').textContent = RECITERS[newReciter] || newReciter;

            // Si un verset est en cours de lecture, relancer avec le nouveau récitateur
            if (state.isPlaying && state.currentAudioIndex >= 0) {
                playAyahAtIndex(state.currentAudioIndex);
            }
            showToast(`Récitateur : ${RECITERS[newReciter]}`);
        }

        function stopAndHideAudio() {
            const audio = document.getElementById('quranAudio');
            audio.pause();
            audio.currentTime = 0;
            state.isPlaying = false;
            state.currentAudioIndex = -1;
            document.getElementById('audioPlayerBar').classList.add('translate-y-full');
            renderSurahContent();
        }

        function updateAudioUI() {
            const item = state.audioPlaylist[state.currentAudioIndex];
            if (item) {
                document.getElementById('audioTrackTitle').textContent = `${item.surahName} — Verset ${item.numberInSurah}`;
                document.getElementById('audioReciterName').textContent = RECITERS[state.reciter] || state.reciter;
            }

            const icon = document.getElementById('mainPlayPauseIcon');
            const wave = document.getElementById('audioWaveIcon');
            if (state.isPlaying) {
                icon.className = 'ph-fill ph-pause text-xl';
                wave.classList.add('animate-pulse');
            } else {
                icon.className = 'ph-fill ph-play text-xl ml-0.5';
                wave.classList.remove('animate-pulse');
            }
        }

        // ==================== MARQUE-PAGES & DERNIÈRE LECTURE (LOCALSTORAGE) ====================
        function saveLastRead(surahNumber, surahName, ayahNumber) {
            const data = {
                surahNumber,
                surahName,
                ayahNumber,
                timestamp: new Date().toLocaleDateString('fr-FR', { day: 'numeric', month: 'short' })
            };
            state.lastRead = data;
            localStorage.setItem('quran_last_read', JSON.stringify(data));
        }

        function renderLastReadCard() {
            const container = document.getElementById('lastReadContent');
            if (!state.lastRead) return;

            const { surahNumber, surahName, ayahNumber, timestamp } = state.lastRead;
            container.innerHTML = `
                <button onclick="openSurah(${surahNumber}, ${ayahNumber})" class="w-full flex items-center justify-between p-3 rounded-xl bg-white/10 hover:bg-white/15 border border-gold-400/30 transition-all group">
                    <div class="text-left">
                        <p class="font-semibold text-white text-sm">${surahNumber}. ${surahName} — Verset ${ayahNumber}</p>
                        <p class="text-xs text-emerald-200">Reprendre la lecture (${timestamp})</p>
                    </div>
                    <span class="w-8 h-8 rounded-lg bg-gold-500 text-emerald-950 flex items-center justify-center group-hover:translate-x-1 transition-transform">
                        <i class="ph-bold ph-arrow-right"></i>
                    </span>
                </button>
            `;
        }

        function checkIsBookmarked(surahNumber, ayahNumber) {
            return state.bookmarks.some(b => b.surahNumber === surahNumber && b.ayahNumber === ayahNumber);
        }

        function toggleBookmark(surahNumber, ayahNumber) {
            const existingIndex = state.bookmarks.findIndex(
                b => b.surahNumber === surahNumber && b.ayahNumber === ayahNumber
            );

            if (existingIndex >= 0) {
                state.bookmarks.splice(existingIndex, 1);
                showToast('Verset retiré des favoris');
            } else {
                const surah = state.surahs.find(s => s.number === surahNumber);
                const frText = state.currentSurahData?.french?.ayahs[ayahNumber - 1]?.text || '';
                state.bookmarks.unshift({
                    surahNumber,
                    surahName: surah ? surah.englishName : `Sourate ${surahNumber}`,
                    ayahNumber,
                    preview: frText.substring(0, 110) + (frText.length > 110 ? '...' : '')
                });
                showToast('Verset ajouté aux favoris');
            }

            localStorage.setItem('quran_bookmarks', JSON.stringify(state.bookmarks));
            updateBookmarkBadge();
            renderSurahContent();
            renderBookmarksList();
        }

        function updateBookmarkBadge() {
            const badge = document.getElementById('bookmarkBadge');
            const count = state.bookmarks.length;
            badge.textContent = count;
            badge.classList.toggle('hidden', count === 0);
        }

        function toggleBookmarksModal() {
            const modal = document.getElementById('bookmarksModal');
            modal.classList.toggle('hidden');
            if (!modal.classList.contains('hidden')) {
                renderBookmarksList();
            }
        }

        function renderBookmarksList() {
            const list = document.getElementById('bookmarksList');
            if (state.bookmarks.length === 0) {
                list.innerHTML = `
                    <div class="text-center py-10 space-y-2">
                        <i class="ph ph-bookmark-simple text-4xl text-gold-500/60"></i>
                        <p class="text-sm font-medium text-slate-600 dark:text-parchment-200">Aucun verset sauvegardé</p>
                        <p class="text-xs text-slate-400">Cliquez sur l'icône marque-page d'un verset pendant votre lecture pour le retrouver ici.</p>
                    </div>
                `;
                return;
            }

            list.innerHTML = state.bookmarks.map(b => `
                <div class="p-3.5 rounded-xl bg-white dark:bg-parchment-800 border border-gold-500/25 flex items-start justify-between gap-3">
                    <div onclick="toggleBookmarksModal(); openSurah(${b.surahNumber}, ${b.ayahNumber})" class="cursor-pointer flex-1">
                        <span class="text-xs font-bold text-emerald-800 dark:text-gold-300">
                            ${b.surahName} (${b.surahNumber}:${b.ayahNumber})
                        </span>
                        <p class="text-xs text-slate-600 dark:text-parchment-200/80 mt-1 leading-relaxed">
                            ${b.preview || 'Cliquez pour lire ce verset'}
                        </p>
                    </div>
                    <button onclick="toggleBookmark(${b.surahNumber}, ${b.ayahNumber})" class="p-1.5 text-slate-400 hover:text-red-500 transition-colors" title="Supprimer">
                        <i class="ph ph-trash text-lg"></i>
                    </button>
                </div>
            `).join('');
        }

        // ==================== NOTIFICATION TOAST ====================
        let toastTimeout;
        function showToast(message) {
            const toast = document.getElementById('toastNotification');
            document.getElementById('toastMessage').textContent = message;
            toast.classList.remove('translate-x-full', 'opacity-0');
            
            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.add('translate-x-full', 'opacity-0');
            }, 2600);
        }
    </script>
</body>
</html>
