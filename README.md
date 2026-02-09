# Empirelitteraire
Histoires et consorts 
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Échos du Quotidien | Mon Blog Personnel</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary-color: #4a6fa5;
            --secondary-color: #166088;
            --accent-color: #e67e22;
            --light-color: #f8f9fa;
            --dark-color: #343a40;
            --gray-color: #6c757d;
            --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            --radius: 8px;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: #f5f7fb;
            background-image: linear-gradient(to bottom, #ffffff 0%, #f8f9ff 100%);
        }

        header {
            background: linear-gradient(135deg, var(--secondary-color), var(--primary-color));
            color: white;
            padding: 2rem 0;
            text-align: center;
            box-shadow: var(--shadow);
            position: relative;
            overflow: hidden;
        }

        header::before {
            content: "";
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, rgba(255,255,255,0) 70%);
            transform: rotate(30deg);
        }

        .header-content {
            position: relative;
            z-index: 2;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 1.5rem;
        }

        h1 {
            font-size: 3.5rem;
            margin-bottom: 0.5rem;
            text-shadow: 0 2px 4px rgba(0,0,0,0.2);
            letter-spacing: -0.5px;
        }

        .subtitle {
            font-size: 1.25rem;
            opacity: 0.9;
            max-width: 600px;
            margin: 0 auto 1.5rem;
        }

        nav {
            background-color: white;
            box-shadow: var(--shadow);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: center;
            padding: 0 1.5rem;
        }

        .nav-links {
            display: flex;
            list-style: none;
        }

        .nav-links li {
            margin: 0;
        }

        .nav-links a {
            display: block;
            padding: 1rem 1.5rem;
            text-decoration: none;
            color: var(--secondary-color);
            font-weight: 600;
            transition: all 0.3s ease;
            position: relative;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-size: 0.9rem;
        }

        .nav-links a:hover, 
        .nav-links a:focus {
            color: var(--accent-color);
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            width: 0;
            height: 3px;
            background-color: var(--accent-color);
            transition: all 0.3s ease;
            transform: translateX(-50%);
        }

        .nav-links a:hover::after {
            width: 70%;
        }

        .container {
            display: flex;
            max-width: 1200px;
            margin: 2.5rem auto;
            padding: 0 1.5rem;
            gap: 2rem;
        }

        main {
            flex: 3;
            min-width: 0;
        }

        aside {
            flex: 1;
            background: white;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            padding: 1.8rem;
            align-self: flex-start;
            position: sticky;
            top: 2rem;
            height: fit-content;
        }

        .post {
            background: white;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            margin-bottom: 2.5rem;
            overflow: hidden;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .post:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.15);
        }

        .post-header {
            padding: 1.8rem;
            border-bottom: 1px solid #eee;
        }

        .post-title {
            font-size: 2.2rem;
            color: var(--secondary-color);
            margin-bottom: 0.5rem;
            line-height: 1.3;
        }

        .post-meta {
            display: flex;
            color: var(--gray-color);
            font-size: 0.95rem;
            margin-top: 0.5rem;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .post-meta span {
            display: flex;
            align-items: center;
        }

        .post-meta span::before {
            content: "";
            display: inline-block;
            width: 6px;
            height: 6px;
            background-color: var(--accent-color);
            border-radius: 50%;
            margin-right: 8px;
        }

        .post-content {
            padding: 1.8rem;
            line-height: 1.7;
        }

        .post-content p {
            margin-bottom: 1rem;
        }

        .read-more {
            display: inline-block;
            background: var(--primary-color);
            color: white;
            padding: 0.5rem 1.2rem;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 600;
            margin-top: 1rem;
            transition: all 0.3s ease;
            border: 2px solid var(--primary-color);
        }

        .read-more:hover {
            background: transparent;
            color: var(--primary-color);
            transform: translateX(5px);
        }

        .author-box {
            text-align: center;
            padding-bottom: 1.5rem;
            border-bottom: 1px solid #eee;
            margin-bottom: 1.5rem;
        }

        .author-img {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            object-fit: cover;
            border: 3px solid var(--primary-color);
            margin: 0 auto 1rem;
            display: block;
            background: var(--primary-color);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            font-size: 2.5rem;
        }

        .author-name {
            font-size: 1.4rem;
            font-weight: 700;
            margin: 0.5rem 0;
            color: var(--secondary-color);
        }

        .author-bio {
            color: var(--gray-color);
            font-size: 0.95rem;
        }

        .social-links {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-top: 1rem;
        }

        .social-links a {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background: var(--light-color);
            color: var(--secondary-color);
            text-decoration: none;
            font-weight: bold;
            transition: all 0.3s ease;
            border: 1px solid #ddd;
        }

        .social-links a:hover {
            background: var(--primary-color);
            color: white;
            transform: translateY(-3px);
        }

        .categories {
            margin-top: 2rem;
        }

        .sidebar-title {
            font-size: 1.5rem;
            color: var(--secondary-color);
            margin-bottom: 1.2rem;
            padding-bottom: 0.5rem;
            border-bottom: 2px solid var(--accent-color);
            display: inline-block;
        }

        .categories ul {
            list-style: none;
            padding-left: 0.5rem;
        }

        .categories li {
            padding: 0.6rem 0;
            border-bottom: 1px solid #f0f0f0;
        }

        .categories a {
            text-decoration: none;
            color: var(--dark-color);
            transition: all 0.3s ease;
            display: block;
            padding-left: 0.5rem;
        }

        .categories a:hover {
            color: var(--accent-color);
            padding-left: 1rem;
        }

        .categories li::before {
            content: "•";
            color: var(--accent-color);
            font-weight: bold;
            display: inline-block;
            width: 1em;
            margin-left: -1em;
        }

        footer {
            background: linear-gradient(135deg, var(--secondary-color), #0d4a6b);
            color: rgba(255, 255, 255, 0.85);
            text-align: center;
            padding: 2rem 1.5rem;
            margin-top: 2rem;
        }

        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
        }

        .copyright {
            font-size: 0.95rem;
            margin-top: 0.5rem;
        }

        @media (max-width: 900px) {
            .container {
                flex-direction: column;
            }
            
            aside {
                position: static;
                width: 100%;
            }
            
            h1 {
                font-size: 2.8rem;
            }
        }

        @media (max-width: 600px) {
            .nav-links {
                flex-direction: column;
            }
            
            .nav-links a {
                padding: 0.8rem 1rem;
                text-align: center;
            }
            
            h1 {
                font-size: 2.3rem;
            }
            
            .subtitle {
                font-size: 1.1rem;
            }
            
            .post-title {
                font-size: 1.9rem;
            }
            
            .container {
                margin: 1.5rem auto;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="header-content">
            <h1>Échos du Quotidien</h1>
            <p class="subtitle">Un regard personnel sur la technologie, les voyages et les petites joies de la vie</p>
        </div>
    </header>

    <nav>
        <div class="nav-container">
            <ul class="nav-links">
                <li><a href="#">Accueil</a></li>
                <li><a href="#">Voyages</a></li>
                <li><a href="#">Technologie</a></li>
                <li><a href="#">Photographie</a></li>
                <li><a href="#">Lectures</a></li>
                <li><a href="#">À propos</a></li>
                <li><a href="#">Contact</a></li>
            </ul>
        </div>
    </nav>

    <div class="container">
        <main>
            <article class="post">
                <div class="post-header">
                    <h2 class="post-title">Voyage à Kyoto : Entre tradition et modernité</h2>
                    <div class="post-meta">
                        <span>10 février 2026</span>
                        <span>Voyages, Culture</span>
                        <span>Par Sophie Martin</span>
                    </div>
                </div>
                <div class="post-content">
                    <p>Kyoto, l'ancienne capitale du Japon, est une ville qui respire l'histoire à chaque coin de rue. Lors de mon séjour de deux semaines, j'ai eu l'occasion d'explorer des temples séculaires, de marcher dans les ruelles pavées de Gion et de contempler les cerisiers en fleurs dans le parc Maruyama.</p>
                    <p>Le contraste fascinant entre les sanctuaires anciens et l'architecture moderne crée une atmosphère unique. J'ai particulièrement apprécié ma visite au temple Fushimi Inari, avec ses milliers de torii vermillon qui serpentent à flanc de montagne. Se lever avant l'aube pour éviter les foules a rendu l'expérience encore plus magique.</p>
                    <p>La gastronomie kyotoïte est tout aussi remarquable. Des kaiseki raffinés aux modestes yudofu (tofu bouilli) des temples bouddhistes, chaque repas raconte une histoire. Sans oublier le matcha, dont la cérémonie traditionnelle m'a profondément touchée par sa simplicité et sa profondeur spirituelle.</p>
                    <a href="#" class="read-more">Lire la suite</a>
                </div>
            </article>

            <article class="post">
                <div class="post-header">
                    <h2 class="post-title">Intelligence artificielle : vers une collaboration humain-machine ?</h2>
                    <div class="post-meta">
                        <span>5 février 2026</span>
                        <span>Technologie, Réflexion</span>
                        <span>Par Sophie Martin</span>
                    </div>
                </div>
                <div class="post-content">
                    <p>Ces derniers mois, l'évolution de l'intelligence artificielle a suscité de nombreuses discussions sur l'avenir du travail et de la créativité. Plutôt que de craindre une substitution totale de l'humain par la machine, je vois émerger des opportunités passionnantes de collaboration.</p>
                    <p>Lors de ma dernière expérience avec des outils d'IA générative, j'ai été impressionnée par leur capacité à m'aider dans mes recherches et à m'inspirer pour mes écrits. L'IA n'a pas remplacé ma voix d'auteur, mais elle m'a permis de gagner du temps sur les tâches répétitives et de me concentrer sur l'essentiel : la narration et l'émotion.</p>
                    <p>Je crois fermement que l'avenir appartient à ceux qui sauront intégrer ces technologies tout en préservant ce qui fait notre humanité : l'empathie, la pensée critique et la capacité à créer des liens authentiques. L'IA devrait être un outil au service de notre créativité, non son remplaçant.</p>
                    <a href="#" class="read-more">Lire la suite</a>
                </div>
            </article>
        </main>

        <aside>
            <div class="author-box">
                <div class="author-img">S</div>
                <h3 class="author-name">Sophie Martin</h3>
                <p class="author-bio">Photographe passionnée et globe-trotteuse dans l'âme. J'aime partager mes réflexions sur la technologie, les voyages et les rencontres qui façonnent notre quotidien.</p>
                <div class="social-links">
                    <a href="#" aria-label="Twitter">T</a>
                    <a href="#" aria-label="Instagram">I</a>
                    <a href="#" aria-label="GitHub">G</a>
                    <a href="#" aria-label="LinkedIn">L</a>
                </div>
            </div>

            <div class="categories">
                <h3 class="sidebar-title">Catégories</h3>
                <ul>
                    <li><a href="#">Voyages (12)</a></li>
                    <li><a href="#">Technologie (8)</a></li>
                    <li><a href="#">Photographie (15)</a></li>
                    <li><a href="#">Lectures (7)</a></li>
                    <li><a href="#">Recettes (5)</a></li>
                    <li><a href="#">Réflexions (10)</a></li>
                </ul>
            </div>

            <div class="categories">
                <h3 class="sidebar-title">Articles récents</h3>
                <ul>
                    <li><a href="#">Mes carnets de voyage numériques</a></li>
                    <li><a href="#">La lenteur comme philosophie de vie</a></li>
                    <li><a href="#">Découverte de Lisbonne en hiver</a></li>
                    <li><a href="#">Pourquoi je suis revenue au film argentique</a></li>
                    <li><a href="#">Mes applications préférées pour écrire</a></li>
                </ul>
            </div>
        </aside>
    </div>

    <footer>
        <div class="footer-content">
            <p>Échos du Quotidien © 2026 | Un blog personnel dédié aux curieux de la vie</p>
            <p class="copyright">Conçu avec ❤️ et HTML/CSS | Tous droits réservés</p>
        </div>
    </footer>
</body>
</html>
