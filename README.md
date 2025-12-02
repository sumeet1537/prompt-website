# prompt-website 
# Creating a complete single-file responsive webpage using TailwindCSS.
# The generated file will be saved to /mnt/data/website_index.html
html_content = """<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Acme UI — Demo</title>
  <meta name="description" content="Prompt-engineered demo page with Navbar, Hero, Services, Contact Form and Footer.">
  <!-- Tailwind CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    // Tailwind config for consistent color palette
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            primary: {
              50: '#eef2ff',
              100: '#e0e7ff',
              200: '#c7d2fe',
              300: '#a5b4fc',
              400: '#7c3aed',
              500: '#6d28d9',
              600: '#5b21b6',
              700: '#4c1d95',
              800: '#3b1464',
              900: '#2b0b3a'
            }
          }
        }
      }
    }
  </script>
  <style>
    /* Minor accessibility helpers */
    :focus{outline: 2px solid rgba(99,102,241,0.25); outline-offset:2px}
  </style>
</head>
<body class="antialiased text-gray-800 bg-white">
  <!-- NAVIGATION -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm shadow-sm">
    <div class="max-w-7xl mx-auto px-6">
      <nav class="flex items-center justify-between h-16">
        <!-- Brand -->
        <a href="#" class="flex items-center gap-3">
          <div class="bg-gradient-to-tr from-primary-500 to-primary-700 text-white rounded-lg w-10 h-10 flex items-center justify-center font-bold">A</div>
          <div>
            <span class="font-semibold text-lg leading-none">Acme UI</span>
            <div class="text-xs text-gray-500 -mt-0.5">Design · Frontend</div>
          </div>
        </a>

        <!-- Desktop Links -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#home" class="text-sm font-medium hover:text-primary-600 transition">Home</a>
          <a href="#services" class="text-sm font-medium hover:text-primary-600 transition">Services</a>
          <a href="#about" class="text-sm font-medium hover:text-primary-600 transition">About</a>
          <a href="#contact" class="text-sm font-medium hover:text-primary-600 transition">Contact</a>
          <a href="#contact" class="inline-flex items-center gap-2 px-4 py-2 bg-primary-600 text-white rounded-md text-sm hover:bg-primary-700 transition">
            <!-- Mail Icon -->
            <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 12H8m0 0l4-4m0 8l-4-4" />
            </svg>
            Get Started
          </a>
        </div>

        <!-- Mobile menu (checkbox toggle, no JS) -->
        <div class="md:hidden">
          <input id="nav-toggle" type="checkbox" class="peer hidden" />
          <label for="nav-toggle" class="cursor-pointer p-2 inline-flex items-center justify-center rounded-md border border-gray-200">
            <!-- Hamburger -->
            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-gray-700" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
            </svg>
          </label>

          <!-- Mobile menu panel -->
          <div class="absolute right-6 top-16 w-[calc(100%-3rem)] bg-white rounded-lg shadow-lg p-4 transform scale-95 origin-top-right transition-all duration-150 opacity-0 pointer-events-none peer-checked:opacity-100 peer-checked:scale-100 peer-checked:pointer-events-auto">
            <a href="#home" class="block py-2 font-medium hover:text-primary-600">Home</a>
            <a href="#services" class="block py-2 font-medium hover:text-primary-600">Services</a>
            <a href="#about" class="block py-2 font-medium hover:text-primary-600">About</a>
            <a href="#contact" class="block py-2 font-medium hover:text-primary-600">Contact</a>
            <a href="#contact" class="mt-3 block text-center px-4 py-2 bg-primary-600 text-white rounded-md font-medium hover:bg-primary-700">Get Started</a>
          </div>
        </div>
      </nav>
    </div>
  </header>

  <!-- HERO -->
  <main id="home" class="pt-10">
    <section class="max-w-7xl mx-auto px-6 py-16 lg:py-24">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
        <div>
          <p class="inline-block px-3 py-1 rounded-full text-xs bg-primary-50 text-primary-700 font-semibold">New · 2025</p>
          <h1 class="mt-6 text-3xl sm:text-4xl lg:text-5xl font-extrabold leading-tight">Beautiful UI sections generated from reusable prompts</h1>
          <p class="mt-6 text-gray-600 max-w-xl">This demo shows a prompt-engineered front-end page with clean Tailwind markup. Designed to be responsive and production-ready—copy, paste, and deploy.</p>
          <div class="mt-8 flex flex-wrap gap-4">
            <a href="#contact" class="inline-flex items-center gap-3 px-5 py-3 bg-primary-600 text-white rounded-lg font-medium shadow hover:bg-primary-700 transition">
              Start a Project
              <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"/>
              </svg>
            </a>
            <a href="#services" class="inline-flex items-center gap-2 px-4 py-3 border border-gray-200 rounded-lg text-sm font-medium hover:bg-gray-50 transition">View Services</a>
          </div>

          <div class="mt-8 flex items-center gap-6">
            <div class="flex items-center gap-3">
              <img src="https://images.unsplash.com/photo-1542744173-8e7e53415bb0?auto=format&fit=crop&w=80&q=60" alt="profile" class="w-12 h-12 rounded-full object-cover shadow-sm">
              <div>
                <div class="text-sm font-semibold">Designed by</div>
                <div class="text-xs text-gray-500">Prompt Engineer</div>
              </div>
            </div>
            <div class="text-sm text-gray-600">Trusted by teams at startups and agencies.</div>
          </div>
        </div>

        <div class="order-first lg:order-last">
          <!-- Image card -->
          <div class="rounded-2xl overflow-hidden shadow-lg">
            <img src="https://images.unsplash.com/photo-1522199710521-72d69614c702?auto=format&fit=crop&w=1200&q=80" alt="Hero illustration" class="w-full h-72 sm:h-96 object-cover">
          </div>
        </div>
      </div>
    </section>

    <!-- SERVICES -->
    <section id="services" class="bg-gray-50">
      <div class="max-w-7xl mx-auto px-6 py-16">
        <div class="text-center max-w-2xl mx-auto">
          <h2 class="text-2xl font-bold">Services we offer</h2>
          <p class="mt-3 text-gray-600">Modular components built from clear, reusable prompts — designed to scale across projects.</p>
        </div>

        <div class="mt-10 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
          <!-- Card 1 -->
          <article class="bg-white p-6 rounded-2xl shadow-sm hover:shadow-md transition">
            <div class="flex items-center justify-center w-12 h-12 rounded-md bg-primary-50 text-primary-600">
              <!-- Icon: Lightning -->
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/>
              </svg>
            </div>
            <h3 class="mt-4 text-lg font-semibold">Rapid Prototyping</h3>
            <p class="mt-2 text-gray-600 text-sm">Turn prompts into interactive visuals quickly — iterate faster and validate ideas early.</p>
          </article>

          <!-- Card 2 -->
          <article class="bg-white p-6 rounded-2xl shadow-sm hover:shadow-md transition">
            <div class="flex items-center justify-center w-12 h-12 rounded-md bg-primary-50 text-primary-600">
              <!-- Icon: Code -->
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 18l6-6-6-6M8 6l-6 6 6 6"/>
              </svg>
            </div>
            <h3 class="mt-4 text-lg font-semibold">Clean Frontend Code</h3>
            <p class="mt-2 text-gray-600 text-sm">Semantic HTML, Tailwind utility classes, and modular patterns ready for production.</p>
          </article>

          <!-- Card 3 -->
          <article class="bg-white p-6 rounded-2xl shadow-sm hover:shadow-md transition">
            <div class="flex items-center justify-center w-12 h-12 rounded-md bg-primary-50 text-primary-600">
              <!-- Icon: Users -->
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a4 4 0 00-3-3.87M9 20H4v-2a4 4 0 013-3.87M15 11a4 4 0 10-6 0"/>
              </svg>
            </div>
            <h3 class="mt-4 text-lg font-semibold">Design Systems</h3>
            <p class="mt-2 text-gray-600 text-sm">Create consistent, reusable UI patterns and a shared visual language for teams.</p>
          </article>

          <!-- Card 4 -->
          <article class="bg-white p-6 rounded-2xl shadow-sm hover:shadow-md transition">
            <div class="flex items-center justify-center w-12 h-12 rounded-md bg-primary-50 text-primary-600">
              <!-- Icon: Shield -->
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 12v.01M12 20a8 8 0 100-16 8 8 0 000 16z"/>
              </svg>
            </div>
            <h3 class="mt-4 text-lg font-semibold">Accessibility</h3>
            <p class="mt-2 text-gray-600 text-sm">Built with semantic markup and focus states to improve accessibility and inclusivity.</p>
          </article>

          <!-- Card 5 -->
          <article class="bg-white p-6 rounded-2xl shadow-sm hover:shadow-md transition">
            <div class="flex items-center justify-center w-12 h-12 rounded-md bg-primary-50 text-primary-600">
              <!-- Icon: Rocket -->
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3c.132 0 .262.002.392.006l2.205.14a2 2 0 011.854 1.338l.7 1.92a2 2 0 01-.293 1.865l-3.33 4.58a2 2 0 01-1.6.822h-1.99a2 2 0 01-1.6-.822L6.84 11.27A2 2 0 016.547 9.4l.7-1.92A2 2 0 018.101 6.14l2.205-.14A6.992 6.992 0 0112 3z"/>
              </svg>
            </div>
            <h3 class="mt-4 text-lg font-semibold">Launch Support</h3>
            <p class="mt-2 text-gray-600 text-sm">From staging to production, assistance for a smooth frontend launch and QA.</p>
          </article>

          <!-- Card 6 -->
          <article class="bg-white p-6 rounded-2xl shadow-sm hover:shadow-md transition">
            <div class="flex items-center justify-center w-12 h-12 rounded-md bg-primary-50 text-primary-600">
              <!-- Icon: Chart -->
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 11V3m4 8V5m-8 8v-4M3 21h18"/>
              </svg>
            </div>
            <h3 class="mt-4 text-lg font-semibold">Analytics-ready</h3>
            <p class="mt-2 text-gray-600 text-sm">Structure prepared for easy integration with analytics and marketing tools.</p>
          </article>
        </div>
      </div>
    </section>

    <!-- CONTACT / LEAD FORM -->
    <section id="contact" class="max-w-7xl mx-auto px-6 py-16">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-10 items-center">
        <div class="max-w-xl">
          <h2 class="text-2xl font-bold">Let's build something great</h2>
          <p class="mt-3 text-gray-600">Share a few details and we'll get back to you within 24-48 hours.</p>

          <dl class="mt-8 grid grid-cols-1 gap-4 text-sm text-gray-700">
            <div class="flex items-start gap-3">
              <div class="pt-1">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-primary-600" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7-5 7 5M5 19h14"/>
                </svg>
              </div>
              <div>
                <div class="font-semibold">Email</div>
                <div class="text-gray-500">hello@acmeui.example</div>
              </div>
            </div>

            <div class="flex items-start gap-3">
              <div class="pt-1">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-primary-600" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8v4a1 1 0 001 1h3l2 3 3-3h6a1 1 0 001-1V8"/>
                </svg>
              </div>
              <div>
                <div class="font-semibold">Phone</div>
                <div class="text-gray-500">+91 98765 43210</div>
              </div>
            </div>
          </dl>
        </div>

        <form class="bg-white p-6 rounded-2xl shadow-sm" novalidate>
          <!-- Name -->
          <label class="block">
            <span class="text-sm font-medium text-gray-700">Full name</span>
            <input required type="text" name="name" placeholder="Your name" class="mt-2 block w-full rounded-md border-gray-200 shadow-sm focus:border-primary-400 focus:ring-primary-200"/>
          </label>

          <!-- Email -->
          <label class="block mt-4">
            <span class="text-sm font-medium text-gray-700">Email</span>
            <input required type="email" name="email" placeholder="you@example.com" class="mt-2 block w-full rounded-md border-gray-200 shadow-sm focus:border-primary-400 focus:ring-primary-200"/>
          </label>

          <!-- Phone -->
          <label class="block mt-4">
            <span class="text-sm font-medium text-gray-700">Phone</span>
            <input type="tel" name="phone" placeholder="+91 98765 43210" class="mt-2 block w-full rounded-md border-gray-200 shadow-sm focus:border-primary-400 focus:ring-primary-200"/>
          </label>

          <!-- Message -->
          <label class="block mt-4">
            <span class="text-sm font-medium text-gray-700">Message</span>
            <textarea name="message" rows="4" placeholder="Tell us about your project" class="mt-2 block w-full rounded-md border-gray-200 shadow-sm focus:border-primary-400 focus:ring-primary-200"></textarea>
          </label>

          <div class="mt-6 flex items-center justify-between gap-4">
            <button type="submit" class="inline-flex items-center gap-2 px-5 py-3 bg-primary-600 text-white rounded-lg font-medium hover:bg-primary-700 transition">
              Send Message
              <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"/>
              </svg>
            </button>

            <p class="text-xs text-gray-500">By submitting you agree to our terms.</p>
          </div>
        </form>
      </div>
    </section>

    <!-- FOOTER -->
    <footer class="bg-gray-900 text-gray-200">
      <div class="max-w-7xl mx-auto px-6 py-12">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div>
            <a href="#" class="flex items-center gap-3">
              <div class="bg-gradient-to-tr from-primary-500 to-primary-700 text-white rounded-lg w-10 h-10 flex items-center justify-center font-bold">A</div>
              <div>
                <div class="font-semibold">Acme UI</div>
                <div class="text-xs text-gray-400">Front-end by Prompt Engineering</div>
              </div>
            </a>
            <p class="mt-4 text-sm text-gray-400 max-w-sm">Clean, responsive UI patterns generated from reusable prompts — ready to drop into your project.</p>
          </div>

          <div class="flex justify-between md:justify-center">
            <div>
              <h4 class="font-semibold mb-3">Links</h4>
              <ul class="space-y-2 text-sm text-gray-400">
                <li><a href="#home" class="hover:text-white">Home</a></li>
                <li><a href="#services" class="hover:text-white">Services</a></li>
                <li><a href="#about" class="hover:text-white">About</a></li>
                <li><a href="#contact" class="hover:text-white">Contact</a></li>
              </ul>
            </div>
          </div>

          <div>
            <h4 class="font-semibold mb-3">Contact</h4>
            <p class="text-sm text-gray-400">hello@acmeui.example</p>
            <div class="mt-4 flex items-center gap-3">
              <!-- Social icons -->
              <a href="#" class="p-2 rounded-md bg-gray-800 hover:bg-primary-700 transition" aria-label="Twitter">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 text-gray-200" viewBox="0 0 24 24" fill="currentColor"><path d="M24 4.557a9.83 9.83 0 01-2.828.775 4.932 4.932 0 002.165-2.724c-.951.564-2.005.974-3.127 1.195a4.916 4.916 0 00-8.379 4.482C7.691 8.094 4.066 6.13 1.64 3.161a4.822 4.822 0 00-.666 2.475 4.92 4.92 0 002.188 4.1 4.903 4.903 0 01-2.228-.616c-.054 2.28 1.581 4.415 3.949 4.89a4.935 4.935 0 01-2.224.084 4.926 4.926 0 004.6 3.417A9.868 9.868 0 010 19.54a13.94 13.94 0 007.548 2.212c9.055 0 14.009-7.496 14.009-13.986 0-.21-.005-.423-.015-.633A10.012 10.012 0 0024 4.557z"/></svg>
              </a>
              <a href="#" class="p-2 rounded-md bg-gray-800 hover:bg-primary-700 transition" aria-label="GitHub">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 text-gray-200" viewBox="0 0 24 24" fill="currentColor"><path d="M12 .5C5.73.5.9 5.33.9 11.6c0 4.78 3.1 8.83 7.41 10.26.54.1.74-.24.74-.53 0-.26-.01-1.13-.02-2.05-3.01.65-3.64-1.45-3.64-1.45-.49-1.25-1.2-1.58-1.2-1.58-.98-.67.07-.66.07-.66 1.08.08 1.64 1.11 1.64 1.11.96 1.65 2.51 1.17 3.12.89.1-.7.38-1.17.69-1.44-2.4-.27-4.92-1.2-4.92-5.36 0-1.18.42-2.15 1.11-2.91-.11-.27-.48-1.36.11-2.83 0 0 .9-.29 2.95 1.1A10.1 10.1 0 0112 6.84c.91.004 1.83.12 2.68.35 2.05-1.39 2.95-1.1 2.95-1.1.59 1.47.22 2.56.11 2.83.69.76 1.11 1.73 1.11 2.91 0 4.17-2.53 5.09-4.94 5.36.39.34.74 1.01.74 2.04 0 1.48-.01 2.67-.01 3.03 0 .29.2.63.75.52A11.6 11.6 0 0023.1 11.6C23.1 5.33 18.27.5 12 .5z"/></svg>
              </a>
              <a href="#" class="p-2 rounded-md bg-gray-800 hover:bg-primary-700 transition" aria-label="Dribbble">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 text-gray-200" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0C5.37 0 0 5.37 0 12c0 6.62 5.37 12 12 12s12-5.38 12-12C24 5.37 18.63 0 12 0zm6.08 6.06c1.6 1.82 2.59 4.24 2.59 6.92 0 .25-.01.5-.03.74-1.77-.22-4.5-.28-7.18.03-.2-.43-.39-.86-.59-1.27 2.96-1.24 5.03-3.39 4.71-6.42zM12 2.3c2.87 0 5.46 1.18 7.32 3.08-.45.42-2.2 1.85-4.75 2.91-1.46-2.6-3.29-4.69-4.75-5.66.7-.27 1.43-.43 2.18-.43zM6 4.9c1.37 1.05 3.18 3.12 4.59 5.66-3.8 1.5-8.54 2.17-10.88 2.29C1.53 9.73 3.73 6.26 6 4.9z"/></svg>
              </a>
            </div>
          </div>
        </div>

        <div class="mt-10 border-t border-gray-800 pt-6 text-sm text-gray-400 text-center">
          © <span id="year"></span> Acme UI. All rights reserved.
        </div>
      </div>
    </footer>
  </main>

  <script>
    // Small script to set year (non-essential for layout)
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
"""

# Save to file
file_path = "/mnt/data/website_index.html"
with open(file_path, "w", encoding="utf-8") as f:
    f.write(html_content)

file_path