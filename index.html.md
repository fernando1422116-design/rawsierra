<!DOCTYPE html>  
<html lang="es">  
<head>  
    <meta charset="UTF-8"/>  
    <meta name="viewport" content="width=device-width, initial-scale=1.0"/>  
    <title>Raw Sierra | Estudio de Fotografía & Cinematografía Profesional</title>  
      
    <!-- Fuentes premium y biblioteca de iconos -->  
    <link rel="preconnect" href="https://fonts.googleapis.com">  
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>  
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Syne:wght@700;800&family=Cinzel:wght@500;600;700&display=swap" rel="stylesheet">  
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css"/>  
  
    <style>  
        /* --- VARIABLES DE DISEÑO PREMIUM (Dorado sobre Grafito) --- */  
        :root {  
            --bg-primary: #0a0a0a;  
            --bg-secondary: #111111;  
            --bg-card: #161616;  
            --accent-gold-light: #f3d18c;  
            --accent-gold: #d4af37; /* Dorado metálico */  
            --accent-gold-dark: #aa841c;  
            --text-main: #ffffff;  
            --text-muted: #aaaaaa;  
            --border-color: #262626;  
            --gold-gradient: linear-gradient(135deg, #f3d18c 0%, #d4af37 50%, #aa841c 100%);  
            --transition-smooth: all 0.5s cubic-bezier(0.16, 1, 0.3, 1);  
        }  
  
        /* --- CONFIGURACIÓN BASE --- */  
        * {  
            margin: 0;  
            padding: 0;  
            box-sizing: border-box;  
            scroll-behavior: smooth;  
        }  
  
        body {  
            background-color: var(--bg-primary);  
            color: var(--text-main);  
            font-family: 'Inter', sans-serif;  
            line-height: 1.6;  
            overflow-x: hidden;  
            transition: padding-top 0.4s ease;  
        }  
  
        a {  
            color: inherit;  
            text-decoration: none;  
            transition: var(--transition-smooth);  
        }  
  
        .container {  
            max-width: 1200px;  
            margin: 0 auto;  
            padding: 0 24px;  
        }  
  
        /* --- TEXTO CON GRADIENTE DORADO --- */  
        .gold-text {  
            background: var(--gold-gradient);  
            -webkit-background-clip: text;  
            -webkit-text-fill-color: transparent;  
            display: inline-block;  
        }  
  
        /* --- LOGO EN SVG DE ALTA PRECISIÓN --- */  
        .logo-svg {  
            display: inline-block;  
            vertical-align: middle;  
            transition: var(--transition-smooth);  
        }  
          
        .logo-svg:hover {  
            transform: scale(1.03);  
            filter: drop-shadow(0 0 8px rgba(212, 175, 55, 0.4));  
        }  
  
        /* --- ENCABEZADO DE NAVEGACIÓN --- */  
        header {  
            position: fixed;  
            top: 0;  
            left: 0;  
            width: 100%;  
            background-color: rgba(10, 10, 10, 0.9);  
            backdrop-filter: blur(15px);  
            -webkit-backdrop-filter: blur(15px);  
            border-bottom: 1px solid var(--border-color);  
            z-index: 1000;  
            padding: 15px 0;  
            transition: var(--transition-smooth);  
        }  
  
        header.scrolled {  
            padding: 10px 0;  
            background-color: rgba(5, 5, 5, 0.98);  
            border-bottom-color: rgba(212, 175, 55, 0.2);  
        }  
  
        .nav-container {  
            display: flex;  
            justify-content: space-between;  
            align-items: center;  
        }  
  
        .logo-container {  
            display: flex;  
            align-items: center;  
            gap: 10px;  
        }  
  
        nav ul {  
            display: flex;  
            list-style: none;  
            gap: 30px;  
            align-items: center;  
        }  
  
        nav ul li a {  
            font-weight: 500;  
            font-size: 0.9rem;  
            letter-spacing: 1px;  
            text-transform: uppercase;  
            opacity: 0.8;  
        }  
  
        nav ul li a:hover, nav ul li a.active {  
            opacity: 1;  
            color: var(--accent-gold);  
        }  
  
        .nav-socials {  
            display: flex;  
            gap: 15px;  
            font-size: 1.1rem;  
            border-left: 1px solid var(--border-color);  
            padding-left: 20px;  
        }  
  
        .nav-socials a:hover {  
            color: var(--accent-gold);  
            transform: translateY(-2px);  
        }  
  
        /* Menú Hamburguesa para Móvil */  
        .menu-toggle {  
            display: none;  
            background: none;  
            border: none;  
            color: var(--text-main);  
            font-size: 1.5rem;  
            cursor: pointer;  
        }  
  
        /* --- HERO (PANTALLA DE INICIO) --- */  
        .hero {  
            min-height: 100vh;  
            display: flex;  
            flex-direction: column;  
            justify-content: center;  
            align-items: center;  
            text-align: center;  
            position: relative;  
            background: radial-gradient(circle at center, rgba(17, 17, 17, 0.25) 0%, rgba(10, 10, 10, 1) 95%),   
                        url('https://images.unsplash.com/photo-1542038784456-1ea8e935640e?q=80&w=1600') no-repeat center center/cover;  
            padding: 120px 24px 60px 24px;  
            transition: background 0.8s ease-in-out;  
        }  
  
        /* Elemento decorativo del logo en grande en el Hero */  
        .hero-logo-wrapper {  
            margin-bottom: 30px;  
            filter: drop-shadow(0 10px 25px rgba(0,0,0,0.8));  
            animation: fadeInLogo 1.5s ease-out;  
        }  
  
        .hero h1 {  
            font-family: 'Cinzel', serif;  
            font-size: clamp(2.2rem, 5vw, 4rem);  
            line-height: 1.2;  
            letter-spacing: 2px;  
            margin-bottom: 15px;  
            font-weight: 600;  
            text-transform: uppercase;  
        }  
  
        .hero p {  
            font-size: clamp(1rem, 2vw, 1.25rem);  
            color: var(--text-muted);  
            margin-bottom: 40px;  
            max-width: 700px;  
            font-weight: 300;  
            letter-spacing: 0.5px;  
        }  
  
        /* --- BOTONES PREMIUM --- */  
        .btn {  
            background: var(--gold-gradient);  
            color: #000000;  
            padding: 14px 35px;  
            font-weight: 600;  
            font-size: 0.85rem;  
            text-transform: uppercase;  
            letter-spacing: 1.5px;  
            border-radius: 4px;  
            display: inline-flex;  
            align-items: center;  
            justify-content: center;  
            gap: 10px;  
            box-shadow: 0 4px 20px rgba(212, 175, 55, 0.25);  
            border: none;  
            cursor: pointer;  
            transition: var(--transition-smooth);  
        }  
  
        .btn:hover {  
            background: linear-gradient(135deg, #ffffff 0%, #f3d18c 100%);  
            color: #000000;  
            transform: translateY(-3px);  
            box-shadow: 0 8px 30px rgba(212, 175, 55, 0.45);  
        }  
  
        .btn:disabled {  
            background: #444;  
            color: #888;  
            cursor: not-allowed;  
            box-shadow: none;  
            transform: none !important;  
        }  
  
        .btn-outline {  
            background-color: transparent;  
            color: var(--text-main);  
            border: 1px solid var(--accent-gold);  
            box-shadow: none;  
        }  
  
        .btn-outline:hover {  
            background: var(--gold-gradient);  
            color: #000;  
            border-color: transparent;  
            box-shadow: 0 8px 25px rgba(212, 175, 55, 0.25);  
        }  
  
        /* --- SECCIÓN SEPARADORA / TÍTULOS --- */  
        section {  
            padding: 100px 0;  
            border-bottom: 1px solid var(--border-color);  
        }  
  
        .section-header {  
            text-align: center;  
            margin-bottom: 60px;  
        }  
  
        .section-tag {  
            background: var(--gold-gradient);  
            -webkit-background-clip: text;  
            -webkit-text-fill-color: transparent;  
            text-transform: uppercase;  
            letter-spacing: 3px;  
            font-size: 0.8rem;  
            font-weight: 700;  
            margin-bottom: 10px;  
            display: inline-block;  
        }  
  
        .section-title {  
            font-family: 'Cinzel', serif;  
            font-size: clamp(1.8rem, 3.5vw, 2.6rem);  
            font-weight: 500;  
            letter-spacing: 1px;  
            text-transform: uppercase;  
            margin-top: 5px;  
        }  
  
        /* --- SERVICIOS --- */  
        .services {  
            background-color: var(--bg-secondary);  
        }  
  
        .services-grid {  
            display: grid;  
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));  
            gap: 30px;  
        }  
  
        .service-card {  
            background-color: var(--bg-card);  
            padding: 45px 30px;  
            border-radius: 8px;  
            border: 1px solid var(--border-color);  
            transition: var(--transition-smooth);  
            position: relative;  
            overflow: hidden;  
        }  
  
        .service-card::before {  
            content: '';  
            position: absolute;  
            top: 0;  
            left: 0;  
            width: 100%;  
            height: 3px;  
            background: var(--gold-gradient);  
            transform: scaleX(0);  
            transform-origin: left;  
            transition: var(--transition-smooth);  
        }  
  
        .service-card:hover {  
            transform: translateY(-8px);  
            border-color: rgba(212, 175, 55, 0.3);  
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);  
        }  
  
        .service-card:hover::before {  
            transform: scaleX(1);  
        }  
  
        .service-icon {  
            font-size: 2.2rem;  
            margin-bottom: 25px;  
            background: var(--gold-gradient);  
            -webkit-background-clip: text;  
            -webkit-text-fill-color: transparent;  
            display: inline-block;  
        }  
  
        .service-card h3 {  
            font-family: 'Cinzel', serif;  
            font-size: 1.25rem;  
            margin-bottom: 15px;  
            letter-spacing: 1px;  
            text-transform: uppercase;  
        }  
  
        .service-card p {  
            color: var(--text-muted);  
            font-size: 0.95rem;  
            font-weight: 300;  
        }  
  
        /* --- SECCIÓN PORTAFOLIO MULTIMEDIA INTERACTIVO --- */  
        .portfolio-section {  
            background-color: var(--bg-primary);  
        }  
  
        /* Filtros interactivos */  
        .filter-container {  
            display: flex;  
            justify-content: center;  
            gap: 12px;  
            margin-bottom: 45px;  
            flex-wrap: wrap;  
        }  
  
        .filter-btn {  
            background-color: transparent;  
            border: 1px solid var(--border-color);  
            color: var(--text-muted);  
            padding: 10px 24px;  
            border-radius: 4px;  
            cursor: pointer;  
            font-weight: 500;  
            font-size: 0.8rem;  
            text-transform: uppercase;  
            letter-spacing: 1px;  
            transition: var(--transition-smooth);  
        }  
  
        .filter-btn:hover, .filter-btn.active {  
            border-color: var(--accent-gold);  
            color: #000;  
            background: var(--gold-gradient);  
            font-weight: 600;  
        }  
  
        /* Cuadrícula Mixta (Fotos y Videos) */  
        .portfolio-grid {  
            display: grid;  
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));  
            gap: 30px;  
        }  
  
        .portfolio-item {  
            background-color: var(--bg-secondary);  
            border-radius: 8px;  
            overflow: hidden;  
            border: 1px solid var(--border-color);  
            cursor: pointer;  
            position: relative;  
            transition: var(--transition-smooth);  
            display: flex;  
            flex-direction: column;  
        }  
  
        .portfolio-item:hover {  
            transform: translateY(-8px);  
            border-color: rgba(212, 175, 55, 0.4);  
            box-shadow: 0 12px 30px rgba(0,0,0,0.6);  
        }  
  
        .item-thumbnail {  
            position: relative;  
            width: 100%;  
            aspect-ratio: 16/9;  
            overflow: hidden;  
            background-color: #000;  
        }  
  
        .item-thumbnail img {  
            width: 100%;  
            height: 100%;  
            object-fit: cover;  
            transition: var(--transition-smooth);  
        }  
  
        /* Superposición en Hover */  
        .item-overlay {  
            position: absolute;  
            top: 0;  
            left: 0;  
            width: 100%;  
            height: 100%;  
            background: rgba(0, 0, 0, 0.5);  
            display: flex;  
            align-items: center;  
            justify-content: center;  
            opacity: 0;  
            transition: var(--transition-smooth);  
        }  
  
        .play-indicator, .zoom-indicator {  
            background: var(--gold-gradient);  
            color: #000000;  
            width: 60px;  
            height: 60px;  
            border-radius: 50%;  
            display: flex;  
            align-items: center;  
            justify-content: center;  
            font-size: 1.3rem;  
            box-shadow: 0 0 20px rgba(212, 175, 55, 0.4);  
            transform: scale(0.8);  
            transition: var(--transition-smooth);  
        }  
  
        .portfolio-item:hover .item-thumbnail img {  
            transform: scale(1.05);  
        }  
  
        .portfolio-item:hover .item-overlay {  
            opacity: 1;  
        }  
  
        .portfolio-item:hover .play-indicator,  
        .portfolio-item:hover .zoom-indicator {  
            transform: scale(1);  
        }  
  
        /* Información del Elemento */  
        .item-info {  
            padding: 24px;  
            background-color: var(--bg-card);  
            flex-grow: 1;  
            display: flex;  
            flex-direction: column;  
        }  
  
        .item-tag {  
            font-size: 0.75rem;  
            color: var(--accent-gold);  
            text-transform: uppercase;  
            font-weight: 600;  
            letter-spacing: 1.5px;  
            margin-bottom: 8px;  
        }  
  
        .item-title {  
            font-family: 'Cinzel', serif;  
            font-size: 1.15rem;  
            font-weight: 600;  
            margin-bottom: 8px;  
            line-height: 1.3;  
        }  
  
        .item-desc {  
            font-size: 0.9rem;  
            color: var(--text-muted);  
            font-weight: 300;  
        }  
  
        /* --- SECCIÓN PAQUETES Y TARIFAS --- */  
        .packages-section {  
            background-color: var(--bg-secondary);  
        }  
  
        .packages-grid {  
            display: grid;  
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));  
            gap: 30px;  
        }  
  
        .package-card {  
            background-color: var(--bg-card);  
            border: 1px solid var(--border-color);  
            border-radius: 8px;  
            padding: 40px 30px;  
            display: flex;  
            flex-direction: column;  
            position: relative;  
            transition: var(--transition-smooth);  
            overflow: hidden;  
        }  
  
        .package-card:hover {  
            transform: translateY(-8px);  
            border-color: rgba(212, 175, 55, 0.4);  
            box-shadow: 0 10px 30px rgba(0,0,0,0.6);  
        }  
  
        .package-card.featured {  
            border-color: var(--accent-gold);  
            box-shadow: 0 5px 20px rgba(212, 175, 55, 0.1);  
        }  
  
        .package-badge {  
            position: absolute;  
            top: 20px;  
            right: 20px;  
            background: var(--gold-gradient);  
            color: #000;  
            font-size: 0.7rem;  
            font-weight: 700;  
            text-transform: uppercase;  
            padding: 4px 12px;  
            border-radius: 4px;  
            letter-spacing: 1px;  
        }  
  
        .package-title {  
            font-family: 'Cinzel', serif;  
            font-size: 1.5rem;  
            margin-bottom: 10px;  
            text-transform: uppercase;  
            letter-spacing: 1px;  
        }  
  
        .package-price {  
            font-size: 2.2rem;  
            font-weight: 700;  
            color: var(--accent-gold);  
            margin-bottom: 20px;  
            font-family: 'Inter', sans-serif;  
        }  
  
        .package-desc {  
            color: var(--text-muted);  
            font-size: 0.9rem;  
            margin-bottom: 25px;  
            font-weight: 300;  
        }  
  
        .package-features {  
            list-style: none;  
            margin-bottom: 35px;  
            flex-grow: 1;  
        }  
  
        .package-features li {  
            font-size: 0.9rem;  
            color: var(--text-main);  
            margin-bottom: 12px;  
            display: flex;  
            align-items: center;  
            gap: 10px;  
            font-weight: 300;  
        }  
  
        .package-features li i {  
            color: var(--accent-gold);  
            font-size: 0.85rem;  
        }  
  
        /* --- SECCIÓN INTEGRACIÓN GEMINI: PLANIFICADOR DE CONCEPTOS --- */  
        .ai-planner-section {  
            background-color: var(--bg-primary);  
            position: relative;  
        }  
  
        .ai-planner-card {  
            background-color: var(--bg-card);  
            border: 1px solid var(--border-color);  
            border-radius: 12px;  
            padding: 50px 40px;  
            box-shadow: 0 20px 40px rgba(0,0,0,0.4);  
            position: relative;  
            overflow: hidden;  
        }  
  
        .ai-planner-card::after {  
            content: '';  
            position: absolute;  
            top: -50%;  
            left: -50%;  
            width: 200%;  
            height: 200%;  
            background: radial-gradient(circle, rgba(212, 175, 55, 0.05) 0%, rgba(0,0,0,0) 70%);  
            pointer-events: none;  
        }  
  
        .planner-form-grid {  
            display: grid;  
            grid-template-columns: 1fr 1fr;  
            gap: 30px;  
            margin-bottom: 30px;  
        }  
  
        @media (max-width: 768px) {  
            .planner-form-grid {  
                grid-template-columns: 1fr;  
            }  
        }  
  
        .ai-output-box {  
            background-color: rgba(10, 10, 10, 0.85);  
            border: 1px solid rgba(212, 175, 55, 0.2);  
            border-radius: 8px;  
            padding: 30px;  
            margin-top: 40px;  
            display: none;  
            text-align: left;  
            position: relative;  
            backdrop-filter: blur(10px);  
            -webkit-backdrop-filter: blur(10px);  
        }  
  
        .ai-output-box.active {  
            display: block;  
            animation: fadeInLogo 0.8s ease-out;  
        }  
  
        .ai-output-title {  
            font-family: 'Cinzel', serif;  
            font-size: 1.4rem;  
            color: var(--accent-gold-light);  
            margin-bottom: 20px;  
            border-bottom: 1px solid var(--border-color);  
            padding-bottom: 10px;  
            letter-spacing: 1px;  
            text-transform: uppercase;  
        }  
  
        .ai-output-content {  
            font-size: 0.95rem;  
            color: var(--text-main);  
            line-height: 1.8;  
            font-weight: 300;  
            max-height: 500px;  
            overflow-y: auto;  
            padding-right: 15px;  
        }  
  
        .ai-output-content h3 {  
            font-family: 'Cinzel', serif;  
            color: var(--accent-gold);  
            font-size: 1.15rem;  
            margin-top: 25px;  
            margin-bottom: 10px;  
            text-transform: uppercase;  
            letter-spacing: 0.5px;  
        }  
  
        .ai-output-content h3:first-child {  
            margin-top: 0;  
        }  
  
        .ai-output-content p {  
            margin-bottom: 15px;  
            color: var(--text-muted);  
        }  
  
        .ai-output-content ul {  
            margin-bottom: 15px;  
            list-style-type: none;  
            padding-left: 5px;  
        }  
  
        .ai-output-content ul li {  
            position: relative;  
            padding-left: 20px;  
            margin-bottom: 8px;  
            color: var(--text-muted);  
        }  
  
        .ai-output-content ul li::before {  
            content: '✦';  
            position: absolute;  
            left: 0;  
            color: var(--accent-gold);  
        }  
  
        .ai-output-content strong {  
            color: #ffffff;  
            font-weight: 600;  
        }  
  
        /* Custom Scrollbar for Output Box */  
        .ai-output-content::-webkit-scrollbar {  
            width: 6px;  
        }  
        .ai-output-content::-webkit-scrollbar-track {  
            background: rgba(0,0,0,0.1);  
        }  
        .ai-output-content::-webkit-scrollbar-thumb {  
            background: var(--accent-gold-dark);  
            border-radius: 10px;  
        }  
  
        .ai-loader {  
            display: none;  
            align-items: center;  
            justify-content: center;  
            flex-direction: column;  
            gap: 15px;  
            margin-top: 30px;  
        }  
  
        .ai-loader-spinner {  
            width: 40px;  
            height: 40px;  
            border: 3px solid rgba(212, 175, 55, 0.1);  
            border-radius: 50%;  
            border-top-color: var(--accent-gold);  
            animation: spin 1s ease-in-out infinite;  
        }  
  
        @keyframes spin {  
            to { transform: rotate(360deg); }  
        }  
  
        /* --- BOTONES E HISTORIAL DEL ADMIN --- */  
        .admin-flex-label {  
            display: flex;  
            justify-content: space-between;  
            align-items: center;  
            margin-bottom: 8px;  
        }  
  
        .ai-assist-btn {  
            background: none;  
            border: none;  
            color: var(--accent-gold);  
            font-size: 0.75rem;  
            cursor: pointer;  
            text-transform: uppercase;  
            letter-spacing: 0.5px;  
            font-weight: 600;  
            display: inline-flex;  
            align-items: center;  
            gap: 5px;  
            transition: var(--transition-smooth);  
        }  
  
        .ai-assist-btn:hover {  
            color: #ffffff;  
            text-shadow: 0 0 5px rgba(212, 175, 55, 0.5);  
        }  
  
        /* --- CONFIGURACIÓN ARCHIVOS LOCALES --- */  
        .file-upload-wrapper {  
            display: flex;  
            gap: 10px;  
            margin-top: 8px;  
        }  
  
        .file-input-hidden {  
            display: none;  
        }  
  
        .btn-file-trigger {  
            background: rgba(212, 175, 55, 0.1);  
            color: var(--accent-gold-light);  
            border: 1px dashed var(--accent-gold);  
            padding: 10px 16px;  
            font-size: 0.8rem;  
            font-weight: 500;  
            text-transform: uppercase;  
            border-radius: 4px;  
            cursor: pointer;  
            display: inline-flex;  
            align-items: center;  
            gap: 8px;  
            transition: var(--transition-smooth);  
        }  
  
        .btn-file-trigger:hover {  
            background: var(--gold-gradient);  
            color: #000;  
            border-style: solid;  
        }  
  
        /* --- TABS EN MODAL DE CONFIGURACIÓN DE REDES/GENERAL --- */  
        .settings-tabs {  
            display: flex;  
            border-bottom: 1px solid var(--border-color);  
            margin-bottom: 25px;  
            gap: 5px;  
        }  
  
        .settings-tab-btn {  
            background: none;  
            border: none;  
            color: var(--text-muted);  
            padding: 10px 15px;  
            font-size: 0.8rem;  
            text-transform: uppercase;  
            letter-spacing: 1px;  
            font-weight: 600;  
            cursor: pointer;  
            border-bottom: 2px solid transparent;  
            transition: var(--transition-smooth);  
        }  
  
        .settings-tab-btn.active {  
            color: var(--accent-gold);  
            border-bottom-color: var(--accent-gold);  
        }  
  
        .settings-tab-content {  
            display: none;  
        }  
  
        .settings-tab-content.active {  
            display: block;  
            animation: fadeInLogo 0.3s ease-out;  
        }  
  
        /* --- BOTÓN FLOTANTE DE WHATSAPP --- */  
        .whatsapp-float {  
            position: fixed;  
            bottom: 30px;  
            right: 30px;  
            background-color: #25d366;  
            color: #fff;  
            width: 60px;  
            height: 60px;  
            border-radius: 50%;  
            display: flex;  
            align-items: center;  
            justify-content: center;  
            font-size: 1.8rem;  
            box-shadow: 0 4px 20px rgba(37, 211, 102, 0.4);  
            z-index: 999;  
            transition: var(--transition-smooth);  
        }  
        .whatsapp-float:hover {  
            transform: translateY(-5px) scale(1.05);  
            box-shadow: 0 8px 30px rgba(37, 211, 102, 0.6);  
            background-color: #20ba5a;  
        }  
  
        /* --- NOTIFICACIONES TOAST --- */  
        .toast-notification {  
            position: fixed;  
            bottom: 30px;  
            left: 30px;  
            background-color: var(--bg-card);  
            border: 1px solid var(--accent-gold);  
            color: var(--text-main);  
            padding: 16px 24px;  
            border-radius: 8px;  
            display: flex;  
            align-items: center;  
            gap: 12px;  
            box-shadow: 0 10px 30px rgba(0,0,0,0.8);  
            z-index: 3000;  
            transform: translateY(150%);  
            transition: var(--transition-smooth);  
        }  
        .toast-notification.active {  
            transform: translateY(0);  
        }  
  
        /* --- MODALES DE CONFIRMACIÓN Y DIÁLOGOS --- */  
        .confirm-modal {  
            position: fixed;  
            top: 0;  
            left: 0;  
            width: 100%;  
            height: 100%;  
            background: rgba(0,0,0,0.9);  
            backdrop-filter: blur(10px);  
            -webkit-backdrop-filter: blur(10px);  
            display: none;  
            align-items: center;  
            justify-content: center;  
            z-index: 2500;  
            padding: 24px;  
        }  
        .confirm-modal.active {  
            display: flex;  
            animation: fadeInLogo 0.3s ease-out;  
        }  
        .confirm-content {  
            background-color: var(--bg-card);  
            border: 1px solid var(--border-color);  
            border-radius: 12px;  
            padding: 35px;  
            width: 100%;  
            max-width: 450px;  
            text-align: center;  
            box-shadow: 0 20px 40px rgba(0,0,0,0.8);  
        }  
        .confirm-title {  
            font-family: 'Cinzel', serif;  
            font-size: 1.3rem;  
            color: var(--accent-gold);  
            margin-bottom: 15px;  
        }  
        .confirm-text {  
            color: var(--text-muted);  
            font-size: 0.95rem;  
            margin-bottom: 25px;  
        }  
        .confirm-btns {  
            display: flex;  
            gap: 15px;  
            justify-content: center;  
        }  
  
        /* --- MEDIA LIGHTBOX MODAL --- */  
        .media-modal {  
            position: fixed;  
            top: 0;  
            left: 0;  
            width: 100%;  
            height: 100%;  
            background: rgba(5, 5, 5, 0.98);  
            backdrop-filter: blur(20px);  
            -webkit-backdrop-filter: blur(20px);  
            display: none;  
            align-items: center;  
            justify-content: center;  
            z-index: 2000;  
            padding: 24px;  
        }  
        .media-modal.active {  
            display: flex;  
            animation: fadeInLogo 0.4s ease-out;  
        }  
        .modal-content {  
            position: relative;  
            width: 100%;  
            max-width: 960px;  
            height: auto;  
            max-height: 90vh;  
            background-color: var(--bg-card);  
            border: 1px solid var(--border-color);  
            border-radius: 12px;  
            padding: 40px;  
            display: flex;  
            flex-direction: column;  
            align-items: center;  
            justify-content: center;  
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.8);  
        }  
        .modal-content.form-modal-content {  
            max-width: 600px;  
            display: block;  
            max-height: 95vh;  
            overflow-y: auto;  
            padding: 40px 30px;  
        }  
        .modal-close {  
            position: absolute;  
            top: 15px;  
            right: 15px;  
            background: none;  
            border: none;  
            color: var(--text-muted);  
            font-size: 0.9rem;  
            cursor: pointer;  
            text-transform: uppercase;  
            letter-spacing: 1px;  
            display: inline-flex;  
            align-items: center;  
            gap: 8px;  
            transition: var(--transition-smooth);  
            z-index: 2001;  
        }  
        .modal-close:hover {  
            color: var(--accent-gold);  
        }  
        #modal-body iframe {  
            width: 100%;  
            aspect-ratio: 16/9;  
            border-radius: 8px;  
            border: 1px solid var(--border-color);  
            max-height: 70vh;  
        }  
        #modal-body img, #modal-body video {  
            max-width: 100%;  
            max-height: 70vh;  
            border-radius: 8px;  
            object-fit: contain;  
        }  
  
        /* --- FORMULARIOS PREMIUM DEL ADMINISTRADOR --- */  
        .admin-form-group {  
            margin-bottom: 20px;  
            text-align: left;  
        }  
        .admin-form-group label {  
            display: block;  
            font-size: 0.8rem;  
            text-transform: uppercase;  
            letter-spacing: 1px;  
            color: var(--accent-gold-light);  
            margin-bottom: 8px;  
            font-weight: 600;  
        }  
        .admin-form-input, .admin-form-select {  
            width: 100%;  
            background-color: var(--bg-primary);  
            border: 1px solid var(--border-color);  
            color: var(--text-main);  
            padding: 12px 16px;  
            border-radius: 4px;  
            font-family: 'Inter', sans-serif;  
            font-size: 0.9rem;  
            transition: var(--transition-smooth);  
        }  
        .admin-form-input:focus, .admin-form-select:focus {  
            outline: none;  
            border-color: var(--accent-gold);  
            box-shadow: 0 0 8px rgba(212, 175, 55, 0.25);  
        }  
        .presets-title {  
            font-size: 0.8rem;  
            text-transform: uppercase;  
            letter-spacing: 1px;  
            color: var(--text-muted);  
            margin: 20px 0 10px 0;  
            font-weight: 600;  
        }  
        .presets-grid {  
            display: grid;  
            grid-template-columns: repeat(2, 1fr);  
            gap: 10px;  
            margin-bottom: 25px;  
        }  
        @media (max-width: 480px) {  
            .presets-grid {  
                grid-template-columns: 1fr;  
            }  
        }  
        .preset-btn {  
            background-color: rgba(255, 255, 255, 0.02);  
            border: 1px solid var(--border-color);  
            color: var(--text-muted);  
            padding: 10px;  
            border-radius: 4px;  
            font-size: 0.75rem;  
            cursor: pointer;  
            text-align: left;  
            transition: var(--transition-smooth);  
            overflow: hidden;  
            text-overflow: ellipsis;  
            white-space: nowrap;  
        }  
        .preset-btn:hover {  
            background-color: rgba(212, 175, 55, 0.05);  
            color: var(--accent-gold-light);  
            border-color: var(--accent-gold);  
        }  
        .form-actions {  
            display: flex;  
            justify-content: flex-end;  
            gap: 15px;  
            margin-top: 30px;  
        }  
  
        /* --- BARRA ADMIN SUPERIOR --- */  
        .admin-top-bar {  
            background: linear-gradient(90deg, #111 0%, #161616 100%);  
            border-bottom: 2px solid var(--accent-gold);  
            color: #ffffff;  
            padding: 10px 24px;  
            display: none; /* Se activa con JS */  
            justify-content: space-between;  
            align-items: center;  
            font-size: 0.85rem;  
            font-weight: 600;  
            letter-spacing: 1px;  
            text-transform: uppercase;  
            position: fixed;  
            top: 0;  
            left: 0;  
            width: 100%;  
            z-index: 1100;  
            box-shadow: 0 4px 15px rgba(0,0,0,0.5);  
        }  
        body.admin-active {  
            padding-top: 45px; /* Compensa la barra fija */  
        }  
        .admin-top-actions {  
            display: flex;  
            gap: 15px;  
        }  
        .admin-action-btn {  
            background: rgba(212, 175, 55, 0.1);  
            color: var(--accent-gold-light);  
            border: 1px solid var(--accent-gold);  
            padding: 6px 16px;  
            font-size: 0.75rem;  
            border-radius: 4px;  
            font-weight: 600;  
            cursor: pointer;  
            transition: var(--transition-smooth);  
        }  
        .admin-action-btn:hover {  
            background: var(--gold-gradient);  
            color: #000;  
        }  
        .admin-logout-btn {  
            background: #ff4d4d;  
            color: #fff;  
            border: none;  
            padding: 6px 16px;  
            font-size: 0.75rem;  
            border-radius: 4px;  
            font-weight: 600;  
            cursor: pointer;  
            transition: var(--transition-smooth);  
        }  
        .admin-logout-btn:hover {  
            background: #ff3333;  
            box-shadow: 0 0 10px rgba(255, 77, 77, 0.4);  
        }  
        /* Control de Elementos del Admin en las tarjetas */  
        .admin-item-controls {  
            position: absolute;  
            top: 10px;  
            right: 10px;  
            display: flex;  
            gap: 8px;  
            z-index: 20;  
        }  
        .admin-control-btn {  
            background: rgba(0,0,0,0.8);  
            color: #fff;  
            border: 1px solid var(--border-color);  
            width: 32px;  
            height: 32px;  
            border-radius: 4px;  
            display: flex;  
            align-items: center;  
            justify-content: center;  
            cursor: pointer;  
            font-size: 0.8rem;  
            transition: var(--transition-smooth);  
        }  
        .admin-control-btn:hover {  
            background: var(--gold-gradient);  
            color: #000;  
            border-color: transparent;  
        }  
        .admin-control-btn.delete-btn:hover, .admin-control-btn.delete-pkg-btn:hover {  
            background: #ff4d4d;  
            color: #fff;  
        }  
  
        /* --- TARJETA DE AGREGAR TRABAJO (ADMIN) --- */  
        .admin-add-card {  
            background-color: rgba(212, 175, 55, 0.03);  
            border: 2px dashed rgba(212, 175, 55, 0.3);  
            border-radius: 8px;  
            display: flex;  
            align-items: center;  
            justify-content: center;  
            min-height: 250px;  
            cursor: pointer;  
            transition: var(--transition-smooth);  
        }  
        .admin-add-card:hover {  
            background-color: rgba(212, 175, 55, 0.08);  
            border-color: var(--accent-gold);  
            box-shadow: 0 12px 30px rgba(212, 175, 55, 0.1);  
        }  
        .add-card-inner {  
            display: flex;  
            flex-direction: column;  
            align-items: center;  
            gap: 15px;  
            color: var(--accent-gold);  
            font-size: 1.1rem;  
            font-weight: 600;  
            letter-spacing: 1px;  
            text-transform: uppercase;  
        }  
        .add-card-inner i {  
            font-size: 2.5rem;  
            transition: var(--transition-smooth);  
        }  
        .admin-add-card:hover .add-card-inner i {  
            transform: scale(1.1);  
        }  
  
        /* --- RESPONSIVO --- */  
        @media (max-width: 992px) {  
            .nav-socials { display: none; }  
        }  
  
        @media (max-width: 768px) {  
            .menu-toggle { display: block; }  
            nav ul {  
                display: none;  
                flex-direction: column;  
                position: absolute;  
                top: 100%;  
                left: 0;  
                width: 100%;  
                background-color: rgba(10, 10, 10, 0.98);  
                border-bottom: 1px solid var(--border-color);  
                padding: 30px 0;  
                gap: 20px;  
                backdrop-filter: blur(15px);  
            }  
            nav ul.mobile-active {  
                display: flex;  
            }  
            .portfolio-grid, .packages-grid {  
                grid-template-columns: 1fr;  
            }  
        }  
    </style>  
</head>  
<body>  
  
    <!-- BARRA ADMIN ACTIVA (TOP) -->  
    <div class="admin-top-bar" id="admin-top-bar">  
        <span>Modo Administrador Activo &bull; Raw Sierra</span>  
        <div class="admin-top-actions">  
            <button class="admin-action-btn" id="admin-config-btn"><i class="fa-solid fa-gears"></i> Ajustes Generales</button>  
            <button class="admin-logout-btn" id="admin-logout-btn">Salir del Modo Admin</button>  
        </div>  
    </div>  
  
    <!-- Botón Flotante de WhatsApp -->  
    <a href="#" class="whatsapp-float dynamic-whatsapp-link" target="_blank" aria-label="Contacto directo por WhatsApp">  
        <i class="fab fa-whatsapp"></i>  
    </a>  
  
    <!-- ENCABEZADO -->  
    <header id="header">  
        <div class="container nav-container">  
            <div class="logo-container">  
                <!-- Logotipo SVG Recreado a partir de tu imagen -->  
                <svg class="logo-svg" width="140" height="42" viewBox="0 0 280 84" xmlns="http://www.w3.org/2000/svg">  
                    <defs>  
                        <linearGradient id="headerGold" x1="0%" y1="0%" x2="100%" y2="100%">  
                            <stop offset="0%" stop-color="#f3d18c" />  
                            <stop offset="50%" stop-color="#d4af37" />  
                            <stop offset="100%" stop-color="#aa841c" />  
                        </linearGradient>  
                    </defs>  
                    <path d="M 30 38 L 45 28 L 55 35 L 75 16 L 95 35 L 105 28 L 120 38" fill="none" stroke="url(#headerGold)" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>  
                    <path d="M 52 24 A 23 23 0 0 1 98 24" fill="none" stroke="url(#headerGold)" stroke-width="1.5" stroke-dasharray="2 2" stroke-linecap="round"/>  
                    <text x="135" y="36" font-family="'Cinzel', serif" font-weight="700" font-size="28" fill="url(#headerGold)" letter-spacing="3">RAW</text>  
                    <text x="137" y="55" font-family="'Inter', sans-serif" font-weight="500" font-size="11" fill="#ffffff" letter-spacing="4.5">SIERRA</text>  
                    <line x1="30" y1="51" x2="120" y2="51" stroke="url(#headerGold)" stroke-width="1"/>  
                    <rect x="70" y="58" width="10" height="7" rx="1" fill="none" stroke="url(#headerGold)" stroke-width="1"/>  
                    <circle cx="75" cy="61.5" r="2" fill="none" stroke="url(#headerGold)" stroke-width="1"/>  
                    <line x1="45" y1="61.5" x2="63" y2="61.5" stroke="url(#headerGold)" stroke-width="0.8"/>  
                    <line x1="82" y1="61.5" x2="100" y2="61.5" stroke="url(#headerGold)" stroke-width="0.8"/>  
                </svg>  
            </div>  
            <nav>  
                <button class="menu-toggle" id="menu-toggle" aria-label="Abrir Menú">  
                    <i class="fa-solid fa-bars"></i>  
                </button>  
                <ul id="nav-list">  
                    <li><a href="#inicio" class="active">Inicio</a></li>  
                    <li><a href="#servicios">Servicios</a></li>  
                    <li><a href="#portafolio">Portafolio</a></li>  
                    <li><a href="#tarifas">Tarifas</a></li>  
                    <li><a href="#planificador">✨ Idea con IA</a></li>  
                    <li><a href="#contacto">Contacto</a></li>  
                    <div class="nav-socials">  
                        <a href="#" class="dynamic-instagram-link" target="_blank" aria-label="Instagram"><i class="fab fa-instagram"></i></a>  
                        <a href="#" class="dynamic-tiktok-link" target="_blank" aria-label="TikTok"><i class="fab fa-tiktok"></i></a>  
                    </div>  
                </ul>  
            </nav>  
        </div>  
    </header>  
  
    <!-- INICIO (HERO) -->  
    <section id="inicio" class="hero">  
        <div class="hero-logo-wrapper">  
            <!-- Emblema de Gran Formato basado de forma precisa en el logo de tu estudio -->  
            <svg width="220" height="190" viewBox="0 0 200 170" xmlns="http://www.w3.org/2000/svg">  
                <defs>  
                    <linearGradient id="heroGold" x1="0%" y1="0%" x2="100%" y2="100%">  
                        <stop offset="0%" stop-color="#ffe6b3" />  
                        <stop offset="50%" stop-color="#d4af37" />  
                        <stop offset="100%" stop-color="#91711e" />  
                    </linearGradient>  
                </defs>  
                <path d="M 62 55 A 40 40 0 0 1 138 55" fill="none" stroke="url(#heroGold)" stroke-width="1.5" stroke-linecap="round"/>  
                <path d="M 28 78 L 65 52 L 78 64 L 105 32 L 138 68 L 150 58 L 172 78" fill="none" stroke="url(#heroGold)" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>  
                <text x="100" y="118" font-family="'Cinzel', serif" font-weight="700" font-size="44" fill="url(#heroGold)" text-anchor="middle" letter-spacing="6">RAW</text>  
                <line x1="15" y1="133" x2="48" y2="133" stroke="url(#heroGold)" stroke-width="1.5"/>  
                <text x="100" y="138" font-family="'Inter', sans-serif" font-weight="600" font-size="14" fill="#ffffff" text-anchor="middle" letter-spacing="8">SIERRA</text>  
                <line x1="152" y1="133" x2="185" y2="133" stroke="url(#heroGold)" stroke-width="1.5"/>  
                <line x1="55" y1="155" x2="80" y2="155" stroke="url(#heroGold)" stroke-width="1.2"/>  
                <path d="M 87 151 L 91 151 L 93 148 L 107 148 L 109 151 L 113 151 C 115 151 117 153 117 155 L 117 165 C 117 167 115 169 113 169 L 87 169 C 85 169 83 167 83 165 L 83 155 C 83 153 85 151 87 151 Z" fill="none" stroke="url(#heroGold)" stroke-width="1.5" stroke-linejoin="round"/>  
                <circle cx="100" cy="160" r="5" fill="none" stroke="url(#heroGold)" stroke-width="1.5"/>  
                <line x1="120" y1="155" x2="145" y2="155" stroke="url(#heroGold)" stroke-width="1.2"/>  
            </svg>  
        </div>  
        <h1 id="hero-title-display">Narración Visual <br><span class="gold-text">De Alta Gama</span></h1>  
        <p id="hero-subtitle-display">Capturamos instantes icónicos y esculpimos historias cinematográficas para eventos trascendentes y marcas exclusivas.</p>  
        <div style="display: flex; gap: 15px; flex-wrap: wrap; justify-content: center;">  
            <a href="#portafolio" class="btn">Explorar Portafolio <i class="fa-solid fa-play"></i></a>  
            <a href="#planificador" class="btn btn-outline">Planear con IA <i class="fa-solid fa-wand-magic-sparkles"></i></a>  
        </div>  
    </section>  
  
    <!-- SERVICIOS -->  
    <section id="servicios" class="services">  
        <div class="container">  
            <div class="section-header">  
                <span class="section-tag">Nuestras Especialidades</span>  
                <h2 class="section-title">Servicios de Foto & Video Pro</h2>  
            </div>  
            <div class="services-grid">  
                <!-- Servicio 1: Sesiones -->  
                <div class="service-card">  
                    <div class="service-icon"><i class="fa-solid fa-camera"></i></div>  
                    <h3>Sesiones Fotográficas</h3>  
                    <p>Sesiones individuales, retratos de estudio, moda y proyectos editoriales personalizados. Diseñados meticulosamente para plasmar tu mejor perfil bajo un juego de iluminación artística.</p>  
                </div>  
                <!-- Servicio 2: Fotografía de Eventos -->  
                <div class="service-card">  
                    <div class="service-icon"><i class="fa-solid fa-images"></i></div>  
                    <h3>Fotografía de Eventos</h3>  
                    <p>Documentación fotográfica de bodas, aniversarios, graduaciones y eventos corporativos de alto nivel. Preservamos las sonrisas, la emotividad y la elegancia natural de cada instante.</p>  
                </div>  
                <!-- Servicio 3: Videos para Eventos -->  
                <div class="service-card">  
                    <div class="service-icon"><i class="fa-solid fa-clapperboard"></i></div>  
                    <h3>Videos para Eventos</h3>  
                    <p>Películas y teasers con factura y colorimetría cinematográfica para tus celebraciones especiales. Revive los momentos clave, discursos y risas con un montaje fluido y conmovedor.</p>  
                </div>  
                <!-- Servicio 4: Videos Promocionales -->  
                <div class="service-card">  
                    <div class="service-icon"><i class="fa-solid fa-bullhorn"></i></div>  
                    <h3>Videos Promocionales</h3>  
                    <p>Producción audiovisual enfocada en negocios, marcas de estilo de vida, comerciales publicitarios y contenido estratégico para redes sociales con el fin de cautivar a tu mercado.</p>  
                </div>  
                <!-- Servicio 5: Creación de Contenido -->  
                <div class="service-card">  
                    <div class="service-icon"><i class="fa-solid fa-mobile-screen-button"></i></div>  
                    <h3>Creación de Contenido para Redes</h3>  
                    <p>Concepción, grabación y postproducción de micro-videos cinemáticos (Reels, TikToks, Shorts) optimizados para potenciar el alcance, feed estético y enganche digital de tu marca.</p>  
                </div>  
            </div>  
        </div>  
    </section>  
  
    <!-- PORTAFOLIO INTERACTIVO MULTIMEDIA -->  
    <section id="portafolio" class="portfolio-section">  
        <div class="container">  
            <div class="section-header">  
                <span class="section-tag">Galería Estética</span>  
                <h2 class="section-title">El Arte en Lente</h2>  
            </div>  
  
            <!-- Filtros de Categorías -->  
            <div class="filter-container">  
                <button class="filter-btn active" data-filter="all">Todos</button>  
                <button class="filter-btn" data-filter="sesion">Sesiones</button>  
                <button class="filter-btn" data-filter="eventos">Eventos</button>  
                <button class="filter-btn" data-filter="promo">Promocionales</button>  
            </div>  
  
            <!-- Cuadrícula Mixta Dinámica -->  
            <div class="portfolio-grid" id="portfolio-grid">  
                <!-- Se cargará de forma dinámica por JavaScript/Firebase -->  
            </div>  
        </div>  
    </section>  
  
    <!-- SECCIÓN PAQUETES Y TARIFAS -->  
    <section id="tarifas" class="packages-section">  
        <div class="container">  
            <div class="section-header">  
                <span class="section-tag">Inversión y Cobertura</span>  
                <h2 class="section-title">Paquetes Disponibles</h2>  
            </div>  
  
            <div class="packages-grid" id="packages-grid">  
                <!-- Carga dinámica desde base de datos o local -->  
            </div>  
        </div>  
    </section>  
  
    <!-- SECCIÓN INTERACTIVA GEMINI: AI CREATIVE CONCEPT PLANNER -->  
    <section id="planificador" class="ai-planner-section">  
        <div class="container">  
            <div class="section-header">  
                <span class="section-tag">Dirección Creativa Automatizada</span>  
                <h2 class="section-title">Crea tu Concepto con Inteligencia Artificial</h2>  
            </div>  
  
            <div class="ai-planner-card">  
                <p style="color: var(--text-muted); margin-bottom: 35px; max-width: 800px; margin-left: auto; margin-right: auto; text-align: center; font-weight: 300;">  
                    ¿Tienes una idea en mente pero no estás seguro de cómo estructurarla? Selecciona tu visión estética y de la mano con nuestro motor creativo impulsado por Gemini, diseñaremos una propuesta conceptual exclusiva para tu próxima sesión o campaña.  
                </p>  
  
                <div class="planner-form-grid">  
                    <div class="admin-form-group">  
                        <label for="ai-project-type">Tipo de Proyecto Visual</label>  
                        <select id="ai-project-type" class="admin-form-select">  
                            <option value="Sesión Fotográfica Individual/Moda">Sesión de Retrato Individual / Moda</option>  
                            <option value="Fotografía & Video de Evento Social">Cobertura de Evento Social (Boda, XV Años, Gala)</option>  
                            <option value="Video Promocional para Negocios">Video Comercial o Reel de Negocio</option>  
                            <option value="Sesión Artística de Parejas">Sesión Fotográfica de Parejas / Casual</option>  
                        </select>  
                    </div>  
  
                    <div class="admin-form-group">  
                        <label for="ai-project-style">Estilo Estético e Iluminación</label>  
                        <select id="ai-project-style" class="admin-form-select">  
                            <option value="Cinematográfico & Dramático (Sombras profundas, tonos cálidos)">Cinematográfico & Dramático (Estilo Película)</option>  
                            <option value="Luz Natural, Fresco & Orgánico (Tonos suaves, exterior)">Luz Natural, Fresco & Orgánico (Espacio Libre)</option>  
                            <option value="Vanguardista & Editorial (Contraste alto, poses de alta costura)">Vanguardista & Editorial (Estilo Revista de Moda)</option>  
                            <option value="Minimalista & Sofisticado (Fondo limpio, enfoque en la mirada)">Minimalista & Sofisticado (Elegancia Pura)</option>  
                            <option value="Retro & Nostálgico (Grano analógico, estética vintage de los 90s)">Retro & Nostálgico (Efecto Film Analógico)</option>  
                        </select>  
                    </div>  
                </div>  
  
                <div class="admin-form-group" style="margin-bottom: 35px;">  
                    <label for="ai-project-keywords">Palabras Clave, Elementos o Ideas Generales</label>  
                    <input type="text" id="ai-project-keywords" class="admin-form-input" placeholder="Ej: vestido satinado rojo, luces neón de noche, bosque con niebla al amanecer, café vintage">  
                </div>  
  
                <button class="btn" id="btn-generate-concept" style="padding: 16px 45px; font-size: 0.9rem; width: 100%; max-width: 400px; margin: 0 auto; display: flex;">  
                    Generar Concepto Exclusivo ✨  
                </button>  
  
                <!-- Animación de carga -->  
                <div class="ai-loader" id="ai-loader">  
                    <div class="ai-loader-spinner"></div>  
                    <span style="font-size: 0.85rem; text-transform: uppercase; letter-spacing: 1.5px; color: var(--accent-gold); font-weight: 600;">Esbozando la visión creativa en la IA...</span>  
                </div>  
  
                <!-- Caja con el resultado obtenido por Gemini -->  
                <div class="ai-output-box" id="ai-output-box">  
                    <h3 class="ai-output-title">Propuesta de Concepto: Raw Sierra Creative Studio</h3>  
                    <div class="ai-output-content" id="ai-output-content">  
                        <!-- El texto estructurado se inyectará aquí -->  
                    </div>  
                    <div style="margin-top: 30px; border-top: 1px solid var(--border-color); padding-top: 25px; text-align: center;">  
                        <p style="color: var(--text-muted); font-size: 0.85rem; margin-bottom: 15px;">¿Te encanta este concepto? Envíalo a nuestro equipo para hacerlo realidad.</p>  
                        <a href="#" class="btn" id="btn-share-concept-whatsapp" target="_blank" style="background: #25d366; color: #fff; box-shadow: none;">  
                            Enviar Concepto por WhatsApp <i class="fab fa-whatsapp"></i>  
                        </a>  
                    </div>  
                </div>  
            </div>  
        </div>  
    </section>  
  
    <!-- CONTACTO -->  
    <section id="contacto" class="contact">  
        <div class="container">  
            <div class="section-header">  
                <span class="section-tag">Hablemos de tu idea</span>  
                <h2 class="section-title">Iniciemos el Viaje Visual</h2>  
            </div>  
            <p>Agenda una consultoría personalizada para diseñar juntos el guion, la locación y el estilo estético de tu próximo evento o campaña de marca.</p>  
              
            <div class="social-buttons">  
                <a href="#" class="social-btn instagram dynamic-instagram-link" target="_blank">  
                    <i class="fab fa-instagram"></i> Instagram  
                </a>  
                <a href="#" class="social-btn tiktok dynamic-tiktok-link" target="_blank">  
                    <i class="fab fa-tiktok"></i> TikTok  
                </a>  
                <a href="#" class="social-btn whatsapp dynamic-whatsapp-link" target="_blank">  
                    <i class="fab fa-whatsapp"></i> Chat de WhatsApp  
                </a>  
            </div>  
        </div>  
    </section>  
  
    <!-- VISOR LIGHTBOX DE MULTIMEDIA -->  
    <div class="media-modal" id="media-modal">  
        <div class="modal-content">  
            <button class="modal-close" id="modal-close">  
                <i class="fa-solid fa-xmark"></i> Cerrar  
            </button>  
            <div id="modal-body">  
                <!-- Carga dinámica -->  
            </div>  
        </div>  
    </div>  
  
    <!-- MODAL INICIAR SESIÓN ADMIN -->  
    <div class="media-modal" id="login-modal">  
        <div class="modal-content form-modal-content">  
            <button class="modal-close" id="login-modal-close">  
                <i class="fa-solid fa-xmark"></i> Cerrar  
            </button>  
            <h3 class="modal-title">Acceso de Administrador</h3>  
            <div class="admin-form-group">  
                <label for="admin-password">Contraseña de Control</label>  
                <input type="password" id="admin-password" class="admin-form-input" placeholder="Ingresa contraseña para editar">  
                <p style="color: var(--text-muted); font-size: 0.75rem; margin-top: 8px;">Por defecto: <span style="color: var(--accent-gold);">rawsierra2026</span></p>  
            </div>  
            <div class="form-actions">  
                <button class="btn" id="btn-login-submit">Acceder</button>  
            </div>  
        </div>  
    </div>  
  
    <!-- MODAL EDICIÓN Y CREACIÓN DE TRABAJOS (ADMIN FORM) -->  
    <div class="media-modal" id="admin-form-modal">  
        <div class="modal-content form-modal-content">  
            <button class="modal-close" id="admin-form-close">  
                <i class="fa-solid fa-xmark"></i> Cerrar  
            </button>  
            <h3 class="modal-title" id="form-modal-headline">Gestionar Trabajo</h3>  
              
            <input type="hidden" id="edit-item-id">  
  
            <div class="admin-form-group">  
                <label for="form-title">Título del Trabajo</label>  
                <input type="text" id="form-title" class="admin-form-input" placeholder="Ej: Boda Cinematográfica en Valle">  
            </div>  
  
            <div class="admin-form-group">  
                <div class="admin-flex-label">  
                    <label for="form-desc">Descripción</label>  
                    <button type="button" class="ai-assist-btn" id="btn-ai-generate-desc">Autoredactar con IA ✨</button>  
                </div>  
                <input type="text" id="form-desc" class="admin-form-input" placeholder="Ej: Cobertura completa de la gala y ceremonia exterior.">  
            </div>  
  
            <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 15px;">  
                <div class="admin-form-group">  
                    <label for="form-category">Categoría</label>  
                    <select id="form-category" class="admin-form-select">  
                        <option value="sesion">Sesión de Fotos</option>  
                        <option value="eventos">Eventos (Foto/Video)</option>  
                        <option value="promo">Promocional de Negocio</option>  
                    </select>  
                </div>  
                <div class="admin-form-group">  
                    <label for="form-type">Tipo de Archivo</label>  
                    <select id="form-type" class="admin-form-select">  
                        <option value="image">Imagen</option>  
                        <option value="video">Video Local (MP4/WebM)</option>  
                        <option value="youtube">Video de YouTube (Enlace)</option>  
                        <option value="instagram">Video de Instagram (Reel/Post)</option>  
                    </select>  
                </div>  
            </div>  
  
            <div class="admin-form-group">  
                <label for="form-src">URL de la Imagen o Video</label>  
                <input type="text" id="form-src" class="admin-form-input" placeholder="Enlace HTTPS directo, de YouTube o Instagram">  
                  
                <div class="file-upload-wrapper">  
                    <input type="file" id="form-file-picker" class="file-input-hidden" accept="image/*,video/*">  
                    <button type="button" class="btn-file-trigger" id="btn-form-file-trigger">  
                        <i class="fa-solid fa-file-arrow-up"></i> Cargar Archivo Local  
                    </button>  
                </div>  
            </div>  
  
            <!-- Grupo de Miniatura Opcional / Forzado para YouTube o Instagram -->  
            <div class="admin-form-group" id="form-thumbnail-group" style="display: none;">  
                <label for="form-thumbnail">Portada / Miniatura Personalizada</label>  
                <input type="text" id="form-thumbnail" class="admin-form-input" placeholder="Enlace de portada (Opcional en YouTube, recomendado en Instagram)">  
                  
                <div class="file-upload-wrapper">  
                    <input type="file" id="form-thumb-file-picker" class="file-input-hidden" accept="image/*">  
                    <button type="button" class="btn-file-trigger" id="btn-form-thumb-file-trigger">  
                        <i class="fa-solid fa-image"></i> Cargar Portada Local (Imagen)  
                    </button>  
                </div>  
            </div>  
  
            <!-- Presets Rápidos de Muestra para Facilitar Carga -->  
            <h4 class="presets-title">Presets rápidos de prueba:</h4>  
            <div class="presets-grid">  
                <button type="button" class="preset-btn" data-type="image" data-src="https://images.unsplash.com/photo-1519741497674-611481863552?q=80&w=1000">📸 Boda Elegante (Foto)</button>  
                <button type="button" class="preset-btn" data-type="image" data-src="https://images.unsplash.com/photo-1492691527719-9d1e07e534b4?q=80&w=1000">📸 Retrato Exterior (Foto)</button>  
                <button type="button" class="preset-btn" data-type="youtube" data-src="https://www.youtube.com/watch?v=ScMzIvxBSi4">🎬 Cortometraje Exterior (YouTube)</button>  
                <button type="button" class="preset-btn" data-type="instagram" data-src="https://www.instagram.com/p/C3paE4Suxxx/">🎬 Reel Estético (Instagram)</button>  
            </div>  
  
            <div class="form-actions">  
                <button class="btn btn-outline" id="btn-form-cancel" style="padding: 10px 24px;">Cancelar</button>  
                <button class="btn" id="btn-form-save" style="padding: 10px 24px;">Guardar Trabajo</button>  
            </div>  
        </div>  
    </div>  
  
    <!-- MODAL EDICIÓN Y CREACIÓN DE PAQUETES (ADMIN PACKAGE FORM) -->  
    <div class="media-modal" id="admin-package-modal">  
        <div class="modal-content form-modal-content">  
            <button class="modal-close" id="admin-package-close">  
                <i class="fa-solid fa-xmark"></i> Cerrar  
            </button>  
            <h3 class="modal-title" id="package-modal-headline">Gestionar Paquete</h3>  
              
            <input type="hidden" id="edit-package-id">  
  
            <div class="admin-form-group">  
                <label for="pform-title">Nombre del Paquete</label>  
                <input type="text" id="pform-title" class="admin-form-input" placeholder="Ej: Retrato Premium o Cobertura Boda Bronce">  
            </div>  
  
            <div class="admin-form-group">  
                <label for="pform-price">Precio</label>  
                <input type="text" id="pform-price" class="admin-form-input" placeholder="Ej: $4,500 MXN o $350 USD">  
            </div>  
  
            <div class="admin-form-group">  
                <label for="pform-desc">Descripción Breve</label>  
                <input type="text" id="pform-desc" class="admin-form-input" placeholder="Ej: Ideal para book personal o sesiones al aire libre.">  
            </div>  
  
            <div class="admin-form-group">  
                <label for="pform-features">Características (una por línea)</label>  
                <textarea id="pform-features" class="admin-form-input" rows="5" placeholder="Sesión de 2 horas&#10;15 Fotografías editadas&#10;Entrega digital en alta resolución&#10;Asesoría de vestuario" style="resize: none;"></textarea>  
            </div>  
  
            <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 15px;">  
                <div class="admin-form-group">  
                    <label for="pform-category">Categoría Recomendada</label>  
                    <select id="pform-category" class="admin-form-select">  
                        <option value="sesion">Sesión</option>  
                        <option value="eventos">Eventos</option>  
                        <option value="promo">Negocios / Promos</option>  
                    </select>  
                </div>  
                <div class="admin-form-group">  
                    <label for="pform-featured">Paquete Destacado</label>  
                    <select id="pform-featured" class="admin-form-select">  
                        <option value="no">No</option>  
                        <option value="yes">Sí (Borde dorado brillante)</option>  
                    </select>  
                </div>  
            </div>  
  
            <div class="form-actions">  
                <button class="btn btn-outline" id="btn-package-cancel" style="padding: 10px 24px;">Cancelar</button>  
                <button class="btn" id="btn-package-save" style="padding: 10px 24px;">Guardar Paquete</button>  
            </div>  
        </div>  
    </div>  
  
    <!-- MODAL DE CONFIGURACIÓN GENERAL, REDES, SEGURIDAD Y DISEÑO -->  
    <div class="media-modal" id="admin-settings-modal">  
        <div class="modal-content form-modal-content">  
            <button class="modal-close" id="admin-settings-close">  
                <i class="fa-solid fa-xmark"></i> Cerrar  
            </button>  
            <h3 class="modal-title">Ajustes Generales del Sitio</h3>  
  
            <!-- Navegación de Pestañas -->  
            <div class="settings-tabs">  
                <button type="button" class="settings-tab-btn active" data-tab="tab-redes">Redes</button>  
                <button type="button" class="settings-tab-btn" data-tab="tab-diseno">Diseño Hero</button>  
                <button type="button" class="settings-tab-btn" data-tab="tab-seguridad">Seguridad</button>  
            </div>  
  
            <!-- Tab 1: Redes Sociales -->  
            <div class="settings-tab-content active" id="tab-redes">  
                <div class="admin-form-group">  
                    <label for="settings-instagram"><i class="fab fa-instagram"></i> Instagram</label>  
                    <input type="text" id="settings-instagram" class="admin-form-input" placeholder="Ej: rawsierra">  
                </div>  
  
                <div class="admin-form-group">  
                    <label for="settings-tiktok"><i class="fab fa-tiktok"></i> TikTok</label>  
                    <input type="text" id="settings-tiktok" class="admin-form-input" placeholder="Ej: rawsierra.estudio">  
                </div>  
  
                <div class="admin-form-group">  
                    <label for="settings-whatsapp"><i class="fab fa-whatsapp"></i> Número WhatsApp</label>  
                    <input type="text" id="settings-whatsapp" class="admin-form-input" placeholder="Ej: 5215512345678">  
                </div>  
  
                <div class="admin-form-group">  
                    <label for="settings-email"><i class="fa-regular fa-envelope"></i> Correo Electrónico</label>  
                    <input type="email" id="settings-email" class="admin-form-input" placeholder="Ej: contacto@rawsierra.com">  
                </div>  
            </div>  
  
            <!-- Tab 2: Diseño de Portada (Hero) -->  
            <div class="settings-tab-content" id="tab-diseno">  
                <div class="admin-form-group">  
                    <label for="settings-hero-title">Título del Hero (Soporta HTML)</label>  
                    <input type="text" id="settings-hero-title" class="admin-form-input" placeholder="Ej: Narración Visual &lt;br&gt;&lt;span class='gold-text'&gt;De Alta Gama&lt;/span&gt;">  
                </div>  
  
                <div class="admin-form-group">  
                    <label for="settings-hero-subtitle">Subtítulo del Hero</label>  
                    <textarea id="settings-hero-subtitle" class="admin-form-input" rows="3" placeholder="Slogan de tu estudio..." style="resize:none;"></textarea>  
                </div>  
  
                <div class="admin-form-group">  
                    <label for="settings-hero-bg">URL de Imagen de Fondo del Hero</label>  
                    <input type="text" id="settings-hero-bg" class="admin-form-input" placeholder="https://images.unsplash.com/...">  
                      
                    <div class="file-upload-wrapper">  
                        <input type="file" id="settings-hero-file" class="file-input-hidden" accept="image/*">  
                        <button type="button" class="btn-file-trigger" id="btn-hero-file-trigger">  
                            <i class="fa-solid fa-image"></i> Cambiar Foto de Fondo (Local)  
                        </button>  
                    </div>  
                </div>  
            </div>  
  
            <!-- Tab 3: Seguridad (Cambio de Contraseña) -->  
            <div class="settings-tab-content" id="tab-seguridad">  
                <div class="admin-form-group">  
                    <label for="settings-pass-current">Contraseña Actual para Validación</label>  
                    <input type="password" id="settings-pass-current" class="admin-form-input" placeholder="Introduce la clave actual">  
                </div>  
                  
                <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 15px;">  
                    <div class="admin-form-group">  
                        <label for="settings-pass-new">Nueva Contraseña</label>  
                        <input type="password" id="settings-pass-new" class="admin-form-input" placeholder="Nueva clave">  
                    </div>  
                    <div class="admin-form-group">  
                        <label for="settings-pass-confirm">Confirmar Nueva Contraseña</label>  
                        <input type="password" id="settings-pass-confirm" class="admin-form-input" placeholder="Confirma clave">  
                    </div>  
                </div>  
            </div>  
  
            <div class="form-actions">  
                <button class="btn btn-outline" id="btn-settings-cancel" style="padding: 10px 24px;">Cancelar</button>  
                <button class="btn" id="btn-settings-save" style="padding: 10px 24px;">Guardar Cambios</button>  
            </div>  
        </div>  
    </div>  
  
    <!-- DIALOG DE CONFIRMACIÓN DE ACCIONES -->  
    <div class="confirm-modal" id="confirm-modal">  
        <div class="confirm-content">  
            <h3 class="confirm-title" id="confirm-headline">¿Estás seguro?</h3>  
            <p class="confirm-text" id="confirm-body-text">Esta acción no se puede deshacer.</p>  
            <div class="confirm-btns">  
                <button class="btn btn-outline" id="btn-confirm-cancel" style="padding: 10px 24px;">Cancelar</button>  
                <button class="btn" id="btn-confirm-accept" style="padding: 10px 24px; background: #ff4d4d; color: white; box-shadow: none;">Eliminar</button>  
            </div>  
        </div>  
    </div>  
  
    <!-- TOAST NOTIFICATION -->  
    <div class="toast-notification" id="toast-notification">  
        <i class="fa-solid fa-circle-check" id="toast-icon"></i>  
        <span id="toast-message">Operación exitosa</span>  
    </div>  
  
    <!-- PIE DE PÁGINA -->  
    <footer>  
        <div class="container">  
            <div class="footer-brand">RAW SIERRA</div>  
            <p>&copy; 2026 Raw Sierra. Todos los derechos reservados. Estudio Creativo de Alta Fidelidad con Inteligencia Artificial.</p>  
            <div class="admin-link-wrapper">  
                <button class="admin-login-trigger-btn" id="admin-login-trigger">  
                    <i class="fa-solid fa-key"></i> Acceso Administrador  
                </button>  
            </div>  
        </div>  
    </footer>  
  
    <!-- LOGICA COMPLETA DE INTERACCIÓN, RESPONSIVIDAD Y BASE DE DATOS + INTEGRACIONES GEMINI API -->  
    <script type="module">  
        // --- IMPORTS DE FIREBASE (ES MODULES DESDE CDN OFICIAL) ---  
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";  
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";  
        import { getFirestore, doc, setDoc, collection, onSnapshot, addDoc, deleteDoc, getDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";  
  
        // --- INICIALIZACIÓN DE FIREBASE ---  
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'raw-sierra-portfolio-2026';  
        let db, auth;  
        let useFirebase = false;  
  
        if (typeof __firebase_config !== 'undefined' && __firebase_config) {  
            try {  
                const firebaseConfig = JSON.parse(__firebase_config);  
                const app = initializeApp(firebaseConfig);  
                auth = getAuth(app);  
                db = getFirestore(app);  
                useFirebase = true;  
            } catch (e) {  
                console.error("Firebase config error, falling back to local memory storage:", e);  
            }  
        }  
  
        // --- EXTRAER ID DE YOUTUBE ---  
        function getYoutubeId(url) {  
            if (!url) return null;  
            const regExp = /^.*(youtu.be\/|v\/|u\/\w\/|embed\/|watch\?v=|\&v=|shorts\/)([^#\&\?]*).*/;  
            const match = url.match(regExp);  
            return (match && match[2].length === 11) ? match[2] : null;  
        }  
  
        // --- EXTRAER EMBED DE INSTAGRAM ---  
        function getInstagramEmbedUrl(url) {  
            if (!url) return '';  
            let clean = url.split('?')[0];  
            if (!clean.endsWith('/')) {  
                clean += '/';  
            }  
            return clean + 'embed/';  
        }  
  
        // --- ELEMENTOS DE MUESTRA POR DEFECTO (SEEDING) ---  
        const defaultItems = [  
            {  
                id: "item1",  
                category: "sesion",  
                type: "image",  
                src: "https://images.unsplash.com/photo-1507679799987-c73779587ccf?q=80&w=1000",  
                title: "Minimalist Portrait",  
                desc: "Sesión fotográfica de retrato de estudio con iluminación de alto contraste dramático.",  
                thumbnail: ""  
            },  
            {  
                id: "item2",  
                category: "promo",  
                type: "youtube",  
                src: "https://www.youtube.com/watch?v=ScMzIvxBSi4",  
                title: "The Outpost Campaign",  
                desc: "Comercial de marca al aire libre grabado con drones de precisión y cámaras de cine.",  
                thumbnail: ""  
            },  
            {  
                id: "item3",  
                category: "eventos",  
                type: "image",  
                src: "https://images.unsplash.com/photo-1511795409834-ef04bbd61622?q=80&w=1000",  
                title: "Golden Hour Gala",  
                desc: "Cobertura fotográfica documental de una recepción de bodas al aire libre.",  
                thumbnail: ""  
            },  
            {  
                id: "item4",  
                category: "eventos",  
                type: "youtube",  
                src: "https://www.youtube.com/watch?v=ScMzIvxBSi4",  
                title: "Unforgettable Moments",  
                desc: "Resumen audiovisual con formato cinematográfico de celebraciones exclusivas.",  
                thumbnail: ""  
            },  
            {  
                id: "item5",  
                category: "sesion",  
                type: "image",  
                src: "https://images.unsplash.com/photo-1492691527719-9d1e07e534b4?q=80&w=1000",  
                title: "Chasing Golden Light",  
                desc: "Sesión fotográfica editorial de moda exterior aprovechando el atardecer dorado.",  
                thumbnail: ""  
            },  
            {  
                id: "item6",  
                category: "promo",  
                type: "instagram",  
                src: "https://www.instagram.com/p/C3paE4Suxxx/",  
                title: "Satin Neon Pulse",  
                desc: "Video comercial con estética cyberpunk y alta fidelidad rítmica para redes sociales.",  
                thumbnail: "https://images.unsplash.com/photo-1611162617213-7d7a39e9b1d7?q=80&w=600"  
            }  
        ];  
  
        const defaultPackages = [  
            {  
                id: "pkg1",  
                title: "Sesión Personal Premium",  
                price: "$3,800 MXN",  
                desc: "Ideal para modelos, retratos corporativos, o books individuales de alta costura.",  
                features: [  
                    "2 horas de sesión en locación o estudio",  
                    "20 fotografías editadas en alta resolución",  
                    "Asesoría de concepto y estilismo",  
                    "Galería de selección digital protegida"  
                ],  
                category: "sesion",  
                featured: "no"  
            },  
            {  
                id: "pkg2",  
                title: "Cinematografía de Bodas",  
                price: "$18,500 MXN",  
                desc: "Nuestro paquete estrella de bodas. Documentamos la magia de tu gran día de principio a fin.",  
                features: [  
                    "Cobertura completa (Preparación, ceremonia y fiesta)",  
                    "Película cinematográfica de 8 a 12 minutos",  
                    "Teaser para redes de 60 segundos",  
                    "Grabación con cámaras de cine 4K y Dron",  
                    "Entrega en cofre personalizado con USB premium"  
                ],  
                category: "eventos",  
                featured: "yes"  
            },  
            {  
                id: "pkg3",  
                title: "Comercial de Negocios",  
                price: "$9,200 MXN",  
                desc: "Impulsa tu marca y aumenta tus ventas con contenido visual que enamora en redes sociales.",  
                features: [  
                    "Filmación en tu negocio o locación (hasta 4 horas)",  
                    "Edición de 1 Video Promocional Principal (60s)",  
                    "3 Reels / TikToks optimizados en vertical",  
                    "Musicalización con licencias libres de derechos",  
                    "Diseño de colores y sonido profesional"  
                ],  
                category: "promo",  
                featured: "no"  
            }  
        ];  
  
        // --- CONFIGURACIÓN DE PÁGINA Y SEGURIDAD POR DEFECTO ---  
        let contactSettings = {  
            instagram: "rawsierra",  
            tiktok: "rawsierra.estudio",  
            whatsapp: "5215512345678",  
            email: "contacto@rawsierra.com"  
        };  
  
        let pageContentSettings = {  
            heroTitle: "Narración Visual <br><span class=\"gold-text\">De Alta Gama</span>",  
            heroSubtitle: "Capturamos instantes icónicos y esculpimos historias cinematográficas para eventos trascendentes y marcas exclusivas.",  
            heroBg: "https://images.unsplash.com/photo-1542038784456-1ea8e935640e?q=80&w=1600"  
        };  
  
        let securitySettings = {  
            password: "rawsierra2026"  
        };  
  
        // --- VARIABLES DE ESTADO LOCAL ---  
        let portfolioItems = [];  
        let packagesItems = [];  
        let isAdmin = false;  
        let currentFilter = 'all';  
        let activeConfirmCallback = null;  
  
        // --- INTEGRACIÓN GEMINI API CON EXPONENTIAL BACKOFF ---  
        async function callGemini(prompt, systemPrompt = "") {  
            const apiKey = ""; // Inyectado dinámicamente en el entorno de ejecución  
            const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;  
  
            const payload = {  
                contents: [{ parts: [{ text: prompt }] }]  
            };  
              
            if (systemPrompt) {  
                payload.systemInstruction = {  
                    parts: [{ text: systemPrompt }]  
                };  
            }  
  
            let currentDelay = 1000;  
            for (let attempt = 0; attempt < 5; attempt++) {  
                try {  
                    const response = await fetch(url, {  
                        method: 'POST',  
                        headers: { 'Content-Type': 'application/json' },  
                        body: JSON.stringify(payload)  
                    });  
  
                    if (response.ok) {  
                        const result = await response.json();  
                        const text = result.candidates?.[0]?.content?.parts?.[0]?.text;  
                        if (text) return text;  
                    }  
                } catch (e) {  
                    // Fail silently for console cleanups on retries  
                }  
                await new Promise(resolve => setTimeout(resolve, currentDelay));  
                currentDelay *= 2;  
            }  
            throw new Error("No fue posible comunicarse con el servicio creativo de Inteligencia Artificial en este momento.");  
        }  
  
        // Parseador básico para estructurar el formato Markdown obtenido de Gemini en HTML limpio  
        function parseMarkdownToHTML(markdown) {  
            let html = markdown;  
            html = html.replace(/### (.*?)\n/g, '<h3>$1</h3>');  
            html = html.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>');  
            html = html.replace(/^\s*-\s+(.*?)$/gm, '<li>$1</li>');  
            html = html.replace(/(<li>.*?<\/li>)/gs, '<ul>$1</ul>');  
            html = html.replace(/<\/ul>\s*<ul>/g, '');  
            html = html.replace(/\n\n/g, '</p><p>');  
            html = html.replace(/\n/g, '<br>');  
            if (!html.startsWith('<p>') && !html.startsWith('<h3>')) {  
                html = '<p>' + html + '</p>';  
            }  
            return html;  
        }  
  
        // --- SISTEMA DE TOAST NOTIFICATIONS (INTEGRADO EN LA ESTÉTICA) ---  
        const toastEl = document.getElementById('toast-notification');  
        const toastMsg = document.getElementById('toast-message');  
        const toastIcon = document.getElementById('toast-icon');  
  
        function showNotification(message, type = "success") {  
            toastMsg.textContent = message;  
            if (type === "success") {  
                toastIcon.className = "fa-solid fa-circle-check";  
                toastIcon.style.color = "var(--accent-gold)";  
            } else {  
                toastIcon.className = "fa-solid fa-circle-exclamation";  
                toastIcon.style.color = "#ff4d4d";  
            }  
            toastEl.classList.add('active');  
            setTimeout(() => {  
                toastEl.classList.remove('active');  
            }, 3000);  
        }  
  
        // --- SISTEMA DE CONFIRMACIÓN PERSONALIZADO ---  
        const confirmModal = document.getElementById('confirm-modal');  
        const confirmHeadline = document.getElementById('confirm-headline');  
        const confirmBodyText = document.getElementById('confirm-body-text');  
        const btnConfirmAccept = document.getElementById('btn-confirm-accept');  
        const btnConfirmCancel = document.getElementById('btn-confirm-cancel');  
  
        function showConfirmDialog(title, body, onConfirm) {  
            confirmHeadline.textContent = title;  
            confirmBodyText.textContent = body;  
            activeConfirmCallback = onConfirm;  
            confirmModal.classList.add('active');  
        }  
  
        function closeConfirmDialog() {  
            confirmModal.classList.remove('active');  
            activeConfirmCallback = null;  
        }  
  
        btnConfirmCancel.addEventListener('click', closeConfirmDialog);  
        btnConfirmAccept.addEventListener('click', () => {  
            if (activeConfirmCallback) activeConfirmCallback();  
            closeConfirmDialog();  
        });  
  
        // --- ENLACES DINÁMICOS DE CONTACTO (SINCRO) ---  
        function updatePublicContactLinks() {  
            const igLinks = document.querySelectorAll('.dynamic-instagram-link');  
            igLinks.forEach(link => {  
                link.href = `https://instagram.com/${contactSettings.instagram}`;  
            });  
  
            const ttLinks = document.querySelectorAll('.dynamic-tiktok-link');  
            ttLinks.forEach(link => {  
                link.href = `https://tiktok.com/@${contactSettings.tiktok}`;  
            });  
  
            const waLinks = document.querySelectorAll('.dynamic-whatsapp-link');  
            waLinks.forEach(link => {  
                link.href = `https://wa.me/${contactSettings.whatsapp}?text=Hola%20Raw%20Sierra,%20me%20gustaría%20cotizar%20un%20servicio%20profesional.`;  
            });  
  
            // Enlaces de cotización por paquetes con mensaje especial de compra  
            const pkgHireBtns = document.querySelectorAll('.dynamic-package-hire');  
            pkgHireBtns.forEach(btn => {  
                const pkgName = btn.getAttribute('data-package-name') || "un servicio";  
                btn.href = `https://wa.me/${contactSettings.whatsapp}?text=Hola%20Raw%20Sierra,%20me%20gustaría%20solicitar%20información%20y%20contratar%20el%20paquete%20"${encodeURIComponent(pkgName)}".`;  
            });  
        }  
  
        // --- ENLACES DINÁMICOS DE DISEÑO (HERO) ---  
        function updateHeroContent() {  
            const titleEl = document.getElementById('hero-title-display');  
            const descEl = document.getElementById('hero-subtitle-display');  
            const heroSection = document.getElementById('inicio');  
  
            if (titleEl) titleEl.innerHTML = pageContentSettings.heroTitle;  
            if (descEl) descEl.textContent = pageContentSettings.heroSubtitle;  
            if (heroSection) {  
                heroSection.style.background = `radial-gradient(circle at center, rgba(17, 17, 17, 0.25) 0%, rgba(10, 10, 10, 1) 95%), url('${pageContentSettings.heroBg}') no-repeat center center/cover`;  
            }  
        }  
  
        // --- LECTURA DE ARCHIVOS LOCALES (BASE64 ENCODER OPTIMIZADO PARA FIRESTORE) ---  
        function setupLocalFileLoader(fileInput, urlTargetInput, previewContainer = null) {  
            fileInput.addEventListener('change', () => {  
                const file = fileInput.files[0];  
                if (!file) return;  
  
                // Validación de tamaño estricta (750 KB para prevenir Base64 de exceder el límite de Firestore)  
                const maxSize = 750 * 1024;  
                if (file.size > maxSize) {  
                    showNotification("El archivo excede el límite recomendado (750 KB) para optimización web. Utiliza imágenes comprimidas o introduce un enlace URL externo.", "error");  
                    fileInput.value = "";  
                    return;  
                }  
  
                const reader = new FileReader();  
                reader.onload = function (e) {  
                    urlTargetInput.value = e.target.result;  
                    if (previewContainer) {  
                        previewContainer.src = e.target.result;  
                    }  
                    showNotification("Archivo local cargado y procesado con éxito.");  
                };  
                reader.readAsDataURL(file);  
            });  
        }  
  
        // --- TRADUCCIÓN DE CATEGORÍAS PARA LA INTERFAZ ---  
        function getCategoryName(category) {  
            switch(category) {  
                case 'sesion': return 'Sesión Fotográfica';  
                case 'eventos': return 'Fotografía & Video de Eventos';  
                case 'promo': return 'Videos Promocionales';  
                default: return 'Trabajo Creativo';  
            }  
        }  
  
        // --- RENDERIZADO DINÁMICO DEL PORTAFOLIO ---  
        const portfolioGrid = document.getElementById('portfolio-grid');  
  
        function renderPortfolio() {  
            portfolioGrid.innerHTML = '';  
  
            // 1. Tarjeta Especial para Agregar Trabajo si el modo Admin está activo  
            if (isAdmin) {  
                const addCard = document.createElement('div');  
                addCard.className = 'admin-add-card';  
                addCard.innerHTML = `  
                    <div class="add-card-inner">  
                        <i class="fa-solid fa-circle-plus"></i>  
                        <span>Agregar Nuevo Trabajo</span>  
                    </div>  
                `;  
                addCard.addEventListener('click', () => openAdminForm());  
                portfolioGrid.appendChild(addCard);  
            }  
  
            // 2. Filtrar elementos según selección del usuario  
            const filteredItems = portfolioItems.filter(item => {  
                return currentFilter === 'all' || item.category === currentFilter;  
            });  
  
            // 3. Crear tarjetas de portafolio  
            filteredItems.forEach(item => {  
                const card = document.createElement('div');  
                card.className = 'portfolio-item';  
                card.setAttribute('data-id', item.id);  
  
                const overlayIcon = (item.type === 'video' || item.type === 'youtube' || item.type === 'instagram')  
                    ? '<div class="play-indicator"><i class="fa-solid fa-play"></i></div>'  
                    : '<div class="zoom-indicator"><i class="fa-solid fa-expand"></i></div>';  
  
                // Añadir controles flotantes si el modo Admin está activo  
                const adminControls = isAdmin ? `  
                    <div class="admin-item-controls">  
                        <button class="admin-control-btn edit-btn" title="Editar"><i class="fa-solid fa-pen"></i></button>  
                        <button class="admin-control-btn delete-btn" title="Eliminar"><i class="fa-solid fa-trash"></i></button>  
                    </div>  
                ` : '';  
  
                // Resolver la imagen miniatura correspondiente  
                let thumbnailSrc = item.src;  
                if (item.type === 'youtube') {  
                    const ytId = getYoutubeId(item.src);  
                    thumbnailSrc = item.thumbnail || (ytId ? `https://img.youtube.com/vi/${ytId}/hqdefault.jpg` : 'https://images.unsplash.com/photo-1542038784456-1ea8e935640e?q=80&w=600');  
                } else if (item.type === 'instagram') {  
                    thumbnailSrc = item.thumbnail || 'https://images.unsplash.com/photo-1611162617213-7d7a39e9b1d7?q=80&w=600';  
                } else if (item.type === 'video') {  
                    thumbnailSrc = item.thumbnail || 'https://images.unsplash.com/photo-1492691527719-9d1e07e534b4?q=80&w=1000';  
                }  
  
                card.innerHTML = `  
                    <div class="item-thumbnail">  
                        <img src="${thumbnailSrc}" alt="${item.title}" onerror="this.src='https://images.unsplash.com/photo-1542038784456-1ea8e935640e?q=80&w=600'">  
                        <div class="item-overlay">  
                            ${overlayIcon}  
                        </div>  
                        ${adminControls}  
                    </div>  
                    <div class="item-info">  
                        <div class="item-tag">${getCategoryName(item.category)}</div>  
                        <h3 class="item-title">${item.title}</h3>  
                        <p class="item-desc">${item.desc}</p>  
                    </div>  
                `;  
  
                // Interacción para abrir elemento multimedia  
                const thumbnail = card.querySelector('.item-thumbnail');  
                thumbnail.addEventListener('click', (e) => {  
                    if (e.target.closest('.admin-item-controls')) return;  
                    openMediaModal(item.type, item.src);  
                });  
  
                // Controladores de botones del Administrador  
                if (isAdmin) {  
                    card.querySelector('.edit-btn').addEventListener('click', (e) => {  
                        e.stopPropagation();  
                        openAdminForm(item);  
                    });  
                    card.querySelector('.delete-btn').addEventListener('click', (e) => {  
                        e.stopPropagation();  
                        deleteItem(item.id);  
                    });  
                }  
  
                portfolioGrid.appendChild(card);  
            });  
        }  
  
        // --- RENDERIZADO DINÁMICO DE LOS PAQUETES ---  
        const packagesGrid = document.getElementById('packages-grid');  
  
        function renderPackages() {  
            packagesGrid.innerHTML = '';  
  
            // Tarjeta de agregar paquete para el administrador  
            if (isAdmin) {  
                const addPkgCard = document.createElement('div');  
                addPkgCard.className = 'admin-add-card';  
                addPkgCard.style.aspectRatio = "auto";  
                addPkgCard.innerHTML = `  
                    <div class="add-card-inner" style="padding: 40px 0;">  
                        <i class="fa-solid fa-circle-plus"></i>  
                        <span>Añadir Nuevo Paquete</span>  
                    </div>  
                `;  
                addPkgCard.addEventListener('click', () => openAdminPackageForm());  
                packagesGrid.appendChild(addPkgCard);  
            }  
  
            packagesItems.forEach(pkg => {  
                const card = document.createElement('div');  
                card.className = `package-card ${pkg.featured === 'yes' ? 'featured' : ''}`;  
                  
                const badge = pkg.featured === 'yes' ? `<span class="package-badge">Recomendado</span>` : '';  
                  
                const adminControls = isAdmin ? `  
                    <div class="admin-item-controls">  
                        <button class="admin-control-btn edit-pkg-btn" title="Editar Paquete"><i class="fa-solid fa-pen"></i></button>  
                        <button class="admin-control-btn delete-pkg-btn" title="Eliminar Paquete"><i class="fa-solid fa-trash"></i></button>  
                    </div>  
                ` : '';  
  
                let featuresHTML = '';  
                if (Array.isArray(pkg.features)) {  
                    pkg.features.forEach(f => {  
                        featuresHTML += `<li><i class="fa-solid fa-circle-check"></i> ${f}</li>`;  
                    });  
                } else if (typeof pkg.features === 'string') {  
                    pkg.features.split('\n').forEach(f => {  
                        if (f.trim()) {  
                            featuresHTML += `<li><i class="fa-solid fa-circle-check"></i> ${f.trim()}</li>`;  
                        }  
                    });  
                }  
  
                card.innerHTML = `  
                    ${badge}  
                    ${adminControls}  
                    <h3 class="package-title">${pkg.title}</h3>  
                    <div class="package-price">${pkg.price}</div>  
                    <p class="package-desc">${pkg.desc}</p>  
                    <ul class="package-features">  
                        ${featuresHTML}  
                    </ul>  
                    <a href="#" class="btn ${pkg.featured === 'yes' ? '' : 'btn-outline'} dynamic-package-hire" data-package-name="${pkg.title}" target="_blank" style="width: 100%; justify-content: center;">  
                        Contratar Paquete  
                    </a>  
                `;  
  
                if (isAdmin) {  
                    card.querySelector('.edit-pkg-btn').addEventListener('click', () => {  
                        openAdminPackageForm(pkg);  
                    });  
                    card.querySelector('.delete-pkg-btn').addEventListener('click', () => {  
                        deletePackageItem(pkg.id);  
                    });  
                }  
  
                packagesGrid.appendChild(card);  
            });  
  
            updatePublicContactLinks();  
        }  
  
        // --- SISTEMA DE ALMACENAMIENTO (FIRESTORE CON CAÍDA A MEMORIA LOCAL) ---  
        let unsubscribePortfolio = null;  
        let unsubscribePackages = null;  
        let unsubscribeSettings = null;  
        let unsubscribePageContent = null;  
        let unsubscribeSecurity = null;  
  
        async function setupDataSync() {  
            if (!useFirebase) {  
                portfolioItems = [...defaultItems];  
                packagesItems = [...defaultPackages];  
                renderPortfolio();  
                renderPackages();  
                updatePublicContactLinks();  
                updateHeroContent();  
                return;  
            }  
  
            try {  
                // RUTAS ESTRICTAS DE FIREBASE (RULE 1)  
                const portfolioCol = collection(db, 'artifacts', appId, 'public', 'data', 'portfolio');  
                const packagesCol = collection(db, 'artifacts', appId, 'public', 'data', 'packages');  
                const settingsDocRef = doc(db, 'artifacts', appId, 'public', 'data', 'settings', 'contact_info');  
                const pageContentDocRef = doc(db, 'artifacts', appId, 'public', 'data', 'settings', 'page_content');  
                const securityDocRef = doc(db, 'artifacts', appId, 'public', 'data', 'settings', 'security');  
  
                // 1. Sincronía del Portafolio  
                unsubscribePortfolio = onSnapshot(portfolioCol, (snapshot) => {  
                    const items = [];  
                    snapshot.forEach(doc => {  
                        items.push({ id: doc.id, ...doc.data() });  
                    });  
  
                    if (items.length === 0) {  
                        seedDefaultDatabase();  
                    } else {  
                        portfolioItems = items;  
                        renderPortfolio();  
                    }  
                }, (error) => {  
                    portfolioItems = [...defaultItems];  
                    renderPortfolio();  
                });  
  
                // 2. Sincronía de Paquetes  
                unsubscribePackages = onSnapshot(packagesCol, (snapshot) => {  
                    const pkgs = [];  
                    snapshot.forEach(doc => {  
                        pkgs.push({ id: doc.id, ...doc.data() });  
                    });  
  
                    if (pkgs.length === 0) {  
                        seedDefaultPackages();  
                    } else {  
                        packagesItems = pkgs;  
                        renderPackages();  
                    }  
                }, (error) => {  
                    packagesItems = [...defaultPackages];  
                    renderPackages();  
                });  
  
                // 3. Sincronía de Configuraciones (Redes)  
                unsubscribeSettings = onSnapshot(settingsDocRef, (docSnap) => {  
                    if (docSnap.exists()) {  
                        contactSettings = docSnap.data();  
                    } else {  
                        setDoc(settingsDocRef, contactSettings);  
                    }  
                    updatePublicContactLinks();  
                }, (error) => {  
                    updatePublicContactLinks();  
                });  
  
                // 4. Sincronía de Diseño del Hero  
                unsubscribePageContent = onSnapshot(pageContentDocRef, (docSnap) => {  
                    if (docSnap.exists()) {  
                        pageContentSettings = docSnap.data();  
                    } else {  
                        setDoc(pageContentDocRef, pageContentSettings);  
                    }  
                    updateHeroContent();  
                }, (error) => {  
                    updateHeroContent();  
                });  
  
                // 5. Sincronía de Seguridad/Contraseña  
                unsubscribeSecurity = onSnapshot(securityDocRef, (docSnap) => {  
                    if (docSnap.exists()) {  
                        securitySettings = docSnap.data();  
                    } else {  
                        setDoc(securityDocRef, securitySettings);  
                    }  
                });  
  
            } catch (err) {  
                portfolioItems = [...defaultItems];  
                packagesItems = [...defaultPackages];  
                renderPortfolio();  
                renderPackages();  
                updatePublicContactLinks();  
                updateHeroContent();  
            }  
        }  
  
        async function seedDefaultDatabase() {  
            if (!useFirebase) return;  
            try {  
                const portfolioCol = collection(db, 'artifacts', appId, 'public', 'data', 'portfolio');  
                for (const item of defaultItems) {  
                    const { id, ...itemData } = item;  
                    await setDoc(doc(portfolioCol, id), itemData);  
                }  
            } catch (e) {}  
        }  
  
        async function seedDefaultPackages() {  
            if (!useFirebase) return;  
            try {  
                const packagesCol = collection(db, 'artifacts', appId, 'public', 'data', 'packages');  
                for (const pkg of defaultPackages) {  
                    const { id, ...pkgData } = pkg;  
                    await setDoc(doc(packagesCol, id), pkgData);  
                }  
            } catch (e) {}  
        }  
  
        // --- CARGA INICIAL DE AUTENTICACIÓN (RULE 3) ---  
        const initAuth = async () => {  
            if (!useFirebase) return;  
            try {  
                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {  
                    await signInWithCustomToken(auth, __initial_auth_token);  
                } else {  
                    await signInAnonymously(auth);  
                }  
            } catch (error) {}  
        };  
  
        if (useFirebase) {  
            onAuthStateChanged(auth, (user) => {  
                if (user) setupDataSync();  
            });  
        }  
  
        const initApp = async () => {  
            await initAuth();  
            if (!useFirebase) {  
                setupDataSync();  
            }  
        }  
        initApp();  
  
        // --- HEADER E HISTORIAL DE SCROLL ---  
        const header = document.getElementById('header');  
        window.addEventListener('scroll', () => {  
            if (window.scrollY > 50) {  
                header.classList.add('scrolled');  
            } else {  
                header.classList.remove('scrolled');  
            }  
        });  
  
        // --- NAVEGACIÓN EN DISPOSITIVOS MÓVILES ---  
        const menuToggle = document.getElementById('menu-toggle');  
        const navList = document.getElementById('nav-list');  
          
        menuToggle.addEventListener('click', () => {  
            navList.classList.toggle('mobile-active');  
            const icon = menuToggle.querySelector('i');  
            icon.className = navList.classList.contains('mobile-active') ? 'fa-solid fa-xmark' : 'fa-solid fa-bars';  
        });  
  
        document.querySelectorAll('nav ul li a').forEach(link => {  
            link.addEventListener('click', () => {  
                navList.classList.remove('mobile-active');  
                menuToggle.querySelector('i').className = 'fa-solid fa-bars';  
            });  
        });  
  
        // --- FILTROS DE PORTAFOLIO ---  
        const filterBtns = document.querySelectorAll('.filter-btn');  
        filterBtns.forEach(btn => {  
            btn.addEventListener('click', () => {  
                filterBtns.forEach(b => b.classList.remove('active'));  
                btn.classList.add('active');  
                currentFilter = btn.getAttribute('data-filter');  
                renderPortfolio();  
            });  
        });  
  
        // --- VISOR LIGHTBOX EMERGENTE ---  
        const mediaModal = document.getElementById('media-modal');  
        const modalBody = document.getElementById('modal-body');  
        const modalClose = document.getElementById('modal-close');  
  
        function openMediaModal(type, src) {  
            modalBody.innerHTML = '';  
              
            if (type === 'youtube') {  
                const ytId = getYoutubeId(src);  
                if (ytId) {  
                    const iframe = document.createElement('iframe');  
                    iframe.src = `https://www.youtube.com/embed/${ytId}?autoplay=1`;  
                    iframe.style.width = '100%';  
                    iframe.style.height = '100%';  
                    iframe.style.border = 'none';  
                    iframe.setAttribute('allow', 'accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture');  
                    iframe.setAttribute('allowfullscreen', 'true');  
                    modalBody.appendChild(iframe);  
                } else {  
                    modalBody.innerHTML = '<p style="color:var(--accent-gold); text-align:center; font-family:\'Cinzel\', serif;">URL de YouTube no válida</p>';  
                }  
            } else if (type === 'instagram') {  
                const embedUrl = getInstagramEmbedUrl(src);  
                if (embedUrl) {  
                    const iframe = document.createElement('iframe');  
                    iframe.src = embedUrl;  
                    iframe.style.width = '100%';  
                    iframe.style.height = '100%';  
                    iframe.style.maxWidth = '450px';  
                    iframe.style.maxHeight = '560px';  
                    iframe.style.border = 'none';  
                    iframe.setAttribute('allowtransparency', 'true');  
                    iframe.setAttribute('scrolling', 'no');  
                    iframe.setAttribute('frameborder', '0');  
                    modalBody.appendChild(iframe);  
                } else {  
                    modalBody.innerHTML = '<p style="color:var(--accent-gold); text-align:center; font-family:\'Cinzel\', serif;">URL de Instagram no válida</p>';  
                }  
            } else if (type === 'video') {  
                const video = document.createElement('video');  
                video.src = src;  
                video.controls = true;  
                video.autoplay = true;  
                video.style.maxWidth = '100%';  
                video.style.maxHeight = '100%';  
                video.setAttribute('controlsList', 'nodownload');  
                modalBody.appendChild(video);  
            } else {  
                const img = document.createElement('img');  
                img.src = src;  
                img.alt = "Imagen del Portafolio";  
                img.style.maxWidth = '100%';  
                img.style.maxHeight = '100%';  
                img.style.objectFit = 'contain';  
                modalBody.appendChild(img);  
            }  
            mediaModal.classList.add('active');  
        }  
  
        function closeMediaModal() {  
            mediaModal.classList.remove('active');  
            const video = modalBody.querySelector('video');  
            if (video) video.pause();  
            setTimeout(() => { modalBody.innerHTML = ''; }, 400);  
        }  
  
        modalClose.addEventListener('click', closeMediaModal);  
        mediaModal.addEventListener('click', (e) => {  
            if (e.target === mediaModal || e.target === modalBody) closeMediaModal();  
        });  
  
        // --- ACCESO Y SEGURIDAD DEL DUEÑO ---  
        const adminLoginTrigger = document.getElementById('admin-login-trigger');  
        const loginModal = document.getElementById('login-modal');  
        const loginModalClose = document.getElementById('login-modal-close');  
        const adminPasswordInput = document.getElementById('admin-password');  
        const btnLoginSubmit = document.getElementById('btn-login-submit');  
        const adminTopBar = document.getElementById('admin-top-bar');  
        const adminLogoutBtn = document.getElementById('admin-logout-btn');  
        const adminConfigBtn = document.getElementById('admin-config-btn');  
  
        adminLoginTrigger.addEventListener('click', () => {  
            adminPasswordInput.value = '';  
            loginModal.classList.add('active');  
            adminPasswordInput.focus();  
        });  
  
        loginModalClose.addEventListener('click', () => {  
            loginModal.classList.remove('active');  
        });  
  
        function doAdminLogin() {  
            const password = adminPasswordInput.value.trim();  
            if (password === securitySettings.password) {  
                isAdmin = true;  
                loginModal.classList.remove('active');  
                document.body.classList.add('admin-active');  
                adminTopBar.style.display = 'flex';  
                renderPortfolio();  
                renderPackages();  
                showNotification("Acceso correcto. Ajustes avanzados activos.");  
            } else {  
                showNotification("Contraseña incorrecta", "error");  
            }  
        }  
  
        btnLoginSubmit.addEventListener('click', doAdminLogin);  
        adminPasswordInput.addEventListener('keydown', (e) => {  
            if (e.key === 'Enter') doAdminLogin();  
        });  
  
        adminLogoutBtn.addEventListener('click', () => {  
            isAdmin = false;  
            document.body.classList.remove('admin-active');  
            adminTopBar.style.display = 'none';  
            renderPortfolio();  
            renderPackages();  
            showNotification("Modo de edición desactivado.");  
        });  
  
        // --- FORMULARIO DE TRABAJOS (ADMIN GALLERY FORM) ---  
        const adminFormModal = document.getElementById('admin-form-modal');  
        const adminFormClose = document.getElementById('admin-form-close');  
        const formHeadline = document.getElementById('form-modal-headline');  
        const formTitle = document.getElementById('form-title');  
        const formDesc = document.getElementById('form-desc');  
        const formCategory = document.getElementById('form-category');  
        const formType = document.getElementById('form-type');  
        const formSrc = document.getElementById('form-src');  
        const formThumbnail = document.getElementById('form-thumbnail');  
        const editItemId = document.getElementById('edit-item-id');  
        const btnFormSave = document.getElementById('btn-form-save');  
        const btnFormCancel = document.getElementById('btn-form-cancel');  
        const formFilePicker = document.getElementById('form-file-picker');  
        const btnFormFileTrigger = document.getElementById('btn-form-file-trigger');  
        const formThumbFilePicker = document.getElementById('form-thumb-file-picker');  
        const btnFormThumbFileTrigger = document.getElementById('btn-form-thumb-file-trigger');  
  
        // Configurar selector de archivos locales  
        btnFormFileTrigger.addEventListener('click', () => formFilePicker.click());  
        setupLocalFileLoader(formFilePicker, formSrc);  
  
        btnFormThumbFileTrigger.addEventListener('click', () => formThumbFilePicker.click());  
        setupLocalFileLoader(formThumbFilePicker, formThumbnail);  
  
        function toggleThumbnailField() {  
            const type = formType.value;  
            const thumbGroup = document.getElementById('form-thumbnail-group');  
            if (type === 'youtube' || type === 'instagram' || type === 'video') {  
                thumbGroup.style.display = 'block';  
            } else {  
                thumbGroup.style.display = 'none';  
            }  
        }  
  
        formType.addEventListener('change', toggleThumbnailField);  
  
        function openAdminForm(item = null) {  
            formFilePicker.value = "";  
            formThumbFilePicker.value = "";  
            if (item) {  
                formHeadline.textContent = "Editar Trabajo";  
                editItemId.value = item.id;  
                formTitle.value = item.title;  
                formDesc.value = item.desc;  
                formCategory.value = item.category;  
                formType.value = item.type;  
                formSrc.value = item.src;  
                formThumbnail.value = item.thumbnail || "";  
            } else {  
                formHeadline.textContent = "Agregar Nuevo Trabajo";  
                editItemId.value = "";  
                formTitle.value = "";  
                formDesc.value = "";  
                formCategory.value = "sesion";  
                formType.value = "image";  
                formSrc.value = "";  
                formThumbnail.value = "";  
            }  
            toggleThumbnailField();  
            adminFormModal.classList.add('active');  
        }  
  
        function closeAdminForm() {  
            adminFormModal.classList.remove('active');  
        }  
  
        adminFormClose.addEventListener('click', closeAdminForm);  
        btnFormCancel.addEventListener('click', closeAdminForm);  
  
        // Presets Rápidos  
        document.querySelectorAll('.preset-btn').forEach(btn => {  
            btn.addEventListener('click', () => {  
                formType.value = btn.getAttribute('data-type');  
                formSrc.value = btn.getAttribute('data-src');  
                toggleThumbnailField();  
                showNotification("Preset multimedia cargado con éxito.");  
            });  
        });  
  
        // Guardar Trabajo  
        btnFormSave.addEventListener('click', async () => {  
            const title = formTitle.value.trim();  
            const desc = formDesc.value.trim();  
            const category = formCategory.value;  
            const type = formType.value;  
            const src = formSrc.value.trim();  
            const thumbnail = formThumbnail.value.trim();  
            const id = editItemId.value;  
  
            if (!title || !desc || !src) {  
                showNotification("Por favor completa todos los campos del formulario.", "error");  
                return;  
            }  
  
            const itemData = { title, desc, category, type, src, thumbnail };  
  
            if (useFirebase) {  
                try {  
                    const portfolioCol = collection(db, 'artifacts', appId, 'public', 'data', 'portfolio');  
                    if (id) {  
                        await setDoc(doc(portfolioCol, id), itemData);  
                        showNotification("Cambios sincronizados en la nube.");  
                    } else {  
                        await addDoc(portfolioCol, itemData);  
                        showNotification("Trabajo agregado con éxito en la nube.");  
                    }  
                } catch (e) {  
                    showNotification("Falla al guardar en base de datos remota.", "error");  
                }  
            } else {  
                if (id) {  
                    const index = portfolioItems.findIndex(i => i.id === id);  
                    if (index !== -1) portfolioItems[index] = { id, ...itemData };  
                    showNotification("Trabajo editado localmente.");  
                } else {  
                    portfolioItems.push({ id: 'local_' + Date.now(), ...itemData });  
                    showNotification("Trabajo creado localmente.");  
                }  
                renderPortfolio();  
            }  
            closeAdminForm();  
        });  
  
        // Eliminar Trabajo  
        async function deleteItem(id) {  
            showConfirmDialog(  
                "¿Eliminar este trabajo?",  
                "Esta acción quitará de forma permanente el elemento del portafolio.",  
                async () => {  
                    if (useFirebase) {  
                        try {  
                            const docRef = doc(db, 'artifacts', appId, 'public', 'data', 'portfolio', id);  
                            await deleteDoc(docRef);  
                            showNotification("Elemento eliminado de la nube.");  
                        } catch (e) {  
                            showNotification("Error al eliminar.", "error");  
                        }  
                    } else {  
                        portfolioItems = portfolioItems.filter(item => item.id !== id);  
                        renderPortfolio();  
                        showNotification("Elemento quitado localmente.");  
                    }  
                }  
            );  
        }  
  
        // --- FORMULARIO DE PAQUETES (ADMIN PACKAGE FORM) ---  
        const adminPackageModal = document.getElementById('admin-package-modal');  
        const adminPackageClose = document.getElementById('admin-package-close');  
        const packageModalHeadline = document.getElementById('package-modal-headline');  
        const pformTitle = document.getElementById('pform-title');  
        const pformPrice = document.getElementById('pform-price');  
        const pformDesc = document.getElementById('pform-desc');  
        const pformFeatures = document.getElementById('pform-features');  
        const pformCategory = document.getElementById('pform-category');  
        const pformFeatured = document.getElementById('pform-featured');  
        const editPackageId = document.getElementById('edit-package-id');  
        const btnPackageSave = document.getElementById('btn-package-save');  
        const btnPackageCancel = document.getElementById('btn-package-cancel');  
  
        function openAdminPackageForm(pkg = null) {  
            if (pkg) {  
                packageModalHeadline.textContent = "Editar Paquete";  
                editPackageId.value = pkg.id;  
                pformTitle.value = pkg.title;  
                pformPrice.value = pkg.price;  
                pformDesc.value = pkg.desc;  
                  
                if (Array.isArray(pkg.features)) {  
                    pformFeatures.value = pkg.features.join('\n');  
                } else {  
                    pformFeatures.value = pkg.features || "";  
                }  
                pformCategory.value = pkg.category;  
                pformFeatured.value = pkg.featured;  
            } else {  
                packageModalHeadline.textContent = "Crear Nuevo Paquete";  
                editPackageId.value = "";  
                pformTitle.value = "";  
                pformPrice.value = "";  
                pformDesc.value = "";  
                pformFeatures.value = "";  
                pformCategory.value = "sesion";  
                pformFeatured.value = "no";  
            }  
            adminPackageModal.classList.add('active');  
        }  
  
        function closeAdminPackageForm() {  
            adminPackageModal.classList.remove('active');  
        }  
  
        adminPackageClose.addEventListener('click', closeAdminPackageForm);  
        btnPackageCancel.addEventListener('click', closeAdminPackageForm);  
  
        // Guardar Paquete  
        btnPackageSave.addEventListener('click', async () => {  
            const title = pformTitle.value.trim();  
            const price = pformPrice.value.trim();  
            const desc = pformDesc.value.trim();  
            const rawFeatures = pformFeatures.value;  
            const category = pformCategory.value;  
            const featured = pformFeatured.value;  
            const id = editPackageId.value;  
  
            if (!title || !price || !desc || !rawFeatures) {  
                showNotification("Por favor completa los campos del paquete.", "error");  
                return;  
            }  
  
            const features = rawFeatures.split('\n').map(f => f.trim()).filter(f => f !== "");  
            const pkgData = { title, price, desc, features, category, featured };  
  
            if (useFirebase) {  
                try {  
                    const packagesCol = collection(db, 'artifacts', appId, 'public', 'data', 'packages');  
                    if (id) {  
                        await setDoc(doc(packagesCol, id), pkgData);  
                        showNotification("Paquete guardado en la nube.");  
                    } else {  
                        await addDoc(packagesCol, pkgData);  
                        showNotification("Nuevo paquete guardado en la nube.");  
                    }  
                } catch (e) {  
                    showNotification("Error de conexión remota.", "error");  
                }  
            } else {  
                if (id) {  
                    const index = packagesItems.findIndex(p => p.id === id);  
                    if (index !== -1) packagesItems[index] = { id, ...pkgData };  
                    showNotification("Paquete guardado en memoria local.");  
                } else {  
                    packagesItems.push({ id: 'pkg_' + Date.now(), ...pkgData });  
                    showNotification("Nuevo paquete guardado.");  
                }  
                renderPackages();  
            }  
            closeAdminPackageForm();  
        });  
  
        // Eliminar Paquete  
        function deletePackageItem(id) {  
            showConfirmDialog(  
                "¿Eliminar este paquete?",  
                "Esta acción quitará de forma permanente el paquete de la lista de tarifas.",  
                async () => {  
                    if (useFirebase) {  
                        try {  
                            const docRef = doc(db, 'artifacts', appId, 'public', 'data', 'packages', id);  
                            await deleteDoc(docRef);  
                            showNotification("Paquete eliminado de la nube.");  
                        } catch (e) {  
                            showNotification("Error al eliminar.", "error");  
                        }  
                    } else {  
                        packagesItems = packagesItems.filter(p => p.id !== id);  
                        renderPackages();  
                        showNotification("Paquete quitado de la lista.");  
                    }  
                }  
            );  
        }  
  
        // --- SISTEMA DE TABS PARA MODAL DE CONFIGURACIÓN ---  
        const tabBtns = document.querySelectorAll('.settings-tab-btn');  
        const tabContents = document.querySelectorAll('.settings-tab-content');  
  
        tabBtns.forEach(btn => {  
            btn.addEventListener('click', () => {  
                tabBtns.forEach(b => b.classList.remove('active'));  
                tabContents.forEach(c => c.classList.remove('active'));  
                  
                btn.classList.add('active');  
                document.getElementById(btn.getAttribute('data-tab')).classList.add('active');  
            });  
        });  
  
        // --- MODAL DE CONFIGURACIÓN GENERAL ---  
        const adminSettingsModal = document.getElementById('admin-settings-modal');  
        const adminSettingsClose = document.getElementById('admin-settings-close');  
          
        // Tab Redes Inputs  
        const settingsInstagram = document.getElementById('settings-instagram');  
        const settingsTiktok = document.getElementById('settings-tiktok');  
        const settingsWhatsapp = document.getElementById('settings-whatsapp');  
        const settingsEmail = document.getElementById('settings-email');  
          
        // Tab Diseño Inputs  
        const settingsHeroTitle = document.getElementById('settings-hero-title');  
        const settingsHeroSubtitle = document.getElementById('settings-hero-subtitle');  
        const settingsHeroBg = document.getElementById('settings-hero-bg');  
        const settingsHeroFile = document.getElementById('settings-hero-file');  
        const btnHeroFileTrigger = document.getElementById('btn-hero-file-trigger');  
  
        // Tab Seguridad Inputs  
        const settingsPassCurrent = document.getElementById('settings-pass-current');  
        const settingsPassNew = document.getElementById('settings-pass-new');  
        const settingsPassConfirm = document.getElementById('settings-pass-confirm');  
  
        const btnSettingsSave = document.getElementById('btn-settings-save');  
        const btnSettingsCancel = document.getElementById('btn-settings-cancel');  
  
        // Setup File Trigger para Diseño de Hero  
        btnHeroFileTrigger.addEventListener('click', () => settingsHeroFile.click());  
        setupLocalFileLoader(settingsHeroFile, settingsHeroBg);  
  
        adminConfigBtn.addEventListener('click', () => {  
            // Inicializar valores de Redes  
            settingsInstagram.value = contactSettings.instagram;  
            settingsTiktok.value = contactSettings.tiktok;  
            settingsWhatsapp.value = contactSettings.whatsapp;  
            settingsEmail.value = contactSettings.email;  
              
            // Inicializar valores de Diseño Hero  
            settingsHeroTitle.value = pageContentSettings.heroTitle;  
            settingsHeroSubtitle.value = pageContentSettings.heroSubtitle;  
            settingsHeroBg.value = pageContentSettings.heroBg;  
            settingsHeroFile.value = "";  
  
            // Limpiar inputs de Seguridad  
            settingsPassCurrent.value = "";  
            settingsPassNew.value = "";  
            settingsPassConfirm.value = "";  
  
            // Activar primera tab por defecto al abrir  
            tabBtns.forEach(b => b.classList.remove('active'));  
            tabContents.forEach(c => c.classList.remove('active'));  
            tabBtns[0].classList.add('active');  
            tabContents[0].classList.add('active');  
  
            adminSettingsModal.classList.add('active');  
        });  
  
        function closeAdminSettings() {  
            adminSettingsModal.classList.remove('active');  
        }  
  
        adminSettingsClose.addEventListener('click', closeAdminSettings);  
        btnSettingsCancel.addEventListener('click', closeAdminSettings);  
  
        // Guardar Ajustes Generales (Soporta Redes, Diseño del Hero y Seguridad)  
        btnSettingsSave.addEventListener('click', async () => {  
            // 1. Procesar Redes  
            const instagram = settingsInstagram.value.trim().replace(/^@/, '');  
            const tiktok = settingsTiktok.value.trim().replace(/^@/, '');  
            const whatsapp = settingsWhatsapp.value.trim().replace(/[\s\+\-]/g, '');  
            const email = settingsEmail.value.trim();  
  
            if (!instagram || !tiktok || !whatsapp || !email) {  
                showNotification("Por favor completa todos los campos de contacto.", "error");  
                return;  
            }  
  
            // 2. Procesar Diseño Hero  
            const heroTitle = settingsHeroTitle.value.trim();  
            const heroSubtitle = settingsHeroSubtitle.value.trim();  
            const heroBg = settingsHeroBg.value.trim();  
  
            if (!heroTitle || !heroSubtitle || !heroBg) {  
                showNotification("Por favor completa los campos del diseño de portada.", "error");  
                return;  
            }  
  
            // 3. Procesar Cambio de Contraseña  
            let passwordChangeNeeded = false;  
            const currentPassValue = settingsPassCurrent.value.trim();  
            const newPassValue = settingsPassNew.value.trim();  
            const confirmPassValue = settingsPassConfirm.value.trim();  
  
            if (currentPassValue || newPassValue || confirmPassValue) {  
                if (currentPassValue !== securitySettings.password) {  
                    showNotification("La contraseña actual introducida no es válida.", "error");  
                    return;  
                }  
                if (!newPassValue) {  
                    showNotification("Por favor especifica tu nueva contraseña.", "error");  
                    return;  
                }  
                if (newPassValue !== confirmPassValue) {  
                    showNotification("Las nuevas contraseñas no coinciden entre sí.", "error");  
                    return;  
                }  
                passwordChangeNeeded = true;  
            }  
  
            // Guardar en Estado Local  
            contactSettings = { instagram, tiktok, whatsapp, email };  
            pageContentSettings = { heroTitle, heroSubtitle, heroBg };  
            if (passwordChangeNeeded) {  
                securitySettings.password = newPassValue;  
            }  
  
            // Guardar en Firestore si está disponible  
            if (useFirebase) {  
                try {  
                    const settingsDocRef = doc(db, 'artifacts', appId, 'public', 'data', 'settings', 'contact_info');  
                    const pageContentDocRef = doc(db, 'artifacts', appId, 'public', 'data', 'settings', 'page_content');  
                    const securityDocRef = doc(db, 'artifacts', appId, 'public', 'data', 'settings', 'security');  
  
                    await setDoc(settingsDocRef, contactSettings);  
                    await setDoc(pageContentDocRef, pageContentSettings);  
                    if (passwordChangeNeeded) {  
                        await setDoc(securityDocRef, securitySettings);  
                    }  
                    showNotification("Todos los cambios y ajustes fueron sincronizados.");  
                } catch (e) {  
                    showNotification("Error de escritura en nube.", "error");  
                }  
            } else {  
                updatePublicContactLinks();  
                updateHeroContent();  
                showNotification("Ajustes y diseño actualizados localmente.");  
            }  
  
            closeAdminSettings();  
        });  
  
  
        // ==========================================  
        //  INTEGRACIÓN DE GEMINI API LLM FEATURES  
        // ==========================================  
  
        // --- FUNCIÓN 1 (CLIENTE): GENERAR PROPUESTA DE CONCEPTO CREATIVO ---  
        const btnGenerateConcept = document.getElementById('btn-generate-concept');  
        const aiLoader = document.getElementById('ai-loader');  
        const aiOutputBox = document.getElementById('ai-output-box');  
        const aiOutputContent = document.getElementById('ai-output-content');  
        const btnShareConceptWhatsapp = document.getElementById('btn-share-concept-whatsapp');  
  
        let rawGeneratedConceptText = "";  
  
        btnGenerateConcept.addEventListener('click', async () => {  
            const projectType = document.getElementById('ai-project-type').value;  
            const projectStyle = document.getElementById('ai-project-style').value;  
            const keywords = document.getElementById('ai-project-keywords').value.trim();  
  
            if (!keywords) {  
                showNotification("Por favor, escribe algunas palabras clave o ideas generales.", "error");  
                return;  
            }  
  
            btnGenerateConcept.disabled = true;  
            aiLoader.style.display = 'flex';  
            aiOutputBox.classList.remove('active');  
  
            const systemPrompt = `Eres el director creativo del prestigioso y exclusivo estudio "Raw Sierra Photography & Film". Tu tono al expresarte es increíblemente sofisticado, poético, lujoso y técnico, digno de una agencia visual de clase mundial.  
Crearás una propuesta de concepto de dirección de arte exclusiva, muy estructurada y bellamente detallada, basándote en las especificaciones del usuario. No uses lenguaje genérico ni pidas disculpas; actúa como un experto de la alta moda y el cine independiente. No uses códigos de bloques complejos.`;  
  
            const prompt = `Diseña una propuesta de dirección artística y creativa detallada para el siguiente proyecto:  
- Tipo de Proyecto Visual: ${projectType}  
- Vibe y Estilo Estético: ${projectStyle}  
- Conceptos y Elementos de Entrada del Cliente: "${keywords}"  
  
Escribe la propuesta en un español impecable, estructurado exactamente con los siguientes encabezados de formato Markdown (###):  
### Concepto Artístico Recomendado  
(Describe la metáfora, la atmósfera poética y el núcleo de la historia que contaremos)  
  
### Paleta de Colores & Vestuario  
(Sugiere una paleta de tonos específicos y estilo de ropa/telas para lograr el contraste ideal con el fondo oscuro y elegante de Raw Sierra)  
  
### Dirección de Iluminación y Tomas Clave  
(Proporciona ideas técnicas detalladas de encuadres, ángulos y el tipo de juego de luz -ej. claroscuro, luz difusa dorada-)  
  
### Propuesta Auditiva & Ritmo Cinematográfico  
(Sugiere el tipo de música y ritmo de edición para el montaje, que capture la esencia de la visión)`;  
  
            try {  
                const responseText = await callGemini(prompt, systemPrompt);  
                rawGeneratedConceptText = responseText;  
                  
                aiOutputContent.innerHTML = parseMarkdownToHTML(responseText);  
                  
                aiLoader.style.display = 'none';  
                aiOutputBox.classList.add('active');  
                  
                const whatsappMsg = `Hola Raw Sierra! He diseñado un concepto creativo para mi próximo proyecto usando su IA. Aquí los detalles:\n\n*Proyecto:* ${projectType}\n*Estilo:* ${projectStyle}\n*Ideas:* ${keywords}\n\nMe encantaría cotizar para hacer esto realidad!`;  
                btnShareConceptWhatsapp.href = `https://wa.me/${contactSettings.whatsapp}?text=${encodeURIComponent(whatsappMsg)}`;  
  
                showNotification("¡Concepto visual sofisticado generado con éxito!");  
            } catch (error) {  
                aiLoader.style.display = 'none';  
                showNotification(error.message, "error");  
            } finally {  
                btnGenerateConcept.disabled = false;  
            }  
        });  
  
        // --- FUNCIÓN 2 (ADMINISTRADOR): REDACTOR AUTOMÁTICO DE DESCRIPCIONES DE LUJO ---  
        const btnAiGenerateDesc = document.getElementById('btn-ai-generate-desc');  
  
        btnAiGenerateDesc.addEventListener('click', async () => {  
            const title = formTitle.value.trim();  
            const categoryValue = formCategory.value;  
            const categoryName = getCategoryName(categoryValue);  
  
            if (!title) {  
                showNotification("Por favor, ingresa primero un título para el trabajo.", "error");  
                return;  
            }  
  
            btnAiGenerateDesc.disabled = true;  
            btnAiGenerateDesc.innerHTML = `<i class="fa-solid fa-spinner fa-spin"></i> Redactando...`;  
  
            const systemPrompt = `Eres un redactor publicitario especializado en firmas de lujo, galerías de arte y moda editorial de alta costura. Escribes en español de manera poética, inspiradora, extremadamente refinada y minimalista.`;  
  
            const prompt = `Escribe una única descripción corta de portafolio para un proyecto visual de alta gama.  
- Título del Trabajo: "${title}"  
- Categoría Artística: ${categoryName}  
  
REGLAS DE SALIDA:  
1. Máximo 25 palabras.  
2. Sin comillas exteriores.  
3. Evita palabras trilladas como "capturando" o "esencia". Elige verbos misteriosos y elegantes de iluminación, tiempo o nostalgia artística.  
4. Entrega solamente el texto directo de la descripción.`;  
  
            try {  
                const generatedDesc = await callGemini(prompt, systemPrompt);  
                formDesc.value = generatedDesc.trim().replace(/^"|"$/g, '');  
                showNotification("Descripción premium generada con IA.");  
            } catch (error) {  
                showNotification("Falla al comunicar con la IA. Inténtalo de nuevo.", "error");  
            } finally {  
                btnAiGenerateDesc.disabled = false;  
                btnAiGenerateDesc.innerHTML = `Autoredactar con IA ✨`;  
            }  
        });  
  
  
        // --- INTERACTIVIDAD TECLA ESCAPE PARA CERRAR ---  
        document.addEventListener('keydown', (e) => {  
            if (e.key === 'Escape') {  
                closeMediaModal();  
                closeAdminForm();  
                closeAdminPackageForm();  
                closeAdminSettings();  
                loginModal.classList.remove('active');  
                closeConfirmDialog();  
            }  
        });  
    </script>  
</body>  
</html>  

|  |  |
| - | - |
|  |  |
  
