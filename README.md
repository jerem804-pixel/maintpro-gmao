```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MaintPro - GMAO Moderne</title>
    <!-- Configuration PWA pour Android -->
    <link rel="manifest" href="manifest.json">
    <meta name="theme-color" content="#2563eb">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- Chart.js pour les graphiques du tableau de bord -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        primary: {
                            50: '#eff6ff',
                            100: '#dbeafe',
                            500: '#3b82f6',
                            600: '#2563eb',
                            700: '#1d4ed8',
                            900: '#1e3a8a',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body { font-family: 'Inter', sans-serif; }
        /* Barre de défilement discrète */
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #f1f5f9; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 9999px; }
        ::-webkit-scrollbar-thumb:hover { background: #94a3b8; }
        .tab-active {
            background-color: #eff6ff;
            color: #1d4ed8;
            font-weight: 600;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased selection:bg-blue-200 selection:text-blue-900">

    <!-- Conteneur principal -->
    <div class="flex h-screen overflow-hidden">

        <!-- Overlay pour mobile -->
        <div id="sidebar-overlay" class="fixed inset-0 bg-slate-900/50 z-20 hidden lg:hidden backdrop-blur-sm transition-opacity" onclick="toggleSidebar()"></div>

        <!-- Barre latérale (Navigation) -->
        <aside id="sidebar" class="fixed inset-y-0 left-0 z-30 w-64 bg-white border-r border-slate-200 transform -translate-x-full lg:translate-x-0 lg:static lg:inset-0 transition-transform duration-300 ease-in-out flex flex-col">
            <!-- Logo -->
            <div class="flex items-center justify-between h-16 px-6 border-b border-slate-100">
                <div class="flex items-center space-x-2.5">
                    <div class="w-9 h-9 bg-blue-600 rounded-xl flex items-center justify-center text-white shadow-sm shadow-blue-200">
                        <i data-lucide="wrench" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <span class="font-bold text-lg tracking-tight text-slate-900">Maint<span class="text-blue-600">Pro</span></span>
                        <span class="block text-[10px] font-medium text-slate-400 uppercase tracking-wider -mt-1">GMAO v2.0</span>
                    </div>
                </div>
                <button onclick="toggleSidebar()" class="lg:hidden p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 hover:text-slate-600">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <!-- Menu -->
            <nav class="flex-1 px-3 py-4 space-y-1 overflow-y-auto">
                <button onclick="switchTab('dashboard')" id="nav-dashboard" class="nav-btn w-full flex items-center space-x-3 px-3.5 py-2.5 rounded-xl text-sm text-slate-600 hover:bg-slate-50 transition-colors tab-active">
                    <i data-lucide="layout-dashboard" class="w-5 h-5"></i>
                    <span>Tableau de bord</span>
                </button>
                <button onclick="switchTab('equipment')" id="nav-equipment" class="nav-btn w-full flex items-center space-x-3 px-3.5 py-2.5 rounded-xl text-sm text-slate-600 hover:bg-slate-50 transition-colors">
                    <i data-lucide="cpu" class="w-5 h-5"></i>
                    <span>Équipements</span>
                    <span id="badge-equipment" class="ml-auto text-xs bg-slate-100 text-slate-600 py-0.5 px-2 rounded-full font-medium">0</span>
                </button>
                <button onclick="switchTab('workorders')" id="nav-workorders" class="nav-btn w-full flex items-center space-x-3 px-3.5 py-2.5 rounded-xl text-sm text-slate-600 hover:bg-slate-50 transition-colors">
                    <i data-lucide="clipboard-list" class="w-5 h-5"></i>
                    <span>Interventions (OT)</span>
                    <span id="badge-workorders" class="ml-auto text-xs bg-amber-100 text-amber-700 py-0.5 px-2 rounded-full font-medium">0</span>
                </button>
                <button onclick="switchTab('inventory')" id="nav-inventory" class="nav-btn w-full flex items-center space-x-3 px-3.5 py-2.5 rounded-xl text-sm text-slate-600 hover:bg-slate-50 transition-colors">
                    <i data-lucide="package" class="w-5 h-5"></i>
                    <span>Stocks & Pièces</span>
                    <span id="badge-stock-alert" class="ml-auto text-xs bg-rose-100 text-rose-700 py-0.5 px-2 rounded-full font-medium hidden">!</span>
                </button>
            </nav>

            <!-- Pied de barre latérale -->
            <div class="p-4 border-t border-slate-100">
                <button onclick="openModal('manager')" title="Cliquez pour modifier le responsable" class="w-full text-left bg-slate-50 hover:bg-slate-100 rounded-xl p-3 flex items-center space-x-3 transition-colors group">
                    <div id="manager-initials" class="w-9 h-9 rounded-full bg-blue-100 text-blue-700 flex items-center justify-center font-semibold text-sm shrink-0">
                        AM
                    </div>
                    <div class="flex-1 min-w-0">
                        <p id="manager-name" class="text-sm font-medium text-slate-900 truncate">Alexandre Martin</p>
                        <p id="manager-role" class="text-xs text-slate-500 truncate">Responsable Maint.</p>
                    </div>
                    <i data-lucide="pencil" class="w-3.5 h-3.5 text-slate-400 opacity-0 group-hover:opacity-100 transition-opacity shrink-0"></i>
                </button>
            </div>
        </aside>

        <!-- Zone de contenu principal -->
        <div class="flex-1 flex flex-col min-w-0 overflow-hidden">

            <!-- Barre supérieure (Header) -->
            <header class="h-16 bg-white border-b border-slate-200 flex items-center justify-between px-4 sm:px-6 lg:px-8 shrink-0">
                <div class="flex items-center space-x-3">
                    <button onclick="toggleSidebar()" class="lg:hidden p-2 -ml-2 rounded-xl text-slate-500 hover:bg-slate-100">
                        <i data-lucide="menu" class="w-6 h-6"></i>
                    </button>
                    <h1 id="page-title" class="text-lg sm:text-xl font-bold text-slate-900 truncate">Tableau de bord</h1>
                </div>
                <div class="flex items-center space-x-2 sm:space-x-3">
                    <button onclick="resetDemoData()" title="Réinitialiser les données de démo" class="hidden sm:flex items-center space-x-1.5 px-3 py-2 text-xs font-medium text-slate-600 bg-slate-100 hover:bg-slate-200 rounded-xl transition-colors">
                        <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i>
                        <span>Réinitialiser</span>
                    </button>
                    <button onclick="openModal('workorder')" class="flex items-center space-x-2 bg-blue-600 hover:bg-blue-700 text-white px-3.5 sm:px-4 py-2 rounded-xl text-sm font-medium shadow-sm shadow-blue-200 transition-colors">
                        <i data-lucide="plus" class="w-4 h-4"></i>
                        <span class="hidden sm:inline">Nouvel OT</span>
                        <span class="sm:hidden">OT</span>
                    </button>
                </div>
            </header>

            <!-- Contenu défilable -->
            <main class="flex-1 overflow-y-auto p-4 sm:p-6 lg:p-8">

                <!-- 1. VUE TABLEAU DE BORD -->
                <section id="view-dashboard" class="space-y-6 max-w-7xl mx-auto">
                    <!-- Cartes KPI -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-5">
                        <!-- KPI 1 -->
                        <div class="bg-white rounded-2xl p-5 border border-slate-200/80 shadow-sm flex items-start justify-between">
                            <div>
                                <p class="text-sm font-medium text-slate-500">Disponibilité Parc</p>
                                <h3 id="kpi-availability" class="text-2xl font-bold text-slate-900 mt-1">--%</h3>
                                <p id="kpi-equipment-count" class="text-xs text-emerald-600 font-medium mt-1.5 flex items-center gap-1">
                                    <i data-lucide="check-circle-2" class="w-3.5 h-3.5"></i> 0/0 opérationnels
                                </p>
                            </div>
                            <div class="p-3 bg-emerald-50 text-emerald-600 rounded-xl">
                                <i data-lucide="activity" class="w-5 h-5"></i>
                            </div>
                        </div>
                        <!-- KPI 2 -->
                        <div class="bg-white rounded-2xl p-5 border border-slate-200/80 shadow-sm flex items-start justify-between">
                            <div>
                                <p class="text-sm font-medium text-slate-500">OT en cours / ouverts</p>
                                <h3 id="kpi-open-ot" class="text-2xl font-bold text-slate-900 mt-1">0</h3>
                                <p id="kpi-urgent-ot" class="text-xs text-amber-600 font-medium mt-1.5 flex items-center gap-1">
                                    <i data-lucide="alert-circle" class="w-3.5 h-3.5"></i> 0 urgent(s)
                                </p>
                            </div>
                            <div class="p-3 bg-amber-50 text-amber-600 rounded-xl">
                                <i data-lucide="wrench" class="w-5 h-5"></i>
                            </div>
                        </div>
                        <!-- KPI 3 -->
                        <div class="bg-white rounded-2xl p-5 border border-slate-200/80 shadow-sm flex items-start justify-between">
                            <div>
                                <p class="text-sm font-medium text-slate-500">Alertes de stock</p>
                                <h3 id="kpi-low-stock" class="text-2xl font-bold text-slate-900 mt-1">0</h3>
                                <p class="text-xs text-rose-600 font-medium mt-1.5 flex items-center gap-1">
                                    <i data-lucide="package-x" class="w-3.5 h-3.5"></i> Sous le seuil min.
                                </p>
                            </div>
                            <div class="p-3 bg-rose-50 text-rose-600 rounded-xl">
                                <i data-lucide="alert-triangle" class="w-5 h-5"></i>
                            </div>
                        </div>
                        <!-- KPI 4 -->
                        <div class="bg-white rounded-2xl p-5 border border-slate-200/80 shadow-sm flex items-start justify-between">
                            <div>
                                <p class="text-sm font-medium text-slate-500">Valeur du stock</p>
                                <h3 id="kpi-stock-value" class="text-2xl font-bold text-slate-900 mt-1">0 €</h3>
                                <p class="text-xs text-slate-500 font-medium mt-1.5 flex items-center gap-1">
                                    <i data-lucide="layers" class="w-3.5 h-3.5"></i> Pièces détachées
                                </p>
                            </div>
                            <div class="p-3 bg-blue-50 text-blue-600 rounded-xl">
                                <i data-lucide="euro" class="w-5 h-5"></i>
                            </div>
                        </div>
                    </div>

                    <!-- Graphique et Dernières Interventions -->
                    <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                        <div class="lg:col-span-2 bg-white rounded-2xl p-5 sm:p-6 border border-slate-200/80 shadow-sm">
                            <div class="flex items-center justify-between mb-4">
                                <h2 class="text-base font-semibold text-slate-900">Répartition des Interventions par Statut</h2>
                                <span class="text-xs font-medium text-slate-500 bg-slate-100 px-2.5 py-1 rounded-lg">Temps réel</span>
                            </div>
                            <div class="relative h-64 w-full">
                                <canvas id="otChart"></canvas>
                            </div>
                        </div>

                        <div class="bg-white rounded-2xl p-5 sm:p-6 border border-slate-200/80 shadow-sm flex flex-col">
                            <div class="flex items-center justify-between mb-4">
                                <h2 class="text-base font-semibold text-slate-900">OT Prioritaires</h2>
                                <button onclick="switchTab('workorders')" class="text-xs font-medium text-blue-600 hover:text-blue-700">Voir tout →</button>
                            </div>
                            <div id="dashboard-recent-ot" class="space-y-3 flex-1 overflow-y-auto">
                                <!-- Injecté par JS -->
                            </div>
                        </div>
                    </div>
                </section>

                <!-- 2. VUE ÉQUIPEMENTS -->
                <section id="view-equipment" class="hidden space-y-6 max-w-7xl mx-auto">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                        <div class="relative flex-1 max-w-md">
                            <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                            <input type="text" id="search-equipment" oninput="renderEquipment()" placeholder="Rechercher un équipement, n° de série..." class="w-full pl-10 pr-4 py-2.5 bg-white border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500 transition-all">
                        </div>
                        <button onclick="openModal('equipment')" class="flex items-center justify-center space-x-2 bg-slate-900 hover:bg-slate-800 text-white px-4 py-2.5 rounded-xl text-sm font-medium transition-colors">
                            <i data-lucide="plus" class="w-4 h-4"></i>
                            <span>Ajouter un équipement</span>
                        </button>
                    </div>

                    <div class="bg-white rounded-2xl border border-slate-200/80 shadow-sm overflow-hidden">
                        <div class="overflow-x-auto">
                            <table class="w-full text-left border-collapse">
                                <thead>
                                    <tr class="bg-slate-50/80 border-b border-slate-200 text-xs font-semibold text-slate-500 uppercase tracking-wider">
                                        <th class="py-3.5 px-5">Équipement</th>
                                        <th class="py-3.5 px-5">Catégorie / Zone</th>
                                        <th class="py-3.5 px-5">N° de série</th>
                                        <th class="py-3.5 px-5">Statut</th>
                                        <th class="py-3.5 px-5 text-right">Actions</th>
                                    </tr>
                                </thead>
                                <tbody id="equipment-table-body" class="divide-y divide-slate-100 text-sm">
                                    <!-- Injecté par JS -->
                                </tbody>
                            </table>
                        </div>
                    </div>
                </section>

                <!-- 3. VUE INTERVENTIONS (OT) -->
                <section id="view-workorders" class="hidden space-y-6 max-w-7xl mx-auto">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                        <div class="flex flex-wrap items-center gap-2">
                            <button onclick="filterOT('Tous')" data-filter="Tous" class="ot-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-semibold bg-slate-900 text-white transition-colors">Tous</button>
                            <button onclick="filterOT('En attente')" data-filter="En attente" class="ot-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-medium bg-white border border-slate-200 text-slate-600 hover:bg-slate-50 transition-colors">En attente</button>
                            <button onclick="filterOT('En cours')" data-filter="En cours" class="ot-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-medium bg-white border border-slate-200 text-slate-600 hover:bg-slate-50 transition-colors">En cours</button>
                            <button onclick="filterOT('Terminé')" data-filter="Terminé" class="ot-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-medium bg-white border border-slate-200 text-slate-600 hover:bg-slate-50 transition-colors">Terminé</button>
                        </div>
                        <div class="relative w-full sm:w-64">
                            <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                            <input type="text" id="search-ot" oninput="renderWorkOrders()" placeholder="Rechercher un OT..." class="w-full pl-10 pr-4 py-2 bg-white border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500">
                        </div>
                    </div>

                    <div id="workorders-grid" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-4">
                        <!-- Injecté par JS -->
                    </div>
                </section>

                <!-- 4. VUE STOCKS & PIÈCES -->
                <section id="view-inventory" class="hidden space-y-6 max-w-7xl mx-auto">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                        <div class="relative flex-1 max-w-md">
                            <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                            <input type="text" id="search-inventory" oninput="renderInventory()" placeholder="Rechercher une pièce, référence..." class="w-full pl-10 pr-4 py-2.5 bg-white border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500">
                        </div>
                        <button onclick="openModal('inventory')" class="flex items-center justify-center space-x-2 bg-slate-900 hover:bg-slate-800 text-white px-4 py-2.5 rounded-xl text-sm font-medium transition-colors">
                            <i data-lucide="plus" class="w-4 h-4"></i>
                            <span>Nouvelle pièce</span>
                        </button>
                    </div>

                    <div class="bg-white rounded-2xl border border-slate-200/80 shadow-sm overflow-hidden">
                        <div class="overflow-x-auto">
                            <table class="w-full text-left border-collapse">
                                <thead>
                                    <tr class="bg-slate-50/80 border-b border-slate-200 text-xs font-semibold text-slate-500 uppercase tracking-wider">
                                        <th class="py-3.5 px-5">Référence / Pièce</th>
                                        <th class="py-3.5 px-5">Emplacement</th>
                                        <th class="py-3.5 px-5">Prix Unitaire</th>
                                        <th class="py-3.5 px-5">Quantité (Seuil)</th>
                                        <th class="py-3.5 px-5 text-right">Ajuster Stock</th>
                                    </tr>
                                </thead>
                                <tbody id="inventory-table-body" class="divide-y divide-slate-100 text-sm">
                                    <!-- Injecté par JS -->
                                </tbody>
                            </table>
                        </div>
                    </div>
                </section>

            </main>
        </div>
    </div>

    <!-- MODALE UNIVERSELLE -->
    <div id="modal-backdrop" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl shadow-xl w-full max-w-lg overflow-hidden border border-slate-100 transform transition-all">
            <div class="flex items-center justify-between px-6 py-4 border-b border-slate-100">
                <h3 id="modal-title" class="text-lg font-bold text-slate-900">Titre</h3>
                <button onclick="closeModal()" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 hover:text-slate-600">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form id="modal-form" onsubmit="handleFormSubmit(event)" class="p-6 space-y-4">
                <div id="modal-fields" class="space-y-4">
                    <!-- Champs injectés dynamiquement -->
                </div>
                <div class="flex items-center justify-end space-x-3 pt-4 border-t border-slate-100">
                    <button type="button" onclick="closeModal()" class="px-4 py-2 text-sm font-medium text-slate-600 hover:bg-slate-100 rounded-xl transition-colors">Annuler</button>
                    <button type="submit" class="px-5 py-2 text-sm font-medium text-white bg-blue-600 hover:bg-blue-700 rounded-xl shadow-sm transition-colors">Enregistrer</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Notification Toast -->
    <div id="toast" class="fixed bottom-5 right-5 z-50 hidden bg-slate-900 text-white px-4 py-3 rounded-xl shadow-lg flex items-center space-x-2.5 text-sm font-medium transform transition-all duration-300">
        <i data-lucide="check-circle" class="w-4 h-4 text-emerald-400"></i>
        <span id="toast-message">Action réussie</span>
    </div>

    <script>
        // --- DONNÉES INITIALES (DÉMO) ---
        const defaultData = {
            manager: {
                name: 'Alexandre Martin',
                role: 'Responsable Maint.'
            },
            technicians: ['Jean Dupont', 'Sophie Bernard', 'Marc Lefevre'],
            equipment: [
                { id: 'EQ-001', name: 'Compresseur Atlas Copco GA30', category: 'Pneumatique', location: 'Atelier A', serial: 'AC-2021-8842', status: 'Opérationnel' },
                { id: 'EQ-002', name: 'Tour CNC Haas ST-20', category: 'Usinage', location: 'Atelier B', serial: 'HS-2022-1049', status: 'En maintenance' },
                { id: 'EQ-003', name: 'Chariot élévateur Toyota 8FBE', category: 'Manutention', location: 'Entrepôt', serial: 'TY-2020-3321', status: 'Opérationnel' },
                { id: 'EQ-004', name: 'Centrale de traitement d\'air', category: 'CVC', location: 'Toiture Nord', serial: 'CTA-2019-092', status: 'En panne' },
                { id: 'EQ-005', name: 'Convoyeur à bande Ligne 2', category: 'Production', location: 'Atelier A', serial: 'CV-2023-4410', status: 'Opérationnel' }
            ],
            workOrders: [
                { id: 'OT-2026-01', title: 'Fuite d\'huile vérin principal', equipmentId: 'EQ-002', type: 'Corrective', priority: 'Haute', status: 'En cours', technician: 'Jean Dupont', date: '2026-12-18' },
                { id: 'OT-2026-02', title: 'Remplacement filtres & courroie', equipmentId: 'EQ-004', type: 'Corrective', priority: 'Urgente', status: 'En attente', technician: 'Non assigné', date: '2026-12-18' },
                { id: 'OT-2026-03', title: 'Vidange annuelle & contrôle', equipmentId: 'EQ-001', type: 'Préventive', priority: 'Normale', status: 'Terminé', technician: 'Sophie Bernard', date: '2026-12-15' },
                { id: 'OT-2026-04', title: 'Vérification tension bande', equipmentId: 'EQ-005', type: 'Préventive', priority: 'Basse', status: 'En attente', technician: 'Jean Dupont', date: '2026-12-19' }
            ],
            inventory: [
                { id: 'PR-101', name: 'Filtre à air industriel G4', ref: 'FLT-G4-200', location: 'Allée A - B2', qty: 3, minQty: 5, price: 24.50 },
                { id: 'PR-102', name: 'Courroie trapézoïdale SPB 1500', ref: 'CRR-SPB-15', location: 'Allée B - A1', qty: 12, minQty: 4, price: 18.00 },
                { id: 'PR-103', name: 'Roulement à billes SKF 6205', ref: 'SKF-6205-2RS', location: 'Tiroir C3', qty: 2, minQty: 6, price: 9.80 },
                { id: 'PR-104', name: 'Huile hydraulique ISO 46 (Bidon 20L)', ref: 'HUI-ISO46-20', location: 'Zone Rétention', qty: 8, minQty: 2, price: 89.00 }
            ]
        };

        // --- ÉTAT DE L'APPLICATION ---
        let state = loadState();
        let currentTab = 'dashboard';
        let currentOTFilter = 'Tous';
        let activeModalType = null;
        let chartInstance = null;

        function loadState() {
            const saved = localStorage.getItem('maintpro_gmao_state');
            if (saved) {
                try {
                    const parsed = JSON.parse(saved);
                    // Assurer la compatibilité avec d'anciennes sauvegardes
                    if (!parsed.manager) parsed.manager = JSON.parse(JSON.stringify(defaultData.manager));
                    if (!parsed.technicians) parsed.technicians = JSON.parse(JSON.stringify(defaultData.technicians));
                    return parsed;
                } catch (e) { console.error(e); }
            }
            return JSON.parse(JSON.stringify(defaultData));
        }

        function saveState() {
            localStorage.setItem('maintpro_gmao_state', JSON.stringify(state));
        }

        function resetDemoData() {
            state = JSON.parse(JSON.stringify(defaultData));
            saveState();
            renderAll();
            showToast('Données de démonstration réinitialisées');
        }

        // --- NAVIGATION & UI ---
        function toggleSidebar() {
            const sidebar = document.getElementById('sidebar');
            const overlay = document.getElementById('sidebar-overlay');
            sidebar.classList.toggle('-translate-x-full');
            overlay.classList.toggle('hidden');
        }

        function switchTab(tab) {
            currentTab = tab;
            // Masquer toutes les vues
            ['dashboard', 'equipment', 'workorders', 'inventory'].forEach(t => {
                document.getElementById(`view-${t}`).classList.add('hidden');
                const btn = document.getElementById(`nav-${t}`);
                btn.classList.remove('tab-active');
                btn.classList.add('text-slate-600');
            });
            // Afficher la vue active
            document.getElementById(`view-${tab}`).classList.remove('hidden');
            const activeBtn = document.getElementById(`nav-${tab}`);
            activeBtn.classList.add('tab-active');
            activeBtn.classList.remove('text-slate-600');

            // Mettre à jour le titre
            const titles = {
                dashboard: 'Tableau de bord',
                equipment: 'Gestion des équipements',
                workorders: 'Interventions (Ordres de travail)',
                inventory: 'Stocks & Pièces détachées'
            };
            document.getElementById('page-title').textContent = titles[tab];

            // Fermer sidebar mobile si ouverte
            if (window.innerWidth < 1024) {
                document.getElementById('sidebar').classList.add('-translate-x-full');
                document.getElementById('sidebar-overlay').classList.add('hidden');
            }

            if (tab === 'dashboard') updateChart();
        }

        function showToast(msg) {
            const toast = document.getElementById('toast');
            document.getElementById('toast-message').textContent = msg;
            toast.classList.remove('hidden');
            setTimeout(() => toast.classList.add('hidden'), 3000);
        }

        // --- RENDU GLOBAL ---
        function renderAll() {
            renderManager();
            renderKPIsAndBadges();
            renderDashboardRecentOT();
            renderEquipment();
            renderWorkOrders();
            renderInventory();
            updateChart();
            lucide.createIcons();
        }

        function renderManager() {
            const name = state.manager?.name || 'Responsable';
            const role = state.manager?.role || 'Responsable Maint.';
            const initials = name
                .trim()
                .split(/\s+/)
                .map(n => n[0])
                .join('')
                .substring(0, 2)
                .toUpperCase() || 'RM';

            document.getElementById('manager-name').textContent = name;
            document.getElementById('manager-role').textContent = role;
            document.getElementById('manager-initials').textContent = initials;
        }

        function renderKPIsAndBadges() {
            const totalEq = state.equipment.length;
            const okEq = state.equipment.filter(e => e.status === 'Opérationnel').length;
            const availability = totalEq ? Math.round((okEq / totalEq) * 100) : 0;

            const openOT = state.workOrders.filter(w => w.status !== 'Terminé').length;
            const urgentOT = state.workOrders.filter(w => w.status !== 'Terminé' && (w.priority === 'Urgente' || w.priority === 'Haute')).length;

            const lowStock = state.inventory.filter(i => i.qty <= i.minQty).length;
            const stockValue = state.inventory.reduce((sum, i) => sum + (i.qty * i.price), 0);

            document.getElementById('kpi-availability').textContent = `${availability}%`;
            document.getElementById('kpi-equipment-count').innerHTML = `<i data-lucide="check-circle-2" class="w-3.5 h-3.5"></i> ${okEq}/${totalEq} opérationnels`;
            document.getElementById('kpi-open-ot').textContent = openOT;
            document.getElementById('kpi-urgent-ot').innerHTML = `<i data-lucide="alert-circle" class="w-3.5 h-3.5"></i> ${urgentOT} prioritaire(s)`;
            document.getElementById('kpi-low-stock').textContent = lowStock;
            document.getElementById('kpi-stock-value').textContent = `${stockValue.toLocaleString('fr-FR', { minimumFractionDigits: 2, maximumFractionDigits: 2 })} €`;

            // Badges menu
            document.getElementById('badge-equipment').textContent = totalEq;
            document.getElementById('badge-workorders').textContent = openOT;
            const stockAlertBadge = document.getElementById('badge-stock-alert');
            if (lowStock > 0) {
                stockAlertBadge.textContent = lowStock;
                stockAlertBadge.classList.remove('hidden');
            } else {
                stockAlertBadge.classList.add('hidden');
            }
        }

        function updateChart() {
            const ctx = document.getElementById('otChart').getContext('2d');
            const attente = state.workOrders.filter(w => w.status === 'En attente').length;
            const cours = state.workOrders.filter(w => w.status === 'En cours').length;
            const termine = state.workOrders.filter(w => w.status === 'Terminé').length;

            if (chartInstance) chartInstance.destroy();

            chartInstance = new Chart(ctx, {
                type: 'bar',
                data: {
                    labels: ['En attente', 'En cours', 'Terminé'],
                    datasets: [{
                        label: 'Nombre d\'interventions',
                        data: [attente, cours, termine],
                        backgroundColor: ['#f59e0b', '#3b82f6', '#10b981'],
                        borderRadius: 8,
                        barThickness: 42
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: { legend: { display: false } },
                    scales: {
                        y: { beginAtZero: true, ticks: { stepSize: 1, precision: 0 }, grid: { color: '#f1f5f9' } },
                        x: { grid: { display: false } }
                    }
                }
            });
        }

        function renderDashboardRecentOT() {
            const container = document.getElementById('dashboard-recent-ot');
            const activeOTs = state.workOrders.filter(w => w.status !== 'Terminé').slice(0, 4);

            if (activeOTs.length === 0) {
                container.innerHTML = `<p class="text-sm text-slate-400 text-center py-8">Aucune intervention active.</p>`;
                return;
            }

            container.innerHTML = activeOTs.map(ot => {
                const eq = state.equipment.find(e => e.id === ot.equipmentId);
                const priorityClass = ot.priority === 'Urgente' ? 'bg-rose-100 text-rose-700' :
                                      ot.priority === 'Haute' ? 'bg-amber-100 text-amber-700' : 'bg-blue-100 text-blue-700';
                return `
                    <div class="p-3 rounded-xl border border-slate-100 bg-slate-50/60 hover:bg-slate-50 transition-colors">
                        <div class="flex items-center justify-between gap-2 mb-1">
                            <span class="text-xs font-mono text-slate-400">${ot.id}</span>
                            <span class="text-[10px] font-semibold px-2 py-0.5 rounded-full ${priorityClass}">${ot.priority}</span>
                        </div>
                        <p class="text-sm font-semibold text-slate-800 truncate">${ot.title}</p>
                        <p class="text-xs text-slate-500 mt-1 truncate">${eq ? eq.name : 'Équipement inconnu'}</p>
                    </div>
                `;
            }).join('');
        }

        // --- ÉQUIPEMENTS ---
        function renderEquipment() {
            const query = document.getElementById('search-equipment').value.toLowerCase();
            const tbody = document.getElementById('equipment-table-body');
            const filtered = state.equipment.filter(e =>
                e.name.toLowerCase().includes(query) ||
                e.serial.toLowerCase().includes(query) ||
                e.location.toLowerCase().includes(query)
            );

            if (filtered.length === 0) {
                tbody.innerHTML = `<tr><td colspan="5" class="py-8 text-center text-slate-400">Aucun équipement trouvé.</td></tr>`;
                return;
            }

            tbody.innerHTML = filtered.map(eq => {
                const statusBadge = eq.status === 'Opérationnel' ? 'bg-emerald-50 text-emerald-700 border-emerald-200' :
                                    eq.status === 'En maintenance' ? 'bg-amber-50 text-amber-700 border-amber-200' :
                                    'bg-rose-50 text-rose-700 border-rose-200';
                return `
                    <tr class="hover:bg-slate-50/80 transition-colors">
                        <td class="py-3.5 px-5">
                            <div class="font-semibold text-slate-900">${eq.name}</div>
                            <div class="text-xs text-slate-400 font-mono">${eq.id}</div>
                        </td>
                        <td class="py-3.5 px-5">
                            <div class="text-slate-700">${eq.category}</div>
                            <div class="text-xs text-slate-400">${eq.location}</div>
                        </td>
                        <td class="py-3.5 px-5 font-mono text-xs text-slate-600">${eq.serial}</td>
                        <td class="py-3.5 px-5">
                            <span class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-medium border ${statusBadge}">
                                ${eq.status}
                            </span>
                        </td>
                        <td class="py-3.5 px-5 text-right">
                            <button onclick="deleteEquipment('${eq.id}')" title="Supprimer" class="p-1.5 text-slate-400 hover:text-rose-600 hover:bg-rose-50 rounded-lg transition-colors">
                                <i data-lucide="trash-2" class="w-4 h-4"></i>
                            </button>
                        </td>
                    </tr>
                `;
            }).join('');
            lucide.createIcons();
        }

        function deleteEquipment(id) {
            state.equipment = state.equipment.filter(e => e.id !== id);
            saveState();
            renderAll();
            showToast('Équipement supprimé');
        }

        // --- INTERVENTIONS (OT) ---
        function filterOT(status) {
            currentOTFilter = status;
            document.querySelectorAll('.ot-filter-btn').forEach(btn => {
                if (btn.dataset.filter === status) {
                    btn.className = 'ot-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-semibold bg-slate-900 text-white transition-colors';
                } else {
                    btn.className = 'ot-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-medium bg-white border border-slate-200 text-slate-600 hover:bg-slate-50 transition-colors';
                }
            });
            renderWorkOrders();
        }

        function renderWorkOrders() {
            const query = document.getElementById('search-ot').value.toLowerCase();
            const grid = document.getElementById('workorders-grid');
            const filtered = state.workOrders.filter(ot => {
                const matchStatus = currentOTFilter === 'Tous' || ot.status === currentOTFilter;
                const matchQuery = ot.title.toLowerCase().includes(query) || ot.id.toLowerCase().includes(query) || ot.technician.toLowerCase().includes(query);
                return matchStatus && matchQuery;
            });

            if (filtered.length === 0) {
                grid.innerHTML = `<div class="col-span-full py-12 text-center text-slate-400 bg-white rounded-2xl border border-slate-200/80">Aucune intervention correspondante.</div>`;
                return;
            }

            grid.innerHTML = filtered.map(ot => {
                const eq = state.equipment.find(e => e.id === ot.equipmentId);
                const priorityColor = ot.priority === 'Urgente' ? 'text-rose-600 bg-rose-50' :
                                      ot.priority === 'Haute' ? 'text-amber-600 bg-amber-50' : 'text-blue-600 bg-blue-50';
                const statusColor = ot.status === 'Terminé' ? 'bg-emerald-500' :
                                    ot.status === 'En cours' ? 'bg-blue-500' : 'bg-amber-500';
                return `
                    <div class="bg-white rounded-2xl p-5 border border-slate-200/80 shadow-sm flex flex-col justify-between hover:border-blue-200 transition-colors">
                        <div>
                            <div class="flex items-center justify-between mb-3">
                                <span class="text-xs font-mono font-medium text-slate-400">${ot.id}</span>
                                <span class="text-xs font-semibold px-2.5 py-0.5 rounded-full ${priorityColor}">${ot.priority}</span>
                            </div>
                            <h3 class="text-base font-bold text-slate-900 mb-1">${ot.title}</h3>
                            <p class="text-xs text-slate-500 flex items-center gap-1.5 mb-4">
                                <i data-lucide="cpu" class="w-3.5 h-3.5"></i> ${eq ? eq.name : 'Équipement supprimé'}
                            </p>
                            <div class="grid grid-cols-2 gap-2 text-xs text-slate-600 bg-slate-50 rounded-xl p-3 mb-4">
                                <div>
                                    <span class="block text-slate-400 text-[10px] uppercase">Type</span>
                                    <span class="font-medium">${ot.type}</span>
                                </div>
                                <div>
                                    <span class="block text-slate-400 text-[10px] uppercase">Technicien</span>
                                    <span class="font-medium truncate block">${ot.technician}</span>
                                </div>
                            </div>
                        </div>
                        <div class="flex items-center justify-between pt-3 border-t border-slate-100">
                            <div class="flex items-center space-x-2">
                                <span class="w-2.5 h-2.5 rounded-full ${statusColor}"></span>
                                <select onchange="changeOTStatus('${ot.id}', this.value)" class="text-xs font-semibold text-slate-700 bg-transparent focus:outline-none cursor-pointer">
                                    <option value="En attente" ${ot.status === 'En attente' ? 'selected' : ''}>En attente</option>
                                    <option value="En cours" ${ot.status === 'En cours' ? 'selected' : ''}>En cours</option>
                                    <option value="Terminé" ${ot.status === 'Terminé' ? 'selected' : ''}>Terminé</option>
                                </select>
                            </div>
                            <button onclick="deleteOT('${ot.id}')" title="Supprimer" class="p-1.5 text-slate-400 hover:text-rose-600 hover:bg-rose-50 rounded-lg transition-colors">
                                <i data-lucide="trash-2" class="w-4 h-4"></i>
                            </button>
                        </div>
                    </div>
                `;
            }).join('');
            lucide.createIcons();
        }

        function changeOTStatus(id, newStatus) {
            const ot = state.workOrders.find(w => w.id === id);
            if (ot) {
                ot.status = newStatus;
                saveState();
                renderAll();
                showToast(`Statut de ${id} mis à jour : ${newStatus}`);
            }
        }

        function deleteOT(id) {
            state.workOrders = state.workOrders.filter(w => w.id !== id);
            saveState();
            renderAll();
            showToast('Intervention supprimée');
        }

        // --- STOCKS & PIÈCES ---
        function renderInventory() {
            const query = document.getElementById('search-inventory').value.toLowerCase();
            const tbody = document.getElementById('inventory-table-body');
            const filtered = state.inventory.filter(i =>
                i.name.toLowerCase().includes(query) ||
                i.ref.toLowerCase().includes(query) ||
                i.location.toLowerCase().includes(query)
            );

            if (filtered.length === 0) {
                tbody.innerHTML = `<tr><td colspan="5" class="py-8 text-center text-slate-400">Aucune pièce trouvée.</td></tr>`;
                return;
            }

            tbody.innerHTML = filtered.map(item => {
                const isLow = item.qty <= item.minQty;
                return `
                    <tr class="hover:bg-slate-50/80 transition-colors">
                        <td class="py-3.5 px-5">
                            <div class="font-semibold text-slate-900 flex items-center gap-2">
                                ${item.name}
                                ${isLow ? `<span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-rose-100 text-rose-700">Stock bas</span>` : ''}
                            </div>
                            <div class="text-xs text-slate-400 font-mono">${item.ref}</div>
                        </td>
                        <td class="py-3.5 px-5 text-slate-600">${item.location}</td>
                        <td class="py-3.5 px-5 font-medium text-slate-800">${item.price.toFixed(2)} €</td>
                        <td class="py-3.5 px-5">
                            <span class="font-bold ${isLow ? 'text-rose-600' : 'text-slate-900'}">${item.qty}</span>
                            <span class="text-xs text-slate-400 ml-1">(min. ${item.minQty})</span>
                        </td>
                        <td class="py-3.5 px-5 text-right">
                            <div class="inline-flex items-center space-x-1 bg-slate-100 rounded-lg p-1">
                                <button onclick="adjustStock('${item.id}', -1)" class="w-7 h-7 flex items-center justify-center rounded-md hover:bg-white text-slate-600 hover:shadow-sm transition-all font-bold">-</button>
                                <button onclick="adjustStock('${item.id}', 1)" class="w-7 h-7 flex items-center justify-center rounded-md hover:bg-white text-slate-600 hover:shadow-sm transition-all font-bold">+</button>
                            </div>
                        </td>
                    </tr>
                `;
            }).join('');
        }

        function adjustStock(id, delta) {
            const item = state.inventory.find(i => i.id === id);
            if (item) {
                item.qty = Math.max(0, item.qty + delta);
                saveState();
                renderAll();
            }
        }

        // --- MODALES & FORMULAIRES ---
        function openModal(type) {
            activeModalType = type;
            const titleEl = document.getElementById('modal-title');
            const fieldsEl = document.getElementById('modal-fields');
            const backdrop = document.getElementById('modal-backdrop');

            if (type === 'workorder') {
                titleEl.textContent = 'Nouvel Ordre de Travail (OT)';
                const eqOptions = state.equipment.map(e => `<option value="${e.id}">${e.name} (${e.id})</option>`).join('');
                const techOptions = (state.technicians || []).map(t => `<option value="${t}">`).join('');
                fieldsEl.innerHTML = `
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Titre de l'intervention *</label>
                        <input name="title" required placeholder="Ex: Remplacement roulement moteur" class="w-full px-3.5 py-2 border border-slate-200 rounded-xl text-sm focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500 outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Équipement concerné *</label>
                        <select name="equipmentId" required class="w-full px-3.5 py-2 border border-slate-200 rounded-xl text-sm bg-white focus:ring-2 focus:ring-blue-500/20 outline-none">
                            ${eqOptions || '<option value="">Aucun équipement disponible</option>'}
                        </select>
                    </div>
                    <div class="grid grid-cols-2 gap-3">
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Type</label>
                            <select name="type" class="w-full px-3.5 py-2 border border-slate-200 rounded-xl text-sm bg-white outline-none">
                                <option value="Corrective">Corrective</option>
                                <option value="Préventive">Préventive</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Priorité</label>
                            <select name="priority" class="w-full px-3.5 py-2 border border-slate-200 rounded-xl text-sm bg-white outline-none">
                                <option value="Normale">Normale</option>
                                <option value="Haute">Haute</option>
                                <option value="Urgente">Urgente</option>
                                <option value="Basse">Basse</option>
                            </select>
                        </div>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Technicien(s) assigné(s)</label>
                        <input name="technician" list="technicians-list" placeholder="Choisir ou saisir un nom (ex: Jean Dupont)" class="w-full px-3.5 py-2 border border-slate-200 rounded-xl text-sm outline-none focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500">
                        <datalist id="technicians-list">${techOptions}</datalist>
                        <p class="text-[11px] text-slate-400 mt-1">Astuce : si vous saisissez un nouveau nom, il sera ajouté automatiquement à la liste.</p>
                    </div>
                `;
            } else if (type === 'manager') {
                titleEl.textContent = 'Modifier le profil du responsable';
                fieldsEl.innerHTML = `
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Nom du responsable *</label>
                        <input name="name" required value="${state.manager?.name || ''}" placeholder="Ex: Alexandre Martin" class="w-full px-3.5 py-2 border border-slate-200 rounded-xl text-sm focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500 outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Fonction / Titre</label>
                        <input name="role" value="${state.manager?.role || ''}" placeholder="Ex: Responsable Maintenance" class="w-full px-3.5 py-2 border border-slate-200 rounded-xl text-sm focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500 outline-none">
                    </div>
                `;
            } else if (type === 'equipment') {
                titleEl.textContent = 'Ajouter un équipement';
                fieldsEl.innerHTML = `
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Nom de l'équipement *</label>
                        <input name="name" required placeholder="Ex: Pompe hydraulique P4" class="w-full px-3.5 py-2 border border-slate-200 rounded-xl text-sm outline-none">
                    </div>
                    <div class="grid grid-cols-2 gap-3">
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Catégorie</label>
                            <input name="category" placeholder="Ex: Hydraulique" class="w-full px-3.5 py-2 border border-slate-200 rounded-xl text-sm outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Zone / Atelier</label>
                            <input name="location" placeholder="Ex: Atelier C" class="w-full px-3.5 py-2 border border-slate-200 rounded-xl text-sm outline-none">
                        </div>
                    </div>
                    <div class="grid grid-cols-2 gap-3">
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">N° de série</label>
                            <input name="serial" placeholder="Ex: SN-2026-01" class="w-full px-3.5 py-2 border border-slate-200 rounded-xl text-sm outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Statut initial</label>
                            <select name="status" class="w-full px-3.5 py-2 border border-slate-200 rounded-xl text-sm bg-white outline-none">
                                <option value="Opérationnel">Opérationnel</option>
                                <option value="En maintenance">En maintenance</option>
                                <option value="En panne">En panne</option>
                            </select>
                        </div>
                    </div>
                `;
            } else if (type === 'inventory') {
                titleEl.textContent = 'Ajouter une pièce au stock';
                fieldsEl.innerHTML = `
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Désignation *</label>
                        <input name="name" required placeholder="Ex: Capteur inductif M12" class="w-full px-3.5 py-2 border border-slate-200 rounded-xl text-sm outline-none">
                    </div>
                    <div class="grid grid-cols-2 gap-3">
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Référence *</label>
                            <input name="ref" required placeholder="Ex: CAP-M12-NO" class="w-full px-3.5 py-2 border border-slate-200 rounded-xl text-sm outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Emplacement</label>
                            <input name="location" placeholder="Ex: Tiroir A4" class="w-full px-3.5 py-2 border border-slate-200 rounded-xl text-sm outline-none">
                        </div>
                    </div>
                    <div class="grid grid-cols-3 gap-3">
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Quantité</label>
                            <input type="number" name="qty" min="0" value="5" required class="w-full px-3.5 py-2 border border-slate-200 rounded-xl text-sm outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Seuil min.</label>
                            <input type="number" name="minQty" min="0" value="2" required class="w-full px-3.5 py-2 border border-slate-200 rounded-xl text-sm outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Prix (€)</label>
                            <input type="number" step="0.01" name="price" min="0" value="15.00" required class="w-full px-3.5 py-2 border border-slate-200 rounded-xl text-sm outline-none">
                        </div>
                    </div>
                `;
            }

            backdrop.classList.remove('hidden');
        }

        function closeModal() {
            document.getElementById('modal-backdrop').classList.add('hidden');
            activeModalType = null;
        }

        function handleFormSubmit(e) {
            e.preventDefault();
            const fd = new FormData(e.target);

            if (activeModalType === 'workorder') {
                const newId = `OT-2026-0${state.workOrders.length + 1}`;
                const techName = (fd.get('technician') || '').trim();
                if (techName && !state.technicians.includes(techName)) {
                    state.technicians.push(techName);
                }
                state.workOrders.unshift({
                    id: newId,
                    title: fd.get('title'),
                    equipmentId: fd.get('equipmentId'),
                    type: fd.get('type'),
                    priority: fd.get('priority'),
                    status: 'En attente',
                    technician: techName || 'Non assigné',
                    date: new Date().toISOString().split('T')[0]
                });
                showToast(`Ordre de travail ${newId} créé`);
            } else if (activeModalType === 'manager') {
                state.manager = {
                    name: (fd.get('name') || '').trim() || 'Responsable',
                    role: (fd.get('role') || '').trim() || 'Responsable Maint.'
                };
                showToast('Profil du responsable mis à jour');
            } else if (activeModalType === 'equipment') {
                const newId = `EQ-00${state.equipment.length + 1}`;
                state.equipment.push({
                    id: newId,
                    name: fd.get('name'),
                    category: fd.get('category') || 'Général',
                    location: fd.get('location') || 'Non définie',
                    serial: fd.get('serial') || 'N/A',
                    status: fd.get('status')
                });
                showToast(`Équipement ${newId} ajouté`);
            } else if (activeModalType === 'inventory') {
                const newId = `PR-${100 + state.inventory.length + 1}`;
                state.inventory.push({
                    id: newId,
                    name: fd.get('name'),
                    ref: fd.get('ref'),
                    location: fd.get('location') || 'Magasin',
                    qty: parseInt(fd.get('qty'), 10) || 0,
                    minQty: parseInt(fd.get('minQty'), 10) || 0,
                    price: parseFloat(fd.get('price')) || 0
                });
                showToast(`Pièce ${fd.get('ref')} ajoutée au stock`);
            }

            saveState();
            closeModal();
            renderAll();
        }

        // --- INITIALISATION ---
        window.onload = () => {
            renderAll();
            // Enregistrement du Service Worker pour le mode hors-ligne / installation Android
            if ('serviceWorker' in navigator) {
                navigator.serviceWorker.register('./sw.js').catch(err => {
                    console.log('Service Worker non enregistré:', err);
                });
            }
        };
    </script>
</body>
</html>
```
