<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cristal Ártico: La Superinteligencia en la Era de la Singularidad</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Tipografía Nórdica / Técnica: Sora, Plus Jakarta Sans & Fira Code -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&family=Sora:wght@600;700;800&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- html2pdf para exportar el informe a PDF -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        display: ['"Sora"', 'sans-serif'],
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                        mono: ['"Fira Code"', 'monospace'],
                    },
                    colors: {
                        fjord: '#061322',
                        fjordDeep: '#040C16',
                        glacierCard: 'rgba(13, 33, 56, 0.72)',
                        auroraCyan: '#38BDF8',
                        iceMint: '#34D399',
                        polarFrost: '#E0F2FE'
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #040C16;
            color: #F0F9FF;
            overflow-x: hidden;
            background-image:
                radial-gradient(circle at 80% 10%, rgba(56, 189, 248, 0.16), transparent 42%),
                radial-gradient(circle at 12% 85%, rgba(52, 211, 153, 0.11), transparent 45%);
        }
        .arctic-panel {
            background: rgba(13, 33, 56, 0.72);
            backdrop-filter: blur(16px);
            border: 1px solid rgba(186, 230, 253, 0.16);
            border-radius: 20px;
            transition: border-color 0.25s ease, transform 0.25s ease;
        }
        .arctic-panel:hover {
            border-color: rgba(56, 189, 248, 0.45);
        }
        .arctic-btn {
            transition: transform 0.16s ease, filter 0.16s ease;
        }
        .arctic-btn:active {
            transform: scale(0.97);
        }
        #pulse-canvas {
            width: 100%;
            height: 100%;
            display: block;
        }
    </style>
