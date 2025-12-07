<script>
  import MapaCCAA from './lib/components/MapaCCAA.svelte';
  import BarrasQuintiles from './lib/components/BarrasQuntilles.svelte';
  import LineaGini from './lib/components/LineaGini.svelte';
</script>

<main class="min-h-screen bg-gradient-to-br from-slate-950 via-slate-900 to-slate-950 py-12 px-6">
  <div class="max-w-7xl mx-auto">
    <header class="text-center mb-16">
      <div class="mb-6">
        <h1 class="text-6xl font-black mb-3 tracking-tight">
          <span class="bg-gradient-to-r from-red-400 via-orange-400 to-yellow-400 bg-clip-text text-transparent">
            El Ascensor Social
          </span>
        </h1>
        <h1 class="text-6xl font-black text-slate-200">en España</h1>
      </div>
      <p class="text-xl text-slate-400 font-light">Dashboard interactivo de movilidad social y desigualdad · Datos INE 2023</p>
    </header>

    <div class="grid lg:grid-cols-2 gap-8 mb-12">
      <div class="backdrop-blur-xl bg-white/5 border border-white/10 rounded-2xl shadow-2xl p-8 hover:bg-white/10 transition-all duration-300">
        <h2 class="text-3xl font-bold mb-6 text-slate-100">Movilidad Intergeneracional</h2>
        <p class="text-slate-400 text-sm mb-6">Distribución de hijos según el quintil de ingresos de sus padres</p>
        <MapaCCAA />
      </div>

      <div class="backdrop-blur-xl bg-white/5 border border-white/10 rounded-2xl shadow-2xl p-8 hover:bg-white/10 transition-all duration-300">
        <h2 class="text-3xl font-bold mb-6 text-slate-100">Acceso a Universidad</h2>
        <p class="text-slate-400 text-sm mb-6">Porcentaje de estudiantes universitarios por quintil de renta</p>
        <BarrasQuintiles />
      </div>
    </div>

    <div class="backdrop-blur-xl bg-white/5 border border-white/10 rounded-2xl shadow-2xl p-8 max-w-5xl mx-auto hover:bg-white/10 transition-all duration-300 mb-12">
      <h2 class="text-3xl font-bold mb-2 text-center text-slate-100">Índice de Desigualdad</h2>
      <p class="text-slate-400 text-sm text-center mb-6">Evolución del coeficiente Gini en España (2004–2023)</p>
      <LineaGini />
    </div>

    <footer class="text-center text-slate-500 text-sm">
      <p>Proyecto Intermodular · Diseño e Interfaces · Análisis de Datos · Programación Multimedia</p>
      <p class="mt-2 text-slate-600">2025 · Datos de <span class="text-slate-400 font-semibold">Instituto Nacional de Estadística (INE)</span></p>
    </footer>
  </div>
</main>

<style>
  :global(body) { 
    margin: 0;
    overflow-x: hidden;
  }
  
  :global(canvas) {
    filter: drop-shadow(0 0 1px rgba(255, 255, 255, 0.1));
  }
</style>