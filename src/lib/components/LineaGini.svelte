<script>
  import { onMount } from 'svelte';
  import Chart from 'chart.js/auto';

  let canvas;

  onMount(async () => {
    const response = await fetch('/data/gini_evolucion_espana.json');
    const datos = await response.json();

    new Chart(canvas, {
      type: 'line',
      data: {
        labels: datos.map(d => d.año),
        datasets: [{
          label: 'Índice Gini',
          data: datos.map(d => d.gini),
          borderColor: '#dc2626',
          backgroundColor: 'rgba(220, 38, 38, 0.1)',
          fill: true,
          tension: 0.4,
          pointBackgroundColor: '#dc2626',
          pointRadius: 5
        }]
      },
      options: {
        responsive: true,
        plugins: {
          title: {
            display: true,
            text: 'Evolución del índice Gini en España (2004–2023)',
            font: { size: 18 }
          }
        },
        scales: {
          y: { min: 30, max: 37 }
        }
      }
    });
  });
</script>

<canvas bind:this={canvas} class="w-full h-96"></canvas>