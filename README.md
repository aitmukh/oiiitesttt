<!DOCTYPE html>
<html lang="kk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aptos Education - Курстар</title>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-blue: #0A66C2; /* Deep blue from "Education" */
            --light-blue: #00C2E0; /* Lighter blue from "Aptos" */
            --accent-orange: #FFA500; /* Orange highlight from "Aptos" */
            --dark-text: #1A202C;
            --light-bg: #F7FAFC;
            --gradient-start: #00ADEF;
            --gradient-end: #00E4B7;
            --card-bg: #FFFFFF;
            --shadow: rgba(0, 0, 0, 0.05);
        }

        body {
            font-family: 'Montserrat', sans-serif;
            margin: 0;
            padding: 0;
            background-color: var(--light-bg);
            color: var(--dark-text);
            line-height: 1.6;
            scroll-behavior: smooth;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        header {
            background: linear-gradient(90deg, var(--gradient-start), var(--gradient-end));
            color: white;
            padding: 20px 0;
            text-align: center;
            box-shadow: 0 4px 15px var(--shadow);
            position: relative;
            overflow: hidden;
        }

        header::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: url('data:image/svg+xml;utf8,<svg width="100%" height="100%" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg"><circle cx="20" cy="20" r="10" fill="rgba(255,255,255,0.1)"/><circle cx="80" cy="50" r="15" fill="rgba(255,255,255,0.1)"/><line x1="10" y1="90" x2="30" y2="70" stroke="rgba(255,255,255,0.1)" stroke-width="2"/><line x1="70" y1="10" x2="90" y2="30" stroke="rgba(255,255,255,0.1)" stroke-width="2"/></svg>') no-repeat center center / cover;
            opacity: 0.3;
            animation: backgroundPan 30s linear infinite;
        }

        @keyframes backgroundPan {
            0% { background-position: 0% 0%; }
            100% { background-position: 100% 100%; }
        }

        .logo-text {
            font-size: 3em;
            font-weight: 700;
            display: inline-block;
            position: relative;
            z-index: 1; /* Ensure text is above pseudo-elements */
        }

        .logo-aptos {
            color: white; /* Initial color, will be overridden by gradient */
            text-shadow: 2px 2px 5px rgba(0,0,0,0.3);
            background: linear-gradient(90deg, #00ADEF, #00E4B7); /* Based on logo's blue/green */
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            position: relative;
            display: inline-block;
        }

        .logo-aptos::after {
            content: '';
            position: absolute;
            background: var(--accent-orange);
            height: 8px; /* Simulate orange streak */
            width: 40%;
            transform: skewX(-20deg) translateX(-50%);
            left: 20%;
            bottom: 25%;
            filter: blur(1px);
        }

        .logo-education {
            color: var(--primary-blue);
            font-size: 0.6em;
            display: block;
            margin-top: -10px;
            font-weight: 600;
        }

        nav {
            background-color: var(--card-bg);
            box-shadow: 0 2px 8px var(--shadow);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        nav ul {
            list-style: none;
            padding: 0;
            margin: 0;
            display: flex;
            justify-content: center;
        }

        nav ul li {
            margin: 0 15px;
        }

        nav ul li a {
            display: block;
            padding: 15px 20px;
            text-decoration: none;
            color: var(--primary-blue);
            font-weight: 600;
            transition: color 0.3s ease, background-color 0.3s ease;
            position: relative;
        }

        nav ul li a::after {
            content: '';
            position: absolute;
            width: 0;
            height: 3px;
            background-color: var(--light-blue);
            left: 50%;
            bottom: 0;
            transform: translateX(-50%);
            transition: width 0.3s ease;
        }

        nav ul li a:hover {
            color: var(--light-blue);
        }

        nav ul li a:hover::after,
        nav ul li a.active::after {
            width: 100%;
        }

        .hero {
            background: url('https://via.placeholder.com/1500x500/00ADEF/FFFFFF?text=Aptos+Education+Hero') no-repeat center center / cover;
            color: white;
            text-align: center;
            padding: 100px 20px;
            position: relative;
            margin-bottom: 40px;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.5); /* Overlay for readability */
        }

        .hero-content {
            position: relative;
            z-index: 1;
        }

        .hero h1 {
            font-size: 3.5em;
            margin-bottom: 20px;
            text-shadow: 3px 3px 8px rgba(0,0,0,0.5);
        }

        .hero p {
            font-size: 1.2em;
            max-width: 800px;
            margin: 0 auto 30px auto;
            text-shadow: 1px 1px 3px rgba(0,0,0,0.3);
        }

        .btn {
            display: inline-block;
            background: linear-gradient(45deg, var(--light-blue), var(--gradient-end));
            color: white;
            padding: 15px 30px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 700;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            box-shadow: 0 5px 15px rgba(0, 228, 183, 0.4);
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(0, 228, 183, 0.6);
        }

        .section-title {
            text-align: center;
            font-size: 2.5em;
            color: var(--primary-blue);
            margin-bottom: 50px;
            position: relative;
        }

        .section-title::after {
            content: '';
            position: absolute;
            width: 80px;
            height: 4px;
            background: linear-gradient(90deg, var(--light-blue), var(--gradient-end));
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            border-radius: 2px;
        }

        .course-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-bottom: 60px;
        }

        .course-card {
            background-color: var(--card-bg);
            border-radius: 15px;
            box-shadow: 0 10px 30px var(--shadow);
            overflow: hidden;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            position: relative;
            border: 1px solid #ebf2f7;
        }

        .course-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.1);
        }

        .course-card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-bottom: 1px solid #eee;
        }

        .course-card-content {
            padding: 25px;
        }

        .course-card h3 {
            font-size: 1.5em;
            color: var(--primary-blue);
            margin-top: 0;
            margin-bottom: 15px;
            min-height: 60px; /* Ensure consistent height */
        }

        .course-card p {
            font-size: 0.95em;
            color: #555;
            margin-bottom: 20px;
            min-height: 50px;
        }

        .course-card .price {
            font-size: 1.3em;
            font-weight: 700;
            color: var(--light-blue);
            margin-bottom: 20px;
            display: block;
        }

        .course-card .btn {
            padding: 10px 20px;
            font-size: 0.9em;
            border-radius: 25px;
            box-shadow: 0 3px 10px rgba(0, 228, 183, 0.3);
        }

        .course-card .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0, 228, 183, 0.5);
        }

        .features {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            margin-bottom: 60px;
        }

        .feature-item {
            text-align: center;
            padding: 30px;
            max-width: 300px;
            flex: 1 1 300px;
            margin: 20px;
            background-color: var(--card-bg);
            border-radius: 15px;
            box-shadow: 0 5px 20px var(--shadow);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            border: 1px solid #ebf2f7;
        }

        .feature-item:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
        }

        .feature-item .icon {
            font-size: 3em;
            color: var(--light-blue);
            margin-bottom: 15px;
        }

        .feature-item h4 {
            font-size: 1.3em;
            color: var(--primary-blue);
            margin-bottom: 10px;
        }

        footer {
            background-color: var(--primary-blue);
            color: white;
            text-align: center;
            padding: 40px 20px;
            margin-top: 60px;
        }

        footer p {
            margin: 0;
            font-size: 0.9em;
        }

        /* Responsive adjustments */
        @media (max-width: 768px) {
            .logo-text {
                font-size: 2.2em;
            }
            .logo-education {
                font-size: 0.7em;
            }
            .hero h1 {
                font-size: 2.5em;
            }
            .hero p {
                font-size: 1em;
            }
            nav ul {
                flex-direction: column;
                align-items: center;
            }
            nav ul li {
                margin: 5px 0;
            }
            .section-title {
                font-size: 2em;
            }
            .course-grid {
                grid-template-columns: 1fr;
            }
            .features {
                flex-direction: column;
                align-items: center;
            }
            .feature-item {
                margin: 10px 0;
            }
        }

        @media (max-width: 480px) {
            .logo-text {
                font-size: 1.8em;
            }
            .logo-aptos::after {
                height: 5px;
                bottom: 20%;
            }
            .logo-education {
                font-size: 0.8em;
            }
            .hero h1 {
                font-size: 2em;
            }
            .hero p {
                font-size: 0.9em;
            }
            .btn {
                padding: 12px 25px;
            }
            .section-title {
                font-size: 1.8em;
            }
            .course-card h3 {
                min-height: auto;
            }
            .course-card p {
                min-height: auto;
            }
        }
    </style>
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const navLinks = document.querySelectorAll('nav ul li a');

            navLinks.forEach(link => {
                link.addEventListener('click', (e) => {
                    e.preventDefault();
                    navLinks.forEach(item => item.classList.remove('active'));
                    link.classList.add('active');
                    const targetId = link.getAttribute('href').substring(1);
                    const targetSection = document.getElementById(targetId);
                    if (targetSection) {
                        window.scrollTo({
                            top: targetSection.offsetTop - 80, // Adjust for fixed nav height
                            behavior: 'smooth'
                        });
                    }
                });
            });

            // Set active link on scroll
            window.addEventListener('scroll', () => {
                let current = '';
                document.querySelectorAll('section').forEach(section => {
                    const sectionTop = section.offsetTop;
                    const sectionHeight = section.clientHeight;
                    if (pageYOffset >= sectionTop - 100) { // Adjust offset
                        current = section.getAttribute('id');
                    }
                });

                navLinks.forEach(link => {
                    link.classList.remove('active');
                    if (link.getAttribute('href').includes(current)) {
                        link.classList.add('active');
                    }
                });
            });
        });
    </script>
