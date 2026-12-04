<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Наш Discord Сервер</title>
    <style>
        /* Базовые настройки */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            background: radial-gradient(circle at center, #1e1f22 0%, #111214 100%);
            font-family: 'gg sans', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: #f2f3f5;
            overflow-x: hidden;
            position: relative;
        }

        /* --- ФОН: Плавающие звездочки --- */
        .bg-stars {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 0;
            pointer-events: none;
            overflow: hidden;
        }

        .star {
            position: absolute;
            background: rgba(88, 101, 242, 0.4);
            border-radius: 50%;
            box-shadow: 0 0 15px rgba(88, 101, 242, 0.8);
            animation: floatUp linear infinite;
            clip-path: polygon(50% 0%, 61% 35%, 98% 35%, 68% 57%, 79% 91%, 50% 70%, 21% 91%, 32% 57%, 2% 35%, 39% 35%);
        }

        @keyframes floatUp {
            0% { transform: translateY(100vh) rotate(0deg) scale(0.5); opacity: 0; }
            20% { opacity: 0.8; }
            80% { opacity: 0.8; }
            100% { transform: translateY(-10vh) rotate(360deg) scale(1.2); opacity: 0; }
        }

        .star:nth-child(1) { width: 20px; height: 20px; left: 10%; animation-duration: 15s; animation-delay: 0s; }
        .star:nth-child(2) { width: 30px; height: 30px; left: 25%; animation-duration: 20s; animation-delay: 2s; background: rgba(235, 69, 158, 0.3); box-shadow: 0 0 20px rgba(235, 69, 158, 0.6); }
        .star:nth-child(3) { width: 15px; height: 15px; left: 80%; animation-duration: 12s; animation-delay: 4s; }
        .star:nth-child(4) { width: 25px; height: 25px; left: 70%; animation-duration: 18s; animation-delay: 1s; background: rgba(255, 255, 255, 0.2); box-shadow: 0 0 15px rgba(255, 255, 255, 0.5); }
        .star:nth-child(5) { width: 35px; height: 35px; left: 45%; animation-duration: 25s; animation-delay: 7s; background: rgba(88, 101, 242, 0.2); }
        .star:nth-child(6) { width: 18px; height: 18px; left: 90%; animation-duration: 14s; animation-delay: 3s; }
        .star:nth-child(7) { width: 22px; height: 22px; left: 5%; animation-duration: 17s; animation-delay: 6s; background: rgba(235, 69, 158, 0.4); }

        /* Свечение на фоне */
        .glow-spot {
            position: fixed;
            border-radius: 50%;
            filter: blur(150px);
            z-index: 0;
            opacity: 0.4;
            pointer-events: none;
        }
        .glow-1 { width: 50vw; height: 50vw; background: #5865F2; top: -20%; left: -10%; }
        .glow-2 { width: 40vw; height: 40vw; background: #eb459e; bottom: -10%; right: -10%; }

        /* --- ШАПКА САЙТА --- */
        header {
            position: relative;
            z-index: 10;
            width: 100%;
            padding: 20px 40px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            backdrop-filter: blur(10px);
            background: rgba(17, 18, 20, 0.5);
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 800;
            color: #fff;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo-icon {
            width: 30px;
            height: 30px;
            background: #5865F2;
            border-radius: 8px;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .header-links a {
            color: #b5bac1;
            text-decoration: none;
            margin-left: 20px;
            font-weight: 600;
            transition: color 0.3s;
        }

        .header-links a:hover {
            color: #fff;
        }

        /* --- ОСНОВНОЙ КОНТЕНТ --- */
        main {
            position: relative;
            z-index: 10;
            flex: 1;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 40px 20px;
        }

        .presentation-card {
            background: rgba(43, 45, 49, 0.85);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 24px;
            padding: 50px;
            max-width: 1100px;
            width: 100%;
            box-shadow: 0 30px 60px rgba(0, 0, 0, 0.8), 
                        0 0 50px rgba(88, 101, 242, 0.2);
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 40px;
        }

        /* Шапка сервера */
        .server-header {
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
        }

        .server-icon {
            width: 120px;
            height: 120px;
            background: #2b2d31;
            border-radius: 36px;
            display: flex;
            justify-content: center;
            align-items: center;
            margin-bottom: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5), 
                        0 0 30px rgba(88, 101, 242, 0.4);
            border: 2px solid rgba(255, 255, 255, 0.1);
        }
        
        .server-icon svg {
            width: 70px;
            height: 70px;
            filter: drop-shadow(0 0 10px rgba(255,255,255,0.3));
        }

        .server-title {
            font-size: 3rem;
            font-weight: 800;
            margin-bottom: 15px;
            background: linear-gradient(90deg, #ffffff, #b5bac1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            letter-spacing: 2px;
        }

        .server-status {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 1.1rem;
            color: #f2f3f5;
            background: rgba(0, 0, 0, 0.3);
            padding: 8px 20px;
            border-radius: 30px;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        .online-dot {
            width: 12px;
            height: 12px;
            background-color: #23a55a;
            border-radius: 50%;
            box-shadow: 0 0 10px #23a55a;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { box-shadow: 0 0 0 0 rgba(35, 165, 90, 0.7); }
            70% { box-shadow: 0 0 0 10px rgba(35, 165, 90, 0); }
            100% { box-shadow: 0 0 0 0 rgba(35, 165, 90, 0); }
        }

        /* Сетка */
        .content-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            width: 100%;
            align-items: start;
        }

        /* Левая колонка */
        .info-side {
            display: flex;
            flex-direction: column;
            gap: 30px;
        }

        .description {
            font-size: 1.15rem;
            line-height: 1.7;
            color: #b5bac1;
        }

        .features-list {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .feature-item {
            display: flex;
            align-items: center;
            gap: 20px;
            background: rgba(255, 255, 255, 0.03);
            padding: 20px;
            border-radius: 16px;
            border: 1px solid rgba(255, 255, 255, 0.05);
            transition: all 0.3s ease;
        }

        .feature-item:hover {
            background: rgba(255, 255, 255, 0.08);
            transform: translateX(5px);
            border-color: rgba(88, 101, 242, 0.5);
        }

        .feature-icon {
            font-size: 1.8rem;
            background: rgba(88, 101, 242, 0.2);
            width: 55px;
            height: 55px;
            display: flex;
            justify-content: center;
            align-items: center;
            border-radius: 16px;
            color: #5865F2;
        }

        .feature-text h4 {
            margin-bottom: 5px;
            color: #ffffff;
            font-size: 1.1rem;
        }

        .feature-text p {
            font-size: 0.9rem;
            color: #949ba4;
        }

        /* Быстрые ссылки */
        .quick-links {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
            margin-top: 10px;
        }

        .quick-links a {
            color: #b5bac1;
            text-decoration: none;
            font-size: 0.9rem;
            background: rgba(255, 255, 255, 0.05);
            padding: 8px 15px;
            border-radius: 8px;
            transition: all 0.3s;
        }

        .quick-links a:hover {
            background: #5865F2;
            color: white;
        }

        /* --- БЛОК КОНТАКТОВ ДЛЯ СОТРУДНИЧЕСТВА --- */
        .contact-box {
            display: flex;
            align-items: center;
            gap: 20px;
            background: rgba(35, 165, 90, 0.1);
            border: 1px solid rgba(35, 165, 90, 0.3);
            padding: 20px;
            border-radius: 16px;
            transition: all 0.3s ease;
            cursor: pointer;
            text-decoration: none;
            margin-top: 10px;
        }

        .contact-box:hover {
            background: rgba(35, 165, 90, 0.2);
            border-color: #23a55a;
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(35, 165, 90, 0.2);
        }

        .contact-icon {
            width: 50px;
            height: 50px;
            background: rgba(35, 165, 90, 0.2);
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            color: #23a55a;
        }

        .contact-icon svg {
            width: 24px;
            height: 24px;
            fill: currentColor;
        }

        .contact-info h4 {
            color: #ffffff;
            font-size: 1.1rem;
            margin-bottom: 4px;
        }

        .contact-info p {
            color: #23a55a;
            font-weight: 700;
            font-size: 1.1rem;
            letter-spacing: 0.5px;
        }

        /* Правая колонка */
        .widget-side {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .widget-wrapper {
            background: rgba(0, 0, 0, 0.4);
            padding: 15px;
            border-radius: 20px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: inset 0 0 30px rgba(0,0,0,0.6);
            display: flex;
            justify-content: center;
        }

        iframe {
            border-radius: 12px;
            border: none;
            display: block;
            box-shadow: 0 10px 20px rgba(0,0,0,0.3);
        }

        /* Кнопка */
        .join-btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
            padding: 20px 60px;
            font-size: 1.3rem;
            font-weight: 800;
            color: #ffffff;
            text-decoration: none;
            background: linear-gradient(135deg, #5865F2, #4752C4);
            border-radius: 50px;
            box-shadow: 0 10px 30px rgba(88, 101, 242, 0.4);
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            position: relative;
            overflow: hidden;
            z-index: 1;
        }

        .join-btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
            transition: left 0.5s ease;
            z-index: -1;
        }

        .join-btn:hover {
            transform: translateY(-5px) scale(1.03);
            box-shadow: 0 15px 40px rgba(88, 101, 242, 0.8), 
                        0 0 30px rgba(235, 69, 158, 0.6);
            background: linear-gradient(135deg, #4752C4, #5865F2);
        }

        .join-btn:hover::before {
            left: 100%;
        }

        .join-btn svg {
            width: 30px;
            height: 30px;
            fill: currentColor;
        }

        /* --- ПОДВАЛ --- */
        footer {
            position: relative;
            z-index: 10;
            text-align: center;
            padding: 30px;
            color: #949ba4;
            font-size: 0.9rem;
            border-top: 1px solid rgba(255, 255, 255, 0.05);
            background: rgba(17, 18, 20, 0.8);
            backdrop-filter: blur(10px);
        }

        footer a {
            color: #5865F2;
            text-decoration: none;
        }
        footer a:hover {
            text-decoration: underline;
        }

        /* Адаптив */
        @media (max-width: 900px) {
            .content-grid {
                grid-template-columns: 1fr;
            }
            .presentation-card {
                padding: 30px;
            }
            .server-title {
                font-size: 2.2rem;
            }
            header {
                flex-direction: column;
                gap: 15px;
                padding: 20px;
            }
            .header-links a {
                margin: 0 10px;
            }
        }
    </style>
</head>
<body>

    <!-- Фоновые звезды -->
    <div class="bg-stars">
        <div class="star"></div>
        <div class="star"></div>
        <div class="star"></div>
        <div class="star"></div>
        <div class="star"></div>
        <div class="star"></div>
        <div class="star"></div>
    </div>

    <!-- Фоновое свечение -->
    <div class="glow-spot glow-1"></div>
    <div class="glow-spot glow-2"></div>

    <!-- Навигация -->
    <header>
        <div class="logo">
            <div class="logo-icon">
                <svg width="18" height="18" viewBox="0 0 127.14 96.36" fill="white" xmlns="http://www.w3.org/2000/svg">
                    <path d="M107.7,8.07A105.15,105.15,0,0,0,81.47,0a72.06,72.06,0,0,0-3.36,6.83A97.68,97.68,0,0,0,49,6.83,72.37,72.37,0,0,0,45.64,0,105.89,105.89,0,0,0,19.39,8.09C2.79,32.65-1.71,56.6.54,80.21h0A105.73,105.73,0,0,0,32.71,96.36,77.7,77.7,0,0,0,39.6,85.25a68.42,68.42,0,0,1-10.85-5.18c.91-.66,1.8-1.34,2.66-2a75.57,75.57,0,0,0,64.32,0c.87.71,1.76,1.39,2.66,2a68.68,68.68,0,0,1-10.87,5.19,77,77,0,0,0,6.89,11.1A105.25,105.25,0,0,0,126.6,80.22h0C129.24,52.84,122.09,29.11,107.7,8.07ZM42.45,65.69C36.18,65.69,31,60,31,53s5-12.74,11.43-12.74S54,46,53.89,53,48.84,65.69,42.45,65.69Zm42.24,0C78.41,65.69,73.25,60,73.25,53s5-12.74,11.44-12.74S96.2,46,96.12,53,91.08,65.69,84.69,65.69Z"/>
                </svg>
            </div>
            SERVER NAME
        </div>
        <div class="header-links">
            <a href="#">Главная</a>
            <a href="#">О нас</a>
            <a href="#contact">Контакты</a>
        </div>
    </header>

    <!-- Основной контент -->
    <main>
        <div class="presentation-card">
            
            <!-- Шапка сервера -->
            <header class="server-header">
                <div class="server-icon">
                    <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
                        <defs>
                            <linearGradient id="starGradient" x1="0%" y1="0%" x2="100%" y2="100%">
                                <stop offset="0%" stop-color="#ffffff" />
                                <stop offset="50%" stop-color="#b5bac1" />
                                <stop offset="100%" stop-color="#757575" />
                            </linearGradient>
                        </defs>
                        <path d="M50,5 C55,35 65,45 95,50 C65,55 55,65 50,95 C45,65 35,55 5,50 C35,45 45,35 50,5 Z" 
                              fill="url(#starGradient)"/>
                    </svg>
                </div>
                <h1 class="server-title">Наш Discord Сервер</h1>
                <div class="server-status">
                    <span class="online-dot"></span>
                    <span>1,248 Участников</span>
                </div>
            </header>

            <!-- Сетка контента -->
            <div class="content-grid">
                
                <!-- Левая часть -->
                <div class="info-side">
                    <p class="description">
                        Добро пожаловать на наш сервер! Здесь ты найдешь крутое общение, 
                        ежедневные ивенты, розыгрыши и море позитива. Мы ждем именно тебя!
                    </p>

                    <div class="features-list">
                        <div class="feature-item">
                            <div class="feature-icon">🎮</div>
                            <div class="feature-text">
                                <h4>Игровые сборы</h4>
                                <p>Играем вместе каждый вечер</p>
                            </div>
                        </div>
                        <div class="feature-item">
                            <div class="feature-icon">🎁</div>
                            <div class="feature-text">
                                <h4>Розыгрыши</h4>
                                <p>Приятные бонусы для активных</p>
                            </div>
                        </div>
                        <div class="feature-item">
                            <div class="feature-icon">💬</div>
                            <div class="feature-text">
                                <h4>Дружелюбие</h4>
                                <p>Адекватная администрация и чат</p>
                            </div>
                        </div>
                    </div>

                    <!-- Быстрые ссылки -->
                    <div class="quick-links">
                        <a href="#">📜 Правила</a>
                        <a href="#">🎉 Ивенты</a>
                        <a href="#">🛡️ Админы</a>
                        <a href="#">❓ FAQ</a>
                    </div>

                    <!-- БЛОК КОНТАКТОВ -->
                    <a href="https://t.me/doza0047" target="_blank" rel="noopener noreferrer" class="contact-box" id="contact">
                        <div class="contact-icon">
                            <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                <path d="M2.01 21L23 12 2.01 3 2 10l15 2-15 2z"/>
                            </svg>
                        </div>
                        <div class="contact-info">
                            <h4>Сотрудничество и реклама</h4>
                            <p>@doza0047</p>
                        </div>
                    </a>

                </div>

                <!-- Правая часть -->
                <div class="widget-side">
                    <div class="widget-wrapper">
                        <iframe 
                            src="https://discord.com/widget?id=1573686388929331331&theme=dark" 
                            width="350" 
                            height="420" 
                            allowtransparency="true" 
                            frameborder="0" 
                            sandbox="allow-popups allow-popups-to-escape-sandbox allow-same-origin allow-scripts">
                        </iframe>
                    </div>
                </div>

            </div>

            <!-- Кнопка -->
            <a href="https://discord.gg/YcZVBszy" target="_blank" rel="noopener noreferrer" class="join-btn">
                <svg viewBox="0 0 127.14 96.36" xmlns="http://www.w3.org/2000/svg">
                    <path d="M107.7,8.07A105.15,105.15,0,0,0,81.47,0a72.06,72.06,0,0,0-3.36,6.83A97.68,97.68,0,0,0,49,6.83,72.37,72.37,0,0,0,45.64,0,105.89,105.89,0,0,0,19.39,8.09C2.79,32.65-1.71,56.6.54,80.21h0A105.73,105.73,0,0,0,32.71,96.36,77.7,77.7,0,0,0,39.6,85.25a68.42,68.42,0,0,1-10.85-5.18c.91-.66,1.8-1.34,2.66-2a75.57,75.57,0,0,0,64.32,0c.87.71,1.76,1.39,2.66,2a68.68,68.68,0,0,1-10.87,5.19,77,77,0,0,0,6.89,11.1A105.25,105.25,0,0,0,126.6,80.22h0C129.24,52.84,122.09,29.11,107.7,8.07ZM42.45,65.69C36.18,65.69,31,60,31,53s5-12.74,11.43-12.74S54,46,53.89,53,48.84,65.69,42.45,65.69Zm42.24,0C78.41,65.69,73.25,60,73.25,53s5-12.74,11.44-12.74S96.2,46,96.12,53,91.08,65.69,84.69,65.69Z"/>
                </svg>
                Войти на сервер
            </a>

        </div>
    </main>

    <!-- Подвал -->
    <footer>
        <p>&copy; 2024 Название Сервера. Сделано с любовью для комьюнити.</p>
        <p style="margin-top: 5px; font-size: 0.8rem;">
            По вопросам сотрудничества: <a href="https://t.me/doza0047" target="_blank">@doza0047</a>
        </p>
        <p style="margin-top: 15px; font-size: 0.8rem;">
            <a href="#">Политика конфиденциальности</a> • <a href="#">Условия использования</a>
        </p>
    </footer>

</body>
</html># -
