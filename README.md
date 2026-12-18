[polio_dev_portfolio.html](https://github.com/user-attachments/files/36528171/polio_dev_portfolio.html)

<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!-- ==========================================
         EDIT YOUR PAGE TITLE HERE
    =========================================== -->
    <title>POLIO.DEV | Class 9 Student Portfolio</title>

    <!-- Google Fonts: Poppins (Headings) & Inter (Body) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Poppins:wght@600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Tailwind Configuration for Dark Mode, Custom Fonts & Electric Blue Accent -->
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        heading: ['Poppins', 'sans-serif'],
                    },
                    colors: {
                        electric: {
                            50: '#eff6ff',
                            100: '#dbeafe',
                            400: '#60a5fa',
                            500: '#3b82f6', // Electric Blue Primary
                            600: '#2563eb',
                            700: '#1d4ed8',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Subtle floating animation for the hero avatar card */
        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }
        .animate-float {
            animation: float 4s ease-in-out infinite;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 dark:bg-slate-950 dark:text-slate-100 transition-colors duration-300 font-sans antialiased">

    <!-- ==========================================
         1. STICKY NAVIGATION BAR
    =========================================== -->
    <header class="sticky top-0 z-50 backdrop-blur-md bg-white/80 dark:bg-slate-950/80 border-b border-slate-200 dark:border-slate-800">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <!-- EDIT YOUR LOGO / NAME HERE -->
            <a href="#home" class="font-heading font-bold text-xl tracking-tight text-slate-900 dark:text-white flex items-center gap-2">
                <span class="w-8 h-8 rounded-lg bg-electric-600 text-white flex items-center justify-center text-sm font-extrabold">PD</span>
                <span>POLIO<span class="text-electric-600">.DEV</span></span>
            </a>

            <!-- Desktop Navigation Links -->
            <nav class="hidden md:flex items-center gap-8 text-sm font-medium">
                <a href="#home" class="hover:text-electric-600 dark:hover:text-electric-400 transition-colors">Home</a>
                <a href="#about" class="hover:text-electric-600 dark:hover:text-electric-400 transition-colors">About</a>
                <a href="#skills" class="hover:text-electric-600 dark:hover:text-electric-400 transition-colors">Skills</a>
                <a href="#projects" class="hover:text-electric-600 dark:hover:text-electric-400 transition-colors">Projects</a>
                <a href="#contact" class="hover:text-electric-600 dark:hover:text-electric-400 transition-colors">Contact</a>
            </nav>

            <!-- Right Controls: Dark/Light Toggle & Mobile Menu Button -->
            <div class="flex items-center gap-3">
                <button id="themeToggle" aria-label="Toggle Dark Mode" class="p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-700 dark:text-yellow-400 transition-all">
                    <!-- Sun Icon (shown in dark mode) -->
                    <svg id="sunIcon" class="w-5 h-5 hidden" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"></path>
                    </svg>
                    <!-- Moon Icon (shown in light mode) -->
                    <svg id="moonIcon" class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"></path>
                    </svg>
                </button>

                <button id="mobileMenuBtn" aria-label="Open Menu" class="md:hidden p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                    </svg>
                </button>
            </div>
        </div>

        <!-- Mobile Navigation Menu -->
        <div id="mobileMenu" class="hidden md:hidden border-t border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-950 px-4 py-3 space-y-2">
            <a href="#home" class="mobile-link block py-2 px-3 rounded-lg hover:bg-slate-100 dark:hover:bg-slate-900 font-medium">Home</a>
            <a href="#about" class="mobile-link block py-2 px-3 rounded-lg hover:bg-slate-100 dark:hover:bg-slate-900 font-medium">About</a>
            <a href="#skills" class="mobile-link block py-2 px-3 rounded-lg hover:bg-slate-100 dark:hover:bg-slate-900 font-medium">Skills</a>
            <a href="#projects" class="mobile-link block py-2 px-3 rounded-lg hover:bg-slate-100 dark:hover:bg-slate-900 font-medium">Projects</a>
            <a href="#contact" class="mobile-link block py-2 px-3 rounded-lg hover:bg-slate-100 dark:hover:bg-slate-900 font-medium">Contact</a>
        </div>
    </header>

    <main>
        <!-- ==========================================
             2. HERO SECTION
        =========================================== -->
        <section id="home" class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-16 md:py-24 flex flex-col-reverse md:flex-row items-center gap-12">
            <!-- Left Text Column -->
            <div class="flex-1 text-center md:text-left">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-electric-50 dark:bg-electric-600/15 text-electric-600 dark:text-electric-400 text-xs font-semibold uppercase tracking-wider mb-6 border border-electric-100 dark:border-electric-500/20">
                    <span class="w-2 h-2 rounded-full bg-electric-500 animate-pulse"></span>
                    Class 9 Student &amp; Tech Explorer
                </div>
                
                <!-- EDIT YOUR HEADLINE HERE -->
                <h1 class="font-heading text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-slate-900 dark:text-white leading-tight mb-5">
                    Welcome to <span class="text-electric-600 dark:text-electric-400">POLIO.DEV</span>.<br>
                    Building cool things with code.
                </h1>

                <!-- EDIT YOUR 1-SENTENCE INTRO HERE -->
                <p class="text-base sm:text-lg text-slate-600 dark:text-slate-400 max-w-xl mx-auto md:mx-0 mb-8 leading-relaxed">
                    I'm a Class 9 student passionate about coding, science, and design—turning curious ideas into real projects while learning every day.
                </p>

                <div class="flex flex-col sm:flex-row items-center justify-center md:justify-start gap-4">
                    <a href="#projects" class="w-full sm:w-auto px-7 py-3.5 rounded-xl bg-electric-600 hover:bg-electric-700 text-white font-semibold shadow-lg shadow-electric-600/25 hover:-translate-y-0.5 transition-all text-center">
                        View My Projects
                    </a>
                    <a href="#contact" class="w-full sm:w-auto px-7 py-3.5 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 hover:border-electric-500 dark:hover:border-electric-500 text-slate-800 dark:text-slate-200 font-semibold transition-all text-center">
                        Say Hello 👋
                    </a>
                </div>
            </div>

            <!-- Right Profile Avatar Card -->
            <div class="flex-shrink-0 animate-float">
                <div class="relative w-64 sm:w-72 p-6 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-2xl shadow-electric-500/10">
                    <!-- Placeholder Avatar (Replace src with your own photo URL anytime) -->
                    <div class="w-full aspect-square rounded-2xl bg-gradient-to-br from-electric-500 to-indigo-600 flex items-center justify-center overflow-hidden mb-4">
                        <img 
                            src="https://placehold.co/400x400/2563eb/ffffff?text=Your+Photo" 
                            alt="Student Profile Avatar"
                            onerror="this.style.display='none'"
                            class="w-full h-full object-cover"
                        >
                    </div>
                    <div class="flex items-center justify-between">
                        <div>
                            <h3 class="font-heading font-bold text-slate-900 dark:text-white text-lg">POLIO.DEV</h3>
                            <p class="text-xs text-slate-500 dark:text-slate-400">Class 9 Student • Aspiring Developer</p>
                        </div>
                        <span class="px-2.5 py-1 rounded-lg bg-emerald-100 dark:bg-emerald-500/20 text-emerald-700 dark:text-emerald-300 text-xs font-semibold">
                            Open to Learn
                        </span>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==========================================
             3. ABOUT ME SECTION
        =========================================== -->
        <section id="about" class="py-16 md:py-24 bg-white dark:bg-slate-900/50 border-y border-slate-200 dark:border-slate-800">
            <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
                <h2 class="font-heading text-3xl sm:text-4xl font-bold text-slate-900 dark:text-white mb-6">
                    About <span class="text-electric-600 dark:text-electric-400">Me</span>
                </h2>
                
                <!-- EDIT YOUR ABOUT PARAGRAPH HERE -->
                <p class="text-base sm:text-lg text-slate-600 dark:text-slate-300 leading-relaxed mb-10">
                    I’m someone who loves a good mix of creativity, logic, and downtime. 
                    When I’m not deep into coding and building cool projects, 
                    you can usually find me keeping a beat and playing the drums—it’s my favorite way to unwind and stay energized. 
                    And when it’s time to really kick back, nothing beats watching movies and getting lost in a great story.
                                             
                    <strong class="text-slate-900 dark:text-white">responsive web design</strong> and 
                    <strong class="text-slate-900 dark:text-white">JavaScript basics</strong> so I can create more interactive apps!
                </p>

                <!-- Quick Stats Cards -->
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 text-left">
                    <div class="p-5 rounded-2xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
                        <div class="text-2xl mb-2">🎓</div>
                        <h3 class="font-heading font-bold text-slate-900 dark:text-white">Class 9 Student</h3>
                        <p class="text-sm text-slate-500 dark:text-slate-400">Balancing academics with tech curiosity.</p>
                    </div>
                    <div class="p-5 rounded-2xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
                        <div class="text-2xl mb-2">🔬</div>
                        <h3 class="font-heading font-bold text-slate-900 dark:text-white">Science &amp; Code</h3>
                        <p class="text-sm text-slate-500 dark:text-slate-400">Favorite subjects: Physics, Math &amp; CS.</p>
                    </div>
                    <div class="p-5 rounded-2xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
                        <div class="text-2xl mb-2">🚀</div>
                        <h3 class="font-heading font-bold text-slate-900 dark:text-white">Currently Learning</h3>
                        <p class="text-sm text-slate-500 dark:text-slate-400">JavaScript DOM &amp; Python projects.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==========================================
             4. SKILLS & TOOLS SECTION
        =========================================== -->
        <section id="skills" class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-16 md:py-24">
            <div class="text-center mb-12">
                <h2 class="font-heading text-3xl sm:text-4xl font-bold text-slate-900 dark:text-white mb-3">
                    Skills &amp; <span class="text-electric-600 dark:text-electric-400">Tools</span>
                </h2>
                <p class="text-slate-600 dark:text-slate-400">The technologies and soft skills I've been practicing.</p>
            </div>

            <!-- EDIT SKILL PERCENTAGES & DESCRIPTIONS BELOW -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
                <!-- HTML -->
                <div class="p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 hover:border-electric-500 hover:-translate-y-1 transition-all shadow-sm">
                    <div class="flex justify-between items-center mb-3">
                        <span class="font-heading font-bold text-slate-900 dark:text-white">HTML</span>
                        <span class="text-xs font-semibold text-electric-600 dark:text-electric-400">85%</span>
                    </div>
                    <div class="w-full h-2 bg-slate-100 dark:bg-slate-800 rounded-full overflow-hidden">
                        <div class="h-full bg-electric-600 rounded-full" style="width: 85%"></div>
                    </div>
                    <p class="text-xs text-slate-500 dark:text-slate-400 mt-3">Page structure &amp; semantic tags</p>
                </div>

                <!-- CSS -->
                <div class="p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 hover:border-electric-500 hover:-translate-y-1 transition-all shadow-sm">
                    <div class="flex justify-between items-center mb-3">
                        <span class="font-heading font-bold text-slate-900 dark:text-white">CSS</span>
                        <span class="text-xs font-semibold text-electric-600 dark:text-electric-400">75%</span>
                    </div>
                    <div class="w-full h-2 bg-slate-100 dark:bg-slate-800 rounded-full overflow-hidden">
                        <div class="h-full bg-electric-600 rounded-full" style="width: 75%"></div>
                    </div>
                    <p class="text-xs text-slate-500 dark:text-slate-400 mt-3">Layouts, Flexbox &amp; responsive design</p>
                </div>

                <!-- JavaScript -->
                <div class="p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 hover:border-electric-500 hover:-translate-y-1 transition-all shadow-sm">
                    <div class="flex justify-between items-center mb-3">
                        <span class="font-heading font-bold text-slate-900 dark:text-white">JavaScript</span>
                        <span class="text-xs font-semibold text-electric-600 dark:text-electric-400">55%</span>
                    </div>
                    <div class="w-full h-2 bg-slate-100 dark:bg-slate-800 rounded-full overflow-hidden">
                        <div class="h-full bg-electric-600 rounded-full" style="width: 55%"></div>
                    </div>
                    <p class="text-xs text-slate-500 dark:text-slate-400 mt-3">Interactivity &amp; basic logic</p>
                </div>

                <!-- Python -->
                <div class="p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 hover:border-electric-500 hover:-translate-y-1 transition-all shadow-sm">
                    <div class="flex justify-between items-center mb-3">
                        <span class="font-heading font-bold text-slate-900 dark:text-white">Python</span>
                        <span class="text-xs font-semibold text-electric-600 dark:text-electric-400">70%</span>
                    </div>
                    <div class="w-full h-2 bg-slate-100 dark:bg-slate-800 rounded-full overflow-hidden">
                        <div class="h-full bg-electric-600 rounded-full" style="width: 70%"></div>
                    </div>
                    <p class="text-xs text-slate-500 dark:text-slate-400 mt-3">Loops, functions &amp; mini-games</p>
                </div>

                <!-- Scratch -->
                <div class="p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 hover:border-electric-500 hover:-translate-y-1 transition-all shadow-sm">
                    <div class="flex justify-between items-center mb-3">
                        <span class="font-heading font-bold text-slate-900 dark:text-white">Scratch</span>
                        <span class="text-xs font-semibold text-electric-600 dark:text-electric-400">90%</span>
                    </div>
                    <div class="w-full h-2 bg-slate-100 dark:bg-slate-800 rounded-full overflow-hidden">
                        <div class="h-full bg-electric-600 rounded-full" style="width: 90%"></div>
                    </div>
                    <p class="text-xs text-slate-500 dark:text-slate-400 mt-3">Visual coding &amp; animations</p>
                </div>

                <!-- Canva -->
                <div class="p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 hover:border-electric-500 hover:-translate-y-1 transition-all shadow-sm">
                    <div class="flex justify-between items-center mb-3">
                        <span class="font-heading font-bold text-slate-900 dark:text-white">Canva</span>
                        <span class="text-xs font-semibold text-electric-600 dark:text-electric-400">85%</span>
                    </div>
                    <div class="w-full h-2 bg-slate-100 dark:bg-slate-800 rounded-full overflow-hidden">
                        <div class="h-full bg-electric-600 rounded-full" style="width: 85%"></div>
                    </div>
                    <p class="text-xs text-slate-500 dark:text-slate-400 mt-3">Posters, slides &amp; graphics</p>
                </div>

                <!-- Public Speaking -->
                <div class="p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 hover:border-electric-500 hover:-translate-y-1 transition-all shadow-sm sm:col-span-2">
                    <div class="flex justify-between items-center mb-3">
                        <span class="font-heading font-bold text-slate-900 dark:text-white">Public Speaking &amp; Teamwork</span>
                        <span class="text-xs font-semibold text-electric-600 dark:text-electric-400">80%</span>
                    </div>
                    <div class="w-full h-2 bg-slate-100 dark:bg-slate-800 rounded-full overflow-hidden">
                        <div class="h-full bg-electric-600 rounded-full" style="width: 80%"></div>
                    </div>
                    <p class="text-xs text-slate-500 dark:text-slate-400 mt-3">Class presentations, debates &amp; school science exhibitions</p>
                </div>
            </div>
        </section>

        <!-- ==========================================
             5. PROJECTS & ACHIEVEMENTS SECTION
        =========================================== -->
        <section id="projects" class="py-16 md:py-24 bg-white dark:bg-slate-900/50 border-y border-slate-200 dark:border-slate-800">
            <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center mb-12">
                    <h2 class="font-heading text-3xl sm:text-4xl font-bold text-slate-900 dark:text-white mb-3">
                        Projects &amp; <span class="text-electric-600 dark:text-electric-400">Achievements</span>
                    </h2>
                    <p class="text-slate-600 dark:text-slate-400">A few things I've built for school and fun.</p>
                </div>

                <!-- 3-Card Project Grid -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    <!-- Project 1 -->
                    <article class="flex flex-col rounded-2xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 overflow-hidden hover:-translate-y-1.5 hover:shadow-xl transition-all">
                        <div class="h-44 bg-gradient-to-br from-blue-500 to-electric-700 flex items-center justify-center text-white text-5xl">
                            🧮
                        </div>
                        <div class="p-6 flex-1 flex flex-col">
                            <h3 class="font-heading font-bold text-xl text-slate-900 dark:text-white mb-2">Smart Quiz App</h3>
                            <p class="text-sm text-slate-600 dark:text-slate-400 mb-4 flex-1">
                                An interactive Class 9 Science &amp; Math quiz game with a live score tracker and instant feedback.
                            </p>
                            <div class="flex flex-wrap gap-2 mb-5">
                                <span class="px-2.5 py-1 text-xs font-medium rounded-lg bg-electric-50 dark:bg-electric-600/20 text-electric-700 dark:text-electric-300">HTML</span>
                                <span class="px-2.5 py-1 text-xs font-medium rounded-lg bg-electric-50 dark:bg-electric-600/20 text-electric-700 dark:text-electric-300">CSS</span>
                                <span class="px-2.5 py-1 text-xs font-medium rounded-lg bg-electric-50 dark:bg-electric-600/20 text-electric-700 dark:text-electric-300">JavaScript</span>
                            </div>
                            <button onclick="openProjectModal('Smart Quiz App', 'Built an interactive multiple-choice quiz to help classmates revise for Class 9 unit tests. It tracks the final score and highlights correct answers immediately.', 'HTML, CSS, JavaScript')" class="w-full py-2.5 rounded-xl bg-electric-600 hover:bg-electric-700 text-white text-sm font-semibold transition-colors">
                                View Details
                            </button>
                        </div>
                    </article>

                    <!-- Project 2 -->
                    <article class="flex flex-col rounded-2xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 overflow-hidden hover:-translate-y-1.5 hover:shadow-xl transition-all">
                        <div class="h-44 bg-gradient-to-br from-emerald-500 to-teal-700 flex items-center justify-center text-white text-5xl">
                            🌱
                        </div>
                        <div class="p-6 flex-1 flex flex-col">
                            <h3 class="font-heading font-bold text-xl text-slate-900 dark:text-white mb-2">Eco-School Poster Series</h3>
                            <p class="text-sm text-slate-600 dark:text-slate-400 mb-4 flex-1">
                                Designed a series of awareness posters and presentation slides for our school's Earth Day exhibition.
                            </p>
                            <div class="flex flex-wrap gap-2 mb-5">
                                <span class="px-2.5 py-1 text-xs font-medium rounded-lg bg-emerald-50 dark:bg-emerald-600/20 text-emerald-700 dark:text-emerald-300">Canva</span>
                                <span class="px-2.5 py-1 text-xs font-medium rounded-lg bg-emerald-50 dark:bg-emerald-600/20 text-emerald-700 dark:text-emerald-300">Public Speaking</span>
                            </div>
                            <button onclick="openProjectModal('Eco-School Poster Series', 'Created 5 vibrant infographic posters explaining waste segregation and energy saving. Presented the project to teachers and parents during the annual Science Fair.', 'Canva, Public Speaking')" class="w-full py-2.5 rounded-xl bg-electric-600 hover:bg-electric-700 text-white text-sm font-semibold transition-colors">
                                View Details
                            </button>
                        </div>
                    </article>

                    <!-- Project 3 -->
                    <article class="flex flex-col rounded-2xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 overflow-hidden hover:-translate-y-1.5 hover:shadow-xl transition-all">
                        <div class="h-44 bg-gradient-to-br from-indigo-500 to-purple-700 flex items-center justify-center text-white text-5xl">
                            🐍
                        </div>
                        <div class="p-6 flex-1 flex flex-col">
                            <h3 class="font-heading font-bold text-xl text-slate-900 dark:text-white mb-2">Python Study Helper</h3>
                            <p class="text-sm text-slate-600 dark:text-slate-400 mb-4 flex-1">
                                A command-line tool that calculates grades, sets Pomodoro study timers, and runs quick math drills.
                            </p>
                            <div class="flex flex-wrap gap-2 mb-5">
                                <span class="px-2.5 py-1 text-xs font-medium rounded-lg bg-indigo-50 dark:bg-indigo-600/20 text-indigo-700 dark:text-indigo-300">Python</span>
                                <span class="px-2.5 py-1 text-xs font-medium rounded-lg bg-indigo-50 dark:bg-indigo-600/20 text-indigo-700 dark:text-indigo-300">Logic</span>
                            </div>
                            <button onclick="openProjectModal('Python Study Helper', 'Developed a beginner-friendly Python script using loops, conditionals, and the time module to calculate percentage marks and run focused 25-minute study sessions.', 'Python')" class="w-full py-2.5 rounded-xl bg-electric-600 hover:bg-electric-700 text-white text-sm font-semibold transition-colors">
                                View Details
                            </button>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- ==========================================
             6. CONTACT SECTION
        =========================================== -->
        <section id="contact" class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 py-16 md:py-24">
            <div class="text-center mb-12">
                <h2 class="font-heading text-3xl sm:text-4xl font-bold text-slate-900 dark:text-white mb-3">
                    Get in <span class="text-electric-600 dark:text-electric-400">Touch</span>
                </h2>
                <p class="text-slate-600 dark:text-slate-400">Have a cool project idea or just want to say hi? Send me a message!</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-5 gap-8">
                <!-- Left Contact Info -->
                <div class="md:col-span-2 space-y-4">
                    <div class="p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
                        <p class="text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1">Email</p>
                        <!-- EDIT YOUR EMAIL HERE -->
                        <a href="mailto:student.example@email.com" class="text-sm font-semibold text-electric-600 dark:text-electric-400 hover:underline break-all">
                            student.example@email.com
                        </a>
                    </div>
                    <div class="p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
                        <p class="text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1">GitHub</p>
                        <!-- EDIT YOUR GITHUB LINK HERE -->
                        <a href="https://github.com/" target="_blank" rel="noopener noreferrer" class="text-sm font-semibold text-electric-600 dark:text-electric-400 hover:underline">
                            github.com/yourusername
                        </a>
                    </div>
                </div>

                <!-- Right Contact Form -->
                <form id="contactForm" class="md:col-span-3 p-6 sm:p-8 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm space-y-4">
                    <div>
                        <label for="name" class="block text-sm font-medium text-slate-700 dark:text-slate-300 mb-1">Your Name</label>
                        <input type="text" id="name" required placeholder="e.g., Riya Verma" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-700 focus:outline-none focus:border-electric-500 transition-colors">
                    </div>
                    <div>
                        <label for="email" class="block text-sm font-medium text-slate-700 dark:text-slate-300 mb-1">Your Email</label>
                        <input type="email" id="email" required placeholder="riya@example.com" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-700 focus:outline-none focus:border-electric-500 transition-colors">
                    </div>
                    <div>
                        <label for="message" class="block text-sm font-medium text-slate-700 dark:text-slate-300 mb-1">Message</label>
                        <textarea id="message" rows="4" required placeholder="Write your message here..." class="w-full px-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-700 focus:outline-none focus:border-electric-500 transition-colors resize-none"></textarea>
                    </div>
                    <button type="submit" class="w-full py-3 rounded-xl bg-electric-600 hover:bg-electric-700 text-white font-semibold shadow-lg shadow-electric-600/20 transition-all">
                        Send Message 🚀
                    </button>

                    <!-- Success Confirmation Banner (Hidden by default) -->
                    <div id="formSuccess" class="hidden p-4 rounded-xl bg-emerald-50 dark:bg-emerald-500/15 border border-emerald-200 dark:border-emerald-500/30 text-emerald-700 dark:text-emerald-300 text-sm font-medium text-center">
                        ✅ Thanks for reaching out! Your message has been sent (demo mode).
                    </div>
                </form>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-200 dark:border-slate-800 py-8 text-center text-sm text-slate-500 dark:text-slate-400">
        <p>Built with ❤️ by <span class="font-semibold text-slate-700 dark:text-slate-200">POLIO.DEV</span> • Class 9 Portfolio © 2026</p>
    </footer>

    <!-- Project Details Modal (Pop-up) -->
    <div id="projectModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/60 backdrop-blur-sm p-4">
        <div class="w-full max-w-md rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-6 shadow-2xl">
            <div class="flex items-start justify-between mb-3">
                <h3 id="modalTitle" class="font-heading text-xl font-bold text-slate-900 dark:text-white">Project Title</h3>
                <button onclick="closeProjectModal()" aria-label="Close modal" class="p-1.5 rounded-lg hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-500">
                    ✕
                </button>
            </div>
            <p id="modalDesc" class="text-sm text-slate-600 dark:text-slate-300 leading-relaxed mb-4"></p>
            <p class="text-xs font-semibold text-electric-600 dark:text-electric-400 mb-6">
                Tools Used: <span id="modalTools" class="font-normal text-slate-600 dark:text-slate-400"></span>
            </p>
            <button onclick="closeProjectModal()" class="w-full py-2.5 rounded-xl bg-electric-600 hover:bg-electric-700 text-white text-sm font-semibold transition-colors">
                Close Preview
            </button>
        </div>
    </div>

    <!-- ==========================================
         JAVASCRIPT (Dark Mode, Menu, Modal & Form)
    =========================================== -->
    <script>
        // 1. Dark / Light Mode Toggle
        const themeToggle = document.getElementById('themeToggle');
        const htmlEl = document.documentElement;
        const sunIcon = document.getElementById('sunIcon');
        const moonIcon = document.getElementById('moonIcon');

        // Load saved theme preference
        if (localStorage.getItem('theme') === 'dark') {
            htmlEl.classList.add('dark');
            sunIcon.classList.remove('hidden');
            moonIcon.classList.add('hidden');
        }

        themeToggle.addEventListener('click', () => {
            htmlEl.classList.toggle('dark');
            const isDark = htmlEl.classList.contains('dark');
            localStorage.setItem('theme', isDark ? 'dark' : 'light');
            sunIcon.classList.toggle('hidden', !isDark);
            moonIcon.classList.toggle('hidden', isDark);
        });

        // 2. Mobile Menu Toggle
        const mobileMenuBtn = document.getElementById('mobileMenuBtn');
        const mobileMenu = document.getElementById('mobileMenu');
        mobileMenuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });
        document.querySelectorAll('.mobile-link').forEach(link => {
            link.addEventListener('click', () => mobileMenu.classList.add('hidden'));
        });

        // 3. Project Details Modal
        const projectModal = document.getElementById('projectModal');
        function openProjectModal(title, desc, tools) {
            document.getElementById('modalTitle').textContent = title;
            document.getElementById('modalDesc').textContent = desc;
            document.getElementById('modalTools').textContent = tools;
            projectModal.classList.remove('hidden');
            projectModal.classList.add('flex');
        }
        function closeProjectModal() {
            projectModal.classList.add('hidden');
            projectModal.classList.remove('flex');
        }
        projectModal.addEventListener('click', (e) => {
            if (e.target === projectModal) closeProjectModal();
        });

        // 4. Contact Form Submission (Front-end Demo Confirmation)
        const contactForm = document.getElementById('contactForm');
        const formSuccess = document.getElementById('formSuccess');

        contactForm.addEventListener('submit', (e) => {
            e.preventDefault();
            formSuccess.classList.remove('hidden');
            contactForm.reset();
            setTimeout(() => {
                formSuccess.classList.add('hidden');
            }, 5000);
        });
    </script>
</body>
</html>
