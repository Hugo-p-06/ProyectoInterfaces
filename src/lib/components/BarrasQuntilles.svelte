<script>
  import { onMount } from 'svelte';
  import Chart from 'chart.js/auto';
  import Papa from 'papaparse';

  let canvas;

  onMount(async () => {
    const response = await fetch('/data/movilidad_quintiles.csv');
    const text = await response.text();
    const result = Papa.parse(text, { header: true }).data;

    new Chart(canvas, {
      type: 'bar',
      data: {
        labels: result.map(r => r.quintil),
        datasets: [{
          label: '% que accede a universidad',
          data: result.map(r => Number(r.porcentaje)),
          backgroundColor: [
            '#991b1b', '#dc2626', '#f87171', '#fb923c', '#fbbf24'
          ],
          borderColor: '#7f1d1d',
          borderWidth: 1
        }]
      },
      options: {
        responsive: true,
        plugins: {
          title: {
            display: true,
            text: 'Acceso a universidad según quintil de renta (España 2022)',
            font: { size: 18 }
          },
          legend: { display: false }
        },
        scales: {
          y: { beginAtZero: true, max: 100, title: { display: true, text: '%' } }
        }
      }
    });
  });
</script>

<canvas bind:this={canvas} class="w-full h-96"></canvas>