</head>
<body>
    <header>
        <div class="container">
            <h1 class="logo-text">
                <span class="logo-aptos">Aptos</span>
                <span class="logo-education">EDUCATION</span>
            </h1>
        </div>
    </header>

    <nav>
        <div class="container">
            <ul>
                <li><a href="#home" class="active">Басты бет</a></li>
                <li><a href="#courses">Курстар</a></li>
                <li><a href="#features">Ерекшеліктер</a></li>
                <li><a href="#contact">Байланыс</a></li>
            </ul>
        </div>
    </nav>

    <section id="home" class="hero">
        <div class="hero-content">
            <h1>БІЛІМІҢДІ ЖАҢА ДЕҢГЕЙГЕ КӨТЕР</h1>
            <p>Aptos Education сапалы онлайн курстар арқылы сіздің әлеуетіңізді ашуға көмектеседі. Бүгіннен бастап дамуды таңда!</p>
            <a href="#courses" class="btn">Курстарды қарау</a>
        </div>
    </section>

    <div class="container">
        <section id="courses">
            <h2 class="section-title">Біздің курстарымыз</h2>
            <div class="course-grid">
                <!-- Course Card 1 -->
                <div class="course-card">
                    <img src="https://via.placeholder.com/400x200/00ADEF/FFFFFF?text=Web+Development" alt="Web Development Course">
                    <div class="course-card-content">
                        <h3>Толыққанды Web әзірлеу</h3>
                        <p>HTML, CSS, JavaScript және заманауи фреймворктармен толыққанды веб-сайттар құруды үйреніңіз.</p>
                        <span class="price">35 000 KZT</span>
                        <a href="#" class="btn">Көбірек білу</a>
                    </div>
                </div>

                <!-- Course Card 2 -->
                <div class="course-card">
                    <img src="https://via.placeholder.com/400x200/00E4B7/FFFFFF?text=Data+Science" alt="Data Science Course">
                    <div class="course-card-content">
                        <h3>Деректер ғылымына кіріспе</h3>
                        <p>Деректерді талдау, машиналық оқыту және Python-ға кірісіңіз.</p>
                        <span class="price">40 000 KZT</span>
                        <a href="#" class="btn">Көбірек білу</a>
                    </div>
                </div>

                <!-- Course Card 3 -->
                <div class="course-card">
                    <img src="https://via.placeholder.com/400x200/FFA500/FFFFFF?text=Graphic+Design" alt="Graphic Design Course">
                    <div class="course-card-content">
                        <h3>Графикалық дизайн негіздері</h3>
                        <p>Adobe Photoshop, Illustrator және Figma арқылы креативті дизайндар жасауды үйреніңіз.</p>
                        <span class="price">30 000 KZT</span>
                        <a href="#" class="btn">Көбірек білу</a>
                    </div>
                </div>

                <!-- Course Card 4 -->
                <div class="course-card">
                    <img src="https://via.placeholder.com/400x200/0A66C2/FFFFFF?text=Mobile+App+Dev" alt="Mobile App Development Course">
                    <div class="course-card-content">
                        <h3>Мобильді қосымшаларды әзірлеу</h3>
                        <p>Flutter немесе React Native көмегімен кросс-платформалық қосымшалар жасауды меңгеріңіз.</p>
                        <span class="price">45 000 KZT</span>
                        <a href="#" class="btn">Көбірек білу</a>
                    </div>
                </div>
            </div>
        </section>

        <section id="features">
            <h2 class="section-title">Неліктен бізді таңдауыңыз керек?</h2>
            <div class="features">
                <div class="feature-item">
                    <div class="icon">🚀</div>
                    <h4>Инновациялық оқыту</h4>
                    <p>Ең жаңа технологиялар мен әдістерді қолданатын заманауи оқыту бағдарламалары.</p>
                </div>
                <div class="feature-item">
                    <div class="icon">👨‍🏫</div>
                    <h4>Тәжірибелі оқытушылар</h4>
                    <p>Өз саласының сарапшылары болып табылатын білікті оқытушылардан үйреніңіз.</p>
                </div>
                <div class="feature-item">
                    <div class="icon">💡</div>
                    <h4>Практикалық білім</h4>
                    <p>Теориялық білімді нақты жобалар арқылы бекітіп, тәжірибе жинақтаңыз.</p>
                </div>
            </div>
        </section>

        <section id="contact">
            <h2 class="section-title">Бізбен байланысыңыз</h2>
            <div style="text-align: center; max-width: 600px; margin: 0 auto; background-color: var(--card-bg); padding: 40px; border-radius: 15px; box-shadow: 0 10px 30px var(--shadow);">
                <p>Сұрақтарыңыз болса немесе қосымша ақпарат қажет болса, бізге хабарласыңыз.</p>
                <p>Электрондық пошта: <a href="mailto:info@aptoseducation.com" style="color: var(--light-blue); text-decoration: none;">info@aptoseducation.com</a></p>
                <p>Телефон: +7 (700) 123-45-67</p>
                <form style="margin-top: 30px; text-align: left;">
                    <div style="margin-bottom: 15px;">
                        <label for="name" style="display: block; margin-bottom: 5px; font-weight: 600;">Аты-жөні:</label>
                        <input type="text" id="name" name="name" style="width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 8px; box-sizing: border-box;" required>
                    </div>
                    <div style="margin-bottom: 15px;">
                        <label for="email" style="display: block; margin-bottom: 5px; font-weight: 600;">Электрондық пошта:</label>
                        <input type="email" id="email" name="email" style="width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 8px; box-sizing: border-box;" required>
                    </div>
                    <div style="margin-bottom: 20px;">
                        <label for="message" style="display: block; margin-bottom: 5px; font-weight: 600;">Хабарламаңыз:</label>
                        <textarea id="message" name="message" rows="5" style="width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 8px; box-sizing: border-box;" required></textarea>
                    </div>
                    <button type="submit" class="btn" style="width: 100%; border: none; cursor: pointer;">Хабарлама жіберу</button>
                </form>
            </div>
        </section>
    </div>

    <footer>
        <div class="container">
            <p>&copy; 2023 Aptos Education. Барлық құқықтар қорғалған.</p>
        </div>
    </footer>
</body>
</html>
