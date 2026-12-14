Welcome to the yasheikhexpress wiki!
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>YASHEIKH EXPRESS - Online Marketplace</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & Plus Jakarta Sans -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Plus+Jakarta+Sans:wght@700;800&display=swap" rel="stylesheet" />
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <!-- Leaflet Interactive Map CSS & JS -->
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <!-- Tone.js for Call Ringtone & Audio Feedback -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            navy: {
              950: '#04193B',
              900: '#072759',
              800: '#0A3678',
              700: '#10499E',
              600: '#1A5EC2',
            },
            brandOrange: {
              600: '#D96800',
              500: '#F57C00',
              400: '#FF9824',
              100: '#FFF3E0',
            }
          },
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Plus Jakarta Sans', 'sans-serif'],
          }
        }
      }
    }
  </script>

  <style>
    body {
      font-family: 'Inter', sans-serif;
      background-color: #F4F7FB;
      color: #0F172A;
      overflow-x: hidden;
    }
    .font-display {
      font-family: 'Plus Jakarta Sans', sans-serif;
    }
    /* Custom scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #E2E8F0;
    }
    ::-webkit-scrollbar-thumb {
      background: #0A3678;
      border-radius: 9999px;
    }
    #liveMap {
      height: 360px;
      width: 100%;
      z-index: 10;
      border-radius: 1rem;
    }
    @keyframes pulseRing {
      0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(245, 124, 0, 0.7); }
      70% { transform: scale(1); box-shadow: 0 0 0 14px rgba(245, 124, 0, 0); }
      100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(245, 124, 0, 0); }
    }
    .pulse-orange {
      animation: pulseRing 2s infinite;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Toast Notification Banner -->
  <div id="toastContainer" class="fixed top-4 right-4 z-[9999] flex flex-col gap-2 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

  <!-- TOP ANNOUNCEMENT & QUICK SOCIAL BAR -->
  <div class="bg-navy-950 text-white text-xs py-2 px-4 border-b border-navy-700/60">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-3">
        <span class="inline-flex items-center gap-1.5 font-semibold text-brandOrange-400">
          <i class="fa-solid fa-bolt"></i> YASHEIKH EXPRESS
        </span>
        <span class="hidden sm:inline text-slate-300">Buy & Sell Cars, Land, Houses, Solar, Phones & Clothes</span>
      </div>
      <div class="flex items-center gap-2 sm:gap-3">
        <a href="https://chat.whatsapp.com/Ef6MbWn2aPWDXlWYk5xUEO?s=cl&p=a&iam=2" target="_blank" rel="noopener"
           class="inline-flex items-center gap-1 bg-emerald-600 hover:bg-emerald-500 text-white px-2.5 py-1 rounded-full font-medium transition">
          <i class="fa-brands fa-whatsapp"></i> WhatsApp Group
        </a>
        <a href="https://facebook.com/groups/1520648093364692/" target="_blank" rel="noopener"
           class="inline-flex items-center gap-1 bg-blue-600 hover:bg-blue-500 text-white px-2.5 py-1 rounded-full font-medium transition">
          <i class="fa-brands fa-facebook"></i> Facebook
        </a>
        <a href="https://www.tiktok.com/@yasheikh.express?_r=1&_t=ZS-9C974Jryqdl" target="_blank" rel="noopener"
           class="inline-flex items-center gap-1 bg-slate-800 hover:bg-slate-700 border border-slate-600 text-white px-2.5 py-1 rounded-full font-medium transition">
          <i class="fa-brands fa-tiktok"></i> TikTok
        </a>
      </div>
    </div>
  </div>

  <!-- MAIN NAVIGATION HEADER -->
  <header class="sticky top-0 z-40 bg-navy-800 text-white shadow-lg border-b-4 border-brandOrange-500">
    <div class="max-w-7xl mx-auto px-4 py-3 flex items-center justify-between gap-3">
      <!-- Brand Logo & Name -->
      <a href="#top" class="flex items-center gap-3 group shrink-0">
        <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-xl overflow-hidden bg-navy-900 border-2 border-brandOrange-500 shadow-md flex items-center justify-center">
          <img src="1000740782.jpg" alt="Yasheikh Express Logo" class="w-full h-full object-cover"
               onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';" />
          <!-- Inline SVG Fallback matching the exact Yasheikh Express Y + Shopping Bag logo -->
          <svg style="display:none" viewBox="0 0 120 120" class="w-full h-full bg-[#0A3678] p-1">
            <circle cx="60" cy="56" r="44" fill="none" stroke="#F57C00" stroke-width="5" stroke-dasharray="210 65" />
            <path d="M26 22 L46 22 L60 44 L74 22 L94 22 L68 58 L52 58 Z" fill="#F57C00" />
            <path d="M48 56 C48 45, 72 45, 72 56" fill="none" stroke="#F57C00" stroke-width="5" />
            <rect x="42" y="56" width="36" height="32" rx="5" fill="#F57C00" />
            <text x="60" y="106" text-anchor="middle" fill="#FFFFFF" font-size="10" font-weight="800" font-family="sans-serif">YASHEIKH EXPRESS</text>
          </svg>
        </div>
        <div>
          <h1 class="font-display font-extrabold text-lg sm:text-xl tracking-tight leading-none text-white">
            YASHEIKH <span class="text-brandOrange-500">EXPRESS</span>
          </h1>
          <p class="text-[11px] sm:text-xs font-semibold tracking-wider text-brandOrange-400 uppercase mt-0.5">
            Online Marketplace
          </p>
        </div>
      </a>

      <!-- Primary Desktop & Mobile Action Buttons -->
      <div class="flex items-center gap-2 sm:gap-3">
        <button onclick="openUploadModal()"
                class="bg-brandOrange-500 hover:bg-brandOrange-600 text-white font-bold text-xs sm:text-sm px-3.5 sm:px-5 py-2.5 rounded-xl shadow-md transition flex items-center gap-2 pulse-orange">
          <i class="fa-solid fa-camera"></i>
          <span>Sell / Upload</span>
        </button>

        <button onclick="openSupportModal('chat')"
                class="bg-navy-900 hover:bg-navy-700 border border-navy-600 text-white font-semibold text-xs sm:text-sm px-3 sm:px-4 py-2.5 rounded-xl transition flex items-center gap-2">
          <i class="fa-solid fa-headset text-brandOrange-400"></i>
          <span class="hidden md:inline">Admin Chat & Call</span>
        </button>

        <button id="authHeaderBtn" onclick="openAuthModal()"
                class="bg-white text-navy-800 hover:bg-brandOrange-100 font-bold text-xs sm:text-sm px-3 sm:px-4 py-2.5 rounded-xl shadow transition flex items-center gap-2">
          <i class="fa-brands fa-google text-brandOrange-500"></i>
          <span id="authHeaderText">Register / Sign In</span>
        </button>
      </div>
    </div>
  </header>

  <!-- HERO SECTION WITH OFFICIAL LOGO & SHAREABLE LINK -->
  <section id="top" class="bg-gradient-to-br from-navy-900 via-navy-800 to-navy-950 text-white py-8 sm:py-12 px-4 border-b border-navy-700">
    <div class="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
      <!-- Left: Headline, Categories & Shareable Link -->
      <div class="lg:col-span-7 space-y-5">
        <div class="inline-flex items-center gap-2 bg-navy-950/80 border border-brandOrange-500/40 px-3.5 py-1.5 rounded-full text-xs sm:text-sm font-medium text-brandOrange-400">
          <span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></span>
          <span>Live Verified Marketplace • Instant Google Registration</span>
        </div>

        <h2 class="font-display font-extrabold text-3xl sm:text-4xl lg:text-5xl leading-tight">
          Buy & Sell <span class="text-brandOrange-500">Cars, Property & Products</span> Easily
        </h2>

        <p class="text-slate-200 text-sm sm:text-base max-w-2xl leading-relaxed">
          Register with Google in one tap, pin your live GPS location, generate persuasive product descriptions with AI, and share your listing directly to our WhatsApp, Facebook, and TikTok communities.
        </p>

        <!-- Primary CTA Buttons -->
        <div class="flex flex-wrap items-center gap-3 pt-1">
          <button onclick="openAuthModal()"
                  class="bg-white hover:bg-slate-100 text-navy-900 font-bold px-5 py-3.5 rounded-xl shadow-lg transition flex items-center gap-2.5 text-sm sm:text-base">
            <img src="https://www.gstatic.com/firebasejs/ui/2.0.0/images/auth/google.svg" alt="Google" class="w-5 h-5" />
            <span>Continue with Google</span>
          </button>

          <button onclick="openUploadModal()"
                  class="bg-brandOrange-500 hover:bg-brandOrange-600 text-white font-bold px-5 py-3.5 rounded-xl shadow-lg transition flex items-center gap-2.5 text-sm sm:text-base">
            <i class="fa-solid fa-cloud-arrow-up"></i>
            <span>Upload Your Product</span>
          </button>

          <button onclick="copyShareableSiteLink()"
                  class="bg-navy-700/80 hover:bg-navy-600 border border-navy-500 text-white font-semibold px-4 py-3.5 rounded-xl transition flex items-center gap-2 text-sm">
            <i class="fa-solid fa-share-nodes text-brandOrange-400"></i>
            <span>Share Website Link</span>
          </button>
        </div>

        <!-- Direct Join Community Buttons -->
        <div class="pt-2">
          <p class="text-xs uppercase tracking-wider text-slate-300 font-semibold mb-2">Join Official Yasheikh Express Channels:</p>
          <div class="flex flex-wrap gap-2.5">
            <a href="https://chat.whatsapp.com/Ef6MbWn2aPWDXlWYk5xUEO?s=cl&p=a&iam=2" target="_blank" rel="noopener"
               class="inline-flex items-center gap-2 bg-emerald-600 hover:bg-emerald-500 text-white text-xs sm:text-sm font-semibold px-4 py-2.5 rounded-xl shadow transition">
              <i class="fa-brands fa-whatsapp text-lg"></i>
              <span>Join WhatsApp Group</span>
            </a>
            <a href="https://facebook.com/groups/1520648093364692/" target="_blank" rel="noopener"
               class="inline-flex items-center gap-2 bg-[#1877F2] hover:bg-blue-500 text-white text-xs sm:text-sm font-semibold px-4 py-2.5 rounded-xl shadow transition">
              <i class="fa-brands fa-facebook text-lg"></i>
              <span>Join Facebook Group</span>
            </a>
            <a href="https://www.tiktok.com/@yasheikh.express?_r=1&_t=ZS-9C974Jryqdl" target="_blank" rel="noopener"
               class="inline-flex items-center gap-2 bg-black hover:bg-slate-900 border border-slate-600 text-white text-xs sm:text-sm font-semibold px-4 py-2.5 rounded-xl shadow transition">
              <i class="fa-brands fa-tiktok text-lg text-brandOrange-400"></i>
              <span>Follow on TikTok</span>
            </a>
          </div>
        </div>
      </div>

      <!-- Right: Official Brand Logo Showcase Card -->
      <div class="lg:col-span-5 flex justify-center">
        <div class="bg-navy-800/90 border-2 border-brandOrange-500/70 rounded-3xl p-5 sm:p-6 shadow-2xl max-w-sm w-full text-center relative overflow-hidden">
          <div class="w-44 h-44 sm:w-52 sm:h-52 mx-auto rounded-2xl overflow-hidden border-4 border-brandOrange-500 shadow-xl bg-navy-900">
            <img src="1000740782.jpg" alt="YASHEIKH EXPRESS Official Logo" class="w-full h-full object-cover"
                 onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';" />
            <svg style="display:none" viewBox="0 0 120 120" class="w-full h-full bg-[#0A3678] p-2">
              <circle cx="60" cy="56" r="44" fill="none" stroke="#F57C00" stroke-width="5" stroke-dasharray="210 65" />
              <path d="M26 22 L46 22 L60 44 L74 22 L94 22 L68 58 L52 58 Z" fill="#F57C00" />
              <path d="M48 56 C48 45, 72 45, 72 56" fill="none" stroke="#F57C00" stroke-width="5" />
              <rect x="42" y="56" width="36" height="32" rx="5" fill="#F57C00" />
              <text x="60" y="106" text-anchor="middle" fill="#FFFFFF" font-size="10" font-weight="800" font-family="sans-serif">YASHEIKH EXPRESS</text>
            </svg>
          </div>

          <div class="mt-4 space-y-1.5">
            <span class="inline-block bg-brandOrange-500/20 text-brandOrange-400 text-xs font-bold px-3 py-1 rounded-full">
              Official Marketplace Portal
            </span>
            <h3 class="font-display font-bold text-lg text-white">Admin: Mustapha Bukar Galtimari</h3>
            <p class="text-xs text-slate-300">24/7 Live Buyer & Seller Support</p>
          </div>

          <div class="grid grid-cols-2 gap-2 mt-4">
            <button onclick="openSupportModal('chat')"
                    class="bg-navy-950 hover:bg-navy-700 border border-navy-600 text-white text-xs font-semibold py-2.5 px-3 rounded-xl flex items-center justify-center gap-1.5 transition">
              <i class="fa-solid fa-comments text-brandOrange-400"></i> Live Chat
            </button>
            <button onclick="openSupportModal('call')"
                    class="bg-brandOrange-500 hover:bg-brandOrange-600 text-white text-xs font-bold py-2.5 px-3 rounded-xl flex items-center justify-center gap-1.5 transition">
              <i class="fa-solid fa-phone-volume"></i> Online Call
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- CATEGORY FILTER BAR -->
  <section class="bg-white border-b border-slate-200 sticky top-[68px] sm:top-[76px] z-30 shadow-sm">
    <div class="max-w-7xl mx-auto px-4 py-3">
      <div class="flex items-center justify-between gap-3 overflow-x-auto pb-1">
        <div id="categoryTabs" class="flex items-center gap-2 shrink-0">
          <button data-cat="All" onclick="filterCategory('All')"
                  class="cat-btn active bg-navy-800 text-white px-4 py-2 rounded-xl text-xs sm:text-sm font-bold transition flex items-center gap-1.5">
            <i class="fa-solid fa-border-all"></i> All Listings
          </button>
          <button data-cat="Car" onclick="filterCategory('Car')"
                  class="cat-btn bg-slate-100 hover:bg-brandOrange-100 text-slate-700 px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition flex items-center gap-1.5">
            <i class="fa-solid fa-car text-brandOrange-500"></i> Car
          </button>
          <button data-cat="Land" onclick="filterCategory('Land')"
                  class="cat-btn bg-slate-100 hover:bg-brandOrange-100 text-slate-700 px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition flex items-center gap-1.5">
            <i class="fa-solid fa-map-location-dot text-brandOrange-500"></i> Land
          </button>
          <button data-cat="Houses" onclick="filterCategory('Houses')"
                  class="cat-btn bg-slate-100 hover:bg-brandOrange-100 text-slate-700 px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition flex items-center gap-1.5">
            <i class="fa-solid fa-house text-brandOrange-500"></i> Houses
          </button>
          <button data-cat="House Rent" onclick="filterCategory('House Rent')"
                  class="cat-btn bg-slate-100 hover:bg-brandOrange-100 text-slate-700 px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition flex items-center gap-1.5">
            <i class="fa-solid fa-key text-brandOrange-500"></i> House Rent
          </button>
          <button data-cat="Solar" onclick="filterCategory('Solar')"
                  class="cat-btn bg-slate-100 hover:bg-brandOrange-100 text-slate-700 px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition flex items-center gap-1.5">
            <i class="fa-solid fa-solar-panel text-brandOrange-500"></i> Solar
          </button>
          <button data-cat="Phone" onclick="filterCategory('Phone')"
                  class="cat-btn bg-slate-100 hover:bg-brandOrange-100 text-slate-700 px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition flex items-center gap-1.5">
            <i class="fa-solid fa-mobile-screen-button text-brandOrange-500"></i> Phone
          </button>
          <button data-cat="Clothes" onclick="filterCategory('Clothes')"
                  class="cat-btn bg-slate-100 hover:bg-brandOrange-100 text-slate-700 px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition flex items-center gap-1.5">
            <i class="fa-solid fa-shirt text-brandOrange-500"></i> Clothes
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- MAIN MARKETPLACE CONTENT -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 py-8 space-y-10">

    <!-- User Profile Status Banner (Visible when signed in) -->
    <div id="userStatusBar" class="hidden bg-white border-l-4 border-brandOrange-500 rounded-2xl p-4 shadow-sm flex flex-wrap items-center justify-between gap-4">
      <div class="flex items-center gap-3">
        <div class="w-11 h-11 rounded-full bg-navy-800 text-white font-bold flex items-center justify-center text-lg" id="userAvatarInitial">
          U
        </div>
        <div>
          <p class="text-sm font-bold text-navy-900" id="userDisplayName">Welcome, Seller</p>
          <p class="text-xs text-slate-500" id="userDisplayMeta">Location not set • Click edit to update</p>
        </div>
      </div>
      <div class="flex flex-wrap items-center gap-2">
        <button onclick="openAuthModal()" class="text-xs font-semibold bg-slate-100 hover:bg-slate-200 text-navy-800 px-3 py-2 rounded-xl transition">
          <i class="fa-solid fa-user-pen mr-1"></i> Edit Profile & Email Receipt
        </button>
        <button onclick="openUploadModal()" class="text-xs font-bold bg-brandOrange-500 hover:bg-brandOrange-600 text-white px-4 py-2 rounded-xl shadow transition">
          <i class="fa-solid fa-plus mr-1"></i> Post New Item
        </button>
      </div>
    </div>

    <!-- LIVE MARKETPLACE LISTINGS FEED (Starts clean with NO fake/sample product photos!) -->
    <section>
      <div class="flex flex-wrap items-center justify-between gap-3 mb-6">
        <div>
          <h3 class="font-display font-extrabold text-2xl text-navy-900 flex items-center gap-2">
            <span>Marketplace Listings</span>
            <span id="listingCountBadge" class="bg-navy-800 text-white text-xs font-bold px-2.5 py-1 rounded-full">0</span>
          </h3>
          <p class="text-xs sm:text-sm text-slate-500">Real user-uploaded cars, properties, solar kits, phones, and clothes</p>
        </div>

        <div class="flex items-center gap-2 w-full sm:w-auto">
          <div class="relative flex-1 sm:w-64">
            <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-sm"></i>
            <input type="text" id="searchInput" oninput="renderListings()" placeholder="Search title or location..."
                   class="w-full pl-9 pr-4 py-2.5 bg-white border border-slate-300 rounded-xl text-sm focus:outline-none focus:border-navy-800" />
          </div>
        </div>
      </div>

      <!-- Empty State (Shows ONLY the official Yasheikh Express logo, zero fake product pictures) -->
      <div id="emptyMarketplaceState" class="bg-white border-2 border-dashed border-navy-800/25 rounded-3xl p-8 sm:p-12 text-center shadow-sm">
        <div cla