</head>
<body class="font-sans antialiased min-h-screen flex flex-col selection:bg-auroraCyan selection:text-fjordDeep">

    <!-- Notificación Toast Ártica (sin alert()) -->
    <div id="arctic-toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- ========================================================= -->
    <!-- CABECERA CRISTAL ÁRTICO                                   -->
    <!-- ========================================================= -->
    <header class="sticky top-0 z-40 border-b border-sky-200/15 bg-fjordDeep/85 backdrop-blur-md">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
            <!-- Logo de Versión -->
            <div class="flex items-center gap-3">
                <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-auroraCyan to-iceMint text-fjordDeep font-display font-extrabold text-sm flex items-center justify-center shadow-md shadow-auroraCyan/20">
                    06
                </div>
                <div class="leading-tight">
                    <span class="font-display font-extrabold text-sm sm:text-base tracking-tight text-white block">SINGULARIDAD<span class="text-auroraCyan">.ÁRTICO</span></span>
                    <span class="font-mono text-[10px] uppercase tracking-widest text-sky-300/80">ESTACIÓN DE ANÁLISIS ASI</span>
                </div>
            </div>

            <!-- Pestañas de Navegación Escritorio -->
            <nav class="hidden md:flex items-center gap-1.5 bg-fjord/90 p-1 rounded-2xl border border-sky-200/15 font-mono text-xs">
                <button onclick="switchArcticTab('radar')" id="atab-radar" class="px-4 py-2 rounded-xl bg-auroraCyan text-fjordDeep font-bold transition-all">
                    01. Radar & Concepto
                </button>
                <button onclick="switchArcticTab('informe')" id="atab-informe" class="px-4 py-2 rounded-xl text-sky-200/80 hover:text-white transition-all">
                    02. Fuentes & PDF
                </button>
                <button onclick="switchArcticTab('guion')" id="atab-guion" class="px-4 py-2 rounded-xl text-sky-200/80 hover:text-white transition-all">
                    03. Guion Avatar (2m)
                </button>
            </nav>

            <!-- Botón Directo a PDF -->
            <button onclick="exportArcticPDF()" class="arctic-btn px-3.5 py-2 rounded-xl bg-gradient-to-r from-auroraCyan to-iceMint text-fjordDeep font-mono text-xs font-bold uppercase flex items-center gap-1.5 shadow-md shadow-auroraCyan/15">
                <i data-lucide="file-down" class="w-4 h-4"></i>
                <span class="hidden sm:inline">Bajar .PDF</span>
                <span class="sm:hidden">PDF</span>
            </button>
        </div>

        <!-- Barra de Navegación Móvil -->
        <div class="md:hidden grid grid-cols-3 border-t border-sky-200/15 bg-fjord/95 font-mono text-[11px] font-bold text-center">
            <button onclick="switchArcticTab('radar')" id="amtab-radar" class="py-2.5 bg-auroraCyan text-fjordDeep">01. Radar</button>
            <button onclick="switchArcticTab('informe')" id="amtab-informe" class="py-2.5 text-sky-200/80">02. PDF</button>
            <button onclick="switchArcticTab('guion')" id="amtab-guion" class="py-2.5 text-sky-200/80">03. 2 Min</button>
        </div>
    </header>

    <!-- ========================================================= -->
    <!-- CONTENIDO PRINCIPAL                                       -->
    <!-- ========================================================= -->
    <main class="flex-grow max-w-7xl w-full mx-auto px-4 sm:px-6 py-8">

        <!-- VISTA 1: RADAR DE SINGULARIDAD + CONCEPTO -->
        <section id="aview-radar" class="space-y-6">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">

                <!-- Bloque Principal de Concepto (7 cols) -->
                <div class="lg:col-span-7 arctic-panel p-6 sm:p-9 flex flex-col justify-between space-y-6">
                    <div class="space-y-4">
                        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-iceMint/15 border border-iceMint/35 text-iceMint font-mono text-xs">
                            <span class="w-2 h-2 rounded-full bg-iceMint animate-pulse"></span>
                            AUTOMEJORA SIN AYUDA HUMANA
                        </div>
                        <h1 class="font-display text-3xl sm:text-5xl font-extrabold leading-[1.06] text-white">
                            La Superinteligencia en la Era de la <span class="text-auroraCyan">Singularidad</span>
                        </h1>
                        <p class="text-sky-100/90 text-sm sm:text-base leading-relaxed">
                            Imagina el instante exacto en el futuro cercano en que la Inteligencia Artificial deja de ser una simple herramienta programada por nosotros y se vuelve tan avanzada que puede <strong class="text-white">mejorarse a sí misma sin ayuda humana</strong>, creando una <strong class="text-iceMint">Superinteligencia</strong> millones de veces más lista que todas las mentes de la Tierra juntas.
                        </p>
                        <p class="text-sky-200/75 text-sm leading-relaxed">
                            Según empresarios tecnológicos como <strong class="text-auroraCyan">Elon Musk</strong>, este avance ya ha llegado y está redefiniendo el ritmo de evolución científica, económica y humana.
                        </p>
                    </div>

                    <div class="flex flex-wrap gap-3 pt-2">
                        <button onclick="switchArcticTab('informe')" class="arctic-btn px-5 py-3 rounded-xl bg-auroraCyan text-fjordDeep font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <i data-lucide="book-open" class="w-4 h-4"></i>
                            <span>Fuentes y Documento .PDF</span>
                        </button>
                        <button onclick="switchArcticTab('guion')" class="arctic-btn px-5 py-3 rounded-xl bg-white/10 hover:bg-white/15 border border-sky-200/20 text-white font-mono text-xs font-semibold uppercase flex items-center gap-2">
                            <i data-lucide="video" class="w-4 h-4 text-iceMint"></i>
                            <span>Guion Avatar (Máx. 2 Min)</span>
                        </button>
                    </div>
                </div>

                <!-- Bloque Simulador de Pulsos Radiales en Canvas 2D (5 cols) -->
                <div class="lg:col-span-5 arctic-panel p-6 flex flex-col justify-between space-y-4">
                    <div class="flex items-center justify-between font-mono text-xs">
                        <span class="text-auroraCyan font-bold uppercase">RADAR DE EXPANSIÓN ASI</span>
                        <span id="radar-stage-badge" class="px-2.5 py-0.5 rounded-full bg-iceMint/15 text-iceMint border border-iceMint/35">
                            ACELERACIÓN ×10⁵
                        </span>
                    </div>

                    <div class="h-48 w-full rounded-2xl bg-fjordDeep/90 border border-sky-200/15 overflow-hidden relative">
                        <canvas id="pulse-canvas"></canvas>
                    </div>

                    <div class="space-y-2.5">
                        <div class="flex justify-between font-mono text-xs text-sky-200/80">
                            <span>TASA DE AUTOMEJORA</span>
                            <span id="radar-rate-label" class="text-auroraCyan font-semibold">66% // Recursiva</span>
                        </div>
                        <input type="range" id="radar-slider" min="10" max="100" value="66" class="w-full accent-auroraCyan cursor-pointer">
                        <p id="radar-caption" class="text-xs text-sky-100/80 leading-relaxed bg-fjordDeep/70 p-3 rounded-xl border border-sky-200/10">
                            Cada ciclo de automejora comprime el tiempo necesario para la siguiente optimización, acercando la inteligencia digital a millones de veces la suma humana.
                        </p>
                    </div>
                </div>

            </div>

            <!-- Tres Pilares Conceptuales -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <div class="arctic-panel p-6 space-y-3 border-t-2 border-t-auroraCyan">
                    <div class="w-10 h-10 rounded-xl bg-auroraCyan/15 text-auroraCyan flex items-center justify-center">
                        <i data-lucide="cpu" class="w-5 h-5"></i>
                    </div>
                    <h2 class="font-display text-lg font-bold text-white">Más Allá de una Herramienta</h2>
                    <p class="text-xs sm:text-sm text-sky-200/80 leading-relaxed">
                        La IA deja de ser un instrumento pasivo controlado exclusivamente por programación humana directa para asumir su propia mejora continua.
                    </p>
                </div>

                <div class="arctic-panel p-6 space-y-3 border-t-2 border-t-iceMint">
                    <div class="w-10 h-10 rounded-xl bg-iceMint/15 text-iceMint flex items-center justify-center">
                        <i data-lucide="sparkles" class="w-5 h-5"></i>
                    </div>
                    <h2 class="font-display text-lg font-bold text-white">Superinteligencia (10⁶×)</h2>
                    <p class="text-xs sm:text-sm text-sky-200/80 leading-relaxed">
                        Una capacidad intelectual millones de veces superior a la de todas las mentes de la Tierra juntas, con impacto transversal en ciencia y sociedad.
                    </p>
                </div>

                <div class="arctic-panel p-6 space-y-3 border-t-2 border-t-sky-400">
                    <div class="w-10 h-10 rounded-xl bg-sky-400/15 text-sky-300 flex items-center justify-center">
                        <i data-lucide="compass" class="w-5 h-5"></i>
                    </div>
                    <h2 class="font-display text-lg font-bold text-white">Postura de Elon Musk</h2>
                    <p class="text-xs sm:text-sm text-sky-200/80 leading-relaxed">
                        Empresarios tecnológicos como Elon Musk sostienen que este avance ya ha llegado, impulsado por la escala del cómputo y los modelos avanzados.
                    </p>
                </div>
            </div>
        </section>

        <!-- VISTA 2: INVESTIGACIÓN CON FUENTES REALES + EXPORTADOR PDF -->
        <section id="aview-informe" class="hidden space-y-6">
            <div class="arctic-panel p-6 sm:p-8 space-y-6">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b border-sky-200/15 pb-5">
                    <div>
                        <span class="font-mono text-xs uppercase text-iceMint">ENTREGABLE 01 // DOCUMENTO .PDF CON FUENTES</span>
                        <h2 class="font-display text-2xl sm:text-3xl font-bold text-white mt-1">Investigación y Exportación a PDF</h2>
                    </div>
                    <div class="flex flex-wrap gap-2.5">
                        <button onclick="runArcticResearch()" id="btn-arctic-research" class="arctic-btn px-4 py-2.5 rounded-xl bg-auroraCyan text-fjordDeep font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <i data-lucide="search" class="w-4 h-4"></i>
                            <span>Investigar con IA</span>
                        </button>
                        <button onclick="exportArcticPDF()" class="arctic-btn px-4 py-2.5 rounded-xl bg-iceMint text-fjordDeep font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <i data-lucide="download" class="w-4 h-4"></i>
                            <span>Descargar .PDF</span>
                        </button>
                    </div>
                </div>

                <!-- Controles de Consulta y Datos del Estudiante -->
                <div class="grid grid-cols-1 md:grid-cols-12 gap-4">
                    <div class="md:col-span-6">
                        <label class="font-mono text-xs text-sky-200/80 block mb-1">Tema a investigar:</label>
                        <input type="text" id="arctic-query-input" value="La Singularidad Tecnológica, automejora recursiva de la IA y las declaraciones de Elon Musk sobre la llegada de la Superinteligencia" class="w-full bg-fjordDeep border border-sky-200/20 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-auroraCyan">
                    </div>
                    <div class="md:col-span-3">
                        <label class="font-mono text-xs text-sky-200/80 block mb-1">Nombre del Estudiante:</label>
                        <input type="text" id="arctic-student-input" value="Estudiante Investigador" oninput="syncArcticPDFHeader()" class="w-full bg-fjordDeep border border-sky-200/20 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-auroraCyan">
                    </div>
                    <div class="md:col-span-3">
                        <label class="font-mono text-xs text-sky-200/80 block mb-1">Asignatura:</label>
                        <input type="text" id="arctic-course-input" value="Inteligencia Artificial" oninput="syncArcticPDFHeader()" class="w-full bg-fjordDeep border border-sky-200/20 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-auroraCyan">
                    </div>
                </div>

                <!-- Hoja Blanca Formateada para Exportar a PDF -->
                <div class="bg-fjordDeep/80 p-4 sm:p-7 rounded-2xl border border-sky-200/15">
                    <div id="arctic-pdf-sheet" class="bg-white text-slate-900 max-w-4xl mx-auto p-6 sm:p-10 rounded-xl shadow-2xl space-y-5">
                        <div class="border-b-2 border-sky-900 pb-4 flex flex-col sm:flex-row sm:items-end justify-between gap-3">
                            <div>
                                <span class="font-mono text-xs font-bold uppercase text-sky-700">Informe de Investigación Académica</span>
                                <h3 class="font-display text-2xl sm:text-3xl font-extrabold text-slate-900 mt-1">La Superinteligencia en la Era de la Singularidad</h3>
                            </div>
                            <div class="font-mono text-xs text-slate-600 sm:text-right">
                                <div><strong>Estudiante:</strong> <span id="arctic-pdf-author">Estudiante Investigador</span></div>
                                <div><strong>Curso:</strong> <span id="arctic-pdf-course">Inteligencia Artificial</span></div>
                            </div>
                        </div>

                        <div id="arctic-pdf-body" class="space-y-3.5 text-sm text-slate-800 leading-relaxed">
                            <p><strong>1. ¿Qué es la Singularidad Tecnológica?:</strong> Es el punto de inflexión en el futuro cercano en el que la Inteligencia Artificial deja de ser una simple herramienta programada por nosotros y adquiere la capacidad de mejorarse a sí misma sin ayuda humana. Planteado por pensadores y científicos como I. J. Good (1965), Vernor Vinge (1993) y Ray Kurzweil, este concepto señala una aceleración histórica sin precedentes.</p>
                            <p><strong>2. Automejora Recursiva y Superinteligencia:</strong> Cuando una IA logra analizar y reescribir su propio código fuente, cada nueva iteración diseña otra versión más avanzada en ciclos cada vez más breves. Así surge una <em>Superinteligencia</em> millones de veces más lista que todas las mentes de la Tierra juntas.</p>
                            <p><strong>3. Postura de Empresarios Tecnológicos (Elon Musk):</strong> Líderes como Elon Musk (fundador de xAI) sostienen que este avance ya ha llegado. El crecimiento acelerado del poder de cómputo y las capacidades de razonamiento autónomo indican que la inteligencia artificial superará pronto la capacidad colectiva humana.</p>
                            <p><strong>4. Oportunidades y Alineación Ética:</strong> Una Superinteligencia puede impulsar avances decisivos en ciencia, salud y energía, pero exige asegurar su alineación ética para proteger y beneficiar a toda la humanidad.</p>
                        </div>

                        <div class="pt-4 border-t border-slate-300">
                            <h4 class="font-mono text-xs font-bold uppercase text-sky-900 mb-2">Fuentes de Información Consultadas</h4>
                            <ul id="arctic-pdf-sources" class="space-y-1.5 text-xs text-slate-700 list-disc pl-5">
                                <li><strong>Good, I. J. (1965).</strong> <em>Speculations Concerning the First Ultraintelligent Machine</em>. Advances in Computers, Vol. 6.</li>
                                <li><strong>Vinge, V. (1993).</strong> <em>The Coming Technological Singularity</em>. NASA Vision-21 Symposium.</li>
                                <li><strong>Kurzweil, R. (2024).</strong> <em>The Singularity Is Nearer: When We Merge with AI</em>. Viking Press.</li>
                                <li><strong>Bostrom, N. (2014).</strong> <em>Superintelligence: Paths, Dangers, Strategies</em>. Oxford University Press.</li>
                                <li><strong>Musk, E. (2024–2026).</strong> Conferencias sobre xAI, supercomputación y la llegada de la Superinteligencia Artificial.</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- VISTA 3: GUION PARA AVATAR Y VOZ CLONADA (MÁX. 2 MIN) -->
        <section id="aview-guion" class="hidden space-y-6">
            <div class="arctic-panel p-6 sm:p-8 space-y-6">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b border-sky-200/15 pb-5">
                    <div>
                        <span class="font-mono text-xs uppercase text-auroraCyan">ENTREGABLE 02 // VIDEO CON AVATAR + VOZ CLONADA (MÁX. 2 MIN)</span>
                        <h2 class="font-display text-2xl sm:text-3xl font-bold text-white mt-1">Guion Cronometrado y Apoyo Multimedia</h2>
                    </div>
                    <div class="flex flex-wrap gap-2.5">
                        <button onclick="generateArcticScript()" id="btn-arctic-script" class="arctic-btn px-4 py-2.5 rounded-xl bg-iceMint text-fjordDeep font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <i data-lucide="sparkles" class="w-4 h-4"></i>
                            <span>Nuevo Guion con IA</span>
                        </button>
                        <button onclick="copyArcticScript()" class="arctic-btn px-4 py-2.5 rounded-xl bg-auroraCyan text-fjordDeep font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <i data-lucide="copy" class="w-4 h-4"></i>
                            <span>Copiar Guion</span>
                        </button>
                    </div>
                </div>

                <!-- Contadores de Tiempo y Voz -->
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 font-mono text-xs">
                    <div class="p-3.5 rounded-2xl bg-fjordDeep border border-sky-200/15 flex items-center justify-between">
                        <span class="text-sky-200/70">DURACIÓN ESTIMADA:</span>
                        <span id="arctic-time-badge" class="text-iceMint font-bold text-sm">01:39 / 02:00 MAX</span>
                    </div>
                    <div class="p-3.5 rounded-2xl bg-fjordDeep border border-sky-200/15 flex items-center justify-between">
                        <span class="text-sky-200/70">PALABRAS:</span>
                        <span id="arctic-words-badge" class="text-white font-bold text-sm">223 palabras</span>
                    </div>
                    <button onclick="toggleArcticVoice()" id="btn-arctic-voice" class="arctic-btn p-3.5 rounded-2xl bg-auroraCyan/15 hover:bg-auroraCyan/25 border border-auroraCyan/40 text-auroraCyan font-bold uppercase flex items-center justify-center gap-2">
                        <i data-lucide="volume-2" class="w-4 h-4"></i>
                        <span>Escuchar Lectura Demo</span>
                    </button>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                    <div class="lg:col-span-7">
                        <textarea id="arctic-script-area" rows="10" oninput="recalcArcticScript()" class="w-full bg-fjordDeep border border-sky-200/20 rounded-2xl p-5 text-sm text-sky-50 leading-relaxed focus:outline-none focus:border-auroraCyan">Hola. Hoy quiero compartir contigo mi investigación sobre la Superinteligencia en la era de la Singularidad.

