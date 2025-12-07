<script>
  import { onMount } from 'svelte';
  import Chart from 'chart.js/auto';
  import Papa from 'papaparse';

  let canvas;

  onMount(async () => {
    const response = await fetch('/data/distribucion_quintiles.csv');
    const text = await response.text();
    const data = Papa.parse(text, { header: true }).data.filter(d => d.quintil_padres);

    const quintiles = ['0-20', '20-40', '40-60', '60-80', '80-100'];
    const colors = ['#991b1b', '#dc2626', '#f87171', '#fbbf24', '#22c55e'];

    const datasets = quintiles.map((q, i) => ({
      label: `Padres: ${q}`,
      data: data.map(d => parseFloat(d[q])),
      backgroundColor: colors[i],
      borderColor: '#333',
      borderWidth: 0.5
    }));

    new Chart(canvas, {
      type: 'bar',
      data: {
        labels: data.map(d => `Hijos: ${d.quintil_padres}`),
        datasets: datasets
      },
      options: {
        responsive: true,
        maintainAspectRatio: true,
        plugins: {
          title: {
            display: true,
            text: 'Movilidad Social: Distribución de hijos por quintil de padres',
            font: { size: 16, weight: 'bold' }
          },
          legend: {
            display: true,
            position: 'top'
          }
        },
        scales: {
          x: {
            stacked: false,
            title: { display: true, text: 'Quintil de ingresos de hijos' }
          },
          y: {
            stacked: false,
            beginAtZero: true,
            max: 35,
            title: { display: true, text: 'Porcentaje (%)' }
          }
        }
      }
    });
  });
</script>

<canvas bind:this={canvas} class="w-full h-96"></canvas>