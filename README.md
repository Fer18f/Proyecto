<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi Espacio Emocional - Bienestar y Salud Mental</title>
    <style>
        :root {
            --indigo-oscuro: #312e81;
            --indigo-medio: #4f46e5;
            --lavanda-claro: #818cf8;
            --lavanda-suave: #e0e7ff;
            --menta-calma: #0d9488;
            --fondo: #f8fafc;
            --texto: #1e293b;
            --blanco: #ffffff;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            background-color: var(--fondo);
            color: var(--texto);
            line-height: 1.6;
        }

        header {
            background-color: var(--indigo-oscuro);
            color: var(--blanco);
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 8px rgba(0,0,0,0.15);
        }

        nav {
            max-width: 1100px;
            margin: auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem;
            flex-wrap: wrap;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            color: var(--lavanda-suave);
        }

        .nav-links {
            list-style: none;
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
        }

        .nav-links a {
            color: var(--blanco);
            text-decoration: none;
            font-size: 0.9rem;
            padding: 0.4rem 0.7rem;
            border-radius: 5px;
            transition: background 0.3s;
        }

        .nav-links a:hover {
            background-color: var(--indigo-medio);
        }

        .hero {
            background: linear-gradient(135deg, var(--indigo-oscuro), var(--indigo-medio));
            color: var(--blanco);
            padding: 4rem 1.5rem;
            text-align: center;
        }

        .hero h1 {
            font-size: 2.8rem;
            margin-bottom: 0.5rem;
        }

        .hero .eslogan {
            font-size: 1.3rem;
            font-style: italic;
            color: var(--lavanda-suave);
            margin-bottom: 2rem;
        }

        .video-box {
            max-width: 650px;
            height: 280px;
            margin: 0 auto 2rem auto;
            background-color: rgba(0, 0, 0, 0.3);
            border: 2px dashed var(--lavanda-suave);
            border-radius: 12px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            cursor: pointer;
            transition: transform 0.3s;
        }

        .video-box:hover {
            transform: scale(1.02);
        }

        .play-btn {
            width: 65px;
            height: 65px;
            background-color: var(--lavanda-claro);
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 1.8rem;
            margin-bottom: 0.8rem;
            box-shadow: 0 4px 10px rgba(0,0,0,0.3);
        }

        .cta-btn {
            display: inline-block;
            background-color: var(--lavanda-suave);
            color: var(--indigo-oscuro);
            font-weight: bold;
            padding: 0.9rem 2rem;
            border-radius: 30px;
            text-decoration: none;
            font-size: 1.1rem;
            transition: background 0.3s, transform 0.2s;
        }

        .cta-btn:hover {
            background-color: var(--blanco);
            transform: translateY(-2px);
        }

        section {
            max-width: 1100px;
            margin: auto;
            padding: 3.5rem 1.5rem;
        }

        h2 {
            text-align: center;
            color: var(--indigo-oscuro);
            font-size: 2rem;
            margin-bottom: 0.5rem;
        }

        .subtitulo {
            text-align: center;
            color: #475569;
            margin-bottom: 2.5rem;
        }

        .grid-3 {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 1.5rem;
        }

        .card {
            background: var(--blanco);
            padding: 1.8rem;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
            border-top: 5px solid var(--lavanda-claro);
        }

        .card h3 {
            color: var(--indigo-medio);
            margin-bottom: 0.8rem;
            font-size: 1.3rem;
        }

        .calma-section {
            background-color: #ccfbf1;
            border-radius: 16px;
            padding: 2.5rem;
        }

        .calma-section h2 {
            color: var(--menta-calma);
        }

        .calma-card {
            border-top-color: var(--menta-calma);
        }

        .calma-card h3 {
            color: var(--menta-calma);
        }

        .reto-item {
            background: var(--blanco);
            padding: 1rem 1.5rem;
            margin-bottom: 1rem;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            box-shadow: 0 2px 6px rgba(0,0,0,0.06);
        }

        .reto-item label {
            display: flex;
            align-items: center;
            gap: 0.8rem;
            cursor: pointer;
            font-weight: 500;
        }

        .reto-item input[type="checkbox"] {
            width: 20px;
            height: 20px;
            accent-color: var(--indigo-medio);
        }

        .progreso-bar {
            background: #e2e8f0;
            border-radius: 20px;
            height: 22px;
            overflow: hidden;
            margin: 1.5rem 0;
        }

        .progreso-fill {
            background: var(--indigo-medio);
            height: 100%;
            width: 0%;
            text-align: center;
            color: var(--blanco);
            font-weight: bold;
            font-size: 0.85rem;
            transition: width 0.4s ease;
        }

        .mensaje-meta {
            display: none;
            background-color: var(--lavanda-suave);
            color: var(--indigo-oscuro);
            padding: 1rem;
            border-radius: 10px;
            text-align: center;
            font-weight: bold;
            margin-top: 1rem;
        }

        .usuarios-box {
            background-color: var(--lavanda-suave);
            padding: 2rem;
            border-radius: 12px;
            margin-top: 2rem;
        }

        footer {
            background-color: var(--indigo-oscuro);
            color: var(--blanco);
            text-align: center;
            padding: 2rem 1rem;
            margin-top: 3rem;
        }

        footer p {
            margin: 0.3rem 0;
            font-size: 0.95rem;
        }
    </style>
