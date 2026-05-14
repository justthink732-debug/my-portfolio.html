<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Anshu & Prateek Portfolio</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    input[type="range"]::-webkit-slider-thumb {
      appearance: none;
      width: 22px;
      height: 22px;
      border-radius: 50%;
      background: #2dd4bf;
      cursor: pointer;
      box-shadow: 0 0 15px rgba(45, 212, 191, 0.7);
      transition: all 0.2s ease;
    }

    input[type="range"]::-webkit-slider-thumb:hover {
      transform: scale(1.15);
    }

    input[type="range"]::-moz-range-thumb {
      width: 22px;
      height: 22px;
      border-radius: 50%;
      background: #2dd4bf;
      border: none;
      cursor: pointer;
    }
  </style>
</head>
<body class="min-h-screen bg-gradient-to-br from-black via-slate-950 to-teal-950 text-white font-sans overflow-x-hidden scroll-smooth">

  <header class="fixed top-0 left-0 w-full bg-black/70 backdrop-blur-md border-b border-white/10 z-50">
    <div class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
      <h1 class="text-2xl font-bold tracking-wide text-white">
        Anshu <span class="text-teal-400">&</span> Prateek
      </h1>

      <nav class="hidden md:flex gap-8 text-sm uppercase tracking-widest text-gray-300">
        <button onclick="scrollToSection('home')" class="hover:text-teal-400 transition">Home</button>
        <button onclick="scrollToSection('about')" class="hover:text-teal-400 transition">About</button>
        <button onclick="scrollToSection('work')" class="hover:text-teal-400 transition">Work</button>
        <button onclick="scrollToSection('contact')" class="hover:text-teal-400 transition">Contact</button>
      </nav>
    </div>
  </header>

  <section id="home" class="relative flex items-center justify-center min-h-screen px-6 text-center">
    <div class="absolute inset-0 bg-gradient-to-br from-teal-500/20 via-transparent to-transparent blur-3xl"></div>

    <div class="relative z-10 max-w-5xl">
      <p class="uppercase tracking-[8px] text-teal-400 mb-6 text-sm">
        UI/UX Designers Portfolio
      </p>

      <h2 class="text-5xl md:text-7xl font-extrabold leading-tight mb-6">
        Designing Modern <br /> Digital Experiences
      </h2>

      <p class="text-gray-400 max-w-2xl mx-auto text-lg leading-relaxed mb-10">
        We provide professional website and app development services with modern UI/UX design and premium digital experiences.
      </p>

      <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
        <button onclick="scrollToSection('work')" class="px-8 py-4 bg-teal-500 hover:bg-teal-400 transition duration-300 rounded-2xl font-semibold shadow-lg shadow-teal-500/30 hover:scale-105">
          View Projects
        </button>

        <button onclick="scrollToSection('contact')" class="px-8 py-4 border border-white/20 hover:border-teal-400 hover:text-teal-400 transition duration-300 rounded-2xl font-semibold hover:scale-105">
          Contact Us
        </button>
      </div>
    </div>
  </section>

  <section id="about" class="py-24 px-6 border-t border-white/10">
    <div class="max-w-6xl mx-auto grid md:grid-cols-2 gap-16 items-center">
      <div>
        <p class="text-teal-400 uppercase tracking-[6px] mb-4 text-sm">About Us</p>

        <h3 class="text-4xl md:text-5xl font-bold mb-6 leading-tight">
          Creative Developers & UI/UX Designers
        </h3>

        <p class="text-gray-400 leading-relaxed mb-6">
          We build modern websites and mobile applications with smooth user experience, responsive layouts, and premium UI design.
        </p>

        <p class="text-gray-400 leading-relaxed">
          Our focus is creating visually attractive and fast digital products for businesses, creators, and startups.
        </p>
      </div>

      <div class="grid grid-cols-2 gap-6">
        <div class="bg-white/5 border border-white/10 rounded-3xl p-8 hover:border-teal-400/40 transition duration-300">
          <h4 class="text-5xl font-bold text-teal-400 mb-3">50+</h4>
          <p class="text-gray-300">Projects Completed</p>
        </div>

        <div class="bg-white/5 border border-white/10 rounded-3xl p-8 hover:border-teal-400/40 transition duration-300">
          <h4 class="text-5xl font-bold text-teal-400 mb-3">3+</h4>
          <p class="text-gray-300">Years Experience</p>
        </div>

        <div class="bg-white/5 border border-white/10 rounded-3xl p-8 hover:border-teal-400/40 transition duration-300">
          <h4 class="text-5xl font-bold text-teal-400 mb-3">100%</h4>
          <p class="text-gray-300">Client Satisfaction</p>
        </div>

        <div class="bg-white/5 border border-white/10 rounded-3xl p-8 hover:border-teal-400/40 transition duration-300">
          <h4 class="text-5xl font-bold text-teal-400 mb-3">24/7</h4>
          <p class="text-gray-300">Support</p>
        </div>
      </div>
    </div>
  </section>

  <section id="work" class="py-24 px-6 border-t border-white/10">
    <div class="max-w-7xl mx-auto">
      <div class="text-center mb-16">
        <p class="text-teal-400 uppercase tracking-[6px] mb-4 text-sm">Portfolio</p>
        <h3 class="text-4xl md:text-5xl font-bold text-white">
          Featured Projects
        </h3>
      </div>

      <div class="grid md:grid-cols-3 gap-8">
        <div class="group bg-white/5 border border-white/10 rounded-3xl overflow-hidden hover:border-teal-400/40 transition duration-300">
          <div class="overflow-hidden h-64">
            <img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?q=80&w=1200&auto=format&fit=crop" alt="Web Development" class="w-full h-full object-cover group-hover:scale-110 transition duration-500" />
          </div>

          <div class="p-8">
            <h4 class="text-2xl font-semibold mb-3 text-teal-400">Web Development</h4>
            <p class="text-gray-400 leading-relaxed">
              Responsive and modern business websites with premium UI/UX.
            </p>
          </div>
        </div>

        <div class="group bg-white/5 border border-white/10 rounded-3xl overflow-hidden hover:border-teal-400/40 transition duration-300">
          <div class="overflow-hidden h-64">
            <img src="https://images.unsplash.com/photo-1559028012-481c04fa702d?q=80&w=1200&auto=format&fit=crop" alt="App Development" class="w-full h-full object-cover group-hover:scale-110 transition duration-500" />
          </div>

          <div class="p-8">
            <h4 class="text-2xl font-semibold mb-3 text-teal-400">App Development</h4>
            <p class="text-gray-400 leading-relaxed">
              Fast and beautiful mobile applications for Android and iOS.
            </p>
          </div>
        </div>

        <div class="group bg-white/5 border border-white/10 rounded-3xl overflow-hidden hover:border-teal-400/40 transition duration-300">
          <div class="overflow-hidden h-64">
            <img src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3?q=80&w=1200&auto=format&fit=crop" alt="UI UX Design" class="w-full h-full object-cover group-hover:scale-110 transition duration-500" />
          </div>

          <div class="p-8">
            <h4 class="text-2xl font-semibold mb-3 text-teal-400">UI/UX Design</h4>
            <p class="text-gray-400 leading-relaxed">
              Modern user interfaces crafted for smooth digital experiences.
            </p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="contact" class="py-24 px-6 border-t border-white/10">
    <div class="max-w-4xl mx-auto text-center">
      <p class="text-teal-400 uppercase tracking-[6px] mb-4 text-sm">Contact</p>

      <h3 class="text-4xl md:text-5xl font-bold mb-6 text-white">
        Let’s Build Something Amazing
      </h3>

      <form class="max-w-3xl mx-auto bg-white/5 border border-white/10 rounded-3xl p-8 space-y-6 text-left">
        <div class="grid md:grid-cols-2 gap-6">
          <input type="text" placeholder="Full Name" required class="w-full bg-black/40 border border-white/10 rounded-2xl px-5 py-4 outline-none focus:border-teal-400 transition" />

          <input type="tel" placeholder="Phone Number" required class="w-full bg-black/40 border border-white/10 rounded-2xl px-5 py-4 outline-none focus:border-teal-400 transition" />
        </div>

        <input type="text" placeholder="Business Name" required class="w-full bg-black/40 border border-white/10 rounded-2xl px-5 py-4 outline-none focus:border-teal-400 transition" />

        <select required class="w-full bg-black/40 border border-white/10 rounded-2xl px-5 py-4 outline-none focus:border-teal-400 transition">
          <option value="">Select Service</option>
          <option>Website Development</option>
          <option>App Development</option>
          <option>UI/UX Design</option>
        </select>

        <div class="bg-black/40 border border-white/10 rounded-2xl px-5 py-8 relative overflow-hidden">
          <div id="priceBubble" class="absolute -top-1 bg-teal-400 text-black font-bold px-4 py-2 rounded-xl shadow-lg transition-all duration-150">
            ₹999
          </div>

          <input
            type="range"
            min="999"
            max="49999"
            value="999"
            id="priceSlider"
            class="w-full h-3 rounded-full appearance-none cursor-pointer bg-gradient-to-r from-teal-500 via-cyan-400 to-teal-300 shadow-lg shadow-teal-500/30"
          />

          <div class="flex justify-between text-sm text-gray-400 mt-5">
            <span>₹999</span>
            <span>₹49999</span>
          </div>
        </div>

        <textarea rows="5" placeholder="Tell us about your project" required class="w-full bg-black/40 border border-white/10 rounded-2xl px-5 py-4 outline-none focus:border-teal-400 transition resize-none"></textarea>

        <button type="submit" class="w-full py-4 bg-teal-500 hover:bg-teal-400 rounded-2xl font-semibold transition duration-300 hover:scale-[1.02]">
          Submit Project Request
        </button>
      </form>
    </div>
  </section>

  <footer class="border-t border-white/10 py-8 text-center text-gray-500 text-sm">
    © 2026 Anshu & Prateek — UI/UX Designers Portfolio | Contact: 8810623956
  </footer>

  <script>
    function scrollToSection(id) {
      const element = document.getElementById(id);
      if (element) {
        element.scrollIntoView({ behavior: 'smooth' });
      }
    }

    const slider = document.getElementById('priceSlider');
    const bubble = document.getElementById('priceBubble');

    function updateSlider() {
      const min = Number(slider.min);
      const max = Number(slider.max);
      const value = Number(slider.value);

      const percent = ((value - min) / (max - min)) * 100;

      bubble.innerHTML = `₹${value}`;
      bubble.style.left = `calc(${percent}% - 35px)`;
    }

    slider.addEventListener('input', updateSlider);

    updateSlider();
  </script>

</body>
</html>