Imagina el momento exacto en el futuro cercano en que la Inteligencia Artificial deja de ser una simple herramienta programada por nosotros y se vuelve tan avanzada que puede mejorarse a sí misma sin ayuda humana. Al reescribir su propio código, cada nueva versión crea otra más inteligente en cuestión de minutos.

De este proceso nace una Superinteligencia: una mente millones de veces más lista que todas las mentes de la Tierra juntas. Según empresarios tecnológicos como Elon Musk, este avance ya ha llegado y lo estamos viendo con el crecimiento acelerado de la inteligencia artificial.

Para nosotros, la Singularidad puede traer grandes avances científicos y médicos, siempre que sepamos guiar su desarrollo con responsabilidad y ética.

Muchas gracias por ver este video.</textarea>
                    </div>

                    <div class="lg:col-span-5 space-y-3 font-mono text-xs">
                        <div class="p-3.5 rounded-2xl bg-fjordDeep border border-sky-200/15">
                            <span class="text-auroraCyan font-bold">00:00 - 00:22 // ESCENA 1</span>
                            <p class="font-sans text-sky-100/80 mt-1">Tu avatar con voz clonada presenta el concepto de Singularidad.</p>
                        </div>
                        <div class="p-3.5 rounded-2xl bg-fjordDeep border border-sky-200/15">
                            <span class="text-iceMint font-bold">00:22 - 00:55 // ESCENA 2</span>
                            <p class="font-sans text-sky-100/80 mt-1">Gráfico de automejora recursiva y el radar de expansión de esta estación.</p>
                        </div>
                        <div class="p-3.5 rounded-2xl bg-fjordDeep border border-sky-200/15">
                            <span class="text-auroraCyan font-bold">00:55 - 01:22 // ESCENA 3</span>
                            <p class="font-sans text-sky-100/80 mt-1">Imágenes de supercomputación y referencia a Elon Musk y la Superinteligencia.</p>
                        </div>
                        <div class="p-3.5 rounded-2xl bg-fjordDeep border border-sky-200/15">
                            <span class="text-iceMint font-bold">01:22 - 01:39 // ESCENA 4</span>
                            <p class="font-sans text-sky-100/80 mt-1">Cierre con tu avatar destacando la ética y el impacto en la humanidad.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <script>
        lucide.createIcons();
        const apiKey = "";

        // Notificación tipo toast (sin alert())
        function arcticNotify(msg) {
            const box = document.getElementById('arctic-toast-container');
            const el = document.createElement('div');
            el.className = 'pointer-events-auto bg-fjord border border-auroraCyan text-white px-4 py-2.5 rounded-xl font-mono text-xs font-semibold shadow-xl transition-all duration-300 opacity-0 translate-y-2';
            el.textContent = msg;
            box.appendChild(el);
            requestAnimationFrame(() => el.classList.remove('opacity-0', 'translate-y-2'));
            setTimeout(() => {
                el.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => el.remove(), 300);
            }, 3200);
        }

        // Navegación entre pestañas
        function switchArcticTab(tabName) {
            ['radar', 'informe', 'guion'].forEach(t => {
                document.getElementById(`aview-${t}`).classList.add('hidden');
                const dBtn = document.getElementById(`atab-${t}`);
                const mBtn = document.getElementById(`amtab-${t}`);
                if (dBtn) {
                    dBtn.classList.remove('bg-auroraCyan', 'text-fjordDeep', 'font-bold');
                    dBtn.classList.add('text-sky-200/80');
                }
                if (mBtn) {
                    mBtn.classList.remove('bg-auroraCyan', 'text-fjordDeep');
                    mBtn.classList.add('text-sky-200/80');
                }
            });

            document.getElementById(`aview-${tabName}`).classList.remove('hidden');
            const activeD = document.getElementById(`atab-${tabName}`);
            const activeM = document.getElementById(`amtab-${tabName}`);
            if (activeD) {
                activeD.classList.remove('text-sky-200/80');
                activeD.classList.add('bg-auroraCyan', 'text-fjordDeep', 'font-bold');
            }
            if (activeM) {
                activeM.classList.remove('text-sky-200/80');
                activeM.classList.add('bg-auroraCyan', 'text-fjordDeep');
            }
        }

        // ==========================================
        // RADAR DE PULSOS EXPANSIVOS EN CANVAS 2D
        // ==========================================
        const pulseCanvas = document.getElementById('pulse-canvas');
        const pulseCtx = pulseCanvas.getContext('2d');
        let autoRate = 66;
        let rings = [];
        let spawnTimer = 0;

        function resizePulseCanvas() {
            if (!pulseCanvas.parentElement) return;
            pulseCanvas.width = pulseCanvas.parentElement.clientWidth;
            pulseCanvas.height = pulseCanvas.parentElement.clientHeight;
        }

        function drawRadarPulse() {
            if (!pulseCtx) return;
            pulseCtx.fillStyle = 'rgba(4, 12, 22, 0.28)';
            pulseCtx.fillRect(0, 0, pulseCanvas.width, pulseCanvas.height);

            const cx = pulseCanvas.width / 2;
            const cy = pulseCanvas.height / 2;
            const speed = 0.7 + (autoRate / 100) * 2.8;
            const interval = Math.max(12, Math.round(45 - (autoRate / 100) * 30));

            spawnTimer++;
            if (spawnTimer >= interval) {
                spawnTimer = 0;
                rings.push({
                    r: 8,
                    alpha: 0.9,
                    color: rings.length % 2 === 0 ? '#38BDF8' : '#34D399'
                });
            }

            // Dibujar y actualizar ondas expansivas
            for (let i = rings.length - 1; i >= 0; i--) {
                const ring = rings[i];
                ring.r += speed;
                ring.alpha -= 0.008 * (0.6 + autoRate / 100);

                if (ring.alpha <= 0) {
                    rings.splice(i, 1);
                    continue;
                }

                pulseCtx.beginPath();
                pulseCtx.arc(cx, cy, ring.r, 0, Math.PI * 2);
                pulseCtx.strokeStyle = ring.color;
                pulseCtx.globalAlpha = Math.max(0, ring.alpha);
                pulseCtx.lineWidth = 2;
                pulseCtx.stroke();
                pulseCtx.globalAlpha = 1;
            }

            // Núcleo central brillante
            pulseCtx.beginPath();
            pulseCtx.arc(cx, cy, 7 + (autoRate / 100) * 6, 0, Math.PI * 2);
            pulseCtx.fillStyle = '#E0F2FE';
            pulseCtx.fill();

            requestAnimationFrame(drawRadarPulse);
        }

        document.getElementById('radar-slider').addEventListener('input', (e) => {
            autoRate = parseInt(e.target.value);
            const label = document.getElementById('radar-rate-label');
            const badge = document.getElementById('radar-stage-badge');
            const cap = document.getElementById('radar-caption');

            label.textContent = `${autoRate}% // ${autoRate > 75 ? 'Singularidad' : autoRate > 35 ? 'Recursiva' : 'Herramienta'}`;
            if (autoRate < 35) {
                badge.textContent = 'MODO HERRAMIENTA ×1';
                cap.textContent = 'Fase inicial: la IA opera bajo programación humana directa sin modificar su propia arquitectura.';
            } else if (autoRate < 75) {
                badge.textContent = 'ACELERACIÓN ×10⁵';
                cap.textContent = 'Cada ciclo de automejora comprime el tiempo necesario para la siguiente optimización, acercando la inteligencia digital a millones de veces la suma humana.';
            } else {
                badge.textContent = 'SINGULARIDAD ×10⁶+';
                cap.textContent = 'Superinteligencia activa: automejora sin ayuda humana y visión proyectada por líderes como Elon Musk.';
            }
        });

        // ==========================================
        // GEMINI API CON REINTENTOS (BACKOFF)
        // ==========================================
        async function callArcticGemini(payload, retries = 3) {
            const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
            let delay = 1000;
            for (let i = 0; i < retries; i++) {
                try {
                    const res = await fetch(url, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (res.ok) return await res.json();
                } catch (err) {
                    if (i === retries - 1) throw err;
                }
                await new Promise(r => setTimeout(r, delay));
                delay *= 2;
            }
        }

        async function runArcticResearch() {
            const q = document.getElementById('arctic-query-input').value.trim();
            if (!q) return arcticNotify('Escribe un tema primero.');

            const btn = document.getElementById('btn-arctic-research');
            btn.disabled = true;
            btn.innerHTML = `<span>Buscando...</span>`;

            try {
                const payload = {
                    contents: [{ parts: [{ text: `Investiga y redacta 4 párrafos académicos claros en español sobre: ${q}. Usa etiquetas <p> y <strong>.` }] }],
                    tools: [{ "google_search": {} }]
                };
                const data = await callArcticGemini(payload);
                const cand = data?.candidates?.[0];
                const txt = cand?.content?.parts?.[0]?.text;

                if (txt) {
                    const html = txt.includes('<p>') ? txt : txt.split('\n\n').map(p => `<p>${p.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>')}</p>`).join('');
                    document.getElementById('arctic-pdf-body').innerHTML = html;

                    const attrs = cand.groundingMetadata?.groundingAttributions || [];
                    const links = attrs.map(a => a.web).filter(w => w?.uri && w?.title);
                    if (links.length > 0) {
                        document.getElementById('arctic-pdf-sources').innerHTML = links.map(l => `
                            <li><strong>${l.title}</strong> — <a href="${l.uri}" target="_blank" class="underline text-sky-700">${l.uri}</a></li>
                        `).join('');
                    }
                    arcticNotify('Investigación actualizada con fuentes.');
                }
            } catch (e) {
                arcticNotify('Contenido base listo para exportar a PDF.');
            } finally {
                btn.disabled = false;
                btn.innerHTML = `<i data-lucide="search" class="w-4 h-4"></i><span>Investigar con IA</span>`;
                lucide.createIcons();
            }
        }

        function recalcArcticScript() {
            const txt = document.getElementById('arctic-script-area').value.trim();
            const words = txt ? txt.split(/\s+/).length : 0;
            const secs = Math.round((words / 135) * 60);
            const m = Math.floor(secs / 60);
            const s = secs % 60;
            document.getElementById('arctic-words-badge').textContent = `${words} palabras`;
            document.getElementById('arctic-time-badge').textContent = `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')} / 02:00 MAX`;
        }

        async function generateArcticScript() {
            const btn = document.getElementById('btn-arctic-script');
            btn.disabled = true;
            btn.innerHTML = `<span>Generando...</span>`;

            try {
                const payload = {
                    contents: [{
                        parts: [{
                            text: "Escribe un guion claro en primera persona de 215 palabras (menos de 2 minutos) para un video con avatar y voz clonada sobre la Superinteligencia en la era de la Singularidad, explicando cómo la IA deja de ser herramienta para mejorarse a sí misma sin ayuda humana y mencionando a Elon Musk. Solo texto hablado."
                        }]
                    }]
                };
                const data = await callArcticGemini(payload);
                const text = data?.candidates?.[0]?.content?.parts?.[0]?.text;
                if (text) {
                    document.getElementById('arctic-script-area').value = text.trim();
                    recalcArcticScript();
                    arcticNotify('Nuevo guion generado.');
                }
            } catch (e) {
                arcticNotify('Puedes editar el guion directamente.');
            } finally {
                btn.disabled = false;
                btn.innerHTML = `<i data-lucide="sparkles" class="w-4 h-4"></i><span>Nuevo Guion con IA</span>`;
                lucide.createIcons();
            }
        }

        function copyArcticScript() {
            const area = document.getElementById('arctic-script-area');
            area.select();
            document.execCommand('copy');
            arcticNotify('Guion copiado al portapapeles.');
        }

        let arcticSpeaking = false;
        function toggleArcticVoice() {
            if (!('speechSynthesis' in window)) return arcticNotify('Voz no disponible en este navegador.');
            const btn = document.getElementById('btn-arctic-voice');
            if (arcticSpeaking) {
                window.speechSynthesis.cancel();
                arcticSpeaking = false;
                btn.innerHTML = `<i data-lucide="volume-2" class="w-4 h-4"></i><span>Escuchar Lectura Demo</span>`;
                lucide.createIcons();
                return;
            }
            const u = new SpeechSynthesisUtterance(document.getElementById('arctic-script-area').value);
            u.lang = 'es-ES';
            u.onend = () => {
                arcticSpeaking = false;
                btn.innerHTML = `<i data-lucide="volume-2" class="w-4 h-4"></i><span>Escuchar Lectura Demo</span>`;
                lucide.createIcons();
            };
            arcticSpeaking = true;
            btn.innerHTML = `<i data-lucide="square" class="w-4 h-4"></i><span>Detener Voz</span>`;
            lucide.createIcons();
            window.speechSynthesis.speak(u);
        }

        function syncArcticPDFHeader() {
            document.getElementById('arctic-pdf-author').textContent = document.getElementById('arctic-student-input').value || 'Estudiante';
            document.getElementById('arctic-pdf-course').textContent = document.getElementById('arctic-course-input').value || 'Inteligencia Artificial';
        }

        function exportArcticPDF() {
            const sheet = document.getElementById('arctic-pdf-sheet');
            arcticNotify('Generando informe .PDF...');
            const opt = {
                margin: 0.45,
                filename: 'CristalArtico_Singularidad_Superinteligencia.pdf',
                image: { type: 'jpeg', quality: 0.98 },
                html2canvas: { scale: 2 },
                jsPDF: { unit: 'in', format: 'letter', orientation: 'portrait' }
            };
            html2pdf().set(opt).from(sheet).save().then(() => {
                arcticNotify('¡PDF descargado correctamente!');
            }).catch(() => window.print());
        }

        window.addEventListener('resize', resizePulseCanvas);
        window.onload = function() {
            resizePulseCanvas();
            drawRadarPulse();
            recalcArcticScript();
        };
    </script>
</body>
</html>