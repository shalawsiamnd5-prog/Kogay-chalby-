<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>کۆگای چەلەبی | Kogay Chalaby</title>
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="کۆگای چەلەبی">
    <meta name="theme-color" content="#0f172a">

    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

    <style>
        body { font-family: 'Vazirmatn', sans-serif; background-color: #f1f5f9; -webkit-tap-highlight-color: transparent; }
        .hide-scrollbar::-webkit-scrollbar { display: none; }
        .hide-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        .glass { background: rgba(255, 255, 255, 0.94); backdrop-filter: blur(12px); }

        @media print {
            body { background: #fff !important; }
            header, nav, .no-print { display: none !important; }
            #printInvoiceModal { position: static !important; background: transparent !important; padding: 0 !important; display: block !important; }
            #printInvoiceCard { box-shadow: none !important; border: none !important; max-width: 100% !important; }
        }
    </style>
</head>
<body class="pb-24 text-slate-800">

    <!-- Top Header -->
    <header class="sticky top-0 z-40 bg-slate-900 text-white shadow-lg no-print">
        <div class="max-w-3xl mx-auto px-4 py-3 flex items-center justify-between">
            <div class="flex items-center gap-2.5">
                <div class="w-10 h-10 rounded-xl bg-amber-500 text-slate-900 flex items-center justify-center font-extrabold text-xl shadow">چ</div>
                <div>
                    <h1 id="brandTitle" class="font-bold text-base leading-tight">کۆگای چەلەبی</h1>
                    <p class="text-[11px] text-emerald-400 flex items-center gap-1">
                        <span class="w-2 h-2 rounded-full bg-emerald-400 inline-block"></span>
                        <span data-i18n="onlineMode">ئامادەیە (بە خەت و بێ خەت)</span>
                    </p>
                </div>
            </div>
            <div class="flex items-center gap-2">
                <button onclick="toggleCurrency()" id="currencyBtn" class="bg-slate-800 border border-slate-700 text-amber-400 text-xs font-bold px-2.5 py-1.5 rounded-lg">IQD</button>
                <select id="langSelect" onchange="changeLang(this.value)" class="bg-slate-800 border border-slate-700 text-white text-xs font-semibold px-2 py-1.5 rounded-lg outline-none">
                    <option value="ku">کوردی</option>
                    <option value="ar">عربي</option>
                    <option value="en">EN</option>
                </select>
            </div>
        </div>
    </header>

    <main class="max-w-3xl mx-auto px-4 pt-4 no-print">

        <!-- TAB 1: PRODUCTS -->
        <section id="tab-products" class="space-y-4">
            <div class="flex gap-2">
                <div class="relative flex-1">
                    <i class="fa-solid fa-magnifying-glass absolute top-3.5 text-slate-400 start-3.5"></i>
                    <input type="text" id="searchInput" oninput="renderProducts()" data-i18n-placeholder="searchPlaceholder" placeholder="گەڕان بە ناو، بارکۆد، یان بەش..." class="w-full bg-white border border-slate-200 rounded-xl py-2.5 ps-10 pe-4 text-sm shadow-sm outline-none">
                </div>
                <button onclick="openScanner('search')" class="bg-slate-900 text-amber-400 px-3.5 rounded-xl shadow-sm flex items-center justify-center">
                    <i class="fa-solid fa-barcode text-xl"></i>
                </button>
            </div>
            <div id="categoryFilters" class="flex gap-2 overflow-x-auto hide-scrollbar pb-1"></div>
            <div id="productsGrid" class="grid grid-cols-2 sm:grid-cols-3 gap-3"></div>
        </section>

        <!-- TAB 2: SHOPS & DEBTS -->
        <section id="tab-shops" class="hidden space-y-4">
            <div class="grid grid-cols-2 gap-2.5">
                <div class="bg-white p-3.5 rounded-2xl shadow-sm border border-slate-100">
                    <p class="text-[11px] text-slate-500" data-i18n="totalShops">کۆی مشتەرییەکان</p>
                    <h3 id="totalShopsCount" class="text-xl font-extrabold text-slate-900 mt-0.5">0</h3>
                </div>
                <div class="bg-white p-3.5 rounded-2xl shadow-sm border border-red-100">
                    <p class="text-[11px] text-red-500" data-i18n="totalDebts">کۆی قەرز</p>
                    <h3 id="totalDebtsCount" class="text-xl font-extrabold text-red-600 mt-0.5">0</h3>
                </div>
            </div>
            <div class="flex items-center justify-between gap-2">
                <div class="relative flex-1">
                    <i class="fa-solid fa-magnifying-glass absolute top-3.5 text-slate-400 start-3.5"></i>
                    <input type="text" id="shopSearchInput" oninput="renderShops()" data-i18n-placeholder="searchShop" placeholder="گەڕان بە ناوی دوکان..." class="w-full bg-white border border-slate-200 rounded-xl py-2.5 ps-10 pe-4 text-sm shadow-sm outline-none">
                </div>
                <button onclick="openShopModal()" class="bg-slate-900 text-white text-xs font-bold px-3.5 py-3 rounded-xl flex items-center gap-1.5 shadow shrink-0">
                    <i class="fa-solid fa-plus text-amber-400"></i>
                    <span data-i18n="addShop">زیادکردنی دوکان</span>
                </button>
            </div>
            <div class="flex gap-2">
                <button id="filterAllShopsBtn" onclick="setShopFilter('ALL')" class="px-3 py-1.5 rounded-full text-xs font-bold bg-slate-900 text-amber-400" data-i18n="all">هەمووی</button>
                <button id="filterDebtorsBtn" onclick="setShopFilter('DEBT')" class="px-3 py-1.5 rounded-full text-xs font-bold bg-white text-red-600 border border-red-200" data-i18n="onlyDebtors">تەنها قەرزدارەکان</button>
            </div>
            <div id="shopsList" class="space-y-3"></div>
        </section>

        <!-- TAB 3: CART / ORDER -->
        <section id="tab-cart" class="hidden space-y-4">
            <div class="bg-white p-4 rounded-2xl shadow-sm border border-slate-100 space-y-3">
                <h2 class="font-bold text-slate-900 flex items-center gap-2">
                    <i class="fa-solid fa-file-invoice text-amber-500"></i>
                    <span data-i18n="currentOrder">وەسڵ و داواکاری ئێستا</span>
                </h2>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                    <div>
                        <label class="text-xs text-slate-500 block mb-1" data-i18n="selectShop">دوکان هەڵبژێرە:</label>
                        <select id="cartShopSelect" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2.5 text-sm outline-none"></select>
                    </div>
                    <div>
                        <label class="text-xs text-slate-500 block mb-1" data-i18n="selectRep">مەندووب هەڵبژێرە:</label>
                        <select id="cartRepSelect" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2.5 text-sm outline-none"></select>
                    </div>
                </div>
            </div>

            <div id="cartItems" class="space-y-2.5"></div>

            <div id="cartSummary" class="hidden bg-white p-4 rounded-2xl shadow-sm border border-slate-100 space-y-3">
                <div class="flex justify-between items-center text-sm border-b border-slate-100 pb-2.5">
                    <span class="text-slate-500" data-i18n="grandTotal">کۆی گشتی وەسڵ:</span>
                    <span id="cartTotalDisplay" class="font-extrabold text-lg text-slate-900">0</span>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                    <div>
                        <label class="text-xs text-slate-500 block mb-1" data-i18n="paidNow">پارەی وەرگیراو (نەقد - IQD)</label>
                        <input type="number" id="paidNowInput" oninput="updateRemainingDebtPreview()" placeholder="0" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm font-bold outline-none">
                    </div>
                    <div class="bg-red-50 border border-red-100 rounded-xl p-2.5 flex flex-col justify-center">
                        <span class="text-[11px] text-red-600" data-i18n="remainingDebt">قەرزی ماوە:</span>
                        <strong id="remainingDebtPreview" class="text-sm font-extrabold text-red-700">0</strong>
                    </div>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 pt-1">
                    <button onclick="saveOrder(false)" class="bg-slate-900 text-amber-400 font-bold py-3 rounded-xl text-sm flex items-center justify-center gap-2">
                        <i class="fa-solid fa-check-circle"></i>
                        <span data-i18n="confirmOrder">تۆمارکردن و وەسڵ</span>
                    </button>
                    <button onclick="saveOrder(true)" class="bg-emerald-600 text-white font-bold py-3 rounded-xl text-sm flex items-center justify-center gap-2">
                        <i class="fa-brands fa-whatsapp text-lg"></i>
                        <span data-i18n="saveAndWhatsapp">تۆمارکردن و واتسئەپ</span>
                    </button>
                </div>
            </div>
        </section>

        <!-- TAB 4: ADMIN -->
        <section id="tab-admin" class="hidden space-y-4">
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
                <div class="bg-white p-3.5 rounded-2xl border border-slate-100 shadow-sm">
                    <p class="text-[11px] text-slate-500" data-i18n="statProducts">بەرهەمەکان</p>
                    <h3 id="statProducts" class="text-xl font-extrabold text-slate-900 mt-0.5">0</h3>
                </div>
                <div class="bg-white p-3.5 rounded-2xl border border-slate-100 shadow-sm">
                    <p class="text-[11px] text-slate-500" data-i18n="statCategories">بەشەکان</p>
                    <h3 id="statCategories" class="text-xl font-extrabold text-blue-600 mt-0.5">0</h3>
                </div>
                <div class="bg-white p-3.5 rounded-2xl border border-slate-100 shadow-sm">
                    <p class="text-[11px] text-slate-500" data-i18n="totalDebts">کۆی قەرز</p>
                    <h3 id="statDebts" class="text-lg font-extrabold text-red-600 mt-0.5">0</h3>
                </div>
                <div class="bg-white p-3.5 rounded-2xl border border-slate-100 shadow-sm">
                    <p class="text-[11px] text-slate-500" data-i18n="statProfit">قازانجی خەمڵێنراو</p>
                    <h3 id="statProfit" class="text-lg font-extrabold text-amber-600 mt-0.5">0</h3>
                </div>
            </div>

            <!-- DAILY SALES REPORT -->
            <div class="bg-white p-4 rounded-2xl border border-amber-200 shadow-sm space-y-3">
                <div class="flex items-center justify-between gap-2">
                    <h3 class="font-bold text-sm flex items-center gap-2 text-slate-900">
                        <i class="fa-solid fa-chart-line text-amber-500"></i>
                        <span data-i18n="dailyReport">ڕاپۆرتی فرۆشتنی ڕۆژانە</span>
                    </h3>
                    <input type="date" id="reportDateInput" onchange="renderDailyReport()" class="bg-slate-50 border border-slate-200 rounded-lg px-2 py-1 text-xs font-bold outline-none">
                </div>
                <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 text-center">
                    <div class="bg-slate-50 p-2.5 rounded-xl">
                        <p class="text-[10px] text-slate-500">ژمارەی وەسڵ</p>
                        <strong id="repInvoicesCount" class="text-sm text-slate-900">0</strong>
                    </div>
                    <div class="bg-amber-50 p-2.5 rounded-xl">
                        <p class="text-[10px] text-amber-700">کۆی فرۆشتن</p>
                        <strong id="repTotalSales" class="text-sm text-amber-900">0</strong>
                    </div>
                    <div class="bg-emerald-50 p-2.5 rounded-xl">
                        <p class="text-[10px] text-emerald-700">نەقدی وەرگیراو</p>
                        <strong id="repTotalPaid" class="text-sm text-emerald-900">0</strong>
                    </div>
                    <div class="bg-red-50 p-2.5 rounded-xl">
                        <p class="text-[10px] text-red-700">قەرزی نوێ</p>
                        <strong id="repTotalDebt" class="text-sm text-red-900">0</strong>
                    </div>
                </div>
                <div id="repByRepList" class="space-y-1.5 pt-1 text-xs"></div>
            </div>

            <!-- MANAGE SALES REPS -->
            <div class="bg-white p-4 rounded-2xl border border-slate-100 shadow-sm space-y-3">
                <h3 class="font-bold text-sm flex items-center gap-2">
                    <i class="fa-solid fa-users text-amber-500"></i>
                    <span data-i18n="manageReps">هەژماری مەندووبەکان</span>
                </h3>
                <div class="flex gap-2">
                    <input type="text" id="newRepInput" placeholder="ناوی مەندووبی نوێ..." class="flex-1 bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm outline-none">
                    <button onclick="addRep()" class="bg-slate-900 text-amber-400 px-4 py-2 rounded-xl text-sm font-bold" data-i18n="add">زیادکردن</button>
                </div>
                <div id="adminRepsList" class="flex flex-wrap gap-2"></div>
            </div>

            <!-- Exchange Rate & Backup -->
            <div class="bg-white p-4 rounded-2xl border border-slate-100 shadow-sm space-y-3">
                <div class="flex items-center justify-between gap-3">
                    <div>
                        <h4 class="font-bold text-sm" data-i18n="exchangeRate">نرخی ١ دۆلار بەرامبەر دینار</h4>
                        <p class="text-[11px] text-slate-500" data-i18n="exchangeHint">بۆ گۆڕینی نرخەکان IQD / USD</p>
                    </div>
                    <div class="flex items-center gap-2">
                        <input type="number" id="exchangeRateInput" class="w-24 bg-slate-50 border border-slate-200 rounded-lg px-2 py-1.5 text-sm font-bold text-center outline-none">
                        <button onclick="saveExchangeRate()" class="bg-slate-900 text-white text-xs px-3 py-2 rounded-lg font-bold" data-i18n="save">سەیڤ</button>
                    </div>
                </div>
                <div class="flex gap-2 pt-2 border-t border-slate-100">
                    <button onclick="exportBackup()" class="flex-1 bg-slate-100 text-slate-800 text-xs font-bold py-2 rounded-xl">
                        <i class="fa-solid fa-download"></i> باکئەپ (JSON)
                    </button>
                    <label class="flex-1 bg-amber-50 text-amber-800 text-xs font-bold py-2 rounded-xl text-center cursor-pointer">
                        <i class="fa-solid fa-upload"></i> گەڕاندنەوەی باکئەپ
                        <input type="file" accept=".json" onchange="importBackup(event)" class="hidden">
                    </label>
                </div>
            </div>

            <!-- Manage Categories -->
            <div class="bg-white p-4 rounded-2xl border border-slate-100 shadow-sm space-y-3">
                <h3 class="font-bold text-sm flex items-center gap-2">
                    <i class="fa-solid fa-layer-group text-amber-500"></i>
                    <span data-i18n="manageCats">بەڕێوەبردنی بەشەکان</span>
                </h3>
                <div class="flex gap-2">
                    <input type="text" id="newCatInput" placeholder="ناوی بەشی نوێ..." class="flex-1 bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm outline-none">
                    <button onclick="addCategory()" class="bg-slate-900 text-amber-400 px-4 py-2 rounded-xl text-sm font-bold" data-i18n="add">زیادکردن</button>
                </div>
                <div id="adminCatList" class="flex flex-wrap gap-2"></div>
            </div>

            <!-- Add / Edit Product -->
            <div class="bg-white p-4 rounded-2xl border border-slate-100 shadow-sm space-y-3">
                <div class="flex items-center justify-between">
                    <h3 class="font-bold text-sm flex items-center gap-2">
                        <i class="fa-solid fa-box-open text-amber-500"></i>
                        <span data-i18n="addProductTitle">زیادکردنی بەرهەمی نوێ</span>
                    </h3>
                    <button onclick="resetProductForm()" class="text-xs text-slate-400 hover:text-red-500" data-i18n="reset">پاککردنەوە</button>
                </div>
                <input type="hidden" id="editProductId">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                    <input type="text" id="pName" placeholder="ناوی بەرهەم" class="bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm outline-none">
                    <select id="pCategory" class="bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm outline-none"></select>
                    <div class="flex gap-1.5">
                        <input type="text" id="pBarcode" placeholder="بارکۆد" class="flex-1 bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm outline-none">
                        <button onclick="openScanner('input')" class="bg-slate-900 text-amber-400 px-3 rounded-xl"><i class="fa-solid fa-barcode"></i></button>
                    </div>
                    <input type="text" id="pImage" placeholder="لینکی وێنە (ئارەزوومەندانە)" class="bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm outline-none">
                    <input type="number" id="pBuyPrice" placeholder="نرخی کڕین (IQD)" class="bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm outline-none">
                    <input type="number" id="pSellPrice" placeholder="نرخی فرۆشتن (IQD)" class="bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm outline-none">
                    <input type="number" id="pDiscount" placeholder="داشکاندن (%)" min="0" max="100" class="bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm outline-none">
                    <input type="number" id="pStock" placeholder="ژمارە لە کۆگا" class="bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm outline-none">
                </div>
                <button onclick="saveProduct()" class="w-full bg-amber-500 text-slate-900 font-bold py-2.5 rounded-xl" data-i18n="saveProduct">سەیڤکردنی بەرهەم</button>
            </div>

            <div class="bg-white p-4 rounded-2xl border border-slate-100 shadow-sm space-y-3">
                <h3 class="font-bold text-sm" data-i18n="manageProducts">لیستی بەرهەمەکان</h3>
                <div id="adminProductsList" class="space-y-2.5 max-h-96 overflow-y-auto"></div>
            </div>
        </section>
    </main>

    <!-- Bottom Nav -->
    <nav class="fixed bottom-0 left-0 right-0 glass border-t border-slate-200 z-40 no-print">
        <div class="max-w-3xl mx-auto flex justify-around items-center py-2">
            <button onclick="switchTab('products')" class="nav-btn flex flex-col items-center text-amber-600 font-bold text-[11px]" data-tab="products">
                <i class="fa-solid fa-store text-lg mb-0.5"></i><span data-i18n="navProducts">کۆگا</span>
            </button>
            <button onclick="switchTab('shops')" class="nav-btn flex flex-col items-center text-slate-500 text-[11px]" data-tab="shops">
                <i class="fa-solid fa-shop text-lg mb-0.5"></i><span data-i18n="navShops">دوکان و قەرز</span>
            </button>
            <button onclick="switchTab('cart')" class="nav-btn relative flex flex-col items-center text-slate-500 text-[11px]" data-tab="cart">
                <i class="fa-solid fa-cart-shopping text-lg mb-0.5"></i>
                <span id="cartBadge" class="absolute -top-1 -end-2 bg-red-500 text-white text-[10px] w-4 h-4 rounded-full flex items-center justify-center font-bold hidden">0</span>
                <span data-i18n="navCart">وەسڵ</span>
            </button>
            <button onclick="openAdminTab()" class="nav-btn flex flex-col items-center text-slate-500 text-[11px]" data-tab="admin">
                <i class="fa-solid fa-user-shield text-lg mb-0.5"></i><span data-i18n="navAdmin">بەڕێوەبردن</span>
            </button>
        </div>
    </nav>

    <!-- Scanner Modal -->
    <div id="scannerModal" class="hidden fixed inset-0 bg-black/80 z-50 flex items-center justify-center p-4 no-print">
        <div class="bg-white w-full max-w-sm rounded-2xl overflow-hidden shadow-2xl">
            <div class="p-3 bg-slate-900 text-white flex justify-between items-center">
                <span class="font-bold text-sm">خوێندنەوەی بارکۆد</span>
                <button onclick="closeScanner()"><i class="fa-solid fa-xmark text-lg"></i></button>
            </div>
            <div id="reader" class="w-full"></div>
        </div>
    </div>

    <!-- Add Shop Modal -->
    <div id="shopModal" class="hidden fixed inset-0 bg-black/60 z-50 flex items-center justify-center p-4 no-print">
        <div class="bg-white w-full max-w-sm rounded-2xl p-5 space-y-3 shadow-2xl">
            <h3 class="font-bold text-slate-900">زیادکردنی دوکان</h3>
            <input type="text" id="sName" placeholder="ناوی دوکان" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm outline-none">
            <input type="text" id="sOwner" placeholder="ناوی خاوەن دوکان" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm outline-none">
            <input type="tel" id="sPhone" placeholder="ژمارەی مۆبایل (964750...)" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm outline-none">
            <input type="number" id="sInitialDebt" placeholder="قەرزی پێشوو (IQD)" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm outline-none">
            <div class="flex gap-2">
                <input type="text" id="sLocation" placeholder="لۆکەیشن (GPS)" class="flex-1 bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm outline-none">
                <button onclick="getGPSLocation()" class="bg-emerald-600 text-white px-3 rounded-xl text-xs font-bold"><i class="fa-solid fa-location-crosshairs"></i> GPS</button>
            </div>
            <div class="flex gap-2 pt-2">
                <button onclick="saveShop()" class="flex-1 bg-slate-900 text-amber-400 font-bold py-2.5 rounded-xl text-sm">سەیڤ</button>
                <button onclick="closeShopModal()" class="flex-1 bg-slate-200 text-slate-700 font-bold py-2.5 rounded-xl text-sm">هەڵوەشاندنەوە</button>
            </div>
        </div>
    </div>

    <!-- Shop Details Modal -->
    <div id="shopDetailsModal" class="hidden fixed inset-0 bg-black/60 z-50 flex items-center justify-center p-4 no-print">
        <div class="bg-white w-full max-w-lg rounded-2xl p-5 space-y-4 shadow-2xl max-h-[90vh] overflow-y-auto">
            <div class="flex items-start justify-between border-b border-slate-100 pb-3">
                <div>
                    <h3 id="detailShopName" class="font-extrabold text-base text-slate-900"></h3>
                    <p id="detailShopMeta" class="text-xs text-slate-500"></p>
                </div>
                <button onclick="closeShopDetails()" class="text-slate-400"><i class="fa-solid fa-xmark text-xl"></i></button>
            </div>
            <div class="bg-red-50 border border-red-100 rounded-2xl p-3.5 flex items-center justify-between gap-2">
                <div>
                    <p class="text-xs text-red-600">قەرزی ئێستای دوکان</p>
                    <h4 id="detailShopDebt" class="text-xl font-extrabold text-red-700">0</h4>
                </div>
                <div class="flex gap-1.5">
                    <input type="number" id="payDebtAmount" placeholder="بڕی پارە" class="w-28 bg-white border border-red-200 rounded-xl px-2.5 py-2 text-xs font-bold outline-none">
                    <button onclick="recordDebtPayment()" class="bg-emerald-600 text-white text-xs font-bold px-3 py-2 rounded-xl">وەرگرتنەوە</button>
                </div>
            </div>
            <div>
                <h4 class="font-bold text-xs text-slate-700 mb-2">مێژووی وەسڵەکانی ئەم دوکانە</h4>
                <div id="detailShopInvoices" class="space-y-2"></div>
            </div>
        </div>
    </div>

    <!-- Printable Invoice Modal -->
    <div id="printInvoiceModal" class="hidden fixed inset-0 bg-black/70 z-50 flex items-center justify-center p-4">
        <div id="printInvoiceCard" class="bg-white w-full max-w-md rounded-2xl p-5 space-y-4 shadow-2xl">
            <div class="flex justify-between items-start border-b border-dashed border-slate-300 pb-3">
                <div>
                    <h2 id="invBrand" class="font-extrabold text-lg text-slate-900">کۆگای چەلەبی</h2>
                    <p class="text-[11px] text-slate-500" id="invDate"></p>
                    <p class="text-xs font-bold text-slate-700 mt-1" id="invShop"></p>
                    <p class="text-[11px] text-slate-500" id="invRep"></p>
                </div>
                <span class="text-[10px] bg-slate-100 px-2 py-1 rounded font-bold" id="invId"></span>
            </div>
            <table class="w-full text-xs">
                <thead>
                    <tr class="border-b border-slate-200 text-slate-500">
                        <th class="text-start py-1.5">بەرهەم</th>
                        <th class="text-center py-1.5">بڕ</th>
                        <th class="text-end py-1.5">کۆ</th>
                    </tr>
                </thead>
                <tbody id="invItems"></tbody>
            </table>
            <div class="border-t border-dashed border-slate-300 pt-3 space-y-1 text-xs">
                <div class="flex justify-between font-bold text-sm"><span>کۆی گشتی:</span><span id="invTotal"></span></div>
                <div class="flex justify-between text-emerald-700"><span>دراو (نەقد):</span><span id="invPaid"></span></div>
                <div class="flex justify-between text-red-600 font-bold"><span>قەرزی ماوە:</span><span id="invDebt"></span></div>
            </div>
            <div class="flex gap-2 pt-2 no-print">
                <button onclick="window.print()" class="flex-1 bg-slate-900 text-amber-400 font-bold py-2.5 rounded-xl text-xs"><i class="fa-solid fa-print"></i> پرێنت / PDF</button>
                <button id="invWhatsappBtn" class="flex-1 bg-emerald-600 text-white font-bold py-2.5 rounded-xl text-xs"><i class="fa-brands fa-whatsapp"></i> واتسئەپ</button>
                <button onclick="closeInvoiceModal()" class="bg-slate-200 text-slate-700 font-bold px-4 py-2.5 rounded-xl text-xs">داخستن</button>
            </div>
        </div>
    </div>

    <script>
        const i18n = {
            ku: { dir: 'rtl', brand: 'کۆگای چەلەبی', onlineMode: 'ئامادەیە (بە خەت و بێ خەت)', searchPlaceholder: 'گەڕان بە ناو، بارکۆد، یان بەش...', all: 'هەمووی', onlyDebtors: 'تەنها قەرزدارەکان', totalShops: 'کۆی مشتەرییەکان', totalDebts: 'کۆی قەرز', addShop: 'زیادکردنی دوکان', searchShop: 'گەڕان بە ناوی دوکان...', currentOrder: 'وەسڵ و داواکاری ئێستا', selectShop: 'دوکان هەڵبژێرە:', selectRep: 'مەندووب هەڵبژێرە:', grandTotal: 'کۆی گشتی وەسڵ:', paidNow: 'پارەی وەرگیراو (IQD)', remainingDebt: 'قەرزی ماوە:', confirmOrder: 'تۆمارکردن و وەسڵ', saveAndWhatsapp: 'تۆمارکردن و واتسئەپ', statProducts: 'بەرهەمەکان', statCategories: 'بەشەکان', statProfit: 'قازانجی خەمڵێنراو', dailyReport: 'ڕاپۆرتی فرۆشتنی ڕۆژانە', manageReps: 'هەژماری مەندووبەکان', exchangeRate: 'نرخی ١ دۆلار', exchangeHint: 'بۆ گۆڕین IQD / USD', save: 'سەیڤ', manageCats: 'بەشەکان', add: 'زیادکردن', addProductTitle: 'زیادکردنی بەرهەم', reset: 'پاککردنەوە', saveProduct: 'سەیڤکردنی بەرهەم', manageProducts: 'لیستی بەرهەمەکان', navProducts: 'کۆگا', navShops: 'دوکان و قەرز', navCart: 'وەسڵ', navAdmin: 'بەڕێوەبردن', addToCart: 'زیادکردن بۆ وەسڵ', buy: 'کڕین', sell: 'فرۆشتن' },
            ar: { dir: 'rtl', brand: 'كوگاي چلبي', onlineMode: 'جاهز (يعمل بدون إنترنت)', searchPlaceholder: 'بحث بالاسم أو الباركود...', all: 'الكل', onlyDebtors: 'المدينون فقط', totalShops: 'إجمالي العملاء', totalDebts: 'إجمالي الديون', addShop: 'إضافة محل', searchShop: 'بحث باسم المحل...', currentOrder: 'الفاتورة الحالية', selectShop: 'اختر المحل:', selectRep: 'اختر المندوب:', grandTotal: 'المجموع الكلي:', paidNow: 'المدفوع نقداً (IQD)', remainingDebt: 'المتبقي (دين):', confirmOrder: 'حفظ وعرض الفاتورة', saveAndWhatsapp: 'حفظ وواتساب', statProducts: 'المنتجات', statCategories: 'الأقسام', statProfit: 'الأرباح المتوقعة', dailyReport: 'تقرير المبيعات اليومي', manageReps: 'حسابات المناديب', exchangeRate: 'سعر الدولار', exchangeHint: 'للتحويل IQD / USD', save: 'حفظ', manageCats: 'الأقسام', add: 'إضافة', addProductTitle: 'إضافة منتج', reset: 'مسح', saveProduct: 'حفظ المنتج', manageProducts: 'قائمة المنتجات', navProducts: 'المخزن', navShops: 'المحلات والديون', navCart: 'الفاتورة', navAdmin: 'الإدارة', addToCart: 'إضافة للفاتورة', buy: 'شراء', sell: 'بيع' },
            en: { dir: 'ltr', brand: 'Kogay Chalaby', onlineMode: 'Ready (Offline Supported)', searchPlaceholder: 'Search name, barcode, category...', all: 'All', onlyDebtors: 'Debtors Only', totalShops: 'Total Clients', totalDebts: 'Total Debts', addShop: 'Add Shop', searchShop: 'Search shop...', currentOrder: 'Current Order', selectShop: 'Select shop:', selectRep: 'Select sales rep:', grandTotal: 'Grand Total:', paidNow: 'Paid Cash (IQD)', remainingDebt: 'Remaining Debt:', confirmOrder: 'Save & Invoice', saveAndWhatsapp: 'Save & WhatsApp', statProducts: 'Products', statCategories: 'Categories', statProfit: 'Est. Profit', dailyReport: 'Daily Sales Report', manageReps: 'Sales Reps Accounts', exchangeRate: '1 USD Rate', exchangeHint: 'IQD / USD', save: 'Save', manageCats: 'Categories', add: 'Add', addProductTitle: 'Add Product', reset: 'Clear', saveProduct: 'Save Product', manageProducts: 'Products List', navProducts: 'Catalog', navShops: 'Shops & Debts', navCart: 'Order', navAdmin: 'Admin', addToCart: 'Add to Order', buy: 'Buy', sell: 'Sell' }
        };

        const defaultData = {
            lang: 'ku', currency: 'IQD', exchangeRate: 1500,
            categories: ['شامپۆ', 'کۆسمەتیک', 'کارەبایی'],
            reps: ['مەندووبی سەرەکی'],
            products: [
                { id: 1, name: 'شامپۆی ئەسڵی ئارگان', category: 'شامپۆ', barcode: '1001', buyPrice: 4000, sellPrice: 6000, discount: 10, stock: 50, image: '' },
                { id: 2, name: 'سێرۆمی قژ تالی ئاوریشم', category: 'کۆسمەتیک', barcode: '1002', buyPrice: 7000, sellPrice: 10000, discount: 0, stock: 30, image: '' }
            ],
            shops: [
                { id: 1, name: 'کۆسمەتیکی هەولێر', owner: 'ئارام', phone: '9647500000000', location: '', debt: 150000, invoices: [] }
            ],
            cart: []
        };

        let appData = JSON.parse(localStorage.getItem('kogay_chalaby_v3')) || defaultData;
        if (!appData.reps || !appData.reps.length) appData.reps = ['مەندووبی سەرەکی'];

        let selectedCategory = 'ALL', shopFilter = 'ALL', activeShopId = null, adminUnlocked = false, html5QrcodeScanner = null, scannerTarget = 'search';

        function saveData() { localStorage.setItem('kogay_chalaby_v3', JSON.stringify(appData)); }
        function formatMoney(iqd) { return appData.currency === 'USD' ? '$' + (Number(iqd || 0) / appData.exchangeRate).toFixed(2) : Number(iqd || 0).toLocaleString() + ' د.ع'; }
        function toggleCurrency() { appData.currency = appData.currency === 'IQD' ? 'USD' : 'IQD'; document.getElementById('currencyBtn').textContent = appData.currency; saveData(); renderAll(); }

        function changeLang(lang) {
            appData.lang = lang;
            const t = i18n[lang];
            document.documentElement.dir = t.dir;
            document.documentElement.lang = lang;
            document.getElementById('brandTitle').textContent = t.brand;
            document.querySelectorAll('[data-i18n]').forEach(el => { const k = el.getAttribute('data-i18n'); if (t[k]) el.textContent = t[k]; });
            document.querySelectorAll('[data-i18n-placeholder]').forEach(el => { const k = el.getAttribute('data-i18n-placeholder'); if (t[k]) el.placeholder = t[k]; });
            saveData(); renderAll();
        }

        function switchTab(tab) {
            ['products', 'shops', 'cart', 'admin'].forEach(t => document.getElementById('tab-' + t).classList.toggle('hidden', t !== tab));
            document.querySelectorAll('.nav-btn').forEach(btn => {
                const a = btn.dataset.tab === tab;
                btn.classList.toggle('text-amber-600', a);
                btn.classList.toggle('font-bold', a);
                btn.classList.toggle('text-slate-500', !a);
            });
            renderAll();
        }

        function openAdminTab() {
            if (!adminUnlocked) {
                if (prompt('پاسۆردی ژووری بەڕێوەبردن (بنەڕەتی: 1234):') !== '1234') return alert('پاسۆرد هەڵەیە!');
                adminUnlocked = true;
            }
            switchTab('admin');
        }

        // Reps
        function addRep() {
            const val = document.getElementById('newRepInput').value.trim();
            if (val && !appData.reps.includes(val)) { appData.reps.push(val); document.getElementById('newRepInput').value = ''; saveData(); renderAll(); }
        }
        function deleteRep(rep) {
            if (appData.reps.length <= 1) return alert('پێویستە لانی کەم یەک مەندووب هەبێت.');
            if (confirm(`سڕینەوەی مەندووب (${rep})؟`)) { appData.reps = appData.reps.filter(r => r !== rep); saveData(); renderAll(); }
        }

        // Daily Sales Report
        function renderDailyReport() {
            const dateInput = document.getElementById('reportDateInput');
            if (!dateInput.value) dateInput.value = new Date().toISOString().slice(0, 10);
            const targetDate = dateInput.value;

            let count = 0, totalSales = 0, totalPaid = 0, totalDebt = 0;
            const byRep = {};

            appData.shops.forEach(s => {
                (s.invoices || []).forEach(inv => {
                    if (inv.isoDate === targetDate) {
                        count++;
                        totalSales += inv.total || 0;
                        totalPaid += inv.paid || 0;
                        totalDebt += inv.debt || 0;
                        const rep = inv.rep || 'مەندووبی سەرەکی';
                        byRep[rep] = (byRep[rep] || 0) + (inv.total || 0);
                    }
                });
            });

            document.getElementById('repInvoicesCount').textContent = count;
            document.getElementById('repTotalSales').textContent = formatMoney(totalSales);
            document.getElementById('repTotalPaid').textContent = formatMoney(totalPaid);
            document.getElementById('repTotalDebt').textContent = formatMoney(totalDebt);

            const repList = document.getElementById('repByRepList');
            const entries = Object.entries(byRep);
            repList.innerHTML = entries.length
                ? `<p class="font-bold text-slate-600 mb-1">فرۆشتن بەپێی مەندووب:</p>` + entries.map(([r, amt]) => `<div class="flex justify-between bg-slate-50 px-3 py-1.5 rounded-lg"><span>${r}</span><strong class="text-slate-900">${formatMoney(amt)}</strong></div>`).join('')
                : `<p class="text-center text-slate-400">لەم بەروارەدا هیچ وەسڵێک نییە.</p>`;
        }

        // Categories
        function renderCategories() {
            const t = i18n[appData.lang];
            document.getElementById('categoryFilters').innerHTML =
                `<button onclick="selectCategory('ALL')" class="px-4 py-1.5 rounded-full text-xs font-bold whitespace-nowrap ${selectedCategory === 'ALL' ? 'bg-slate-900 text-amber-400' : 'bg-white text-slate-600 border border-slate-200'}">${t.all}</button>` +
                appData.categories.map(c => `<button onclick="selectCategory('${c}')" class="px-4 py-1.5 rounded-full text-xs font-bold whitespace-nowrap ${selectedCategory === c ? 'bg-slate-900 text-amber-400' : 'bg-white text-slate-600 border border-slate-200'}">${c}</button>`).join('');
            document.getElementById('pCategory').innerHTML = appData.categories.map(c => `<option value="${c}">${c}</option>`).join('');
            document.getElementById('adminCatList').innerHTML = appData.categories.map(c => `<span class="bg-slate-100 px-3 py-1 rounded-full text-xs font-semibold flex items-center gap-2">${c}<button onclick="deleteCategory('${c}')" class="text-red-500"><i class="fa-solid fa-xmark"></i></button></span>`).join('');
            document.getElementById('adminRepsList').innerHTML = appData.reps.map(r => `<span class="bg-amber-50 text-amber-900 px-3 py-1 rounded-full text-xs font-semibold flex items-center gap-2">${r}<button onclick="deleteRep('${r}')" class="text-red-500"><i class="fa-solid fa-xmark"></i></button></span>`).join('');
            document.getElementById('cartRepSelect').innerHTML = appData.reps.map(r => `<option value="${r}">${r}</option>`).join('');
        }
        function selectCategory(c) { selectedCategory = c; renderAll(); }
        function addCategory() { const v = document.getElementById('newCatInput').value.trim(); if (v && !appData.categories.includes(v)) { appData.categories.push(v); document.getElementById('newCatInput').value = ''; saveData(); renderAll(); } }
        function deleteCategory(c) { if (confirm(`سڕینەوەی بەشی (${c})؟`)) { appData.categories = appData.categories.filter(x => x !== c); if (selectedCategory === c) selectedCategory = 'ALL'; saveData(); renderAll(); } }

        // Products
        function renderProducts() {
            const t = i18n[appData.lang];
            const q = document.getElementById('searchInput').value.trim().toLowerCase();
            const filtered = appData.products.filter(p => (selectedCategory === 'ALL' || p.category === selectedCategory) && (!q || p.name.toLowerCase().includes(q) || p.category.toLowerCase().includes(q) || (p.barcode && p.barcode.toLowerCase().includes(q))));
            document.getElementById('productsGrid').innerHTML = filtered.length ? filtered.map(p => {
                const sell = p.discount > 0 ? p.sellPrice * (1 - p.discount / 100) : p.sellPrice;
                const img = p.image ? `<img src="${p.image}" class="w-full h-28 object-cover rounded-xl bg-slate-100">` : `<div class="w-full h-28 rounded-xl bg-slate-100 flex items-center justify-center text-slate-400 text-3xl"><i class="fa-solid fa-box-open"></i></div>`;
                return `<div class="bg-white rounded-2xl p-2.5 shadow-sm border border-slate-100 flex flex-col justify-between relative">
                    ${p.discount > 0 ? `<span class="absolute top-3.5 start-3.5 bg-red-500 text-white text-[10px] font-bold px-2 py-0.5 rounded-full">-${p.discount}%</span>` : ''}
                    <div>${img}<span class="inline-block mt-2 text-[10px] font-semibold bg-amber-50 text-amber-700 px-2 py-0.5 rounded-md">${p.category}</span><h3 class="font-bold text-xs text-slate-900 mt-1 line-clamp-2">${p.name}</h3></div>
                    <div class="mt-2 pt-2 border-t border-slate-100">
                        ${p.discount > 0 ? `<span class="text-[10px] text-slate-400 line-through block">${formatMoney(p.sellPrice)}</span>` : ''}
                        <span class="font-extrabold text-sm text-slate-900">${formatMoney(sell)}</span>
                        <button onclick="addToCart(${p.id})" class="mt-2 w-full bg-slate-900 text-amber-400 text-[11px] font-bold py-1.5 rounded-xl"><i class="fa-solid fa-plus"></i> ${t.addToCart}</button>
                    </div>
                </div>`;
            }).join('') : `<div class="col-span-full text-center py-10 text-slate-400 text-sm">هیچ بەرهەمێک نەدۆزرایەوە.</div>`;
        }

        function saveProduct() {
            const id = document.getElementById('editProductId').value;
            const name = document.getElementById('pName').value.trim();
            const sellPrice = Number(document.getElementById('pSellPrice').value) || 0;
            if (!name || !sellPrice) return alert('ناوی بەرهەم و نرخی فرۆشتن بنووسە!');
            const obj = { id: id ? Number(id) : Date.now(), name, category: document.getElementById('pCategory').value, barcode: document.getElementById('pBarcode').value.trim(), image: document.getElementById('pImage').value.trim(), buyPrice: Number(document.getElementById('pBuyPrice').value) || 0, sellPrice, discount: Number(document.getElementById('pDiscount').value) || 0, stock: Number(document.getElementById('pStock').value) || 0 };
            if (id) { const idx = appData.products.findIndex(p => p.id == id); if (idx > -1) appData.products[idx] = obj; } else appData.products.unshift(obj);
            resetProductForm(); saveData(); renderAll();
        }
        function editProduct(id) {
            const p = appData.products.find(x => x.id === id); if (!p) return;
            document.getElementById('editProductId').value = p.id; document.getElementById('pName').value = p.name; document.getElementById('pCategory').value = p.category; document.getElementById('pBarcode').value = p.barcode; document.getElementById('pImage').value = p.image || ''; document.getElementById('pBuyPrice').value = p.buyPrice; document.getElementById('pSellPrice').value = p.sellPrice; document.getElementById('pDiscount').value = p.discount || 0; document.getElementById('pStock').value = p.stock || 0; window.scrollTo({ top: 0, behavior: 'smooth' });
        }
        function deleteProduct(id) { if (confirm('سڕینەوەی بەرهەم؟')) { appData.products = appData.products.filter(p => p.id !== id); saveData(); renderAll(); } }
        function resetProductForm() { document.getElementById('editProductId').value = ''; ['pName', 'pBarcode', 'pImage', 'pBuyPrice', 'pSellPrice', 'pDiscount', 'pStock'].forEach(i => document.getElementById(i).value = ''); }

        function renderAdmin() {
            const t = i18n[appData.lang];
            document.getElementById('statProducts').textContent = appData.products.length;
            document.getElementById('statCategories').textContent = appData.categories.length;
            document.getElementById('statDebts').textContent = formatMoney(appData.shops.reduce((s, x) => s + (x.debt || 0), 0));
            document.getElementById('exchangeRateInput').value = appData.exchangeRate;
            let profit = 0; appData.products.forEach(p => { const s = p.discount > 0 ? p.sellPrice * (1 - p.discount / 100) : p.sellPrice; profit += Math.max(0, s - p.buyPrice) * (p.stock || 1); });
            document.getElementById('statProfit').textContent = formatMoney(profit);
            document.getElementById('adminProductsList').innerHTML = appData.products.map(p => `<div class="bg-slate-50 p-3 rounded-xl flex items-center justify-between gap-2 border border-slate-100"><div class="min-w-0"><h4 class="font-bold text-xs truncate">${p.name}</h4><p class="text-[10px] text-slate-500">${p.category} | ${t.buy}: ${formatMoney(p.buyPrice)} | ${t.sell}: ${formatMoney(p.sellPrice)}</p></div><div class="flex gap-1.5 shrink-0"><button onclick="editProduct(${p.id})" class="bg-blue-100 text-blue-700 w-8 h-8 rounded-lg"><i class="fa-solid fa-pen text-xs"></i></button><button onclick="deleteProduct(${p.id})" class="bg-red-100 text-red-700 w-8 h-8 rounded-lg"><i class="fa-solid fa-trash text-xs"></i></button></div></div>`).join('');
            renderDailyReport();
        }
        function saveExchangeRate() { const v = Number(document.getElementById('exchangeRateInput').value); if (v > 0) { appData.exchangeRate = v; saveData(); renderAll(); alert('سەیڤ کرا!'); } }
        function exportBackup() { const a = document.createElement('a'); a.href = URL.createObjectURL(new Blob([JSON.stringify(appData, null, 2)], { type: 'application/json' })); a.download = `kogay-chalaby-${new Date().toISOString().slice(0,10)}.json`; a.click(); }
        function importBackup(e) { const f = e.target.files[0]; if (!f) return; const r = new FileReader(); r.onload = ev => { try { appData = JSON.parse(ev.target.result); saveData(); renderAll(); alert('گەڕێندرایەوە!'); } catch { alert('فایل هەڵەیە.'); } }; r.readAsText(f); }

        // Shops & Debts
        function setShopFilter(f) { shopFilter = f; document.getElementById('filterAllShopsBtn').className = f === 'ALL' ? 'px-3 py-1.5 rounded-full text-xs font-bold bg-slate-900 text-amber-400' : 'px-3 py-1.5 rounded-full text-xs font-bold bg-white text-slate-600 border border-slate-200'; document.getElementById('filterDebtorsBtn').className = f === 'DEBT' ? 'px-3 py-1.5 rounded-full text-xs font-bold bg-red-600 text-white' : 'px-3 py-1.5 rounded-full text-xs font-bold bg-white text-red-600 border border-red-200'; renderShops(); }
        function openShopModal() { document.getElementById('shopModal').classList.remove('hidden'); }
        function closeShopModal() { document.getElementById('shopModal').classList.add('hidden'); }
        function getGPSLocation() { if (!navigator.geolocation) return alert('GPS نییە.'); navigator.geolocation.getCurrentPosition(p => document.getElementById('sLocation').value = `https://maps.google.com/?q=${p.coords.latitude},${p.coords.longitude}`, () => alert('لۆکەیشن وەرنەگیرا.')); }
        function saveShop() { const n = document.getElementById('sName').value.trim(); if (!n) return alert('ناوی دوکان بنووسە!'); appData.shops.unshift({ id: Date.now(), name: n, owner: document.getElementById('sOwner').value.trim(), phone: document.getElementById('sPhone').value.trim().replace(/\D/g, ''), location: document.getElementById('sLocation').value.trim(), debt: Number(document.getElementById('sInitialDebt').value) || 0, invoices: [] }); ['sName', 'sOwner', 'sPhone', 'sLocation', 'sInitialDebt'].forEach(i => document.getElementById(i).value = ''); closeShopModal(); saveData(); renderAll(); }
        function renderShops() {
            const q = document.getElementById('shopSearchInput').value.trim().toLowerCase();
            document.getElementById('totalShopsCount').textContent = appData.shops.length;
            document.getElementById('totalDebtsCount').textContent = formatMoney(appData.shops.reduce((s, x) => s + (x.debt || 0), 0));
            const filtered = appData.shops.filter(s => (!q || s.name.toLowerCase().includes(q) || (s.owner && s.owner.toLowerCase().includes(q))) && (shopFilter === 'ALL' || (s.debt || 0) > 0));
            document.getElementById('shopsList').innerHTML = filtered.map(s => `<div onclick="openShopDetails(${s.id})" class="bg-white p-4 rounded-2xl shadow-sm border ${(s.debt || 0) > 0 ? 'border-red-200' : 'border-slate-100'} flex items-center justify-between cursor-pointer"><div><h3 class="font-bold text-sm text-slate-900">${s.name}</h3><p class="text-xs text-slate-500">${s.owner || ''} ${s.phone ? '• ' + s.phone : ''}</p><div class="flex gap-2 mt-1.5">${(s.debt || 0) > 0 ? `<span class="text-[11px] font-extrabold bg-red-50 text-red-600 px-2.5 py-0.5 rounded-full">قەرزدارە: ${formatMoney(s.debt)}</span>` : `<span class="text-[11px] font-bold bg-emerald-50 text-emerald-700 px-2.5 py-0.5 rounded-full">بێ قەرز</span>`}<span class="text-[11px] bg-slate-100 text-slate-600 px-2 py-0.5 rounded-full">وەسڵ: ${(s.invoices || []).length}</span></div></div><div class="flex gap-1.5" onclick="event.stopPropagation()">${s.location ? `<a href="${s.location}" target="_blank" class="bg-emerald-50 text-emerald-700 w-9 h-9 rounded-xl flex items-center justify-center"><i class="fa-solid fa-location-dot"></i></a>` : ''}${s.phone ? `<a href="tel:${s.phone}" class="bg-blue-50 text-blue-700 w-9 h-9 rounded-xl flex items-center justify-center"><i class="fa-solid fa-phone"></i></a>` : ''}</div></div>`).join('');
            document.getElementById('cartShopSelect').innerHTML = `<option value="">-- دوکان هەڵبژێرە --</option>` + appData.shops.map(s => `<option value="${s.id}">${s.name}</option>`).join('');
        }
        function openShopDetails(id) {
            activeShopId = id; const s = appData.shops.find(x => x.id === id); if (!s) return;
            document.getElementById('detailShopName').textContent = s.name; document.getElementById('detailShopMeta').textContent = `${s.owner || ''} • ${s.phone || ''}`; document.getElementById('detailShopDebt').textContent = formatMoney(s.debt || 0); document.getElementById('payDebtAmount').value = '';
            const invs = s.invoices || [];
            document.getElementById('detailShopInvoices').innerHTML = invs.length ? invs.map(i => `<div onclick="showInvoiceModal(${s.id}, ${i.id})" class="bg-slate-50 border border-slate-200 rounded-xl p-3 flex items-center justify-between cursor-pointer"><div><p class="font-bold text-xs">وەسڵ #${i.id} (${i.rep || 'مەندووب'})</p><p class="text-[10px] text-slate-500">${i.date} • کۆ: ${formatMoney(i.total)}</p></div><span class="text-[11px] font-bold ${i.debt > 0 ? 'text-red-600' : 'text-emerald-600'}">${i.debt > 0 ? 'قەرز: ' + formatMoney(i.debt) : 'تەواو دراوە'}</span></div>`).join('') : `<p class="text-xs text-slate-400 text-center py-4">هیچ وەسڵێک نییە.</p>`;
            document.getElementById('shopDetailsModal').classList.remove('hidden');
        }
        function closeShopDetails() { document.getElementById('shopDetailsModal').classList.add('hidden'); }
        function recordDebtPayment() { const a = Number(document.getElementById('payDebtAmount').value); if (!a || a <= 0) return alert('بڕی پارە بنووسە!'); const s = appData.shops.find(x => x.id === activeShopId); if (!s) return; s.debt = Math.max(0, (s.debt || 0) - a); saveData(); openShopDetails(s.id); renderShops(); }

        // Cart
        function addToCart(pid) { const p = appData.products.find(x => x.id === pid); if (!p) return; const sell = p.discount > 0 ? p.sellPrice * (1 - p.discount / 100) : p.sellPrice; const ex = appData.cart.find(c => c.id === pid); if (ex) ex.qty++; else appData.cart.push({ id: p.id, name: p.name, price: sell, qty: 1 }); saveData(); updateCartBadge(); }
        function updateCartBadge() { const c = appData.cart.reduce((s, i) => s + i.qty, 0); const b = document.getElementById('cartBadge'); b.textContent = c; b.classList.toggle('hidden', c === 0); }
        function getCartTotalIQD() { return appData.cart.reduce((s, i) => s + i.price * i.qty, 0); }
        function updateRemainingDebtPreview() { document.getElementById('remainingDebtPreview').textContent = formatMoney(Math.max(0, getCartTotalIQD() - (Number(document.getElementById('paidNowInput').value) || 0))); }
        function renderCart() {
            const c = document.getElementById('cartItems'), s = document.getElementById('cartSummary');
            if (!appData.cart.length) { c.innerHTML = `<div class="text-center py-10 text-slate-400 text-sm">وەسڵەکە بەتاڵە.</div>`; s.classList.add('hidden'); return; }
            s.classList.remove('hidden');
            c.innerHTML = appData.cart.map((i, idx) => `<div class="bg-white p-3 rounded-xl flex items-center justify-between shadow-sm border border-slate-100"><div><h4 class="font-bold text-xs">${i.name}</h4><p class="text-[11px] text-amber-600 font-bold">${formatMoney(i.price)}</p></div><div class="flex items-center gap-2"><button onclick="changeQty(${idx}, -1)" class="w-7 h-7 bg-slate-100 rounded-lg font-bold">-</button><span class="text-xs font-bold w-4 text-center">${i.qty}</span><button onclick="changeQty(${idx}, 1)" class="w-7 h-7 bg-slate-900 text-amber-400 rounded-lg font-bold">+</button></div></div>`).join('');
            const tot = getCartTotalIQD(); document.getElementById('cartTotalDisplay').textContent = formatMoney(tot); document.getElementById('paidNowInput').value = tot; updateRemainingDebtPreview();
        }
        function changeQty(idx, d) { appData.cart[idx].qty += d; if (appData.cart[idx].qty <= 0) appData.cart.splice(idx, 1); saveData(); renderCart(); updateCartBadge(); }
        function saveOrder(wa) {
            const sid = Number(document.getElementById('cartShopSelect').value); if (!sid) return alert('تکایە دوکان هەڵبژێرە!');
            const shop = appData.shops.find(x => x.id === sid); if (!shop) return;
            const total = getCartTotalIQD(), paid = Math.min(total, Number(document.getElementById('paidNowInput').value) || 0), debt = Math.max(0, total - paid);
            const inv = { id: Math.floor(100000 + Math.random() * 900000), isoDate: new Date().toISOString().slice(0, 10), date: new Date().toLocaleString('ku-IQ'), rep: document.getElementById('cartRepSelect').value, items: JSON.parse(JSON.stringify(appData.cart)), total, paid, debt };
            shop.invoices = shop.invoices || []; shop.invoices.unshift(inv); shop.debt = (shop.debt || 0) + debt;
            appData.cart = []; saveData(); renderAll(); showInvoiceModal(shop.id, inv.id); if (wa) sendInvoiceWhatsapp(shop, inv);
        }
        function showInvoiceModal(sid, iid) {
            const s = appData.shops.find(x => x.id === sid), i = (s?.invoices || []).find(x => x.id === iid); if (!s || !i) return;
            document.getElementById('invBrand').textContent = i18n[appData.lang].brand; document.getElementById('invDate').textContent = i.date; document.getElementById('invShop').textContent = `دوکان: ${s.name}`; document.getElementById('invRep').textContent = `مەندووب: ${i.rep || '-'}`; document.getElementById('invId').textContent = `#${i.id}`;
            document.getElementById('invItems').innerHTML = i.items.map(it => `<tr class="border-b border-slate-100"><td class="py-1.5">${it.name}</td><td class="text-center py-1.5">${it.qty}</td><td class="text-end py-1.5 font-bold">${formatMoney(it.price * it.qty)}</td></tr>`).join('');
            document.getElementById('invTotal').textContent = formatMoney(i.total); document.getElementById('invPaid').textContent = formatMoney(i.paid); document.getElementById('invDebt').textContent = formatMoney(i.debt);
            document.getElementById('invWhatsappBtn').onclick = () => sendInvoiceWhatsapp(s, i);
            document.getElementById('printInvoiceModal').classList.remove('hidden');
        }
        function closeInvoiceModal() { document.getElementById('printInvoiceModal').classList.add('hidden'); }
        function sendInvoiceWhatsapp(shop, inv) {
            let txt = `*کۆگای چەلەبی (Kogay Chalaby)*\nوەسڵ #${inv.id}\nدوکان: ${shop.name}\nمەندووب: ${inv.rep || '-'}\nبەروار: ${inv.date}\n------------------\n`;
            inv.items.forEach(i => txt += `• ${i.name} × ${i.qty} = ${formatMoney(i.price * i.qty)}\n`);
            txt += `------------------\nکۆی گشتی: ${formatMoney(inv.total)}\nدراو: ${formatMoney(inv.paid)}\nقەرزی وەسڵ: ${formatMoney(inv.debt)}\nکۆی قەرزی دوکان: ${formatMoney(shop.debt || 0)}`;
            const phone = (shop.phone || '').replace(/\D/g, '');
            window.open(phone ? `https://wa.me/${phone}?text=${encodeURIComponent(txt)}` : `https://wa.me/?text=${encodeURIComponent(txt)}`, '_blank');
        }

        // Scanner
        function openScanner(t) { scannerTarget = t; document.getElementById('scannerModal').classList.remove('hidden'); html5QrcodeScanner = new Html5Qrcode("reader"); html5QrcodeScanner.start({ facingMode: "environment" }, { fps: 10, qrbox: 220 }, txt => { if (scannerTarget === 'search') { document.getElementById('searchInput').value = txt; renderProducts(); } else document.getElementById('pBarcode').value = txt; closeScanner(); }, () => {}).catch(() => { alert('کامێرا نەکرایەوە.'); closeScanner(); }); }
        function closeScanner() { document.getElementById('scannerModal').classList.add('hidden'); if (html5QrcodeScanner) html5QrcodeScanner.stop().catch(() => {}); }

        function renderAll() { renderCategories(); renderProducts(); renderShops(); renderCart(); renderAdmin(); updateCartBadge(); }
        document.getElementById('langSelect').value = appData.lang;
        document.getElementById('currencyBtn').textContent = appData.currency;
        changeLang(appData.lang);
    </script>
</body>
</html>