</head>
<body>

    <header>
        <nav>
            <div class="logo">🧠 Mi Espacio Emocional</div>
            <ul class="nav-links">
                <li><a href="#inicio">1. Inicio</a></li>
                <li><a href="#emociones">2. Emociones</a></li>
                <li><a href="#tres-p">3. Las 3P</a></li>
                <li><a href="#calma">4. Calma</a></li>
                <li><a href="#habitos">5. Hábitos</a></li>
                <li><a href="#retos">6. Retos</a></li>
            </ul>
        </nav>
    </header>

    <div id="inicio" class="hero">
        <h1>Mi Espacio Emocional</h1>
        <p class="eslogan">"Sentir es humano, cuidarte es tu poder"</p>
        <p style="max-width: 700px; margin: 0 auto 2rem auto;">
            Un sitio educativo para aprender a reconocer lo que sientes, gestionar el estrés escolar o familiar y construir hábitos saludables para tu bienestar mental.
        </p>

        <div class="video-box" onclick="alert('Ejercicio rápido de pausa: Inhala profundo durante 4 segundos, sostén el aire 4 segundos y exhala lentamente en 6 segundos.')">
            <div class="play-btn">▶</div>
            <p><strong>Cápsula de Bienestar y Respiración Guiada</strong></p>
            <small>Haz clic para iniciar una pausa consciente</small>
        </div>

        <a href="#emociones" class="cta-btn">Explorar mi bienestar emocional</a>
    </div>

    <section id="emociones">
        <h2>2. Identificación de Emociones</h2>
        <p class="subtitulo">No existen emociones "malas"; todas nos dan información importante sobre lo que necesitamos.</p>
        
        <div class="grid-3">
            <div class="card">
                <h3>😊 Alegría y Calma</h3>
                <p>Nos indican seguridad, conexión y bienestar en nuestro entorno.</p>
                <ul style="margin-left: 1.2rem; margin-top: 0.5rem;">
                    <li>Motivación para aprender y compartir</li>
                    <li>Sensación de gratitud y tranquilidad</li>
                    <li>Fortalecimiento de la autoestima</li>
                </ul>
            </div>

            <div class="card">
                <h3>😢 Tristeza y Desánimo</h3>
                <p>Aparecen ante pérdidas, decepciones o cansancio emocional.</p>
                <ul style="margin-left: 1.2rem; margin-top: 0.5rem;">
                    <li>Nos invitan a pedir apoyo o consuelo</li>
                    <li>Señalan la necesidad de descansar</li>
                    <li>Ayudan a procesar cambios difíciles</li>
                </ul>
            </div>

            <div class="card">
                <h3>😠 Enojo y Ansiedad</h3>
                <p>Surgen cuando percibimos injusticia, presión o incertidumbre.</p>
                <ul style="margin-left: 1.2rem; margin-top: 0.5rem;">
                    <li>Nos alertan para poner límites sanos</li>
                    <li>Requieren canalizarse sin dañar a otros</li>
                    <li>Se regulan con pausas y respiración</li>
                </ul>
            </div>
        </div>
    </section>

    <section id="tres-p">
        <h2>3. Las Tres P del Equilibrio (3P)</h2>
        <p class="subtitulo">Pasos prácticos para actuar cuando una emoción intensa te abruma.</p>

        <div class="grid-3">
            <div class="card">
                <h3>⏸️ Pausar</h3>
                <p>Detente antes de reaccionar impulsivamente. Date unos segundos para respirar, tomar distancia de la situación y evitar decir o hacer algo de lo que te arrepientas.</p>
            </div>

            <div class="card">
                <h3>💭 Pensar</h3>
                <p>Nombra exactamente lo que sientes (¿es enojo, miedo, frustración?) y pregúntate qué lo provocó y cuál es la mejor forma de resolverlo.</p>
            </div>

            <div class="card">
                <h3>🗣️ Platicar</h3>
                <p>Expresa tus emociones de manera asertiva con alguien de confianza: un amigo, familiar, docente o profesional que pueda escucharte sin juzgar.</p>
            </div>
        </div>
    </section>

    <section id="calma">
        <div class="calma-section">
            <h2>4. Técnicas de Calma y Regulación</h2>
            <p class="subtitulo">Herramientas sencillas para reducir el estrés y la ansiedad en cualquier lugar.</p>

            <div class="grid-3">
                <div class="card calma-card">
                    <h3>🌬️ Respiración 4-4-6</h3>
                    <p>Inhala por la nariz en 4 segundos, mantén el aire 4 segundos y suéltalo despacio por la boca en 6 segundos para calmar tu ritmo cardíaco.</p>
                </div>

                <div class="card calma-card">
                    <h3>👀 Técnica 5-4-3-2-1</h3>
                    <p>Conecta con el presente nombrando 5 cosas que ves, 4 que puedes tocar, 3 que escuchas, 2 que hueles y 1 que puedes saborear.</p>
                </div>

                <div class="card calma-card">
                    <h3>📓 Escritura Terapéutica</h3>
                    <p>Escribe en una libreta todo lo que te preocupa sin filtros; sacar los pensamientos de tu mente ayuda a ordenarlos y aliviar la carga.</p>
                </div>
            </div>
        </div>
    </section>

    <section id="habitos">
        <h2>5. Hábitos Saludables y Empatía</h2>
        <p class="subtitulo">Acciones cotidianas para fortalecer nuestra salud mental en la escuela y el hogar.</p>

        <div class="grid-3">
            <div class="card">
                <h3>🏫 En la Escuela</h3>
                <p>Practica la empatía escuchando a tus compañeros, evita las burlas o el chantaje emocional y organiza tus tiempos de estudio para evitar el estrés.</p>
            </div>

            <div class="card">
                <h3>🏠 En el Hogar</h3>
                <p>Establece horarios adecuados de sueño, desconéctate de pantallas antes de dormir y dedica tiempo de calidad para convivir con tu familia.</p>
            </div>

            <div class="card">
                <h3>🏃 Autocuidado Físico</h3>
                <p>Realiza actividad física regular, mantente hidratado y sal a caminar al aire libre para liberar endorfinas y mejorar tu estado de ánimo.</p>
            </div>
        </div>

        <div class="usuarios-box">
            <h3 style="color: var(--indigo-oscuro); margin-bottom: 1rem;">👥 ¿Quiénes participan en Mi Espacio Emocional?</h3>
            <p><strong>• Estudiantes:</strong> Aprenden a reconocer sus sentimientos, manejar el estrés y practicar la empatía diaria.</p>
            <p><strong>• Docentes:</strong> Cuentan con una guía visual para fomentar un ambiente escolar seguro y respetuoso.</p>
            <p><strong>• Familias:</strong> Fortalecen la comunicación afectiva y el apoyo mutuo dentro de casa.</p>
        </div>
    </section>

    <section id="retos">
        <h2>6. Retos de Bienestar Emocional</h2>
        <p class="subtitulo">Marca las acciones de autocuidado que cumplas esta semana para elevar tu bienestar:</p>

        <div class="progreso-bar">
            <div id="barra" class="progreso-fill">0%</div>
        </div>

        <div class="reto-item">
            <label><input type="checkbox" class="reto-check" onchange="actualizarProgreso()"> Practicar 3 minutos de respiración profunda antes de dormir o estudiar.</label>
            <span>+25%</span>
        </div>

        <div class="reto-item">
            <label><input type="checkbox" class="reto-check" onchange="actualizarProgreso()"> Escribir en mi libreta 3 cosas por las que me siento agradecido hoy.</label>
            <span>+25%</span>
        </div>

        <div class="reto-item">
            <label><input type="checkbox" class="reto-check" onchange="actualizarProgreso()"> Escuchar con empatía a un amigo o familiar sin interrumpir ni juzgar.</label>
            <span>+25%</span>
        </div>

        <div class="reto-item">
            <label><input type="checkbox" class="reto-check" onchange="actualizarProgreso()"> Desconectarme del celular al menos 30 minutos antes de acostarme.</label>
            <span>+25%</span>
        </div>

        <div id="mensajeMeta" class="mensaje-meta">
            🎉 ¡Felicidades! Has completado el 100% de tus retos de bienestar emocional de esta semana.
        </div>
    </section>

    <footer>
        <p><strong>Proyecto Integrador: Mi comunidad en la web</strong></p>
        <p>Integrante: Valeria Ivana Osorio Dominguez</p>
        <p style="font-size: 0.85rem; color: var(--lavanda-suave); margin-top: 0.5rem;">Mi Espacio Emocional © 2026 - Cuidar tu mente también es prioridad</p>
    </footer>

    <script>
        function actualizarProgreso() {
            const checkboxes = document.querySelectorAll('.reto-check');
            let marcados = 0;
            checkboxes.forEach(cb => {
                if (cb.checked) marcados++;
            });
            const porcentaje = (marcados / checkboxes.length) * 100;
            const barra = document.getElementById('barra');
            const mensaje = document.getElementById('mensajeMeta');

            barra.style.width = porcentaje + '%';
            barra.textContent = porcentaje + '%';

            if (porcentaje === 100) {
                mensaje.style.display = 'block';
            } else {
                mensaje.style.display = 'none';
            }
        }
    </script>

</body>
</html>
