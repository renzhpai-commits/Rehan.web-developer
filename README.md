<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />

<title>Rehan | Premium Website Developer</title>

<!-- SEO -->
<meta name="description" content="Affordable website developer in India. Modern, fast & mobile-friendly websites starting at ₹500.">
<meta name="keywords" content="website developer, affordable website, business website, web designer india">

<script src="https://cdn.tailwindcss.com"></script>
<script>
tailwind.config = {
  theme: {
    extend: {
      colors: {
        glass: 'rgba(255,255,255,0.08)',
      }
    }
  }
}
</script>

<style>
html { scroll-behavior: smooth; }

.glass {
  backdrop-filter: blur(12px);
}

/* 🔥 GLOW CARD EFFECT */
.glow-card {
  position: relative;
  border-radius: 1.5rem;
  overflow: hidden;
}

.glow-card::before {
  content: "";
  position: absolute;
  inset: -2px;
  background: conic-gradient(
    from 0deg,
    transparent,
    #22c55e,
    transparent,
    #22c55e,
    transparent
  );
  animation: spin 4s linear infinite;
}

.glow-card::after {
  content: "";
  position: absolute;
  inset: 3px;
  background: rgba(0,0,0,0.85);
  border-radius: 1.3rem;
  z-index: 1;
}

.glow-content {
  position: relative;
  z-index: 2;
}

@keyframes spin {
  100% { transform: rotate(360deg); }
}
</style>
</head>

<body class="bg-gradient-to-br from-black via-gray-900 to-black text-white">



<!-- HERO -->
<section class="min-h-screen flex items-center justify-center px-6">
  <div class="text-center max-w-xl">
    <img src="rehan.png"
      class="w-32 h-32 mx-auto rounded-full border-4 border-green-500 shadow-xl">

    <h1 class="text-4xl font-bold mt-6">Rehan</h1>
    <p class="text-gray-400 mt-2 text-lg">
      I build modern, fast & affordable websites for businesses
    </p>

    <div class="mt-6 flex gap-4 justify-center">
      <a href="https://wa.me/918081103291"
        target="_blank"
        class="bg-green-500 hover:bg-green-600 text-black px-6 py-3 rounded-full font-semibold transition">
        WhatsApp Me
      </a>
      <a href="#pricing"
        class="border border-gray-700 px-6 py-3 rounded-full hover:bg-gray-800 transition">
        View Packages
      </a>
    </div>

    <div class="mt-10 animate-bounce text-gray-400">↓ Scroll</div>
  </div>
</section>

<!-- TRUST -->
<section class="py-10 text-center text-gray-400">
⚡ Trusted by local businesses • Fast delivery • Mobile-friendly
</section>

<!-- PRICING -->
<section id="pricing" class="py-20 px-6">
<h2 class="text-3xl font-bold text-center mb-12">Website Packages</h2>

<div class="grid md:grid-cols-3 gap-8 max-w-6xl mx-auto">

<div class="glass bg-glass p-8 rounded-2xl border border-gray-800 hover:scale-105 transition">
<h3 class="text-xl font-semibold">Simple Website</h3>
<p class="text-4xl font-bold text-green-400 mt-3">₹500</p>
<ul class="mt-6 space-y-2 text-gray-300">
<li>✔ Clean design</li>
<li>✔ Mobile friendly</li>
<li>✔ Contact button</li>
</ul>
</div>

<div class="glow-card scale-110 shadow-2xl">
  <div class="glass glow-content bg-glass p-8 rounded-2xl border border-green-500">
    <h3 class="text-xl font-semibold">Modern 1-Page Website</h3>
    <p class="text-4xl font-bold text-green-400 mt-3">₹999</p>
    <ul class="mt-6 space-y-2 text-gray-300">
      <li>✔ Modern UI/UX</li>
      <li>✔ WhatsApp redirect</li>
      <li>✔ Smooth animations</li>
      <li>✔ Fast loading</li>
    </ul>
  </div>
</div>

<div class="glass bg-glass p-8 rounded-2xl border border-gray-800 hover:scale-105 transition">
<h3 class="text-xl font-semibold">Premium Animated Website</h3>
<p class="text-4xl font-bold text-green-400 mt-3">₹2999</p>
<ul class="mt-6 space-y-2 text-gray-300">
<li>✔ Premium animations</li>
<li>✔ Custom design</li>
<li>✔ Business ready</li>
<li>✔ Priority support</li>
</ul>
</div>

</div>

<p class="text-center text-gray-400 mt-10">
⚡ Delivery in 2–4 days • 💯 Satisfaction guaranteed
</p>
</section>

<!-- HOW IT WORKS -->
<section class="py-20 px-6 bg-black/30 text-center">
<h2 class="text-3xl font-bold mb-12">How It Works</h2>

<div class="grid md:grid-cols-3 gap-8 max-w-5xl mx-auto text-gray-300">
  <div class="glass p-6 rounded-xl">1️⃣ WhatsApp me your requirement</div>
  <div class="glass p-6 rounded-xl">2️⃣ I design & build your website</div>
  <div class="glass p-6 rounded-xl">3️⃣ Website delivered in 2–4 days</div>
</div>
</section>

<!-- WHY CHOOSE ME -->
<section class="py-20 px-6 text-center">
<h2 class="text-3xl font-bold mb-10">Why Choose Me?</h2>
<div class="grid md:grid-cols-3 gap-8 max-w-5xl mx-auto text-gray-300">
  <div class="glass p-6 rounded-xl">⚡ Fast & Clean Delivery</div>
  <div class="glass p-6 rounded-xl">📱 100% Mobile Friendly</div>
  <div class="glass p-6 rounded-xl">💬 Direct WhatsApp Support</div>
</div>
</section>

<!-- FAQ -->
<section class="py-20 px-6">
<h2 class="text-3xl font-bold text-center mb-12">FAQs</h2>

<div class="max-w-3xl mx-auto space-y-4 text-gray-300">
  <div class="glass p-5 rounded-xl">
    <strong>Do you provide domain & hosting?</strong>
    <p class="text-gray-400 mt-2">No, but I help you buy it easily.</p>
  </div>
  <div class="glass p-5 rounded-xl">
    <strong>Will my website work on mobile?</strong>
    <p class="text-gray-400 mt-2">Yes, 100% mobile-friendly.</p>
  </div>
  <div class="glass p-5 rounded-xl">
    <strong>Can I update content later?</strong>
    <p class="text-gray-400 mt-2">Yes, I guide you or update it.</p>
  </div>
</div>
</section>

<!-- CONTACT -->
<section id="contact" class="py-20 text-center bg-black/40">
<h2 class="text-3xl font-bold mb-6">Contact Me</h2>
<p class="text-gray-400 mb-6">Fast reply on WhatsApp</p>

<a href="https://wa.me/918081103291"
 class="bg-green-500 text-black px-8 py-4 rounded-full font-semibold hover:bg-green-600 transition">
Chat on WhatsApp
</a>
</section>

<footer class="text-center py-6 text-gray-500">
Built with ❤️ by Rehan • Affordable Websites for Everyone
</footer>

</body>
</html>
