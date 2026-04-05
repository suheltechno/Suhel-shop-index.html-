<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Suhel Shop • Payment Gateway Ready | Suhel Choudhary</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://checkout.razorpay.com/v1/checkout.js"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.6.0/css/all.min.css">
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&amp;family=Poppins:wght@600;700&display=swap');
    body { font-family: 'Inter', sans-serif; }
    .hero-bg { 
      background: linear-gradient(135deg, #00ff88, #00ccff, #00aaff, #0088ff); 
      animation: gradient 15s ease infinite;
    }
    @keyframes gradient { 
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }
    .product-card { transition: all 0.5s cubic-bezier(0.34, 1.56, 0.64, 1); }
    .product-card:hover { transform: scale(1.08) translateY(-12px); box-shadow: 0 25px 50px -12px rgb(16 185 129); }
    .neon-green { text-shadow: 0 0 20px #00ff88, 0 0 40px #00ff88; }
    .section-header { font-family: 'Poppins', sans-serif; }
    .payment-option { transition: all 0.3s; }
    .payment-option:hover { transform: scale(1.05); border-color: #10b981; }
  </style>
</head>
<body class="bg-zinc-950 text-white overflow-x-hidden">

  <!-- NAVBAR -->
  <nav class="bg-black/95 backdrop-blur-2xl sticky top-0 z-50 border-b-2 border-emerald-500">
    <div class="max-w-7xl mx-auto px-6 py-5 flex items-center justify-between">
      <div class="flex items-center gap-3">
        <div class="w-12 h-12 bg-gradient-to-br from-emerald-400 via-cyan-400 to-blue-500 rounded-3xl flex items-center justify-center text-4xl font-black">SS</div>
        <div>
          <h1 class="text-5xl font-bold tracking-[-2px] neon-green">SUHEL SHOP</h1>
          <p class="text-emerald-300 text-xs -mt-1 tracking-widest">.in • PAYMENT READY</p>
        </div>
      </div>

      <!-- Search Bar -->
      <div class="flex-1 max-w-3xl mx-8">
        <div class="relative">
          <input id="searchInput" type="text" 
                 class="w-full bg-zinc-900 border-2 border-emerald-500 focus:border-cyan-400 rounded-3xl py-5 px-8 outline-none text-xl placeholder:text-zinc-400"
                 placeholder="Search 1000+ products... 🔥">
          <button onclick="filterProducts()" class="absolute right-6 top-1/2 -translate-y-1/2 bg-emerald-500 text-black px-8 py-3 rounded-3xl font-semibold">Search</button>
        </div>
      </div>

      <div class="flex items-center gap-8 text-3xl">
        <i onclick="showAccountModal()" class="fas fa-user-circle cursor-pointer hover:text-cyan-400 transition"></i>
        <div onclick="toggleWishlist()" class="relative cursor-pointer">
          <i class="fas fa-heart"></i>
          <span id="wishlistCount" class="absolute -top-1 -right-1 bg-red-500 text-[10px] font-bold w-6 h-6 rounded-2xl flex items-center justify-center">0</span>
        </div>
        <div onclick="toggleCart()" class="relative cursor-pointer">
          <i class="fas fa-shopping-bag"></i>
          <span id="cartCount" class="absolute -top-1 -right-1 bg-emerald-500 text-[10px] font-bold w-6 h-6 rounded-2xl flex items-center justify-center">0</span>
        </div>
      </div>
    </div>

    <!-- Category Bar -->
    <div class="bg-zinc-900 border-t border-emerald-600 py-4">
      <div class="max-w-7xl mx-auto px-6 flex flex-wrap gap-x-8 gap-y-3 text-sm font-semibold">
        <a onclick="filterCategory('all')" class="hover:text-emerald-400 cursor-pointer flex items-center gap-1"><i class="fas fa-tags"></i> All</a>
        <a onclick="filterCategory('fashion')" class="hover:text-emerald-400 cursor-pointer">Fashion</a>
        <a onclick="filterCategory('electronics')" class="hover:text-cyan-400 cursor-pointer">Electronics</a>
        <a onclick="filterCategory('beauty')" class="hover:text-pink-400 cursor-pointer">Beauty</a>
        <a onclick="filterCategory('home')" class="hover:text-amber-400 cursor-pointer">Home &amp; Living</a>
        <a onclick="filterCategory('kids')" class="hover:text-orange-400 cursor-pointer">Kids Zone</a>
        <a onclick="filterCategory('sports')" class="hover:text-blue-400 cursor-pointer">Sports &amp; Fitness</a>
        <a onclick="filterCategory('accessories')" class="hover:text-purple-400 cursor-pointer">Accessories</a>
      </div>
    </div>
  </nav>

  <!-- HERO BANNER -->
  <div class="hero-bg h-[620px] flex items-center justify-center text-center px-6 relative">
    <div class="max-w-5xl">
      <h1 class="text-7xl md:text-8xl font-bold neon-green leading-none mb-6">SUHEL SHOP</h1>
      <p class="text-4xl mb-8 text-white/90">1000+ Trendy Products • Green &amp; Blue Vibes • Instant Payment</p>
      <p class="text-2xl mb-12">Email: choudharysuhel31@gmail.com | +91 7455832589</p>
      <button onclick="document.getElementById('productsSection').scrollIntoView({behavior:'smooth'})" 
              class="bg-white text-emerald-600 px-16 py-7 rounded-3xl text-3xl font-bold hover:scale-110 transition-all shadow-2xl">START SHOPPING NOW</button>
      <div class="mt-16 flex justify-center gap-12 text-6xl opacity-80">
        <div>🛍️</div><div>📱</div><div>👟</div><div>💄</div><div>🎧</div>
      </div>
    </div>
  </div>

  <!-- TRUST BAR -->
  <div class="bg-emerald-600 py-4 text-center text-white text-lg font-medium flex flex-wrap justify-center items-center gap-x-12 gap-y-3">
    <div><i class="fas fa-truck"></i> Free Shipping above ₹999</div>
    <div><i class="fas fa-shield-alt"></i> 100% Secure Payment</div>
    <div><i class="fas fa-sync"></i> 30-Day Easy Return</div>
    <div><i class="fas fa-phone"></i> Support: 7455832589</div>
    <div class="flex items-center gap-2"><i class="fas fa-qrcode"></i> UPI / PhonePe Accepted</div>
  </div>

  <!-- FILTERS + PRODUCTS SECTION -->
  <div id="productsSection" class="max-w-7xl mx-auto px-6 py-12">
    <div class="flex flex-col md:flex-row justify-between items-start md:items-center mb-10">
      <h2 class="section-header text-5xl font-bold">Fresh Drops • 25+ New Items</h2>
      
      <div class="flex flex-wrap gap-4 mt-6 md:mt-0">
        <div class="flex items-center gap-2">
          <span class="font-medium">Max Price:</span>
          <input type="range" id="priceRange" min="0" max="10000" value="10000" oninput="filterProducts()" class="accent-emerald-400 w-52">
          <span id="priceValue" class="font-mono text-emerald-400">₹10000</span>
        </div>
        <select id="sortSelect" onchange="filterProducts()" class="bg-zinc-900 border border-emerald-400 rounded-3xl px-8 py-4 text-lg">
          <option value="default">Sort: Relevance</option>
          <option value="low">Price Low → High</option>
          <option value="high">Price High → Low</option>
        </select>
      </div>
    </div>

    <div id="productGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 2xl:grid-cols-6 gap-8">
      <!-- JS will populate 25+ products -->
    </div>
  </div>

  <!-- QUICK VIEW MODAL -->
  <div id="quickViewModal" onclick="if(event.target===this)closeQuickView()" class="hidden fixed inset-0 bg-black/90 z-[9999] flex items-center justify-center">
    <div onclick="event.stopImmediatePropagation()" class="bg-white text-zinc-950 max-w-4xl w-full mx-4 rounded-3xl overflow-hidden">
      <div class="flex flex-col md:flex-row">
        <div id="modalEmoji" class="md:w-1/2 h-96 flex items-center justify-center text-[180px] bg-gradient-to-br from-emerald-100 to-cyan-100"></div>
        <div class="md:w-1/2 p-10">
          <h2 id="modalName" class="text-4xl font-bold mb-2"></h2>
          <p id="modalPrice" class="text-5xl font-bold text-emerald-600 mb-6"></p>
          <p id="modalDesc" class="text-xl text-zinc-600 mb-8"></p>
          <div class="flex gap-4">
            <button onclick="addCurrentToCartFromModal()" class="flex-1 bg-emerald-600 text-white py-7 rounded-3xl text-2xl font-semibold">Add to Cart • Pay Later</button>
            <button onclick="closeQuickView()" class="flex-1 border-2 border-zinc-300 py-7 rounded-3xl text-2xl">Close</button>
          </div>
          <div class="mt-8 text-sm flex items-center gap-8">
            <div>🚚 2-4 Days Delivery</div>
            <div>🔒 Secure Checkout</div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- CART SIDEBAR -->
  <div id="cartSidebar" onclick="if(event.target===this)toggleCart()" class="hidden fixed inset-0 bg-black/70 z-[11000] flex justify-end">
    <div onclick="event.stopImmediatePropagation()" class="bg-zinc-900 w-full max-w-xl h-full overflow-auto shadow-2xl">
      <div class="p-8">
        <div class="flex justify-between items-center mb-8 border-b pb-6">
          <h3 class="text-5xl font-bold">Your Cart</h3>
          <button onclick="toggleCart()" class="text-6xl text-zinc-400">×</button>
        </div>
        
        <div id="cartItemsContainer" class="space-y-8 mb-12"></div>
        
        <div class="border-t border-emerald-700 pt-8">
          <div class="flex justify-between text-3xl font-semibold mb-2">
            <span>Total</span>
            <span id="cartTotalDisplay">₹0</span>
          </div>
          <p class="text-emerald-400 text-sm">Including GST • Free shipping if above ₹999</p>
          
          <button onclick="showPaymentModal()" class="mt-10 w-full py-8 bg-gradient-to-r from-emerald-500 to-cyan-500 text-black text-3xl font-bold rounded-3xl">PROCEED TO PAYMENT GATEWAY</button>
        </div>
      </div>
    </div>
  </div>

  <!-- PAYMENT GATEWAY MODAL (MAIN FEATURE) -->
  <div id="paymentModal" onclick="if(event.target===this)hidePaymentModal()" class="hidden fixed inset-0 bg-black/90 z-[12000] flex items-center justify-center">
    <div onclick="event.stopImmediatePropagation()" class="bg-zinc-900 rounded-3xl max-w-2xl w-full mx-4 p-10">
      <h2 class="text-5xl font-bold text-center mb-8">Choose Payment Method</h2>
      <p class="text-center text-emerald-400 mb-10">Suhel Shop • Order Total: <span id="paymentTotalAmount" class="font-bold text-3xl"></span></p>
      
      <!-- Razorpay Option -->
      <div onclick="initiateRazorpayPayment()" class="payment-option border-4 border-emerald-500 rounded-3xl p-8 mb-8 flex items-center gap-8 cursor-pointer hover:bg-emerald-900/30">
        <div class="text-7xl">💳</div>
        <div class="flex-1">
          <h4 class="text-3xl font-semibold">Razorpay • Cards / UPI / Wallets</h4>
          <p class="text-zinc-400">Instant, secure &amp; 100% protected</p>
        </div>
        <div class="text-emerald-400 text-6xl">→</div>
      </div>

      <!-- PhonePe / UPI Option -->
      <div onclick="showUPISection()" class="payment-option border-4 border-purple-500 rounded-3xl p-8 mb-8 flex items-center gap-8 cursor-pointer hover:bg-purple-900/30">
        <div class="text-7xl">📱</div>
        <div class="flex-1">
          <h4 class="text-3xl font-semibold">PhonePe / UPI</h4>
          <p class="text-zinc-400">Scan QR or pay to +91 7455832589</p>
        </div>
        <div class="text-purple-400 text-6xl">→</div>
      </div>

      <!-- India Post Payments Bank Option -->
      <div onclick="showBankDetails()" class="payment-option border-4 border-blue-500 rounded-3xl p-8 flex items-center gap-8 cursor-pointer hover:bg-blue-900/30">
        <div class="text-7xl">🏦</div>
        <div class="flex-1">
          <h4 class="text-3xl font-semibold">India Post Payments Bank</h4>
          <p class="text-zinc-400">A/c: 0S4910131861 • CIF: 612238389S</p>
        </div>
        <div class="text-blue-400 text-6xl">→</div>
      </div>

      <div class="flex justify-center gap-4 mt-10">
        <button onclick="hidePaymentModal()" class="px-12 py-5 text-xl border border-zinc-400 rounded-3xl">Cancel</button>
      </div>
    </div>
  </div>

  <!-- UPI / PhonePe QR SECTION (inside modal) -->
  <div id="upiSection" class="hidden fixed inset-0 bg-black/90 z-[13000] flex items-center justify-center">
    <div class="bg-white text-black max-w-lg w-full rounded-3xl p-10 text-center">
      <h3 class="text-4xl font-bold mb-6">Pay via PhonePe / UPI</h3>
      <p class="mb-8 text-xl">Scan the QR code below or pay to <span class="font-mono bg-emerald-100 px-3 py-1 rounded-2xl">+91 7455832589</span></p>
      
      <!-- Your uploaded PhonePe QR -->
      <div class="bg-black rounded-3xl p-6 mb-8">
        <img src="data:image/png;base64,PLACEHOLDER_FOR_YOUR_QR" alt="PhonePe QR Code for SUHEL" class="mx-auto block rounded-2xl shadow-2xl" style="width:280px;height:280px">
        <p class="text-center text-xs mt-4 text-emerald-600">SUHEL • PhonePe Accepted Here</p>
      </div>
      
      <p class="text-sm text-zinc-500 mb-8">After payment send screenshot to choudharysuhel31@gmail.com</p>
      
      <button onclick="hideUPISection()" class="w-full py-6 text-2xl bg-purple-600 text-white rounded-3xl">Done • Back to Shop</button>
    </div>
  </div>

  <!-- BANK DETAILS MODAL -->
  <div id="bankModal" class="hidden fixed inset-0 bg-black/90 z-[13000] flex items-center justify-center">
    <div class="bg-white text-black max-w-lg w-full rounded-3xl p-10">
      <h3 class="text-4xl font-bold mb-8">India Post Payments Bank</h3>
      <img src="data:image/jpeg;base64,PLACEHOLDER_FOR_YOUR_CARD" alt="Your Bank Card" class="mx-auto rounded-2xl mb-8 shadow-2xl">
      <div class="space-y-6 text-lg">
        <div><strong>Name:</strong> SUHEL</div>
        <div><strong>A/c Number:</strong> 0S4910131861</div>
        <div><strong>CIF Number:</strong> 612238389S</div>
        <div><strong>IFSC:</strong> IPOS0000001</div>
        <div><strong>Email:</strong> choudharysuhel31@gmail.com</div>
        <div><strong>Phone:</strong> +91 7455832589</div>
      </div>
      <p class="text-center text-emerald-600 mt-10 text-sm">Transfer amount and send screenshot on WhatsApp / Email</p>
      <button onclick="hideBankModal()" class="mt-10 w-full py-6 bg-blue-600 text-white text-2xl rounded-3xl">Back</button>
    </div>
  </div>

  <!-- ACCOUNT MODAL -->
  <div id="accountModal" onclick="if(event.target===this)closeAccountModal()" class="hidden fixed inset-0 bg-black/80 z-[14000] flex items-center justify-center">
    <div onclick="event.stopImmediatePropagation()" class="bg-zinc-900 rounded-3xl w-full max-w-md p-10">
      <h2 class="text-4xl font-bold mb-8">Hi Suhel Choudhary 👋</h2>
      <div class="bg-emerald-900/30 rounded-3xl p-6 mb-8">
        <p class="font-medium">Email: choudharysuhel31@gmail.com</p>
        <p class="font-medium">Phone: +91 7455832589</p>
      </div>
      <button onclick="fakeOrderHistory()" class="w-full py-6 mb-4 border border-emerald-400 rounded-3xl text-xl">View My Orders</button>
      <button onclick="closeAccountModal()" class="w-full py-6 text-zinc-400">Close Account</button>
    </div>
  </div>

  <!-- FOOTER -->
  <footer class="bg-black py-20">
    <div class="max-w-7xl mx-auto px-6 grid grid-cols-2 md:grid-cols-4 gap-12">
      <div>
        <div class="flex items-center gap-3 mb-6">
          <div class="w-12 h-12 bg-gradient-to-br from-emerald-400 to-cyan-400 rounded-3xl flex items-center justify-center text-4xl">SS</div>
          <h1 class="text-4xl font-bold neon-green">SUHEL SHOP</h1>
        </div>
        <p class="text-zinc-400">Full payment gateway integrated website made specially for Suhel Choudhary.</p>
        <p class="mt-6 text-xs text-emerald-300">© 2026 • Delhi, India</p>
      </div>
      <div>
        <h4 class="font-semibold mb-6 text-xl">Products</h4>
        <ul class="space-y-3 text-zinc-400">
          <li>Fashion</li><li>Electronics</li><li>Beauty</li><li>Home</li><li>Kids</li><li>Sports</li>
        </ul>
      </div>
      <div>
        <h4 class="font-semibold mb-6 text-xl">Payment</h4>
        <ul class="space-y-3 text-zinc-400">
          <li>Razorpay</li><li>PhonePe UPI</li><li>India Post Bank</li><li>Cards &amp; Wallets</li>
        </ul>
      </div>
      <div>
        <h4 class="font-semibold mb-6 text-xl">Contact</h4>
        <p class="text-emerald-400">choudharysuhel31@gmail.com</p>
        <p class="text-emerald-400">+91 7455832589</p>
        <p class="mt-8 text-xs">Made with ❤️ by Grok for Suhel Choudhary</p>
      </div>
    </div>
  </footer>

  <script>
    // ==================== 25+ PRODUCTS ====================
    let products = [
      {id:1, name:"Neon Green Oversized Hoodie", price:2199, category:"fashion", emoji:"🧥", desc:"Ultra-soft premium cotton with reflective print"},
      {id:2, name:"Wireless Earbuds Pro Max", price:1499, category:"electronics", emoji:"🎧", desc:"40H playtime, ANC, touch control"},
      {id:3, name:"Blue Cargo Denim Jeans", price:1699, category:"fashion", emoji:"👖", desc:"Relaxed fit with 8 pockets"},
      {id:4, name:"Vitamin C Glow Serum", price:799, category:"beauty", emoji:"🧴", desc:"Brightens skin in 7 days"},
      {id:5, name:"RGB Gaming Keyboard", price:2899, category:"electronics", emoji:"⌨️", desc:"Mechanical switches, rainbow lights"},
      {id:6, name:"Kids Dino Hoodie Set", price:999, category:"kids", emoji:"🦖", desc:"Super soft fleece"},
      {id:7, name:"Smart LED Desk Lamp", price:1199, category:"home", emoji:"💡", desc:"App controlled, 5 color modes"},
      {id:8, name:"Cyan Blue Running Sneakers", price:2499, category:"fashion", emoji:"👟", desc:"Lightweight, breathable"},
      {id:9, name:"Matte Liquid Lipstick Kit", price:599, category:"beauty", emoji:"💄", desc:"12 long-lasting shades"},
      {id:10, name:"Ceramic Coffee Mug Set", price:699, category:"home", emoji:"☕", desc:"Microwave & dishwasher safe"},
      {id:11, name:"Holographic Sunglasses", price:899, category:"accessories", emoji:"🕶️", desc:"UV protection, stylish"},
      {id:12, name:"Bluetooth Neckband Earphones", price:1299, category:"electronics", emoji:"🎧", desc:"10H battery"},
      {id:13, name:"Pastel Oversized T-Shirt", price:799, category:"fashion", emoji:"👕", desc:"100% cotton"},
      {id:14, name:"Mini Drone with HD Camera", price:3499, category:"electronics", emoji:"🚁", desc:"4K video, 15 min flight"},
      {id:15, name:"Unicorn Plush Backpack", price:899, category:"kids", emoji:"🦄", desc:"For school & travel"},
      {id:16, name:"Aroma Essential Oil Diffuser", price:1299, category:"home", emoji:"🪔", desc:"7 color lights"},
      {id:17, name:"Cricket Bat & Ball Set", price:1599, category:"sports", emoji:"🏏", desc:"Full size for kids & adults"},
      {id:18, name:"Gold Plated Chain Set", price:699, category:"accessories", emoji:"📿", desc:"Hypoallergenic"},
      {id:19, name:"Wireless Mouse RGB", price:799, category:"electronics", emoji:"🖱️", desc:"Silent click"},
      {id:20, name:"Face Moisturizer SPF 50", price:599, category:"beauty", emoji:"🧴", desc:"Matte finish"},
      {id:21, name:"Green Cargo Shorts", price:999, category:"fashion", emoji:"🩳", desc:"Summer ready"},
      {id:22, name:"Portable Power Bank 20000mAh", price:1899, category:"electronics", emoji:"🔋", desc:"Fast charging"},
      {id:23, name:"Kids Cartoon Water Bottle", price:399, category:"kids", emoji:"🍼", desc:"Leak proof"},
      {id:24, name:"Yoga Mat with Carry Bag", price:1299, category:"sports", emoji:"🧘", desc:"Non-slip 6mm"},
      {id:25, name:"LED Strip Lights 5m", price:899, category:"home", emoji:"💡", desc:"App controlled, music sync"}
    ];

    let cart = [];
    let wishlist = [];
    let currentProduct = null;
    let currentTotal = 0;

    // Render all products
    function renderProducts(filtered) {
      const grid = document.getElementById('productGrid');
      grid.innerHTML = '';
      filtered.forEach(product => {
        const isWishlisted = wishlist.some(w => w.id === product.id);
        const cardHTML = `
          <div class="product-card bg-zinc-9
