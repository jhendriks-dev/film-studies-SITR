<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Singin' in the Rain Genre Workbook</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:ital,wght@0,300;0,400;0,500;0,600;0,700;0,800;1,400&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Montserrat', sans-serif;
            background-color: #f8fafc;
            color: #0f172a;
        }
        .font-serif-title {
            font-family: 'Montserrat', sans-serif;
            letter-spacing: -0.02em;
        }
        /* Custom scrollbar for smooth aesthetic */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- School Email Sign-In Gate Overlay -->
    <div id="loginGate" class="fixed inset-0 bg-slate-900/95 backdrop-blur-sm z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 sm:p-8 shadow-2xl border border-slate-200 space-y-6">
            <div class="flex items-center gap-3">
                <div class="w-12 h-12 rounded-xl bg-amber-500 text-slate-900 flex items-center justify-center font-bold text-2xl shadow-inner">
                    🎬
                </div>
                <div>
                    <h2 class="font-bold text-xl text-slate-900">Singin' in the Rain Genre Workbook</h2>
                    <p class="text-xs text-slate-500 font-medium">Film Studies • Student Sign-In</p>
                </div>
            </div>
            
            <p class="text-sm text-slate-600 leading-relaxed">
                Please sign in with your <strong>school email address</strong> to begin your workbook. Your progress saves automatically in this browser—please stay on the same device and browser until you download your PDF at the end of the lesson.
            </p>

            <form onsubmit="handleSignIn(event)" class="space-y-4">
                <div>
                    <label for="studentEmail" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">School Email Address</label>
                    <input type="email" id="studentEmail" required placeholder="e.g. j.smith@school.ac.uk" 
                        class="w-full p-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-amber-500 focus:border-amber-500 text-sm">
                    <p id="loginError" class="text-xs text-rose-600 font-semibold mt-1.5 hidden">Please enter a valid school email address.</p>
                </div>
                <button type="submit" class="w-full bg-amber-500 hover:bg-amber-400 text-slate-900 font-bold text-sm py-3 rounded-xl shadow transition">
                    Start Workbook →
                </button>
            </form>
        </div>
    </div>

    <!-- Top Navigation Bar -->
    <header class="bg-slate-900 text-white sticky top-0 z-40 shadow-md border-b border-amber-500/30">
        <div class="max-w-6xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-4">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-amber-500 text-slate-900 flex items-center justify-center font-bold text-xl shadow-inner">
                    🎬
                </div>
                <div>
                    <h1 class="font-serif-title text-base sm:text-xl font-bold tracking-tight text-amber-400">Singin' in the Rain Genre Workbook</h1>
                    <p class="text-xs text-slate-300 flex items-center gap-2">
                        <span>Film Studies • <span id="headerUserEmail" class="text-amber-200/90 font-medium">Not signed in</span></span>
                        <button type="button" onclick="switchUser()" class="text-[11px] underline text-slate-400 hover:text-white">Switch User</button>
                    </p>
                </div>
            </div>

            <div class="flex items-center gap-3">
                <div class="hidden sm:flex items-center gap-2 bg-slate-800 px-3 py-1.5 rounded-lg border border-slate-700">
                    <span class="text-xs text-slate-400">Progress:</span>
                    <div class="w-24 h-2 bg-slate-700 rounded-full overflow-hidden">
                        <div id="progressBar" class="h-full bg-amber-400 transition-all duration-500" style="width: 17%"></div>
                    </div>
                    <span id="progressText" class="text-xs font-semibold text-amber-400">1/6</span>
                </div>
                <button onclick="downloadPDF()" class="bg-amber-500 hover:bg-amber-400 text-slate-900 font-bold text-xs sm:text-sm px-4 py-2 rounded-xl shadow transition flex items-center gap-2">
                    <span>📥</span> Download PDF
                </button>
            </div>
        </div>

        <!-- Step Navigation Pills -->
        <nav class="bg-slate-800/90 border-t border-slate-700 overflow-x-auto">
            <div class="max-w-6xl mx-auto px-4 py-2 flex gap-2 min-w-max" id="navTabs">
                <!-- Populated by JS -->
            </div>
        </nav>
    </header>

    <!-- Custom Toast Notification (No alert() used) -->
    <div id="toast" class="fixed bottom-5 right-5 bg-slate-900 text-white px-5 py-3 rounded-xl shadow-2xl border border-amber-500/40 transform translate-y-24 opacity-0 transition-all duration-300 z-50 flex items-center gap-3">
        <span class="text-amber-400 text-lg">✓</span>
        <span id="toastMsg" class="text-sm font-medium">Action completed</span>
    </div>

    <!-- 5-Minute Inactivity Nudge Modal -->
    <div id="inactivityModal" class="fixed inset-0 bg-slate-900/80 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 sm:p-8 shadow-2xl border-2 border-amber-500 text-center space-y-4">
            <div class="w-14 h-14 rounded-full bg-amber-100 text-amber-600 flex items-center justify-center text-3xl mx-auto">
                ⏰
            </div>
            <h3 class="font-serif-title text-xl font-bold text-slate-900">Quick Reminder</h3>
            <p class="text-base text-slate-700 font-medium leading-relaxed">
                "Hello, please focus on the task at hand! Thanks, Mr Hendriks"
            </p>
            <button type="button" onclick="dismissInactivityModal()" class="w-full bg-amber-500 hover:bg-amber-400 text-slate-900 font-bold text-sm py-3 rounded-xl shadow transition">
                I'm back on task →
            </button>
        </div>
    </div>

    <!-- Main Content Container -->
    <main class="flex-grow max-w-5xl w-full mx-auto px-4 py-8">
        
        <!-- Teacher Cover Message -->
        <div class="bg-amber-50 border-l-4 border-amber-500 p-4 rounded-r-xl mb-8 shadow-sm flex items-start gap-3">
            <span class="text-xl mt-0.5">👋</span>
            <div class="text-sm text-slate-700">
                <strong class="text-slate-900 block mb-0.5">Cover Lesson Instructions:</strong>
                Use the module tabs above to navigate through your workbook (you can go back to earlier modules anytime for help, and click any <strong>?</strong> icon next to a text box if you need a hint). Your answers save automatically. At the end of the lesson, click <strong>"Download PDF"</strong> in the top right to save your multi-page workbook and upload it directly to Google Classroom.
            </div>
        </div>

        <!-- ================= SECTION 1: STARTER ================= -->
        <section id="step-0" class="lesson-step space-y-6">
            <div class="bg-white rounded-2xl p-6 sm:p-8 shadow-sm border border-slate-200">
                <div class="inline-block px-3 py-1 bg-amber-100 text-amber-800 text-xs font-bold uppercase tracking-wider rounded-full mb-3">Module 1</div>
                <h2 class="font-serif-title text-2xl sm:text-3xl font-bold text-slate-900 mb-2">Starter: Foundations of Genre</h2>
                <p class="text-slate-600 mb-6">Before exploring how <em>Singin' in the Rain</em> plays with the rules, test your existing knowledge of Film Studies terminology and the musical genre.</p>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-5 mb-8">
                    <div class="space-y-2">
                        <div class="flex items-start justify-between gap-2">
                            <label class="block text-sm font-semibold text-slate-800">1. What is a "convention" in Film Studies?</label>
                            <button type="button" onclick="toggleHint('hint-s1')" title="Show hint" class="w-6 h-6 rounded-full bg-amber-100 hover:bg-amber-200 text-amber-800 font-bold text-xs flex items-center justify-center shrink-0 transition">?</button>
                        </div>
                        <div id="hint-s1" class="hidden bg-amber-50 border border-amber-200 rounded-lg p-2.5 text-xs text-slate-700">
                            <strong>Hint:</strong> A convention is a recognised rule, ingredient, or expectation (such as settings, character types, themes, or techniques) that audiences expect to see in a particular film genre.
                        </div>
                        <textarea data-save="starter_q1" rows="4" class="w-full p-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-amber-500 focus:border-amber-500 text-sm" placeholder="Write your definition here..."></textarea>
                    </div>

                    <div class="space-y-2">
                        <div class="flex items-start justify-between gap-2">
                            <label class="block text-sm font-semibold text-slate-800">2. What genre (or sub-genre) is Singin' in the Rain?</label>
                            <button type="button" onclick="toggleHint('hint-s2')" title="Show hint" class="w-6 h-6 rounded-full bg-amber-100 hover:bg-amber-200 text-amber-800 font-bold text-xs flex items-center justify-center shrink-0 transition">?</button>
                        </div>
                        <div id="hint-s2" class="hidden bg-amber-50 border border-amber-200 rounded-lg p-2.5 text-xs text-slate-700">
                            <strong>Hint:</strong> Think beyond just "Musical"—it is a Classic Hollywood MGM <em>Backstage Musical</em> (and Romantic Comedy) because the plot revolves around putting on a show/film.
                        </div>
                        <textarea data-save="starter_q2" rows="4" class="w-full p-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-amber-500 focus:border-amber-500 text-sm" placeholder="Identify the genre and sub-genre..."></textarea>
                    </div>

                    <div class="space-y-2">
                        <div class="flex items-start justify-between gap-2">
                            <label class="block text-sm font-semibold text-slate-800">3. List 3–4 typical conventions of the Musical genre:</label>
                            <button type="button" onclick="toggleHint('hint-s3')" title="Show hint" class="w-6 h-6 rounded-full bg-amber-100 hover:bg-amber-200 text-amber-800 font-bold text-xs flex items-center justify-center shrink-0 transition">?</button>
                        </div>
                        <div id="hint-s3" class="hidden bg-amber-50 border border-amber-200 rounded-lg p-2.5 text-xs text-slate-700">
                            <strong>Hint:</strong> Consider how characters express big emotions, what happens to the realism of the story, how sets look, and what kind of endings musicals usually have.
                        </div>
                        <textarea data-save="starter_q3" rows="4" class="w-full p-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-amber-500 focus:border-amber-500 text-sm" placeholder="e.g., Characters burst into song..."></textarea>
                    </div>
                </div>

                <!-- Interactive Convention Selection Task (Replaces Q4) -->
                <div class="bg-slate-50 rounded-2xl p-6 border border-slate-200">
                    <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
                        <h3 class="font-serif-title text-lg font-bold text-slate-900">4. Spot the Musical Conventions</h3>
                        <span id="conventionSortStatus" class="text-xs font-bold px-3 py-1 rounded-full bg-slate-200 text-slate-700">0 / 6 Selected</span>
                    </div>
                    <p class="text-sm text-slate-600 mb-4">Below is a randomised list of 12 conventions from different film genres (Musical, Horror, Western, Sci-Fi, Crime). Select the <strong>6 conventions</strong> you think belong to the <strong>Musical genre</strong>, then click <strong>Check My Selections</strong>.</p>
                    
                    <div id="conventionSortGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3 mb-4">
                        <!-- Populated by JS -->
                    </div>

                    <div class="flex flex-wrap items-center justify-between gap-3 pt-2">
                        <p id="conventionFeedback" class="text-xs sm:text-sm font-semibold text-slate-600"></p>
                        <button type="button" id="checkConventionsBtn" onclick="checkConventionSelections()" class="px-5 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-900 font-bold text-xs sm:text-sm shadow transition">
                            Check My 6 Selections
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================= SECTION 2: MUSICAL CONVENTIONS CHECKLIST ================= -->
        <section id="step-1" class="lesson-step hidden space-y-6">
            <div class="bg-white rounded-2xl p-6 sm:p-8 shadow-sm border border-slate-200">
                <div class="inline-block px-3 py-1 bg-blue-100 text-blue-800 text-xs font-bold uppercase tracking-wider rounded-full mb-3">Module 2</div>
                <h2 class="font-serif-title text-2xl sm:text-3xl font-bold text-slate-900 mb-2">Musical Film Conventions Audit</h2>
                <p class="text-slate-600 mb-4">Audit the core musical conventions below. For each convention, decide whether <em>Singin' in the Rain</em> <strong>Adhered</strong> to it, <strong>Subverted</strong> it, or if it was <strong>Not used</strong>.</p>

                <!-- Key Definitions Box -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-6">
                    <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-3.5">
                        <span class="text-xs font-bold uppercase tracking-wider text-emerald-800 block mb-1">Adhered (Followed)</span>
                        <p class="text-xs sm:text-sm text-slate-700">The film follows and sticks to the traditional rules or expectations of the musical genre.</p>
                    </div>
                    <div class="bg-purple-50 border border-purple-200 rounded-xl p-3.5">
                        <span class="text-xs font-bold uppercase tracking-wider text-purple-800 block mb-1">Subverted (Challenged)</span>
                        <p class="text-xs sm:text-sm text-slate-700">The film deliberately twists, mocks, or overturns the expected musical convention to surprise the audience.</p>
                    </div>
                </div>

                <div class="space-y-3" id="conventionsChecklist">
                    <!-- Populated by JS -->
                </div>

                <div class="mt-6 pt-6 border-t border-slate-200 grid grid-cols-1 md:grid-cols-2 gap-5">
                    <div>
                        <div class="flex items-start justify-between gap-2 mb-1.5">
                            <label class="block text-sm font-semibold text-slate-800">Choose 3 conventions mentioned above and suggest scenes/sequences from <em>Singin' in the Rain</em> that apply to them:</label>
                            <button type="button" onclick="toggleHint('hint-audit1')" title="Show hint" class="w-6 h-6 rounded-full bg-amber-100 hover:bg-amber-200 text-amber-800 font-bold text-xs flex items-center justify-center shrink-0 transition">?</button>
                        </div>
                        <div id="hint-audit1" class="hidden bg-amber-50 border border-amber-200 rounded-lg p-2.5 text-xs text-slate-700 mb-2">
                            <strong>Hint:</strong> Think about scenes like Don dancing in the rain ("Singin' in the Rain"), Cosmo's slapstick routine ("Make 'Em Laugh"), the "Broadway Melody" ballet sequence, or Don setting up wind machines and lights for Kathy ("You Were Meant For Me").
                        </div>
                        <textarea data-save="audit_scenes" rows="4" class="w-full p-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-amber-500 text-sm" placeholder="1. [Convention] — applies to [Scene/Sequence] because...&#10;2. ...&#10;3. ..."></textarea>
                    </div>
                    <div>
                        <div class="flex items-start justify-between gap-2 mb-1.5">
                            <label class="block text-sm font-semibold text-slate-800">Are there any other musical conventions not included on this list?</label>
                            <button type="button" onclick="toggleHint('hint-audit2')" title="Show hint" class="w-6 h-6 rounded-full bg-amber-100 hover:bg-amber-200 text-amber-800 font-bold text-xs flex items-center justify-center shrink-0 transition">?</button>
                        </div>
                        <div id="hint-audit2" class="hidden bg-amber-50 border border-amber-200 rounded-lg p-2.5 text-xs text-slate-700 mb-2">
                            <strong>Hint:</strong> Think about synchronised group choreography, vibrant Technicolor costumes, recurring musical motifs/reprises, or stock character archetypes (the charming lead, the comic sidekick, the diva villain).
                        </div>
                        <textarea data-save="audit_extra" rows="4" class="w-full p-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-amber-500 text-sm" placeholder="Think about choreography, costumes, lighting, archetypes..."></textarea>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================= SECTION 3: SUBVERSION & KEY TERMS MATCHING ================= -->
        <section id="step-2" class="lesson-step hidden space-y-6">
            <div class="bg-white rounded-2xl p-6 sm:p-8 shadow-sm border border-slate-200">
                <div class="inline-block px-3 py-1 bg-purple-100 text-purple-800 text-xs font-bold uppercase tracking-wider rounded-full mb-3">Module 3</div>
                <h2 class="font-serif-title text-2xl sm:text-3xl font-bold text-slate-900 mb-2">Subverting the Genre & Key Terminology</h2>
                <p class="text-slate-600 mb-6">Explore how <em>Singin' in the Rain</em> actively subverts traditional musical expectations, then match the key Film Studies terms to their correct definitions.</p>

                <!-- 1. How SITR Subverts Conventions (Now First) -->
                <div class="bg-slate-50 rounded-2xl p-6 border border-slate-200 mb-8">
                    <h3 class="font-serif-title text-xl font-bold text-slate-900 mb-4">4 Ways <em>Singin' in the Rain</em> Subverts Musical Conventions</h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
                            <span class="text-amber-600 font-bold text-sm block mb-1">1. Satire of Hollywood</span>
                            <p class="text-xs sm:text-sm text-slate-600">Uses sharp satire to mock the film industry itself—exposing studio fakery, manufactured star personas, and bad acting.</p>
                        </div>
                        <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
                            <span class="text-amber-600 font-bold text-sm block mb-1">2. Grounded Settings</span>
                            <p class="text-xs sm:text-sm text-slate-600">Includes song and dance performances grounded in realistic settings and the characters' everyday working lives rather than pure fantasy worlds.</p>
                        </div>
                        <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
                            <span class="text-amber-600 font-bold text-sm block mb-1">3. The 'Backstage' Reality</span>
                            <p class="text-xs sm:text-sm text-slate-600">Focuses on the messy technical mechanics of filmmaking (microphones, dubbing, failed screenings) rather than pure escapism.</p>
                        </div>
                        <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
                            <span class="text-amber-600 font-bold text-sm block mb-1">4. Subverting the Romance</span>
                            <p class="text-xs sm:text-sm text-slate-600">The love story is not the sole driving focus of the film, and Kathy Selden is witty, outspoken, and career-driven—not a passive 'love interest'.</p>
                        </div>
                    </div>
                </div>

                <!-- 2. Click-to-Connect Key Terms & Definitions -->
                <div class="bg-white rounded-2xl p-6 border-2 border-slate-200 mb-6">
                    <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
                        <h3 class="font-serif-title text-lg font-bold text-slate-900">Key Terminology: Click & Connect</h3>
                        <span id="matchStatus" class="text-xs font-bold px-3 py-1 rounded-full bg-slate-100 text-slate-700">0 / 3 Matched</span>
                    </div>
                    <p class="text-sm text-slate-600 mb-5">Click a <strong>Key Term</strong> on the left, then click its matching <strong>Definition</strong> on the right to connect them.</p>

                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6 items-start">
                        <div id="matchTermsCol" class="space-y-3">
                            <!-- Populated by JS -->
                        </div>
                        <div id="matchDefsCol" class="space-y-3">
                            <!-- Populated by JS -->
                        </div>
                    </div>
                </div>

                <!-- Check Your Understanding Text Box -->
                <div class="bg-slate-50 rounded-2xl p-6 border border-slate-200">
                    <div class="flex items-start justify-between gap-2 mb-2">
                        <label class="block text-sm font-semibold text-slate-800">Check Your Understanding: How does showing the "backstage" mechanics of filmmaking affect the audience's <em>suspension of disbelief</em>?</label>
                        <button type="button" onclick="toggleHint('hint-sub1')" title="Show hint" class="w-6 h-6 rounded-full bg-amber-100 hover:bg-amber-200 text-amber-800 font-bold text-xs flex items-center justify-center shrink-0 transition">?</button>
                    </div>
                    <div id="hint-sub1" class="hidden bg-amber-50 border border-amber-200 rounded-lg p-2.5 text-xs text-slate-700 mb-2">
                        <strong>Hint:</strong> Normally, musicals hide cameras, microphones, and stage lights so the audience forgets they are watching a constructed film (maintaining <em>suspension of disbelief</em>). By showing Kathy dubbing Lina's voice or Don turning on wind machines, the film reminds us of its artificiality—yet still keeps us emotionally invested!
                    </div>
                    <textarea data-save="subversion_reflection" rows="3" class="w-full p-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-amber-500 text-sm bg-white" placeholder="Write a short analytical response using at least two of the key terms above..."></textarea>
                </div>
            </div>
        </section>

        <!-- ================= SECTION 4: CONVENTIONS APPLICATION TABLE ================= -->
        <section id="step-3" class="lesson-step hidden space-y-6">
            <div class="bg-white rounded-2xl p-6 sm:p-8 shadow-sm border border-slate-200">
                <div class="inline-block px-3 py-1 bg-emerald-100 text-emerald-800 text-xs font-bold uppercase tracking-wider rounded-full mb-3">Module 4</div>
                <h2 class="font-serif-title text-2xl sm:text-3xl font-bold text-slate-900 mb-2">Genre Conventions Application Table</h2>
                <p class="text-slate-600 mb-6">Complete the analytical table below. Describe each convention in your own words, apply it to a specific moment in <em>Singin' in the Rain</em>, and identify whether that moment <strong>adheres to</strong> or <strong>subverts</strong> the convention.</p>

                <div class="overflow-x-auto rounded-xl border border-slate-200">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="bg-slate-900 text-white text-xs uppercase tracking-wider">
                                <th class="p-4 w-1/4">Convention</th>
                                <th class="p-4 w-1/4">Describe the Convention</th>
                                <th class="p-4 w-1/3">Application to Moment in SITR</th>
                                <th class="p-4 w-1/6">Adheres / Subverts?</th>
                            </tr>
                        </thead>
                        <tbody id="applicationTableBody" class="divide-y divide-slate-200 text-sm bg-white">
                            <!-- Populated by JS -->
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- ================= SECTION 5: MGM GOLDEN AGE & CONTEXT ================= -->
        <section id="step-4" class="lesson-step hidden space-y-6">
            <div class="bg-white rounded-2xl p-6 sm:p-8 shadow-sm border border-slate-200">
                <div class="inline-block px-3 py-1 bg-amber-100 text-amber-800 text-xs font-bold uppercase tracking-wider rounded-full mb-3">Module 5</div>
                <h2 class="font-serif-title text-2xl sm:text-3xl font-bold text-slate-900 mb-2">Institutional Context: The MGM Musical & The Freed Unit</h2>
                <p class="text-slate-600 mb-6">The 1940s–50s was the 'Golden Age' of the MGM Musical. Select one of the 5 research pillars below (or your assigned group topic) and use the built-in fact file + your own research to summarise its importance.</p>

                <!-- Topic Selector Tabs -->
                <div class="flex flex-wrap gap-2 mb-6" id="mgmTopicButtons">
                    <!-- Populated by JS -->
                </div>

                <!-- Dynamic Topic Card -->
                <div id="mgmTopicDisplay" class="bg-slate-900 text-white rounded-2xl p-6 mb-6 shadow-md">
                    <!-- Populated by JS -->
                </div>

                <!-- Blended Learning: Debbie Reynolds Reflection -->
                <div class="bg-amber-50/70 rounded-2xl p-6 border border-amber-200">
                    <div class="flex items-center gap-2 mb-2">
                        <span class="text-lg">🎙️</span>
                        <h3 class="font-serif-title text-lg font-bold text-slate-900">Blended Learning Reflection: Debbie Reynolds (Kathy Selden)</h3>
                    </div>
                    <p class="text-sm text-slate-700 mb-4">Debbie Reynolds was only 19 years old with no prior professional dance training when cast alongside Gene Kelly and Donald O'Connor. She famously practised until her feet bled during the gruelling "Good Morning" sequence—and ironic to the film's plot, her singing voice in "Would You?" was actually dubbed by Betty Noyes!</p>
                    
                    <div class="flex items-start justify-between gap-2 mb-1.5">
                        <label class="block text-sm font-semibold text-slate-800">How does knowing the real behind-the-scenes production story of Debbie Reynolds add to our understanding of MGM's studio system and the themes of <em>Singin' in the Rain</em>?</label>
                        <button type="button" onclick="toggleHint('hint-debbie')" title="Show hint" class="w-6 h-6 rounded-full bg-amber-200 hover:bg-amber-300 text-amber-900 font-bold text-xs flex items-center justify-center shrink-0 transition">?</button>
                    </div>
                    <div id="hint-debbie" class="hidden bg-white border border-amber-300 rounded-lg p-2.5 text-xs text-slate-700 mb-2">
                        <strong>Hint:</strong> Consider two angles: (1) MGM's studio system demanded gruelling perfection from young contract stars to create effortless on-screen glamour, and (2) it creates a meta-layer of irony—while Kathy Selden dubs Lina Lamont in the film's story, Debbie Reynolds herself was dubbed in real life!
                    </div>
                    <textarea data-save="debbie_reynolds" rows="3" class="w-full p-3 rounded-xl border border-amber-300 focus:ring-2 focus:ring-amber-500 text-sm bg-white" placeholder="Write your reflection here..."></textarea>
                </div>
            </div>
        </section>

        <!-- ================= SECTION 6: EXAM PRACTICE [10 MARKS] ================= -->
        <section id="step-5" class="lesson-step hidden space-y-6">
            <div class="bg-white rounded-2xl p-6 sm:p-8 shadow-sm border border-slate-200">
                <div class="inline-block px-3 py-1 bg-indigo-100 text-indigo-800 text-xs font-bold uppercase tracking-wider rounded-full mb-3">Module 6</div>
                <h2 class="font-serif-title text-2xl sm:text-3xl font-bold text-slate-900 mb-2">Exam Practice Question [10 Marks]</h2>
                
                <div class="bg-slate-900 text-white p-6 rounded-2xl mb-6 border-l-4 border-amber-400 shadow">
                    <p class="font-serif-title text-lg sm:text-xl leading-relaxed mb-3">
                        Explore how genre conventions are used in the film you have studied. In your answer you may consider:
                    </p>
                    <ul class="list-disc list-inside text-amber-300 text-sm sm:text-base space-y-1 mb-3">
                        <li>iconography, including mise-en-scène</li>
                        <li>characters and representations</li>
                        <li>narratives and themes</li>
                    </ul>
                    <div class="text-right font-bold text-amber-400">[10 Marks]</div>
                </div>

                <!-- Planning Scaffold -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-6">
                    <div class="bg-slate-50 p-4 rounded-xl border border-slate-200">
                        <h4 class="font-bold text-slate-900 text-sm mb-1">1. Iconography & Mise-en-scène</h4>
                        <p class="text-xs text-slate-600">Mention lavish MGM Technicolor sets, costumes, props (umbrellas, stage lights, wind machines) and how backlot settings ground the spectacle.</p>
                    </div>
                    <div class="bg-slate-50 p-4 rounded-xl border border-slate-200">
                        <h4 class="font-bold text-slate-900 text-sm mb-1">2. Characters & Representation</h4>
                        <p class="text-xs text-slate-600">Contrast Don Lockwood (charismatic song-and-dance star) and Kathy Selden (independent, talented, subverting the passive love interest) with Lina Lamont (satirical caricature).</p>
                    </div>
                    <div class="bg-slate-50 p-4 rounded-xl border border-slate-200">
                        <h4 class="font-bold text-slate-900 text-sm mb-1">3. Narratives & Themes</h4>
                        <p class="text-xs text-slate-600">Discuss the dual narrative (romance + saving <em>The Duelling Cavalier</em>), backstage realism vs. escapism, and how songs advance plot or express emotion.</p>
                    </div>
                </div>

                <div class="space-y-2">
                    <div class="flex flex-wrap justify-between items-center gap-2">
                        <div class="flex items-center gap-2">
                            <label class="block text-sm font-bold text-slate-800">Write your 10-mark exam response below (aim for 250–350 words):</label>
                            <button type="button" onclick="toggleHint('hint-exam')" title="Show hint" class="w-6 h-6 rounded-full bg-amber-100 hover:bg-amber-200 text-amber-800 font-bold text-xs flex items-center justify-center shrink-0 transition">?</button>
                        </div>
                        <span id="wordCount" class="text-xs font-semibold text-slate-500 bg-slate-100 px-2.5 py-1 rounded-full">0 words</span>
                    </div>
                    <div id="hint-exam" class="hidden bg-amber-50 border border-amber-200 rounded-lg p-3 text-xs text-slate-700">
                        <strong>Essay Structure Hint:</strong><br>
                        • <strong>Intro:</strong> Introduce <em>Singin' in the Rain</em> (1952, dir. Gene Kelly & Stanley Donen) as an MGM backstage musical that both adheres to and satirically subverts musical conventions.<br>
                        • <strong>Paragraph 1 (Mise-en-scène):</strong> Analyse a key scene like "You Were Meant For Me" (exposing stage lights/wind machines vs. creating romantic spectacle).<br>
                        • <strong>Paragraph 2 (Characters):</strong> Analyse how Kathy Selden subverts the passive female love interest, while Lina Lamont satirises silent-era stardom.<br>
                        • <strong>Paragraph 3 (Narrative & Themes):</strong> Discuss how songs like "Singin' in the Rain" or "Good Morning" express emotion and solve narrative problems, linking briefly to MGM's post-war Freed Unit context.
                    </div>
                    <textarea id="examEssay" data-save="exam_essay" rows="10" class="w-full p-4 rounded-xl border border-slate-300 focus:ring-2 focus:ring-amber-500 text-sm leading-relaxed" placeholder="Begin your response by identifying Singin' in the Rain (1952, dir. Gene Kelly & Stanley Donen) as an MGM backstage musical that both celebrates and satirically subverts traditional musical conventions..."></textarea>
                </div>
            </div>
        </section>

        <!-- Bottom Navigation Controls -->
        <div class="mt-8 flex items-center justify-between pt-4 border-t border-slate-200">
            <button id="prevBtn" onclick="changeStep(-1)" class="px-5 py-2.5 rounded-xl border border-slate-300 bg-white text-slate-700 font-semibold text-sm hover:bg-slate-50 disabled:opacity-40 disabled:cursor-not-allowed transition">
                ← Previous Module
            </button>
            <button id="nextBtn" onclick="changeStep(1)" class="px-6 py-2.5 rounded-xl bg-slate-900 text-white font-semibold text-sm hover:bg-slate-800 shadow transition">
                Next Module →
            </button>
        </div>

    </main>

    <script>
        // Lesson Structure Data (6 Modules)
        const steps = [
            { title: "1. Starter", short: "Starter" },
            { title: "2. Conventions Audit", short: "Conventions" },
            { title: "3. Subversion & Terms", short: "Subversion" },
            { title: "4. Application Table", short: "Table Task" },
            { title: "5. MGM Context", short: "MGM Context" },
            { title: "6. Exam Practice [10]", short: "Exam [10]" }
        ];

        // Module 1: 12 Mixed Conventions (6 Musical + 6 Other Genres)
        const mixedConventions = [
            { id: "mc_1", text: "Characters spontaneously burst into song and choreographed dance", isMusical: true },
            { id: "mc_2", text: "Isolated rural cabins, dark shadows, and jump scares", isMusical: false },
            { id: "mc_3", text: "Non-diegetic orchestral accompaniment appearing from 'nowhere'", isMusical: true },
            { id: "mc_4", text: "High-noon gun duels in dusty frontier towns", isMusical: false },
            { id: "mc_5", text: "Vibrant Technicolor spectacle and lavish, large-scale sets", isMusical: true },
            { id: "mc_6", text: "Futuristic dystopian technology and interstellar travel", isMusical: false },
            { id: "mc_7", text: "Songs used to advance the plot or reveal inner emotions", isMusical: true },
            { id: "mc_8", text: "Hard-boiled detectives investigating a murder in rain-slicked alleys", isMusical: false },
            { id: "mc_9", text: "Uplifting, optimistic tone centred around a romantic subplot", isMusical: true },
            { id: "mc_10", text: "Masked serial killers stalking a group of teenagers", isMusical: false },
            { id: "mc_11", text: "A protagonist driven by an artistic dream or showbiz ambition", isMusical: true },
            { id: "mc_12", text: "High-speed car chases and ticking-time-bomb espionage", isMusical: false }
        ];

        const musicalConventions = [
            "Realistic Narrative vs. Spectacle (elements of both)",
            "Songs used to advance plot and/or express characters' feelings",
            "Singing and dancing is part of the character's world (diegetic)",
            "Musical accompaniment comes from 'nowhere' (non-diegetic)",
            "Largely happy subject matter, often with a romantic subplot",
            "Sometimes darker elements or obstacles that must be overcome",
            "Protagonist with a dream that drives the narrative forward",
            "Surreal style or tone, often beyond realistic constraints",
            "Often features big, lavish sets and Technicolor spectacle"
        ];

        // Module 3: Key Terms Matching Pairs
        const keyTermsData = [
            {
                id: "verisimilitude",
                term: "Verisimilitude",
                definition: "The appearance of being true, believable, or real within the fictional world of the film."
            },
            {
                id: "suspension",
                term: "Suspension of Disbelief",
                definition: "The willingness of an audience to overlook fantastical elements (such as sudden singing and dancing), allowing themselves to become immersed in the story."
            },
            {
                id: "subversion",
                term: "Subvert / Subversion",
                definition: "To undermine, challenge, or overturn the power, authority, or expected rules of an established system or genre."
            }
        ];

        // Shuffled order for definitions display
        const shuffledDefinitionsOrder = ["suspension", "subversion", "verisimilitude"];

        const tableConventions = [
            {
                id: "tbl_1",
                name: "Realistic Narrative vs. Spectacle",
                hint: "Think about how the film balances everyday studio problems (silent-to-sound transition) with huge dreamlike dance numbers like 'Broadway Melody'."
            },
            {
                id: "tbl_2",
                name: "Songs Advance Plot / Express Feelings",
                hint: "Consider 'Singin' in the Rain' (Don expressing his joy at falling in love) or 'Good Morning' (coming up with the idea to dub Lina's voice)."
            },
            {
                id: "tbl_3",
                name: "Musical Accompaniment from 'Nowhere'",
                hint: "Notice when an invisible full orchestra plays while Don dances down an ordinary street—versus 'You Were Meant For Me', where he visibly turns on studio equipment."
            },
            {
                id: "tbl_4",
                name: "Romantic Subplot",
                hint: "Think about Don and Kathy's relationship—how does Kathy challenge Don rather than simply swooning over him?"
            },
            {
                id: "tbl_5",
                name: "Surreal Style Beyond Realistic Constraints",
                hint: "Consider Cosmo's gravity-defying wall flips in 'Make 'Em Laugh' or the surreal green scarf dancing in the wind during 'Broadway Melody'."
            },
            {
                id: "tbl_6",
                name: "Big, Lavish Sets",
                hint: "Compare the grand theatrical sets of 'Beautiful Girl' and 'Broadway Melody' with the stripped-back, empty soundstage in 'You Were Meant For Me'."
            }
        ];

        const mgmTopics = [
            {
                id: "postwar",
                title: "The Post-War Era",
                prompts: [
                    "Why were musicals so popular after WW2?",
                    "Give examples of themes and narratives that were appealing to American audiences at this time.",
                    "How might audiences relate to the characters and storyline of SITR?"
                ],
                factFile: "Following WWII (post-1945), American audiences craved optimism, colour, escapism, and celebratory energy after years of rationing and conflict. Economic prosperity fuelled cinema attendance, and stories about overcoming professional setbacks through teamwork and joy resonated deeply with a hopeful post-war public."
            },
            {
                id: "stars",
                title: "The Stars",
                prompts: [
                    "Who were some of MGM's biggest stars?",
                    "Give examples of other famous films they starred in.",
                    "Can you find any examples of awards won by these stars?"
                ],
                factFile: "MGM boasted 'more stars than there are in heaven'. Key musical icons included Gene Kelly (An American in Paris, On the Town), Judy Garland (The Wizard of Oz, Meet Me in St. Louis), Fred Astaire (Easter Parade), and Donald O'Connor (who won a Golden Globe for SITR)."
            },
            {
                id: "theatre",
                title: "Golden Era of Musical Theatre",
                prompts: [
                    "How did the popularity of Musical Theatre influence and support the rise in the movie musical?",
                    "Can you give some examples of stage musicals adapted for screen?",
                    "Why might the themes and narratives of these musicals appeal to film audiences?"
                ],
                factFile: "Broadway's Golden Age (Rodgers & Hammerstein, Lerner & Loewe) proved audiences loved integrated musicals where songs pushed the story forward. Hits like Oklahoma!, Annie Get Your Gun, and Show Boat were adapted by Hollywood, bringing built-in audiences and theatrical choreography to cinema."
            },
            {
                id: "songbook",
                title: "The Great American Songbook",
                prompts: [
                    "What do we mean by this term?",
                    "Which period of time does this term apply to?",
                    "Give some examples of notable composers and their most famous works."
                ],
                factFile: "The Great American Songbook refers to the canon of most influential American popular songs and jazz standards from the 1920s–1950s (Tin Pan Alley, Broadway, Hollywood). Composers include George & Ira Gershwin, Irving Berlin, Cole Porter, and Arthur Freed & Nacio Herb Brown (who wrote almost all the songs in SITR!)."
            },
            {
                id: "freed",
                title: "The Freed Unit",
                prompts: [
                    "Who was Arthur Freed & what was his role at MGM?",
                    "Which notable films did he work on?",
                    "What was his influence on the development of the musical genre & which stars did he make into household names?"
                ],
                factFile: "Arthur Freed was a lyricist-turned-producer who headed MGM's elite 'Freed Unit'. He revolutionised movie musicals by integrating dance with camera movement and hiring top creative talent (Stanley Donen, Vincente Minnelli, Gene Kelly). He produced The Wizard of Oz, Meet Me in St. Louis, An American in Paris, and Singin' in the Rain."
            }
        ];

        let currentStep = 0;
        let currentMgmTopic = 0;
        let studentEmail = "";
        let selectedMatchTerm = null;
        let shuffledConventions = [];
        let conventionsChecked = false;
        let inactivityTimer = null;

        // Initialize UI on Load
        document.addEventListener("DOMContentLoaded", () => {
            checkAuth();
            initShuffledConventions();
            renderConventionSort();
            renderChecklist();
            renderMatchGame();
            renderTable();
            renderMgmTopics();
            loadSavedData();
            updateNavigation();
            setupInactivityMonitor();
        });

        // 5-Minute Inactivity Monitor
        function setupInactivityMonitor() {
            const events = ["mousemove", "mousedown", "keydown", "touchstart", "scroll"];
            events.forEach(evt => {
                document.addEventListener(evt, resetInactivityTimer, { passive: true });
            });
            resetInactivityTimer();
        }

        function resetInactivityTimer() {
            const modal = document.getElementById("inactivityModal");
            // Do not reset automatically if the nudge is currently showing
            if (modal && !modal.classList.contains("hidden")) return;

            clearTimeout(inactivityTimer);
            inactivityTimer = setTimeout(() => {
                if (modal) modal.classList.remove("hidden");
            }, 5 * 60 * 1000); // 5 minutes
        }

        function dismissInactivityModal() {
            const modal = document.getElementById("inactivityModal");
            if (modal) modal.classList.add("hidden");
            resetInactivityTimer();
        }

        function initShuffledConventions() {
            shuffledConventions = [...mixedConventions];
            for (let i = shuffledConventions.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [shuffledConventions[i], shuffledConventions[j]] = [shuffledConventions[j], shuffledConventions[i]];
            }
            conventionsChecked = localStorage.getItem("sitr_conventions_verified") === "true";
        }

        function toggleHint(hintId) {
            const el = document.getElementById(hintId);
            if (el) {
                el.classList.toggle("hidden");
            }
        }

        // Authentication / School Email Sign-In Logic
        function checkAuth() {
            const savedEmail = localStorage.getItem("sitr_student_email");
            const loginGate = document.getElementById("loginGate");
            const headerEmailEl = document.getElementById("headerUserEmail");
            if (savedEmail && savedEmail.includes("@")) {
                studentEmail = savedEmail;
                if (headerEmailEl) headerEmailEl.textContent = studentEmail;
                if (loginGate) loginGate.classList.add("hidden");
            } else {
                if (loginGate) loginGate.classList.remove("hidden");
            }
        }

        function handleSignIn(e) {
            e.preventDefault();
            const input = document.getElementById("studentEmail");
            const errorEl = document.getElementById("loginError");
            const val = input.value.trim();

            if (!val || !val.includes("@") || val.length < 5) {
                errorEl.classList.remove("hidden");
                return;
            }

            errorEl.classList.add("hidden");
            studentEmail = val;
            localStorage.setItem("sitr_student_email", studentEmail);
            document.getElementById("headerUserEmail").textContent = studentEmail;
            document.getElementById("loginGate").classList.add("hidden");
            showToast(`Signed in as ${studentEmail}`);
        }

        function switchUser() {
            localStorage.removeItem("sitr_student_email");
            studentEmail = "";
            document.getElementById("studentEmail").value = "";
            document.getElementById("headerUserEmail").textContent = "Not signed in";
            document.getElementById("loginGate").classList.remove("hidden");
        }

        // Module 1: Selected Conventions Storage Helper
        function getSelectedConventions() {
            try {
                return JSON.parse(localStorage.getItem("sitr_selected_conventions") || "[]");
            } catch {
                return [];
            }
        }

        function renderConventionSort() {
            const grid = document.getElementById("conventionSortGrid");
            const selected = getSelectedConventions();
            const correctCount = selected.filter(id => {
                const item = mixedConventions.find(m => m.id === id);
                return item && item.isMusical;
            }).length;

            const statusBadge = document.getElementById("conventionSortStatus");
            const feedbackEl = document.getElementById("conventionFeedback");

            if (conventionsChecked && correctCount === 6 && selected.length === 6) {
                statusBadge.textContent = "6 / 6 Correct ✓";
                statusBadge.className = "text-xs font-bold px-3 py-1 rounded-full bg-emerald-100 text-emerald-800";
                feedbackEl.textContent = "Spot on! You identified all 6 musical conventions.";
                feedbackEl.className = "text-xs sm:text-sm font-semibold text-emerald-700";
            } else {
                statusBadge.textContent = `${selected.length} / 6 Selected`;
                statusBadge.className = selected.length === 6
                    ? "text-xs font-bold px-3 py-1 rounded-full bg-amber-100 text-amber-800"
                    : "text-xs font-bold px-3 py-1 rounded-full bg-slate-200 text-slate-700";
            }

            grid.innerHTML = shuffledConventions.map(item => {
                const isSelected = selected.includes(item.id);
                let cardClasses = "bg-white border-slate-300 text-slate-700 hover:border-amber-400 hover:bg-amber-50/40";
                let iconClasses = "border border-slate-300 text-transparent";
                let iconChar = "✓";

                if (isSelected) {
                    if (conventionsChecked) {
                        if (item.isMusical) {
                            cardClasses = "bg-emerald-50 border-emerald-500 text-emerald-950 shadow-sm";
                            iconClasses = "bg-emerald-600 text-white";
                        } else {
                            cardClasses = "bg-rose-50 border-rose-500 text-rose-950 shadow-sm";
                            iconClasses = "bg-rose-600 text-white";
                            iconChar = "✕";
                        }
                    } else {
                        cardClasses = "bg-amber-50 border-amber-500 text-slate-900 shadow-sm";
                        iconClasses = "bg-amber-500 text-slate-900";
                    }
                }

                return `
                    <button type="button" onclick="toggleConventionChoice('${item.id}')"
                        class="text-left p-3.5 rounded-xl border text-xs sm:text-sm font-medium transition flex items-start gap-2.5 ${cardClasses}">
                        <span class="w-5 h-5 rounded-md flex items-center justify-center text-xs font-bold shrink-0 mt-0.5 ${iconClasses}">${iconChar}</span>
                        <span>${item.text}</span>
                    </button>
                `;
            }).join("");
        }

        function toggleConventionChoice(id) {
            let selected = getSelectedConventions();
            if (selected.includes(id)) {
                selected = selected.filter(x => x !== id);
            } else {
                if (selected.length >= 6) {
                    showToast("You have already selected 6 conventions. Deselect one first to swap.");
                    return;
                }
                selected.push(id);
            }

            // Reset verification state when student changes their choices
            conventionsChecked = false;
            localStorage.setItem("sitr_conventions_verified", "false");
            localStorage.setItem("sitr_selected_conventions", JSON.stringify(selected));
            document.getElementById("conventionFeedback").textContent = "";
            renderConventionSort();
            updateNavigation();
        }

        function checkConventionSelections() {
            const selected = getSelectedConventions();
            const feedbackEl = document.getElementById("conventionFeedback");

            if (selected.length < 6) {
                showToast(`Please select 6 conventions first (${selected.length}/6 selected).`);
                return;
            }

            conventionsChecked = true;
            const correctCount = selected.filter(id => {
                const item = mixedConventions.find(m => m.id === id);
                return item && item.isMusical;
            }).length;

            if (correctCount === 6) {
                localStorage.setItem("sitr_conventions_verified", "true");
                showToast("All 6 musical conventions correct!");
            } else {
                localStorage.setItem("sitr_conventions_verified", "false");
                feedbackEl.textContent = `You got ${correctCount} out of 6 right. Deselect the red ones and try swapping them!`;
                feedbackEl.className = "text-xs sm:text-sm font-semibold text-rose-600";
                showToast(`${correctCount}/6 correct — check the highlighted feedback!`);
            }

            renderConventionSort();
            updateNavigation();
        }

        // Module 3: Click-to-Connect Key Terms Matching Logic
        function getMatchedTerms() {
            try {
                return JSON.parse(localStorage.getItem("sitr_matched_terms") || "[]");
            } catch {
                return [];
            }
        }

        function renderMatchGame() {
            const termsCol = document.getElementById("matchTermsCol");
            const defsCol = document.getElementById("matchDefsCol");
            const matched = getMatchedTerms();

            const statusEl = document.getElementById("matchStatus");
            statusEl.textContent = `${matched.length} / ${keyTermsData.length} Matched`;
            statusEl.className = matched.length === keyTermsData.length
                ? "text-xs font-bold px-3 py-1 rounded-full bg-emerald-100 text-emerald-800"
                : "text-xs font-bold px-3 py-1 rounded-full bg-slate-100 text-slate-700";

            termsCol.innerHTML = keyTermsData.map((item, index) => {
                const isMatched = matched.includes(item.id);
                const isSelected = selectedMatchTerm === item.id;
                return `
                    <button type="button" onclick="selectTermToMatch('${item.id}')" ${isMatched ? 'disabled' : ''}
                        class="w-full text-left p-4 rounded-xl border-2 font-bold text-sm transition flex items-center justify-between ${
                            isMatched
                                ? 'bg-emerald-50 border-emerald-500 text-emerald-900 cursor-default'
                                : isSelected
                                    ? 'bg-amber-500 border-amber-600 text-slate-900 shadow-md scale-[1.01]'
                                    : 'bg-slate-900 border-slate-800 text-white hover:border-amber-400'
                        }">
                        <span>${index + 1}. ${item.term}</span>
                        <span class="text-xs font-semibold px-2 py-0.5 rounded-full ${
                            isMatched ? 'bg-emerald-200 text-emerald-900' : isSelected ? 'bg-slate-900 text-amber-400' : 'bg-slate-800 text-slate-300'
                        }">
                            ${isMatched ? '✓ Connected' : isSelected ? 'Selected' : 'Click to select'}
                        </span>
                    </button>
                `;
            }).join("");

            defsCol.innerHTML = shuffledDefinitionsOrder.map(defId => {
                const item = keyTermsData.find(k => k.id === defId);
                const isMatched = matched.includes(item.id);
                return `
                    <button type="button" onclick="selectDefinitionToMatch('${item.id}')" ${isMatched ? 'disabled' : ''}
                        class="w-full text-left p-3.5 rounded-xl border-2 text-xs sm:text-sm leading-relaxed transition ${
                            isMatched
                                ? 'bg-emerald-50 border-emerald-500 text-emerald-950 cursor-default'
                                : selectedMatchTerm
                                    ? 'bg-white border-amber-300 text-slate-800 hover:bg-amber-50 hover:border-amber-500 shadow-sm'
                                    : 'bg-slate-50 border-slate-200 text-slate-700 hover:border-slate-300'
                        }">
                        ${isMatched ? `<span class="block text-xs font-bold text-emerald-700 mb-1">✓ ${item.term}</span>` : ''}
                        <span>${item.definition}</span>
                    </button>
                `;
            }).join("");
        }

        function selectTermToMatch(termId) {
            const matched = getMatchedTerms();
            if (matched.includes(termId)) return;
            selectedMatchTerm = selectedMatchTerm === termId ? null : termId;
            renderMatchGame();
        }

        function selectDefinitionToMatch(defId) {
            const matched = getMatchedTerms();
            if (matched.includes(defId)) return;

            if (!selectedMatchTerm) {
                showToast("Click a Key Term on the left first!");
                return;
            }

            if (selectedMatchTerm === defId) {
                matched.push(defId);
                localStorage.setItem("sitr_matched_terms", JSON.stringify(matched));
                selectedMatchTerm = null;
                showToast("Correct match!");
                renderMatchGame();
                updateNavigation();
            } else {
                showToast("Not a match—read the definition carefully and try again.");
                selectedMatchTerm = null;
                renderMatchGame();
            }
        }

        // Step Completion Gate Checks (6 Modules)
        function isStepComplete(stepIdx) {
            if (stepIdx === 0) {
                const textDone = ["starter_q1", "starter_q2", "starter_q3"]
                    .every(k => (localStorage.getItem("sitr_" + k) || "").trim().length > 0);
                const selected = getSelectedConventions();
                const correctCount = selected.filter(id => {
                    const item = mixedConventions.find(m => m.id === id);
                    return item && item.isMusical;
                }).length;
                return textDone && conventionsChecked && selected.length === 6 && correctCount === 6;
            }
            if (stepIdx === 1) {
                const allAudited = musicalConventions.every((_, idx) => !!localStorage.getItem(`sitr_audit_${idx}`));
                const notesFilled = ["audit_scenes", "audit_extra"]
                    .every(k => (localStorage.getItem("sitr_" + k) || "").trim().length > 0);
                return allAudited && notesFilled;
            }
            if (stepIdx === 2) {
                const allMatched = getMatchedTerms().length === keyTermsData.length;
                const reflectionDone = (localStorage.getItem("sitr_subversion_reflection") || "").trim().length > 0;
                return allMatched && reflectionDone;
            }
            if (stepIdx === 3) {
                return tableConventions.every(r => 
                    (localStorage.getItem(`sitr_${r.id}_desc`) || "").trim().length > 0 &&
                    (localStorage.getItem(`sitr_${r.id}_app`) || "").trim().length > 0 &&
                    (localStorage.getItem(`sitr_${r.id}_status`) || "").trim().length > 0
                );
            }
            if (stepIdx === 4) {
                const hasAnyMgmNote = mgmTopics.some(t => (localStorage.getItem(`sitr_mgm_${t.id}`) || "").trim().length > 0);
                const hasDebbieNote = (localStorage.getItem("sitr_debbie_reynolds") || "").trim().length > 0;
                return hasAnyMgmNote && hasDebbieNote;
            }
            if (stepIdx === 5) {
                return (localStorage.getItem("sitr_exam_essay") || "").trim().length > 0;
            }
            return true;
        }

        function getHighestUnlockedStep() {
            let maxUnlocked = 0;
            for (let i = 0; i < steps.length - 1; i++) {
                if (isStepComplete(i)) {
                    maxUnlocked = i + 1;
                } else {
                    break;
                }
            }
            return maxUnlocked;
        }

        function renderNav() {
            const nav = document.getElementById("navTabs");
            const highestUnlocked = getHighestUnlockedStep();
            nav.innerHTML = steps.map((s, idx) => {
                const isLocked = idx > highestUnlocked;
                const isDone = isStepComplete(idx);
                return `
                    <button onclick="goToStep(${idx})" id="tab-${idx}" ${isLocked ? 'disabled' : ''}
                        class="px-3.5 py-1.5 rounded-lg text-xs font-semibold transition whitespace-nowrap flex items-center gap-1.5 ${
                            idx === currentStep 
                                ? 'bg-amber-500 text-slate-900 shadow' 
                                : isLocked 
                                    ? 'text-slate-500 bg-slate-800/40 cursor-not-allowed opacity-60' 
                                    : 'text-slate-200 hover:bg-slate-700'
                        }">
                        <span>${isLocked ? '🔒' : isDone ? '✓' : ''}</span>
                        <span>${s.title}</span>
                    </button>
                `;
            }).join("");
        }

        function renderChecklist() {
            const container = document.getElementById("conventionsChecklist");
            container.innerHTML = musicalConventions.map((conv, idx) => `
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 p-3.5 rounded-xl bg-slate-50 border border-slate-200 hover:border-amber-300 transition">
                    <span class="text-sm font-medium text-slate-800">${conv}</span>
                    <div class="flex items-center gap-1.5 shrink-0">
                        ${["Adhered", "Subverted", "Not used"].map(opt => `
                            <button type="button" onclick="selectAudit(${idx}, '${opt}')" data-audit-btn="${idx}-${opt}"
                                class="audit-btn-${idx} px-3 py-1 rounded-lg text-xs font-semibold border border-slate-300 bg-white text-slate-600 hover:bg-slate-100 transition">
                                ${opt}
                            </button>
                        `).join("")}
                    </div>
                </div>
            `).join("");
        }

        function selectAudit(idx, value) {
            localStorage.setItem(`sitr_audit_${idx}`, value);
            document.querySelectorAll(`.audit-btn-${idx}`).forEach(btn => {
                btn.classList.remove("bg-amber-500", "text-slate-900", "border-amber-500", "bg-slate-800", "text-white");
                btn.classList.add("bg-white", "text-slate-600", "border-slate-300");
            });
            const active = document.querySelector(`[data-audit-btn="${idx}-${value}"]`);
            if (active) {
                active.classList.remove("bg-white", "text-slate-600", "border-slate-300");
                active.classList.add("bg-amber-500", "text-slate-900", "border-amber-500");
            }
            updateNavigation();
        }

        function renderTable() {
            const tbody = document.getElementById("applicationTableBody");
            tbody.innerHTML = tableConventions.map(row => `
                <tr class="hover:bg-slate-50/80">
                    <td class="p-3 font-semibold text-slate-800 align-top">
                        <div class="flex items-start justify-between gap-1.5">
                            <span>${row.name}</span>
                            <button type="button" onclick="toggleHint('hint-${row.id}')" title="Show hint" class="w-5 h-5 rounded-full bg-amber-100 hover:bg-amber-200 text-amber-800 font-bold text-[11px] flex items-center justify-center shrink-0 transition">?</button>
                        </div>
                        <div id="hint-${row.id}" class="hidden mt-2 bg-amber-50 border border-amber-200 rounded-lg p-2 text-[11px] font-normal text-slate-700 leading-snug">
                            <strong>Hint:</strong> ${row.hint}
                        </div>
                    </td>
                    <td class="p-3 align-top">
                        <textarea data-save="${row.id}_desc" rows="3" class="w-full p-2 rounded-lg border border-slate-300 text-xs focus:ring-2 focus:ring-amber-500" placeholder="Explain what this means..."></textarea>
                    </td>
                    <td class="p-3 align-top">
                        <textarea data-save="${row.id}_app" rows="3" class="w-full p-2 rounded-lg border border-slate-300 text-xs focus:ring-2 focus:ring-amber-500" placeholder="Give a specific example from SITR..."></textarea>
                    </td>
                    <td class="p-3 align-top">
                        <select data-save="${row.id}_status" class="w-full p-2 rounded-lg border border-slate-300 text-xs bg-white focus:ring-2 focus:ring-amber-500">
                            <option value="">Select...</option>
                            <option value="Adheres">Adheres to convention</option>
                            <option value="Subverts">Subverts convention</option>
                            <option value="Both">Both adheres & subverts</option>
                        </select>
                    </td>
                </tr>
            `).join("");
        }

        function renderMgmTopics() {
            const btnContainer = document.getElementById("mgmTopicButtons");
            btnContainer.innerHTML = mgmTopics.map((t, idx) => `
                <button onclick="selectMgmTopic(${idx})" id="mgm-btn-${idx}"
                    class="px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold border transition ${idx === currentMgmTopic ? 'bg-amber-500 text-slate-900 border-amber-500 shadow-sm' : 'bg-white text-slate-700 border-slate-300 hover:bg-slate-50'}">
                    ${t.title}
                </button>
            `).join("");

            const topic = mgmTopics[currentMgmTopic];
            const display = document.getElementById("mgmTopicDisplay");
            display.innerHTML = `
                <div class="flex flex-col lg:flex-row gap-6">
                    <div class="lg:w-1/2 space-y-3">
                        <span class="text-xs uppercase tracking-widest text-amber-400 font-bold">Research Pillar</span>
                        <h3 class="font-serif-title text-2xl font-bold text-white">${topic.title}</h3>
                        <div class="bg-slate-800/80 p-4 rounded-xl border border-slate-700">
                            <p class="text-xs font-semibold text-amber-300 uppercase mb-1">Context Fact File:</p>
                            <p class="text-sm text-slate-200 leading-relaxed">${topic.factFile}</p>
                        </div>
                        <div>
                            <p class="text-xs font-semibold text-slate-400 uppercase mb-1">Key Questions to Answer:</p>
                            <ul class="list-disc list-inside text-xs sm:text-sm text-slate-300 space-y-1">
                                ${topic.prompts.map(p => `<li>${p}</li>`).join("")}
                            </ul>
                        </div>
                    </div>
                    <div class="lg:w-1/2 flex flex-col">
                        <div class="flex items-center justify-between gap-2 mb-2">
                            <label class="text-xs font-semibold text-amber-400 uppercase">Your Research Notes for "${topic.title}":</label>
                            <button type="button" onclick="toggleHint('hint-mgm')" title="Show hint" class="w-6 h-6 rounded-full bg-amber-500 hover:bg-amber-400 text-slate-900 font-bold text-xs flex items-center justify-center shrink-0 transition">?</button>
                        </div>
                        <div id="hint-mgm" class="hidden bg-slate-800 border border-amber-400/50 rounded-lg p-2.5 text-xs text-amber-100 mb-2">
                            <strong>Hint:</strong> Use the Fact File on the left to answer the three bulleted questions in your own words, and connect it back to why <em>Singin' in the Rain</em> (1952) was so successful.
                        </div>
                        <textarea id="mgm-note-${topic.id}" oninput="saveMgmNote('${topic.id}', this.value)" rows="8" 
                            class="w-full flex-grow p-3.5 rounded-xl bg-slate-800 border border-slate-600 text-white placeholder-slate-400 text-sm focus:ring-2 focus:ring-amber-400 focus:border-amber-400" 
                            placeholder="Summarise your findings using the Fact File and your own research to answer the prompts...">${localStorage.getItem('sitr_mgm_' + topic.id) || ''}</textarea>
                    </div>
                </div>
            `;
        }

        function selectMgmTopic(idx) {
            currentMgmTopic = idx;
            renderMgmTopics();
        }

        function saveMgmNote(topicId, val) {
            localStorage.setItem('sitr_mgm_' + topicId, val);
            updateNavigation();
        }

        // Step Navigation Logic
        function goToStep(index) {
            const highestUnlocked = getHighestUnlockedStep();
            if (index > highestUnlocked) {
                showToast("Please complete all tasks in the current module before moving on.");
                return;
            }
            document.querySelectorAll(".lesson-step").forEach((sec, idx) => {
                sec.classList.toggle("hidden", idx !== index);
            });
            currentStep = index;
            updateNavigation();
            window.scrollTo({ top: 0, behavior: "smooth" });
        }

        function changeStep(delta) {
            const next = currentStep + delta;
            if (delta > 0 && !isStepComplete(currentStep)) {
                showToast("Complete all tasks in this module before moving to the next section.");
                return;
            }
            if (next >= 0 && next < steps.length) {
                goToStep(next);
            }
        }

        function updateNavigation() {
            renderNav();

            document.getElementById("prevBtn").disabled = currentStep === 0;
            const nextBtn = document.getElementById("nextBtn");
            const canAdvance = isStepComplete(currentStep);

            if (currentStep === steps.length - 1) {
                nextBtn.textContent = "Finish & Download PDF ✓";
                nextBtn.disabled = false;
                nextBtn.className = "px-6 py-2.5 rounded-xl bg-amber-500 text-slate-900 font-bold text-sm hover:bg-amber-400 shadow transition";
                nextBtn.onclick = downloadPDF;
            } else {
                nextBtn.textContent = canAdvance ? "Next Module →" : "Complete All Tasks to Continue 🔒";
                nextBtn.disabled = !canAdvance;
                nextBtn.className = canAdvance 
                    ? "px-6 py-2.5 rounded-xl bg-slate-900 text-white font-semibold text-sm hover:bg-slate-800 shadow transition"
                    : "px-6 py-2.5 rounded-xl bg-slate-300 text-slate-500 font-semibold text-sm cursor-not-allowed transition";
                nextBtn.onclick = () => changeStep(1);
            }

            const pct = Math.round(((currentStep + 1) / steps.length) * 100);
            document.getElementById("progressBar").style.width = `${pct}%`;
            document.getElementById("progressText").textContent = `${currentStep + 1}/${steps.length}`;
        }

        // Auto-save & Load Logic
        function loadSavedData() {
            document.querySelectorAll("[data-save]").forEach(el => {
                const key = "sitr_" + el.getAttribute("data-save");
                const saved = localStorage.getItem(key);
                if (saved) el.value = saved;

                const eventType = el.tagName === "SELECT" ? "change" : "input";
                el.addEventListener(eventType, () => {
                    localStorage.setItem(key, el.value);
                    if (el.id === "examEssay") updateWordCount();
                    updateNavigation();
                });
            });

            // Restore checklist buttons
            musicalConventions.forEach((_, idx) => {
                const savedAudit = localStorage.getItem(`sitr_audit_${idx}`);
                if (savedAudit) selectAudit(idx, savedAudit);
            });

            updateWordCount();
            updateNavigation();
        }

        function updateWordCount() {
            const text = document.getElementById("examEssay").value.trim();
            const count = text ? text.split(/\s+/).length : 0;
            document.getElementById("wordCount").textContent = `${count} word${count === 1 ? '' : 's'}`;
        }

        // Multi-Page PDF Generation using jsPDF
        function downloadPDF() {
            if (!window.jspdf || !window.jspdf.jsPDF) {
                showToast("PDF generator is still loading—please try again in a second.");
                return;
            }

            const { jsPDF } = window.jspdf;
            const doc = new jsPDF({ unit: "mm", format: "a4" });
            const pageWidth = doc.internal.pageSize.getWidth();
            const pageHeight = doc.internal.pageSize.getHeight();
            const margin = 15;
            const maxLineWidth = pageWidth - margin * 2;
            let y = 20;

            function checkPageBreak(neededHeight) {
                if (y + neededHeight > pageHeight - 18) {
                    doc.addPage();
                    y = 20;
                }
            }

            function addSectionBanner(title) {
                checkPageBreak(14);
                doc.setFillColor(15, 23, 42); // Slate 900
                doc.roundedRect(margin, y, maxLineWidth, 8, 1.5, 1.5, "F");
                doc.setTextColor(251, 191, 36); // Amber 400
                doc.setFont("helvetica", "bold");
                doc.setFontSize(10.5);
                doc.text(title, margin + 3, y + 5.5);
                y += 12;
                doc.setTextColor(15, 23, 42);
            }

            function addQA(label, answer) {
                doc.setFont("helvetica", "bold");
                doc.setFontSize(9.5);
                doc.setTextColor(30, 41, 59);
                const labelLines = doc.splitTextToSize(label, maxLineWidth);
                checkPageBreak(labelLines.length * 4.5 + 8);
                doc.text(labelLines, margin, y);
                y += labelLines.length * 4.5 + 1;

                doc.setFont("helvetica", "normal");
                doc.setFontSize(9.5);
                doc.setTextColor(51, 65, 85);
                const ansText = (answer && answer.trim()) ? answer.trim() : "[Not completed]";
                const ansLines = doc.splitTextToSize(ansText, maxLineWidth - 4);
                checkPageBreak(ansLines.length * 4.5 + 5);
                doc.text(ansLines, margin + 2, y);
                y += ansLines.length * 4.5 + 5;
            }

            // Document Header Banner
            doc.setFillColor(15, 23, 42);
            doc.rect(0, 0, pageWidth, 28, "F");
            doc.setTextColor(251, 191, 36);
            doc.setFont("helvetica", "bold");
            doc.setFontSize(16);
            doc.text("Singin' in the Rain Genre Workbook", margin, 12);

            doc.setTextColor(226, 232, 240);
            doc.setFont("helvetica", "normal");
            doc.setFontSize(9.5);
            doc.text(`Student: ${studentEmail || "Not signed in"}   |   Date: ${new Date().toLocaleDateString("en-GB")}`, margin, 21);
            y = 36;

            // Module 1
            addSectionBanner("MODULE 1: STARTER — FOUNDATIONS OF GENRE");
            addQA("1. What is a 'convention' in Film Studies?", localStorage.getItem("sitr_starter_q1"));
            addQA("2. What genre (or sub-genre) is Singin' in the Rain?", localStorage.getItem("sitr_starter_q2"));
            addQA("3. List 3–4 typical conventions of the Musical genre:", localStorage.getItem("sitr_starter_q3"));
            const selectedIds = getSelectedConventions();
            const selectedNames = selectedIds
                .map(id => mixedConventions.find(m => m.id === id)?.text)
                .filter(Boolean)
                .join("; ");
            addQA("4. Selected Musical Conventions (6/6):", selectedNames);

            // Module 2
            addSectionBanner("MODULE 2: MUSICAL FILM CONVENTIONS AUDIT");
            musicalConventions.forEach((conv, idx) => {
                const status = localStorage.getItem(`sitr_audit_${idx}`) || "Unanswered";
                addQA(`• ${conv}`, `Status: ${status}`);
            });
            addQA("3 Conventions & Suggested Scenes/Sequences in SITR:", localStorage.getItem("sitr_audit_scenes"));
            addQA("Additional Musical Conventions Suggested:", localStorage.getItem("sitr_audit_extra"));

            // Module 3
            doc.addPage();
            y = 20;
            addSectionBanner("MODULE 3: SUBVERTING THE GENRE & KEY TERMINOLOGY");
            const matched = getMatchedTerms();
            const termsSummary = keyTermsData
                .map(k => `${k.term} (${matched.includes(k.id) ? "Matched ✓" : "Unmatched"}): ${k.definition}`)
                .join("\n");
            addQA("Key Terminology Matching:", termsSummary);
            addQA("Backstage Mechanics & Suspension of Disbelief Reflection:", localStorage.getItem("sitr_subversion_reflection"));

            // Module 4
            addSectionBanner("MODULE 4: GENRE CONVENTIONS APPLICATION TABLE");
            tableConventions.forEach(row => {
                const status = localStorage.getItem(`sitr_${row.id}_status`) || "Unselected";
                const desc = localStorage.getItem(`sitr_${row.id}_desc`) || "N/A";
                const app = localStorage.getItem(`sitr_${row.id}_app`) || "N/A";
                addQA(`${row.name} [${status}]`, `Description: ${desc}\nSITR Moment: ${app}`);
            });

            // Module 5
            doc.addPage();
            y = 20;
            addSectionBanner("MODULE 5: INSTITUTIONAL CONTEXT — MGM & THE FREED UNIT");
            mgmTopics.forEach(t => {
                const note = localStorage.getItem(`sitr_mgm_${t.id}`);
                if (note && note.trim()) {
                    addQA(`Research Pillar — ${t.title}:`, note);
                }
            });
            addQA("Blended Learning Reflection — Debbie Reynolds (Kathy Selden):", localStorage.getItem("sitr_debbie_reynolds"));

            // Module 6
            addSectionBanner("MODULE 6: EXAM PRACTICE QUESTION [10 MARKS]");
            addQA("Explore how genre conventions are used in the film you have studied [10 Marks]:", localStorage.getItem("sitr_exam_essay"));

            // Page Numbers Footer
            const totalPages = doc.internal.getNumberOfPages();
            for (let p = 1; p <= totalPages; p++) {
                doc.setPage(p);
                doc.setFont("helvetica", "normal");
                doc.setFontSize(8);
                doc.setTextColor(148, 163, 184);
                doc.text(`Singin' in the Rain Genre Workbook • ${studentEmail || "Student"}`, margin, pageHeight - 8);
                doc.text(`Page ${p} of ${totalPages}`, pageWidth - margin - 18, pageHeight - 8);
            }

            const safeName = (studentEmail || "student").split("@")[0].replace(/[^a-z0-9_-]/gi, "_");
            doc.save(`SITR_Genre_Workbook_${safeName}.pdf`);
            showToast("Multi-page PDF downloaded! Ready to upload to Google Classroom.");
        }

        function showToast(msg) {
            const toast = document.getElementById("toast");
            document.getElementById("toastMsg").textContent = msg;
            toast.classList.remove("translate-y-24", "opacity-0");
            setTimeout(() => {
                toast.classList.add("translate-y-24", "opacity-0");
            }, 3500);
        }
    </script>
</body>
</html>
