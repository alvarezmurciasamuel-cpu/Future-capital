<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Estrategia Financiera | Proyecto IB</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;700;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #00ff88; --secondary: #60efff; --dark: #0a0f1d;
            --card-bg: #161b2d; --text: #ffffff;
        }
        body { 
            font-family: 'Plus Jakarta Sans', sans-serif; 
            margin: 0; 
            background: var(--dark); 
            color: var(--text);
            background-image: radial-gradient(circle at 10% 20%, rgba(0, 255, 136, 0.05) 0%, transparent 40%),
                              radial-gradient(circle at 90% 80%, rgba(96, 239, 255, 0.05) 0%, transparent 40%);
        }
        
        /* Navegación Decorada */
        nav { 
            background: rgba(22, 27, 45, 0.8); 
            backdrop-filter: blur(10px);
            padding: 20px; 
            position: sticky; 
            top: 0; 
            z-index: 1000; 
            display: flex; 
            justify-content: center; 
            gap: 15px;
            border-bottom: 2px solid var(--primary);
        }
        .nav-btn { 
            background: #1e253a; border: 2px solid var(--primary); color: var(--primary); 
            padding: 12px 24px; cursor: pointer; border-radius: 12px; font-weight: 700; 
            transition: 0.3s; text-transform: uppercase; letter-spacing: 1px;
        }
        .nav-btn.active { background: var(--primary); color: var(--dark); box-shadow: 0 0 20px var(--primary); }

        .container { max-width: 1100px; margin: 40px auto; padding: 0 20px; }
        .view { display: none; animation: fadeIn 0.4s ease; }
        .view.active { display: block; }
        @keyframes fadeIn { from { opacity: 0; transform: scale(0.98); } to { opacity: 1; transform: scale(1); } }

        /* Tarjetas Decoradas */
        .card { 
            background: var(--card-bg); padding: 40px; border-radius: 24px; 
            border: 1px solid rgba(255,255,255,0.1); 
            box-shadow: 0 20px 40px rgba(0,0,0,0.4); 
            margin-bottom: 30px; 
        }
        h1 { font-size: 3rem; text-align: center; background: linear-gradient(to right, var(--primary), var(--secondary)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; margin-bottom: 10px; }
        h2 { color: var(--secondary); font-size: 2rem; margin-top: 0; }
        
        /* Sección Explicativa */
        .info-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(450px, 1fr)); gap: 25px; }
        .info-item { background: rgba(255,255,255,0.03); padding: 25px; border-radius: 18px; border-left: 5px solid var(--primary); }
        .info-item h3 { margin-top: 0; color: var(--primary); }

        /* Quiz */
        .option-btn { 
            width: 100%; padding: 18px; margin: 10px 0; border: 1px solid #31394e; 
            border-radius: 15px; background: #1e253a; color: white; cursor: pointer; 
            text-align: left; font-size: 1.1rem; transition: 0.2s; 
        }
        .option-btn:hover { border-color: var(--secondary); background: #262f4a; transform: translateX(5px); }
        .score-display { font-size: 4rem; font-weight: 800; color: var(--primary); text-shadow: 0 0 20px var(--primary); }

        /* Calculadora Pro */
        .calc-layout { display: grid; grid-template-columns: 350px 1fr; gap: 40px; }
        .input-box { background: #1e253a; padding: 25px; border-radius: 20px; border: 1px solid var(--secondary); }
        input { 
            width: 100%; padding: 15px; background: var(--dark); border: 1px solid #31394e; 
            border-radius: 10px; color: white; font-size: 1.1rem; margin-top: 5px; margin-bottom: 20px;
            box-sizing: border-box;
        }
        .main-btn { 
            width: 100%; padding: 20px; background: var(--primary); color: var(--dark); 
            border: none; border-radius: 12px; font-weight: 800; font-size: 1.1rem; cursor: pointer; transition: 0.3s;
        }
        .main-btn:hover { transform: translateY(-3px); box-shadow: 0 10px 20px rgba(0, 255, 136, 0.3); }

        @media (max-width: 800px) { .info-grid, .calc-layout { grid-template-columns: 1fr; } }
    </style>
</head>
<body>

<nav>
    <button class="nav-btn active" onclick="showView('inicio', this)">Introducción</button>
    <button class="nav-btn" onclick="showView('explicacion', this)">Conceptos</button>
    <button class="nav-btn" onclick="showView('quiz', this)">Desafío</button>
    <button class="nav-btn" onclick="showView('calculadora', this)">Simulador</button>
</nav>

<div class="container">

    <div id="inicio" class="view active">
        <h1>FUTURE CAPITAL</h1>
        <p style="text-align:center; font-size: 1.3rem; color: #94a3b8;">Análisis de Inteligencia Financiera aplicada para jóvenes del Siglo XXI.</p>
        <div class="card" style="text-align: center;">
            <p style="font-size: 1.2rem;">Esta plataforma ha sido diseñada para demostrar el impacto matemático de nuestras decisiones financieras hoy. No se trata solo de dinero, se trata de <strong>libertad</strong> y <strong>tiempo</strong>.</p>
            <div style="margin-top: 30px;">
                <span style="border: 1px solid var(--primary); padding: 10px 20px; border-radius: 50px; color: var(--primary);">Nivel Académico: Pre-Universitario</span>
            </div>
        </div>
    </div>

    <div id="explicacion" class="view">
        <h1>Fundamentos Financieros</h1>
        <div class="info-grid">
            <div class="info-item">
                <h3>1. ¿Qué es el Interés Compuesto?</h3>
                <p>Es un efecto multiplicador. Ocurre cuando los rendimientos que genera tu inversión se quedan dentro y empiezan a generar sus propios rendimientos. Es una curva de crecimiento que premia la paciencia y el tiempo por encima de todo.</p>
            </div>
            <div class="info-item">
                <h3>2. ¿Invertir o Ahorrar?</h3>
                <p>Ahorrar es una estrategia de preservación (guardar para el corto plazo). Invertir es una estrategia de crecimiento (comprar activos que generen valor). En una economía inflacionaria, el ahorro pasivo es una pérdida garantizada de poder adquisitivo.</p>
            </div>
            <div class="info-item">
                <h3>3. El Fenómeno de la Inflación</h3>
                <p>Es el aumento persistente de los precios. Si tu dinero rinde un 5% pero la inflación es del 8%, estás empobreciendo aunque veas números más grandes en tu cuenta. Tu meta siempre debe ser un rendimiento real positivo.</p>
            </div>
            <div class="info-item">
                <h3>4. El Riesgo en la Inversión</h3>
                <p>Invertir no es apostar; es gestionar probabilidades. El riesgo se mitiga mediante la diversificación (repartir capital) y el estudio de los activos. El mayor riesgo de todos es no tomar ninguno y dejar que el tiempo pase sin actuar.</p>
            </div>
        </div>
    </div>

    <div id="quiz" class="view">
        <div class="card" id="quiz-box">
            <h2 id="q-number">Pregunta 1/10</h2>
            <p id="q-text" style="font-size: 1.4rem; font-weight: 600; margin-bottom: 25px;"></p>
            <div id="q-options"></div>
        </div>
        
        <div class="card" id="quiz-results" style="display:none; text-align: center;">
            <div class="score-display" id="final-score">0</div>
            <h2>Resultado del Análisis</h2>
            <p id="final-msg" style="font-size: 1.2rem; margin-bottom: 30px;"></p>
            <button class="main-btn" onclick="location.reload()" style="width: auto; padding: 15px 40px;">Reiniciar Test</button>
        </div>
    </div>

    <div id="calculadora" class="view">
        <div class="card">
            <h2>Simulador de Proyección de Activos</h2>
            <div class="calc-layout">
                <div class="input-box">
                    <label>Inversión Inicial</label>
                    <input type="number" id="p" value="1000">
                    <label>Aportación Mensual</label>
                    <input type="number" id="m" value="100">
                    <label>Tasa Estimada Anual (%)</label>
                    <input type="number" id="r" value="10">
                    <label>Años de Horizonte</label>
                    <input type="number" id="t" value="20">
                    <button class="main-btn" onclick="runCalc()">Simular Crecimiento</button>
                </div>
                <div>
                    <canvas id="mainChart" style="max-height: 350px;"></canvas>
                    <div id="result-label" style="text-align: center; margin-top: 25px; font-size: 1.8rem; font-weight: 800; color: var(--primary);"></div>
                </div>
            </div>
        </div>
    </div>

</div>

<script>
    function showView(id, btn) {
        document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
        document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
        document.getElementById(id).classList.add('active');
        btn.classList.add('active');
    }

    // 10 Preguntas Nivel 15-18 años
    const questions = [
        { q: "¿Qué define mejor al interés compuesto?", o: ["Interés que se paga una sola vez", "Interés calculado sobre el capital inicial y los intereses acumulados", "Un cargo por mora bancaria"], a: 1 },
        { q: "Si la inflación es del 7% y tu banco te da el 3% anual, ¿qué sucede?", o: ["Tu capital crece un 10%", "Estás perdiendo un 4% de valor real", "Tu dinero mantiene su valor"], a: 1 },
        { q: "¿Qué es el 'Costo de Oportunidad'?", o: ["Lo que pagas por una oferta", "El valor de la mejor alternativa sacrificada al tomar una decisión", "El costo de abrir una cuenta"], a: 1 },
        { q: "¿Cuál es el beneficio principal de la diversificación?", o: ["Garantizar que siempre ganarás", "Reducir el riesgo total del portafolio", "Pagar menos impuestos"], a: 1 },
        { q: "¿Qué es un activo financiero?", o: ["Una deuda que tienes con el banco", "Un recurso que genera ingresos o se aprecia en el tiempo", "Un gasto necesario"], a: 1 },
        { q: "¿Qué significa que un activo sea 'volátil'?", o: ["Que su precio desaparece", "Que su valor fluctúa significativamente en poco tiempo", "Que es muy seguro"], a: 1 },
        { q: "Según la Regla del 72, si inviertes al 8%, ¿en cuánto tiempo duplicas tu dinero?", o: ["9 años", "12 años", "72 años"], a: 0 },
        { q: "¿Cuál es el factor más influyente en el interés compuesto a largo plazo?", o: ["El monto inicial", "La tasa de interés", "El tiempo"], a: 2 },
        { q: "¿Qué es el 'Fondo de Emergencia'?", o: ["Dinero para comprar criptomonedas", "Ahorro líquido para cubrir 3-6 meses de gastos ante imprevistos", "Un préstamo rápido"], a: 1 },
        { q: "¿Por qué invertir joven es una ventaja comparativa?", o: ["Porque tienes más dinero", "Porque el tiempo permite que el interés compuesto actúe de forma más potente", "No es una ventaja"], a: 1 }
    ];

    let currentQ = 0; let score = 0;

    function loadQuiz() {
        const q = questions[currentQ];
        document.getElementById('q-number').innerText = `Pregunta ${currentQ + 1}/10`;
        document.getElementById('q-text').innerText = q.q;
        const opts = document.getElementById('q-options');
        opts.innerHTML = '';
        q.o.forEach((opt, i) => {
            const b = document.createElement('button');
            b.className = 'option-btn';
            b.innerText = opt;
            b.onclick = () => {
                if(i === q.a) score++;
                currentQ++;
                if(currentQ < questions.length) loadQuiz();
                else showResults();
            };
            opts.appendChild(b);
        });
    }

    function showResults() {
        document.getElementById('quiz-box').style.display = 'none';
        const res = document.getElementById('quiz-results');
        res.style.display = 'block';
        document.getElementById('final-score').innerText = `${score}/10`;
        let msg = score >= 8 ? "Dominio Financiero Superior. Estás listo para gestionar activos." : (score >= 5 ? "Conocimiento sólido, pero debes profundizar en gestión de riesgos." : "Nivel básico. Se recomienda estudiar conceptos macroeconómicos.");
        document.getElementById('final-msg').innerText = msg;
    }

    let chart;
    function runCalc() {
        const p = parseFloat(document.getElementById('p').value) || 0;
        const m = parseFloat(document.getElementById('m').value) || 0;
        const r = (parseFloat(document.getElementById('r').value)/100)/12;
        const t = parseInt(document.getElementById('t').value) || 0;

        let labels = [], data = [], saldo = p;
        for(let i=0; i<=t; i++) {
            labels.push("Año " + i);
            data.push(Math.round(saldo));
            for(let j=0; j<12; j++) saldo = (saldo * (1+r)) + m;
        }

        document.getElementById('result-label').innerText = `TOTAL: $${Math.round(saldo).toLocaleString()}`;
        const ctx = document.getElementById('mainChart').getContext('2d');
        if(chart) chart.destroy();
        chart = new Chart(ctx, {
            type: 'line',
            data: {
                labels: labels,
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

