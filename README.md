                datasets: [{
                    label: 'Proyección de Patrimonio',
                    data: data,
                    borderColor: '#00ff88',
                    backgroundColor: 'rgba(0, 255, 136, 0.1)',
                    fill: true,
                    tension: 0.3,
                    borderWidth: 3
                }]
            },
            options: { responsive: true, plugins: { legend: { display: false } } }
        });
    }

    window.onload = () => { loadQuiz(); runCalc(); };
</script>

</body>
</html>
