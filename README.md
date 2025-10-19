<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Diwali - SuguretaDeep Innovaters</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            box-sizing: border-box;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html, body {
            height: 100%;
            font-family: 'Inter', sans-serif;
            overflow-x: hidden;
        }

        body {
            background: linear-gradient(135deg, #dcfce7 0%, #fef3c7 50%, #fed7aa 100%);
            min-height: 100%;
            position: relative;
        }

        /* Floating Diyas Background */
        .floating-diyas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }

        .diya {
            position: absolute;
            font-size: 2rem;
            opacity: 0.3;
            animation: float 6s ease-in-out infinite;
        }

        .diya:nth-child(1) { top: 10%; left: 10%; animation-delay: 0s; }
        .diya:nth-child(2) { top: 20%; right: 15%; animation-delay: 2s; }
        .diya:nth-child(3) { top: 60%; left: 5%; animation-delay: 4s; }
        .diya:nth-child(4) { bottom: 20%; right: 10%; animation-delay: 1s; }
        .diya:nth-child(5) { top: 40%; left: 80%; animation-delay: 3s; }

        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(5deg); }
        }

        /* Main Container */
        .container {
            position: relative;
            z-index: 2;
            min-height: 100%;
            display: flex;
            flex-direction: column;
        }

        /* Header */
        .header {
            padding: 1.5rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.2);
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            font-size: 1.5rem;
            font-weight: 600;
            color: #92400e;
        }

        .brand-icon {
            font-size: 2rem;
            animation: glow 2s ease-in-out infinite alternate;
        }

        @keyframes glow {
            from { filter: drop-shadow(0 0 5px #fbbf24); }
            to { filter: drop-shadow(0 0 15px #fb923c); }
        }

        .back-btn {
            padding: 0.75rem 1.5rem;
            background: linear-gradient(135deg, #4ade80, #22c55e);
            color: white;
            text-decoration: none;
            border-radius: 25px;
            font-weight: 500;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(74, 222, 128, 0.3);
        }

        .back-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(74, 222, 128, 0.4);
        }

        /* Main Content */
        .main-content {
            flex: 1;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 2rem;
            text-align: center;
        }

        /* Hero Section */
        .hero {
            margin-bottom: 3rem;
        }

        .hero-diya {
            font-size: 5rem;
            margin-bottom: 1.5rem;
            display: inline-block;
            animation: heroGlow 3s ease-in-out infinite;
        }

        @keyframes heroGlow {
            0%, 100% { 
                filter: drop-shadow(0 0 20px #fbbf24);
                transform: scale(1);
            }
            50% { 
                filter: drop-shadow(0 0 40px #fb923c);
                transform: scale(1.05);
            }
        }

        .hero-title {
            font-size: 3rem;
            font-weight: 700;
            background: linear-gradient(135deg, #92400e, #fb923c, #fbbf24);
            background-clip: text;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 1rem;
            animation: fadeInUp 1s ease-out;
        }

        .hero-subtitle {
            font-size: 1.25rem;
            color: #92400e;
            font-weight: 400;
            animation: fadeInUp 1s ease-out 0.3s both;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Message Card */
        .message-card {
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(15px);
            border-radius: 20px;
            padding: 2.5rem;
            margin: 2rem 0;
            max-width: 600px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.3);
            animation: fadeInUp 1s ease-out 0.6s both;
        }

        .message-text {
            font-size: 1.1rem;
            line-height: 1.7;
            color: #374151;
            margin-bottom: 1.5rem;
        }

        .message-icons {
            display: flex;
            justify-content: center;
            gap: 1rem;
            font-size: 1.5rem;
        }

        /* About Section */
        .about-section {
            background: rgba(74, 222, 128, 0.1);
            border-radius: 20px;
            padding: 2rem;
            margin: 2rem 0;
            max-width: 500px;
            animation: fadeInUp 1s ease-out 0.9s both;
        }

        .about-title {
            font-size: 1.5rem;
            font-weight: 600;
            color: #92400e;
            margin-bottom: 1rem;
        }

        .about-text {
            color: #374151;
            line-height: 1.6;
        }

        /* CTA Section */
        .cta-section {
            margin: 3rem 0;
            animation: fadeInUp 1s ease-out 1.2s both;
        }

        .cta-button {
            display: inline-block;
            padding: 1rem 2.5rem;
            background: linear-gradient(135deg, #fb923c, #fbbf24);
            color: white;
            text-decoration: none;
            border-radius: 30px;
            font-size: 1.1rem;
            font-weight: 600;
            transition: all 0.3s ease;
            box-shadow: 0 8px 25px rgba(251, 146, 60, 0.3);
            animation: pulse 2s infinite;
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 35px rgba(251, 146, 60, 0.4);
        }

        @keyframes pulse {
            0%, 100% { box-shadow: 0 8px 25px rgba(251, 146, 60, 0.3); }
            50% { box-shadow: 0 8px 25px rgba(251, 146, 60, 0.5); }
        }

        /* Footer */
        .footer {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            padding: 2rem;
            text-align: center;
            border-top: 1px solid rgba(255, 255, 255, 0.2);
        }

        .footer-brand {
            font-size: 1.1rem;
            font-weight: 500;
            color: #92400e;
            margin-bottom: 1rem;
        }

        .footer-links {
            display: flex;
            justify-content: center;
            gap: 2rem;
            flex-wrap: wrap;
        }

        .footer-link {
            color: #374151;
            text-decoration: none;
            transition: color 0.3s ease;
        }

        .footer-link:hover {
            color: #fb923c;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .header {
                padding: 1rem;
                flex-direction: column;
                gap: 1rem;
            }

            .brand {
                font-size: 1.25rem;
            }

            .hero-title {
                font-size: 2rem;
            }

            .hero-subtitle {
                font-size: 1rem;
            }

            .hero-diya {
                font-size: 4rem;
            }

            .message-card {
                padding: 1.5rem;
                margin: 1rem;
            }

            .about-section {
                padding: 1.5rem;
                margin: 1rem;
            }

            .footer-links {
                flex-direction: column;
                gap: 1rem;
            }
        }

        @media (max-width: 480px) {
            .main-content {
                padding: 1rem;
            }

            .hero-title {
                font-size: 1.5rem;
            }

            .hero-diya {
                font-size: 3rem;
            }

            .message-card {
                padding: 1rem;
            }
        }
    </style>
</head>
<body>
    <div class="floating-diyas">
        <div class="diya">🪔</div>
        <div class="diya">🪔</div>
        <div class="diya">🪔</div>
        <div class="diya">🪔</div>
        <div class="diya">🪔</div>
    </div>

    <div class="container">
        <header class="header">
            <div class="brand">
                <span class="brand-icon">🪔</span>
                SuguretaDeep Innovaters
            </div>
        </header>

        <main class="main-content">
            <section class="hero">
                <div class="hero-diya">🪔</div>
                <h1 class="hero-title">Happy Diwali from<br>SuguretaDeep Innovaters</h1>
                <p class="hero-subtitle">Let's celebrate this Diwali with light, love, and sustainability.</p>
            </section>

            <section class="message-card">
                <p class="message-text">
                    This Diwali, may your life be illuminated with eco-friendly joy, endless prosperity, and pure happiness. Thank you for joining us in celebrating sustainably and lighting the way to a greener future.
                </p>
                <div class="message-icons">
                    <span>🪔</span>
                    <span>🌱</span>
                    <span>✨</span>
                </div>
            </section>

            <section class="about-section">
                <h2 class="about-title">Lighting the Future, Sustainably</h2>
                <p class="about-text">
                    Our biodegradable diyas and eco-friendly celebration products help you honor traditions while protecting our planet. Every light you kindle with us is a step towards sustainable festivities.
                </p>
            </section>

            <section class="cta-section">
                <a href="#" class="cta-button">Comming Soon</a>
            </section>
        </main>

        <footer class="footer">
            <div class="footer-brand">
                Lighting the way to sustainable celebrations 🌱
            </div>
            <div class="footer-links">
                <a href="#" class="footer-link">Contact Us</a>
                <a href="#" class="footer-link">Instagram</a>
                <a href="#" class="footer-link">Facebook</a>
                <a href="#" class="footer-link">WhatsApp</a>
            </div>
        </footer>
    </div>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'990d55612039abaa',t:'MTc2MDg0NjA2MC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>

