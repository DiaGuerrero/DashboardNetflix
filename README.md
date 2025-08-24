<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Netflix - Dashboard de KPIs Estratégicos</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #000000 0%, #1a1a1a 100%);
            color: #ffffff;
            min-height: 100vh;
        }

        .dashboard-container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 20px;
        }

        .dashboard-header {
            text-align: center;
            margin-bottom: 40px;
            padding: 20px;
        }

        .dashboard-header h1 {
            font-size: 3rem;
            color: #E50914;
            font-weight: bold;
            letter-spacing: 2px;
            margin-bottom: 10px;
        }

        .dashboard-header h2 {
            font-size: 1.5rem;
            color: #ffffff;
            margin-bottom: 10px;
        }

        .dashboard-header p {
            font-size: 1rem;
            color: #cccccc;
        }

        .kpi-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .kpi-card {
            background: linear-gradient(145deg, #2a2a2a, #1a1a1a);
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 10px 30px rgba(229, 9, 20, 0.1);
            border: 1px solid #333;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .kpi-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 40px rgba(229, 9, 20, 0.2);
            border-color: #E50914;
        }

        .kpi-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, #E50914, #ff4757);
        }

        .kpi-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .kpi-header h3 {
            font-size: 1rem;
            color: #ffffff;
            font-weight: 600;
        }

        .kpi-header i {
            font-size: 1.2rem;
            color: #E50914;
        }

        .kpi-value {
            font-size: 2.8rem;
            font-weight: bold;
            color: #ffffff;
            text-align: center;
            margin: 20px 0;
        }

        .trend-up {
            color: #00ff88 !important;
        }

        .trend-down {
            color: #00ff88 !important;
        }

        .kpi-subtitle {
            font-size: 0.9rem;
            color: #cccccc;
            text-align: center;
            margin-top: 15px;
        }

        /* Visualizaciones específicas */
        .line-chart {
            height: 40px;
            background: linear-gradient(90deg, #00ff88, #E50914);
            border-radius: 20px;
            margin: 15px 0;
            position: relative;
            overflow: hidden;
        }

        .line-chart::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(45deg, transparent 30%, rgba(255,255,255,0.1) 50%, transparent 70%);
            animation: shimmer 2s infinite;
        }

        .bar-chart {
            display: flex;
            align-items: end;
            height: 50px;
            gap: 5px;
            margin: 15px 0;
        }

        .bar {
            background: linear-gradient(180deg, #E50914, #ff4757);
            border-radius: 3px 3px 0 0;
            flex: 1;
            transition: all 0.3s ease;
        }

        .bar:nth-child(1) { height: 60%; }
        .bar:nth-child(2) { height: 80%; }
        .bar:nth-child(3) { height: 100%; }
        .bar:nth-child(4) { height: 70%; }

        .progress-bar {
            width: 100%;
            height: 20px;
            background: #333;
            border-radius: 10px;
            overflow: hidden;
            margin: 15px 0;
        }

        .progress-fill {
            height: 100%;
            width: 70%;
            background: linear-gradient(90deg, #00ff88, #E50914);
            border-radius: 10px;
            transition: width 1s ease-in-out;
        }

        .gauge {
            width: 80px;
            height: 40px;
            border: 4px solid #333;
            border-bottom: none;
            border-radius: 80px 80px 0 0;
            position: relative;
            margin: 15px auto;
        }

        .gauge::before {
            content: '';
            position: absolute;
            width: 2px;
            height: 30px;
            background: #00ff88;
            left: 50%;
            bottom: 0;
            transform-origin: bottom;
            transform: translateX(-50%) rotate(45deg);
        }

        .pie-chart {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: conic-gradient(#E50914 0deg 198deg, #333 198deg 360deg);
            margin: 15px auto;
            position: relative;
        }

        .pie-chart::before {
            content: '55%';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            color: white;
            font-size: 0.7rem;
            font-weight: bold;
        }

        .world-icon {
            font-size: 3rem;
            color: #E50914;
            text-align: center;
            margin: 15px 0;
        }

        .large-icon {
            font-size: 3rem;
            color: #E50914;
            text-align: center;
            margin: 15px 0;
        }

        /* Colores específicos por KPI */
        .kpi-retention .kpi-value { color: #00ff88; }
        .kpi-subscribers .kpi-value { color: #4fc3f7; }
        .kpi-engagement .kpi-value { color: #ffb74d; }
        .kpi-cancellation .kpi-value { color: #fff176; }
        .kpi-cac .kpi-value { color: #00ff88; }
        .kpi-buffer .kpi-value { color: #00ff88; }
        .kpi-completion .kpi-value { color: #00ff88; }
        .kpi-original .kpi-value { color: #E50914; }

        @keyframes shimmer {
            0% { transform: translateX(-100%); }
            100% { transform: translateX(100%); }
        }

        .footer {
            text-align: center;
            padding: 20px;
            color: #666;
            border-top: 1px solid #333;
            margin-top: 40px;
        }

        @media (max-width: 768px) {
            .kpi-grid {
                grid-template-columns: 1fr;
            }
            .dashboard-header h1 {
                font-size: 2rem;
            }
            .kpi-value {
                font-size: 2rem;
            }
        }
    </style>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body>
    <div class="dashboard-container">
        <!-- Header -->
        <header class="dashboard-header">
            <h1>NETFLIX</h1>
            <h2>Dashboard de KPIs Estratégicos</h2>
            <p>Métricas clave de rendimiento empresarial</p>
        </header>

        <!-- KPI Grid -->
        <main class="kpi-grid">
            <!-- KPI 1: Tasa de Retención -->
            <div class="kpi-card kpi-retention">
                <div class="kpi-header">
                    <h3>Tasa de Retención de Suscriptores</h3>
                    <i class="fas fa-arrow-up trend-up"></i>
                </div>
                <div class="kpi-value">88%</div>
                <div class="line-chart"></div>
                <p class="kpi-subtitle">% de usuarios que renuevan su suscripción</p>
            </div>

            <!-- KPI 2: Suscriptores Activos -->
            <div class="kpi-card kpi-subscribers">
                <div class="kpi-header">
                    <h3>Suscriptores Activos</h3>
                    <i class="fas fa-users"></i>
                </div>
                <div class="kpi-value">240M</div>
                <div class="large-icon">
                    <i class="fas fa-user"></i>
                </div>
                <p class="kpi-subtitle">Total de usuarios con cuenta activa</p>
            </div>

            <!-- KPI 3: Engagement -->
            <div class="kpi-card kpi-engagement">
                <div class="kpi-header">
                    <h3>Engagement Promedio por Usuario</h3>
                    <i class="fas fa-play-circle"></i>
                </div>
                <div class="kpi-value">2.5 hrs</div>
                <div class="bar-chart">
                    <div class="bar"></div>
                    <div class="bar"></div>
                    <div class="bar"></div>
                    <div class="bar"></div>
                </div>
                <p class="kpi-subtitle">Tiempo de visualización diario</p>
            </div>

            <!-- KPI 4: Cancelación por Región -->
            <div class="kpi-card kpi-cancellation">
                <div class="kpi-header">
                    <h3>Tasa de Cancelación por Región</h3>
                    <i class="fas fa-globe"></i>
                </div>
                <div class="kpi-value">5%</div>
                <div class="world-icon">
                    <i class="fas fa-globe-americas"></i>
                </div>
                <p class="kpi-subtitle">Cancelaciones por región geográfica</p>
            </div>

            <!-- KPI 5: CAC -->
            <div class="kpi-card kpi-cac">
                <div class="kpi-header">
                    <h3>Costo por Nuevo Suscriptor (CAC)</h3>
                    <i class="fas fa-arrow-down trend-down"></i>
                </div>
                <div class="kpi-value">$12</div>
                <div class="large-icon">
                    <i class="fas fa-dollar-sign"></i>
                </div>
                <p class="kpi-subtitle">Gasto en marketing por adquisición</p>
            </div>

            <!-- KPI 6: Buffer -->
            <div class="kpi-card kpi-buffer">
                <div class="kpi-header">
                    <h3>Tiempo Promedio de Buffer</h3>
                    <i class="fas fa-tachometer-alt"></i>
                </div>
                <div class="kpi-value">3 seg</div>
                <div class="gauge"></div>
                <p class="kpi-subtitle">Promedio de segundos de buffer por sesión</p>
            </div>

            <!-- KPI 7: Visionado Completo -->
            <div class="kpi-card kpi-completion">
                <div class="kpi-header">
                    <h3>% de Visionado Completo</h3>
                    <i class="fas fa-check-circle"></i>
                </div>
                <div class="kpi-value">70%</div>
                <div class="progress-bar">
                    <div class="progress-fill"></div>
                </div>
                <p class="kpi-subtitle">Contenido completado vs iniciado</p>
            </div>

            <!-- KPI 8: Contenido Original -->
            <div class="kpi-card kpi-original">
                <div class="kpi-header">
                    <h3>Popularidad Contenido Original</h3>
                    <i class="fas fa-film"></i>
                </div>
                <div class="kpi-value">55%</div>
                <div class="pie-chart"></div>
                <p class="kpi-subtitle">Contenido original vs licencias</p>
            </div>
        </main>

        <footer class="footer">
            <p>Dashboard de KPIs Netflix - Análisis Estratégico de Datos</p>
            <p>Última actualización: <span id="timestamp"></span></p>
        </footer>
    </div>

    <script>
        // Actualizar timestamp
        document.getElementById('timestamp').textContent = new Date().toLocaleString('es-ES');

        // Animaciones al cargar
        window.addEventListener('load', function() {
            const cards = document.querySelectorAll('.kpi-card');
            cards.forEach((card, index) => {
                setTimeout(() => {
                    card.style.opacity = '0';
                    card.style.transform = 'translateY(20px)';
                    card.style.transition = 'all 0.6s ease';
                    setTimeout(() => {
                        card.style.opacity = '1';
                        card.style.transform = 'translateY(0)';
                    }, 100);
                }, index * 100);
            });
        });
    </script>
</body>
</html>
