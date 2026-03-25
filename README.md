<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jefatura de Investigación de Personas Desaparecidas - DINASED</title>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@600;700;800&family=Roboto:wght@400;500;600&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --azul-policia: #003366;
            --azul-oscuro: #001a33;
            --dorado: #D4AF37;
            --dorado-claro: #F4E4A6;
            --blanco: #ffffff;
            --gris-claro: #f8f9fa;
        }

        body {
            font-family: 'Roboto', sans-serif;
            background: linear-gradient(135deg, var(--azul-oscuro) 0%, var(--azul-policia) 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
        }

        header {
            background: linear-gradient(135deg, var(--azul-oscuro) 0%, var(--azul-policia) 100%);
            padding: 40px 30px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            margin-bottom: 40px;
            border: 2px solid var(--dorado);
            text-align: center;
        }

        h1 {
            font-family: 'Montserrat', sans-serif;
            font-size: 2.5rem;
            font-weight: 800;
            color: var(--blanco);
            text-transform: uppercase;
            letter-spacing: 2px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
            margin-bottom: 15px;
        }

        h2 {
            font-family: 'Montserrat', sans-serif;
            font-size: 1.3rem;
            font-weight: 600;
            color: var(--dorado);
            letter-spacing: 3px;
            text-shadow: 1px 1px 3px rgba(0,0,0,0.4);
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
            margin-bottom: 40px;
        }

        .card {
            background: var(--gris-claro);
            border-radius: 12px;
            padding: 30px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.2);
            transition: all 0.3s ease;
            border: 2px solid transparent;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .card:hover {
            transform: translateY(-8px);
            box-shadow: 0 12px 30px rgba(0,0,0,0.3);
            border-color: var(--dorado);
        }

        .icon-container {
            width: 80px;
            height: 80px;
            background: linear-gradient(135deg, var(--azul-policia), var(--azul-oscuro));
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 20px;
            border: 3px solid var(--dorado);
            box-shadow: 0 5px 15px rgba(0,51,102,0.3);
        }

        .icon-container svg {
            width: 45px;
            height: 45px;
            fill: var(--dorado);
        }

        h3 {
            font-family: 'Montserrat', sans-serif;
            font-size: 1.1rem;
            font-weight: 700;
            color: var(--azul-policia);
            text-align: center;
            margin-bottom: 20px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .btn {
            display: inline-block;
            width: 100%;
            padding: 14px 20px;
            background: linear-gradient(135deg, var(--azul-policia), var(--azul-oscuro));
            color: var(--blanco);
            text-decoration: none;
            border-radius: 8px;
            font-weight: 600;
            text-align: center;
            transition: all 0.3s ease;
            border: 2px solid var(--dorado);
            font-size: 0.95rem;
        }

        .btn:hover {
            background: var(--dorado);
            color: var(--azul-oscuro);
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(212, 175, 55, 0.4);
        }

        footer {
            text-align: center;
            padding: 25px;
            background: rgba(0, 26, 51, 0.6);
            border-radius: 12px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(212, 175, 55, 0.3);
        }

        footer p {
            color: var(--dorado-claro);
            font-size: 0.9rem;
            font-weight: 500;
            letter-spacing: 0.5px;
        }

        @media (max-width: 768px) {
            h1 {
                font-size: 1.8rem;
            }

            h2 {
                font-size: 1rem;
                letter-spacing: 2px;
            }

            .grid {
                grid-template-columns: 1fr;
            }

            .card {
                padding: 25px;
            }

            h3 {
                font-size: 1rem;
                min-height: auto;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Jefatura de Investigación de Personas Desaparecidas</h1>
            <h2>DINASED - DMG - ZONA 8</h2>
        </header>

        <div class="grid">
            <!-- Tarjeta 1: Control de Kilometraje -->
            <div class="card">
                <div class="icon-container">
                    <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 18c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8z" fill="currentColor"/>
                        <path d="M12.5 7H11v6l5.25 3.15.75-1.23-4.5-2.67z" fill="currentColor"/>
                        <circle cx="12" cy="12" r="2" fill="currentColor"/>
                    </svg>
                </div>
                <h3>Control de Kilometraje</h3>
                <a href="https://forms.gle/zXU8wsg5tw7jVbKz6" class="btn" target="_blank" rel="noopener noreferrer">
                    Acceder al Formulario
                </a>
            </div>

            <!-- Tarjeta 2: Actividades Operativas -->
            <div class="card">
                <div class="icon-container">
                    <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <rect x="4" y="4" width="16" height="14" rx="2" fill="none" stroke="currentColor" stroke-width="2"/>
                        <circle cx="12" cy="12" r="3.5" fill="none" stroke="currentColor" stroke-width="2"/>
                        <circle cx="12" cy="12" r="1.5" fill="currentColor"/>
                        <path d="M9 2l-1 2M15 2l1 2" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
                    </svg>
                </div>
                <h3>Actividades Operativas</h3>
                <a href="https://forms.gle/1howzLgStD9J5KVTA" class="btn" target="_blank" rel="noopener noreferrer">
                    Acceder al Formulario
                </a>
            </div>

            <!-- Tarjeta 3: Denuncias REACCION -->
            <div class="card">
                <div class="icon-container">
                    <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <path d="M14 2H6c-1.1 0-2 .9-2 2v16c0 1.1.9 2 2 2h12c1.1 0 2-.9 2-2V8l-6-6z" fill="none" stroke="currentColor" stroke-width="2"/>
                        <path d="M14 2v6h6" fill="none" stroke="currentColor" stroke-width="2"/>
                        <path d="M12 11v4M12 17h.01" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"/>
                    </svg>
                </div>
                <h3>Denuncias REACCION</h3>
                <a href="https://forms.gle/D83EhSEcFpjcx6NE6" class="btn" target="_blank" rel="noopener noreferrer">
                    Acceder al Formulario
                </a>
            </div>

            <!-- Tarjeta 4: LOCALIZADOS Cero Impunidad -->
            <div class="card">
                <div class="icon-container">
                    <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7z" fill="none" stroke="currentColor" stroke-width="2"/>
                        <circle cx="12" cy="9" r="3" fill="currentColor"/>
                    </svg>
                </div>
                <h3>LOCALIZADOS Cero Impunidad</h3>
                <a href="https://forms.gle/fvFi4Jhu85jwFFDR9" class="btn" target="_blank" rel="noopener noreferrer">
                    Acceder al Formulario
                </a>
            </div>

            <!-- Tarjeta 5: Seguimiento Cero Impunidad -->
            <div class="card">
                <div class="icon-container">
                    <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <rect x="4" y="13" width="4" height="8" fill="currentColor" rx="1"/>
                        <rect x="10" y="9" width="4" height="12" fill="currentColor" rx="1"/>
                        <rect x="16" y="5" width="4" height="16" fill="currentColor" rx="1"/>
                        <path d="M3 22h18" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
                    </svg>
                </div>
                <h3>Seguimiento Cero Impunidad</h3>
                <a href="https://docs.google.com/spreadsheets/d/1icvmqQVerUcT4qwCFqQBZuEjsnMcsmq65oMNyl_VRgo/edit?usp=sharing" class="btn" target="_blank" rel="noopener noreferrer">
                    Acceder a la Hoja
                </a>
            </div>

            <!-- Tarjeta 6: Parte Policial Web -->
            <div class="card">
                <div class="icon-container">
                    <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <rect x="3" y="3" width="18" height="18" rx="2" fill="none" stroke="currentColor" stroke-width="2"/>
                        <path d="M3 8h18" stroke="currentColor" stroke-width="2"/>
                        <circle cx="6" cy="5.5" r="0.8" fill="currentColor"/>
                        <circle cx="8.5" cy="5.5" r="0.8" fill="currentColor"/>
                        <circle cx="11" cy="5.5" r="0.8" fill="currentColor"/>
                        <rect x="6" y="11" width="12" height="2" rx="1" fill="currentColor"/>
                        <rect x="6" y="15" width="8" height="2" rx="1" fill="currentColor"/>
                    </svg>
                </div>
                <h3>Parte Policial Web</h3>
                <a href="https://partepolicial.ministeriodelinterior.gob.ec/" class="btn" target="_blank" rel="noopener noreferrer">
                    Acceder al Sistema
                </a>
            </div>

            <!-- Tarjeta 7: MAS BUSCADOS -->
            <div class="card">
                <div class="icon-container">
                    <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <path d="M12 2L2 7v10c0 5.55 3.84 10.74 9 12 5.16-1.26 9-6.45 9-12V7l-10-5z" fill="none" stroke="currentColor" stroke-width="2"/>
                        <path d="M12 8v4M12 16h.01" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"/>
                    </svg>
                </div>
                <h3>MAS BUSCADOS</h3>
                <a href="https://www.policia.gob.ec/programa-los-mas-buscados/" class="btn" target="_blank" rel="noopener noreferrer">
                    Acceder al Programa
                </a>
            </div>

            <!-- Tarjeta 8: Sistema DAVID -->
            <div class="card">
                <div class="icon-container">
                    <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <circle cx="12" cy="8" r="4" fill="currentColor"/>
                        <path d="M12 14c-4.5 0-8 2-8 4.5V20h16v-1.5c0-2.5-3.5-4.5-8-4.5z" fill="currentColor"/>
                    </svg>
                </div>
                <h3>Sistema DAVID</h3>
                <a href="http://registrodesaparecidos.ministeriodelinterior.gob.ec:38080/registrodesaparecidos-war/" class="btn" target="_blank" rel="noopener noreferrer">
                    Acceder al Sistema
                </a>
            </div>

            <!-- Tarjeta 9: SIAF Denuncias -->
            <div class="card">
                <div class="icon-container">
                    <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <path d="M6 2h12c1.1 0 2 .9 2 2v16c0 1.1-.9 2-2 2H6c-1.1 0-2-.9-2-2V4c0-1.1.9-2 2-2z" fill="none" stroke="currentColor" stroke-width="2"/>
                        <path d="M9 2v20" stroke="currentColor" stroke-width="2"/>
                        <rect x="11" y="7" width="6" height="2" rx="1" fill="currentColor"/>
                        <rect x="11" y="11" width="6" height="2" rx="1" fill="currentColor"/>
                        <rect x="11" y="15" width="4" height="2" rx="1" fill="currentColor"/>
                    </svg>
                </div>
                <h3>SIAF Denuncias</h3>
                <a href="https://www.gestiondefiscalias.gob.ec/siaf/loginSIAF.php" class="btn" target="_blank" rel="noopener noreferrer">
                    Acceder al Sistema
                </a>
            </div>

            <!-- Tarjeta 10: Consulta P.P.N.N -->
            <div class="card">
                <div class="icon-container">
                    <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <circle cx="10" cy="10" r="7" fill="none" stroke="currentColor" stroke-width="2"/>
                        <path d="M15 15l6 6" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"/>
                        <path d="M10 7v6M7 10h6" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
                    </svg>
                </div>
                <h3>Consulta P.P.N.N</h3>
                <a href="https://aplicaciones.ministeriodelinterior.gob.ec:1341/login" class="btn" target="_blank" rel="noopener noreferrer">
                    Acceder al Sistema
                </a>
            </div>
        </div>

        <footer>
            <p>© 2026 Policía Nacional del Ecuador - Jefatura de Investigación de Personas Desaparecidas | DINASED - DMG - ZONA 8</p>
        </footer>
    </div>
</body>
</html>
