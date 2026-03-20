# ahuja-generators
We deal in all silent generator work Pan India
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ahuja Generators | Silent Diesel Generators & Services - Pan India</title>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #1a1a2e;
            --secondary: #16213e;
            --accent: #e94560;
            --gold: #ffd700;
            --light: #f8f9fa;
            --dark: #0f0f1a;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: var(--dark);
            color: var(--light);
            overflow-x: hidden;
        }

        /* Animated Background */
        .bg-animation {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            background: linear-gradient(135deg, #0f0f1a 0%, #1a1a2e 50%, #16213e 100%);
        }

        .bg-animation::before {
            content: '';
            position: absolute;
            width: 200%;
            height: 200%;
            top: -50%;
            left: -50%;
            background: radial-gradient(circle, rgba(233, 69, 96, 0.1) 0%, transparent 50%),
                        radial-gradient(circle, rgba(255, 215, 0, 0.05) 0%, transparent 50%);
            animation: pulse 15s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: translate(0, 0) scale(1); }
            50% { transform: translate(25%, 25%) scale(1.1); }
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 1rem 5%;
            background: rgba(15, 15, 26, 0.95);
            backdrop-filter: blur(10px);
            z-index: 1000;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid rgba(233, 69, 96, 0.3);
        }

        .logo-container {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .logo-img {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, var(--gold) 0%, var(--accent) 100%);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            box-shadow: 0 0 20px rgba(255, 215, 0, 0.4);
            animation: glow-logo 3s ease-in-out infinite alternate;
        }

        @keyframes glow-logo {
            from { box-shadow: 0 0 20px rgba(255, 215, 0, 0.4); }
            to { box-shadow: 0 0 40px rgba(233, 69, 96, 0.6); }
        }

        .logo-text {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.5rem;
            font-weight: 900;
            color: var(--gold);
            text-decoration: none;
            line-height: 1.2;
        }

        .logo-subtext {
            font-size: 0.7rem;
            color: var(--accent);
            letter-spacing: 2px;
        }

        .nav-links {
            display: flex;
            gap: 2.5rem;
            list-style: none;
        }

        .nav-links a {
            color: var(--light);
            text-decoration: none;
            font-weight: 500;
            position: relative;
            transition: color 0.3s;
            font-size: 0.95rem;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--accent);
            transition: width 0.3s;
        }

        .nav-links a:hover {
            color: var(--accent);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .mobile-menu {
            display: none;
            flex-direction: column;
            gap: 5px;
            cursor: pointer;
        }

        .mobile-menu span {
            width: 25px;
            height: 3px;
            background: var(--gold);
            transition: 0.3s;
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            padding: 8rem 5% 5rem;
            position: relative;
            gap: 3rem;
        }

        .hero-content {
            flex: 1;
            max-width: 600px;
            z-index: 2;
        }

        .hero h1 {
            font-family: 'Orbitron', sans-serif;
            font-size: clamp(2rem, 5vw, 3.5rem);
            font-weight: 900;
            margin-bottom: 1rem;
            background: linear-gradient(135deg, var(--gold) 0%, var(--accent) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            line-height: 1.2;
            animation: glow 3s ease-in-out infinite alternate;
        }

        @keyframes glow {
            from { filter: drop-shadow(0 0 20px rgba(255, 215, 0, 0.3)); }
            to { filter: drop-shadow(0 0 40px rgba(233, 69, 96, 0.5)); }
        }

        .hero-subtitle {
            font-size: 1.3rem;
            color: rgba(255, 255, 255, 0.9);
            margin-bottom: 1.5rem;
            font-weight: 300;
        }

        .hero-brands {
            display: flex;
            flex-wrap: wrap;
            gap: 0.8rem;
            margin: 1.5rem 0;
        }

        .brand-tag {
            background: rgba(255, 215, 0, 0.15);
            border: 1px solid var(--gold);
            color: var(--gold);
            padding: 0.4rem 1rem;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
            transition: all 0.3s;
        }

        .brand-tag:hover {
            background: var(--gold);
            color: var(--dark);
            transform: translateY(-2px);
        }

        .hero-stats {
            display: flex;
            gap: 2rem;
            margin: 2rem 0;
            flex-wrap: wrap;
        }

        .stat {
            text-align: center;
            padding: 1.2rem;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            border: 1px solid rgba(233, 69, 96, 0.2);
            backdrop-filter: blur(10px);
            min-width: 120px;
            transition: transform 0.3s, border-color 0.3s;
        }

        .stat:hover {
            transform: translateY(-5px);
            border-color: var(--accent);
        }

        .stat-number {
            font-family: 'Orbitron', sans-serif;
            font-size: 2rem;
            color: var(--accent);
            font-weight: 700;
        }

        .stat-label {
            font-size: 0.8rem;
            color: rgba(255, 255, 255, 0.7);
            margin-top: 0.3rem;
        }

        .cta-buttons {
            display: flex;
            gap: 1rem;
            margin-top: 2rem;
            flex-wrap: wrap;
        }

        .btn {
            padding: 1rem 2rem;
            border: none;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--accent) 0%, #ff6b6b 100%);
            color: white;
            box-shadow: 0 10px 30px rgba(233, 69, 96, 0.4);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(233, 69, 96, 0.6);
        }

        .btn-secondary {
            background: transparent;
            color: var(--gold);
            border: 2px solid var(--gold);
        }

        .btn-secondary:hover {
            background: var(--gold);
            color: var(--dark);
            transform: translateY(-3px);
        }

        .hero-image {
            flex: 1;
            max-width: 600px;
            position: relative;
        }

        .hero-image img {
            width: 100%;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5);
            border: 2px solid rgba(255, 215, 0, 0.3);
        }

        .floating-badge {
            position: absolute;
            background: var(--accent);
            color: white;
            padding: 0.8rem 1.2rem;
            border-radius: 10px;
            font-weight: 700;
            box-shadow: 0 10px 30px rgba(233, 69, 96, 0.4);
            animation: float 3s ease-in-out infinite;
        }

        .badge-1 { top: 10%; left: -20px; animation-delay: 0s; }
        .badge-2 { bottom: 20%; right: -20px; animation-delay: 1.5s; background: var(--gold); color: var(--dark); }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        /* Brands Section */
        .brands-section {
            padding: 4rem 5%;
            background: rgba(255, 255, 255, 0.02);
            text-align: center;
        }

        .brands-section h2 {
            font-family: 'Orbitron', sans-serif;
            color: var(--gold);
            margin-bottom: 3rem;
            font-size: 2rem;
        }

        .brands-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 2rem;
            max-width: 1200px;
            margin: 0 auto;
            align-items: center;
        }

        .brand-card {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(255, 215, 0, 0.2);
            border-radius: 15px;
            padding: 1.5rem;
            transition: all 0.3s;
            height: 100px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-family: 'Orbitron', sans-serif;
            font-weight: 700;
            font-size: 1.1rem;
            color: var(--light);
            position: relative;
            overflow: hidden;
        }

        .brand-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 215, 0, 0.2), transparent);
            transition: left 0.5s;
        }

        .brand-card:hover::before {
            left: 100%;
        }

        .brand-card:hover {
            transform: translateY(-5px);
            border-color: var(--accent);
            box-shadow: 0 10px 30px rgba(233, 69, 96, 0.3);
        }

        .brand-cummins { color: #e31937; border-color: #e31937; }
        .brand-kirloskar { color: #00a651; border-color: #00a651; }
        .brand-tata { color: #1e88e5; border-color: #1e88e5; }
        .brand-mahindra { color: #ff6f00; border-color: #ff6f00; }
        .brand-escort { color: #e53935; border-color: #e53935; }
        .brand-eicher { color: #d32f2f; border-color: #d32f2f; }
        .brand-ashok { color: #1976d2; border-color: #1976d2; }

        /* Products Section */
        .products {
            padding: 6rem 5%;
        }

        .section-header {
            text-align: center;
            margin-bottom: 4rem;
        }

        .section-header h2 {
            font-family: 'Orbitron', sans-serif;
            font-size: 2.5rem;
            color: var(--gold);
            margin-bottom: 1rem;
            position: relative;
            display: inline-block;
        }

        .section-header h2::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 60px;
            height: 3px;
            background: var(--accent);
        }

        .section-header p {
            color: rgba(255, 255, 255, 0.7);
            max-width: 600px;
            margin: 1rem auto 0;
        }

        .product-showcase {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 3rem;
            max-width: 1400px;
            margin: 0 auto;
        }

        .product-item {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 20px;
            overflow: hidden;
            border: 1px solid rgba(255, 215, 0, 0.2);
            transition: all 0.4s;
        }

        .product-item:hover {
            transform: translateY(-10px);
            border-color: var(--accent);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4);
        }

        .product-image {
            width: 100%;
            height: 250px;
            overflow: hidden;
            position: relative;
        }

        .product-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .product-item:hover .product-image img {
            transform: scale(1.1);
        }

        .product-brand-tag {
            position: absolute;
            top: 1rem;
            right: 1rem;
            background: var(--accent);
            color: white;
            padding: 0.3rem 1rem;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 700;
        }

        .product-content {
            padding: 1.5rem;
        }

        .product-content h3 {
            font-family: 'Orbitron', sans-serif;
            color: var(--gold);
            margin-bottom: 0.5rem;
            font-size: 1.2rem;
        }

        .product-specs {
            display: flex;
            gap: 1rem;
            margin: 1rem 0;
            flex-wrap: wrap;
        }

        .spec {
            background: rgba(233, 69, 96, 0.2);
            padding: 0.3rem 0.8rem;
            border-radius: 15px;
            font-size: 0.85rem;
            color: var(--accent);
            font-weight: 600;
        }

        .product-content p {
            color: rgba(255, 255, 255, 0.7);
            font-size: 0.9rem;
            line-height: 1.6;
        }

        /* Services Section */
        .services {
            padding: 6rem 5%;
            background: rgba(255, 255, 255, 0.02);
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .service-card {
            background: linear-gradient(135deg, rgba(233, 69, 96, 0.1) 0%, rgba(255, 215, 0, 0.05) 100%);
            border: 1px solid rgba(233, 69, 96, 0.3);
            border-radius: 20px;
            padding: 3rem 2rem;
            position: relative;
            overflow: hidden;
            transition: transform 0.3s;
        }

        .service-card:hover {
            transform: scale(1.02);
        }

        .service-badge {
            position: absolute;
            top: 1rem;
            right: 1rem;
            background: var(--accent);
            color: white;
            padding: 0.5rem 1rem;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 700;
            animation: pulse-badge 2s infinite;
        }

        @keyframes pulse-badge {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        .service-icon {
            font-size: 3.5rem;
            margin-bottom: 1.5rem;
        }

        .service-card h3 {
            font-family: 'Orbitron', sans-serif;
            color: var(--light);
            margin-bottom: 1rem;
            font-size: 1.5rem;
        }

        .service-features {
            list-style: none;
            margin-top: 1.5rem;
        }

        .service-features li {
            padding: 0.5rem 0;
            color: rgba(255, 255, 255, 0.8);
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .service-features li::before {
            content: '✓';
            color: var(--accent);
            font-weight: bold;
        }

        /* Gallery Section */
        .gallery {
            padding: 6rem 5%;
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .gallery-item {
            position: relative;
            border-radius: 15px;
            overflow: hidden;
            border: 2px solid rgba(255, 215, 0, 0.3);
            transition: all 0.4s;
            cursor: pointer;
        }

        .gallery-item:hover {
            transform: scale(1.05);
            border-color: var(--accent);
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.4);
        }

        .gallery-item img {
            width: 100%;
            height: 250px;
            object-fit: cover;
            display: block;
        }

        .gallery-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(to top, rgba(0,0,0,0.9), transparent);
            padding: 2rem 1rem 1rem;
            transform: translateY(100%);
            transition: transform 0.3s;
        }

        .gallery-item:hover .gallery-overlay {
            transform: translateY(0);
        }

        .gallery-overlay h4 {
            color: var(--gold);
            font-family: 'Orbitron', sans-serif;
            margin-bottom: 0.3rem;
        }

        .gallery-overlay p {
            color: rgba(255, 255, 255, 0.8);
            font-size: 0.9rem;
        }

        /* Why Choose Us */
        .features {
            padding: 6rem 5%;
            background: rgba(255, 255, 255, 0.02);
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            max-width: 1000px;
            margin: 0 auto;
        }

        .feature-item {
            text-align: center;
            padding: 2rem;
            background: rgba(255, 255, 255, 0.03);
            border-radius: 15px;
            border: 1px solid rgba(255, 215, 0, 0.1);
            transition: all 0.3s;
        }

        .feature-item:hover {
            border-color: var(--accent);
            transform: translateY(-5px);
        }

        .feature-number {
            font-family: 'Orbitron', sans-serif;
            font-size: 3rem;
            color: var(--accent);
            font-weight: 900;
            margin-bottom: 0.5rem;
        }

        .feature-item h4 {
            color: var(--gold);
            margin-bottom: 0.5rem;
        }

        .feature-item p {
            color: rgba(255, 255, 255, 0.7);
            font-size: 0.9rem;
        }

        /* Contact Section */
        .contact {
            padding: 6rem 5%;
            background: linear-gradient(135deg, rgba(233, 69, 96, 0.1) 0%, rgba(26, 26, 46, 0.5) 100%);
        }

        .contact-container {
            max-width: 1000px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
        }

        .contact-info h3 {
            font-family: 'Orbitron', sans-serif;
            color: var(--gold);
            margin-bottom: 2rem;
            font-size: 1.5rem;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin-bottom: 1.5rem;
            padding: 1rem;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 10px;
            border: 1px solid rgba(255, 215, 0, 0.2);
            transition: all 0.3s;
        }

        .contact-item:hover {
            border-color: var(--accent);
            transform: translateX(10px);
        }

        .contact-icon {
            font-size: 1.5rem;
            width: 50px;
            height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            background: var(--accent);
            border-radius: 50%;
            flex-shrink: 0;
        }

        .contact-details h4 {
            color: var(--light);
            margin-bottom: 0.2rem;
        }

        .contact-details p, .contact-details a {
            color: rgba(255, 255, 255, 0.8);
            text-decoration: none;
            font-size: 0.95rem;
            display: block;
        }

        .contact-details a:hover {
            color: var(--gold);
        }

        .contact-form {
            background: rgba(255, 255, 255, 0.05);
            padding: 2rem;
            border-radius: 20px;
            border: 1px solid rgba(233, 69, 96, 0.3);
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            color: var(--gold);
            font-weight: 500;
        }

        .form-group input,
        .form-group textarea,
        .form-group select {
            width: 100%;
            padding: 1rem;
            background: rgba(255, 255, 255, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 10px;
            color: white;
            font-family: inherit;
            transition: border-color 0.3s;
        }

        .form-group input:focus,
        .form-group textarea:focus,
        .form-group select:focus {
            outline: none;
            border-color: var(--accent);
        }

        .form-group textarea {
            resize: vertical;
            min-height: 120px;
        }

        /* Footer */
        footer {
            background: var(--dark);
            padding: 3rem 5%;
            text-align: center;
            border-top: 1px solid rgba(233, 69, 96, 0.3);
        }

        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
        }

        .footer-logo {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 1rem;
            margin-bottom: 1rem;
        }

        .footer-logo-icon {
            width: 50px;
            height: 50px;
            background: linear-gradient(135deg, var(--gold) 0%, var(--accent) 100%);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
        }

        .footer-logo-text {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.5rem;
            color: var(--gold);
            text-align: left;
        }

        .footer-logo-text small {
            display: block;
            font-size: 0.7rem;
            color: var(--accent);
            letter-spacing: 2px;
        }

        .footer-tagline {
            color: rgba(255, 255, 255, 0.6);
            margin-bottom: 2rem;
        }

        .footer-brands {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin-bottom: 2rem;
            flex-wrap: wrap;
            font-size: 0.9rem;
            color: rgba(255, 255, 255, 0.5);
        }

        .footer-contact {
            display: flex;
            justify-content: center;
            gap: 3rem;
            margin-bottom: 2rem;
            flex-wrap: wrap;
        }

        .footer-contact a {
            color: var(--light);
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 0.5rem;
            transition: color 0.3s;
            font-weight: 600;
        }

        .footer-contact a:hover {
            color: var(--accent);
        }

        .copyright {
            color: rgba(255, 255, 255, 0.4);
            font-size: 0.9rem;
            padding-top: 2rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
        }

        /* Responsive */
        @media (max-width: 968px) {
            .hero {
                flex-direction: column;
                text-align: center;
            }

            .hero-content {
                max-width: 100%;
            }

            .hero-brands {
                justify-content: center;
            }

            .hero-stats {
                justify-content: center;
            }

            .cta-buttons {
                justify-content: center;
            }

            .hero-image {
                max-width: 100%;
            }

            .contact-container {
                grid-template-columns: 1fr;
            }

            .nav-links {
                display: none;
            }

            .mobile-menu {
                display: flex;
            }
        }

        @media (max-width: 768px) {
            .brands-grid {
                grid-template-columns: repeat(2, 1fr);
            }

            .gallery-grid {
                grid-template-columns: 1fr;
            }
        }

        /* Scroll animations */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: opacity 0.6s, transform 0.6s;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body>
    <div class="bg-animation"></div>

    <!-- Navigation -->
    <nav>
        <div class="logo-container">
            <div class="logo-img">⚡</div>
            <div>
                <a href="#" class="logo-text">AHUJA GENERATORS</a>
                <div class="logo-subtext">POWERING INDIA SINCE 2014</div>
            </div>
        </div>
        <ul class="nav-links">
            <li><a href="#home">Home</a></li>
            <li><a href="#brands">Brands</a></li>
            <li><a href="#products">Products</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#gallery">Gallery</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
        <div class="mobile-menu" onclick="toggleMenu()">
            <span></span>
            <span></span>
            <span></span>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-content">
            <h1>AUTHORIZED DEALER OF ALL MAJOR BRANDS</h1>
            <p class="hero-subtitle">Silent Diesel Generators • 24/7 Breakdown Service • Pan India Coverage</p>
            
            <div class="hero-brands">
                <span class="brand-tag">Cummins</span>
                <span class="brand-tag">Kirloskar</span>
                <span class="brand-tag">Tata</span>
                <span class="brand-tag">Mahindra</span>
                <span class="brand-tag">Escort</span>
                <span class="brand-tag">Eicher</span>
                <span class="brand-tag">Ashok Leyland</span>
            </div>

            <div class="hero-stats">
                <div class="stat">
                    <div class="stat-number">15-2000</div>
                    <div class="stat-label">KVA Range</div>
                </div>
                <div class="stat">
                    <div class="stat-number">24/7</div>
                    <div class="stat-label">Service Support</div>
                </div>
                <div class="stat">
                    <div class="stat-number">10+</div>
                    <div class="stat-label">Years Experience</div>
                </div>
            </div>

            <div class="cta-buttons">
                <a href="#contact" class="btn btn-primary">Get Quote Now →</a>
                <a href="tel:7017657454" class="btn btn-secondary">📞 Emergency Service</a>
            </div>
        </div>

        <div class="hero-image">
            <img src="https://kimi-web-img.moonshot.cn/img/5.imimg.com/a3324fb7247b586fc14764502cdbb13ceef01a80.jpg" alt="Silent Diesel Generator - Ashok Leyland">
            <div class="floating-badge badge-1">⚡ 2000 KVA</div>
            <div class="floating-badge badge-2">🔇 Silent</div>
        </div>
    </section>

    <!-- Brands Section -->
    <section class="brands-section" id="brands">
        <h2>AUTHORIZED DEALER OF PREMIUM BRANDS</h2>
        <div class="brands-grid">
            <div class="brand-card brand-cummins">CUMMINS</div>
            <div class="brand-card brand-kirloskar">KIRLOSKAR</div>
            <div class="brand-card brand-tata">TATA</div>
            <div class="brand-card brand-mahindra">MAHINDRA</div>
            <div class="brand-card brand-escort">ESCORT</div>
            <div class="brand-card brand-eicher">EICHER</div>
            <div class="brand-card brand-ashok">ASHOK LEYLAND</div>
        </div>
    </section>

    <!-- Products Section -->
    <section class="products" id="products">
        <div class="section-header fade-in">
            <h2>SILENT GENERATOR RANGE</h2>
            <p>All brands available from 15 KVA to 2000 KVA with complete installation and AMC support</p>
        </div>
        
        <div class="product-showcase">
            <div class="product-item fade-in">
                <div class="product-image">
                    <img src="https://kimi-web-img.moonshot.cn/img/www.cummins.com/1e1aa4107a51d8b4a7fe7dfd9dc998d8b2720e7f.jpg" alt="Cummins Silent Generator">
                    <span class="product-brand-tag">CUMMINS</span>
                </div>
                <div class="product-content">
                    <h3>Cummins Silent DG Set</h3>
                    <div class="product-specs">
                        <span class="spec">15-2000 KVA</span>
                        <span class="spec">Silent</span>
                        <span class="spec">CPCB IV+</span>
                    </div>
                    <p>World-renowned reliability with superior fuel efficiency and lowest noise levels. Available in all ranges with comprehensive warranty.</p>
                </div>
            </div>

            <div class="product-item fade-in">
                <div class="product-image">
                    <img src="https://kimi-web-img.moonshot.cn/img/www.sunbeampower.com/cc0a64f51b9511ad14ab01f33ed4a67ce01d2e90.jpg" alt="Kirloskar Silent Generator">
                    <span class="product-brand-tag">KIRLOSKAR</span>
                </div>
                <div class="product-content">
                    <h3>Kirloskar Green Generator</h3>
                    <div class="product-specs">
                        <span class="spec">15-625 KVA</span>
                        <span class="spec">Silent</span>
                        <span class="spec">Eco-Friendly</span>
                    </div>
                    <p>India's most trusted brand with green technology. High performance engines with excellent after-sales support network.</p>
                </div>
            </div>

            <div class="product-item fade-in">
                <div class="product-image">
                    <img src="https://kimi-web-img.moonshot.cn/img/5.imimg.com/ef5c537be970a1d9fadff9795537738d12bda099.jpg" alt="Tata Silent Generator">
                    <span class="product-brand-tag">TATA</span>
                </div>
                <div class="product-content">
                    <h3>Tata Silent Generator</h3>
                    <div class="product-specs">
                        <span class="spec">25-125 KVA</span>
                        <span class="spec">Silent</span>
                        <span class="spec">Robust</span>
                    </div>
                    <p>Tata's legacy of trust in power generation. Rugged build quality suitable for harsh Indian conditions with minimal maintenance.</p>
                </div>
            </div>

            <div class="product-item fade-in">
                <div class="product-image">
                    <img src="https://kimi-web-img.moonshot.cn/img/www.auzaro.com/fb4b7061c46c4b6dac9ed545bfae94ed0e873289.aspx" alt="Mahindra Powerol Generator">
                    <span class="product-brand-tag">MAHINDRA</span>
                </div>
                <div class="product-content">
                    <h3>Mahindra Powerol</h3>
                    <div class="product-specs">
                        <span class="spec">5-625 KVA</span>
                        <span class="spec">Silent</span>
                        <span class="spec">Fuel Efficient</span>
                    </div>
                    <p>Best-in-class fuel efficiency with lowest operating costs. Perfect for commercial and residential applications.</p>
                </div>
            </div>

            <div class="product-item fade-in">
                <div class="product-image">
                    <img src="https://kimi-web-img.moonshot.cn/img/www.elmotalternators.com/04cff04bd3245f34bc535c839d4651e203f6a145.png" alt="Escorts Silent Generator">
                    <span class="product-brand-tag">ESCORT</span>
                </div>
                <div class="product-content">
                    <h3>Escorts Silent DG</h3>
                    <div class="product-specs">
                        <span class="spec">10-125 KVA</span>
                        <span class="spec">Silent</span>
                        <span class="spec">Compact</span>
                    </div>
                    <p>Compact design with powerful performance. Ideal for small to medium businesses with space constraints.</p>
                </div>
            </div>

            <div class="product-item fade-in">
                <div class="product-image">
                    <img src="https://kimi-web-img.moonshot.cn/img/5.imimg.com/ed802ce1e20466c0e942f1f52f40c80111889361.png" alt="Eicher Silent Generator">
                    <span class="product-brand-tag">EICHER</span>
                </div>
                <div class="product-content">
                    <h3>Eicher TMTL Generator</h3>
                    <div class="product-specs">
                        <span class="spec">5-125 KVA</span>
                        <span class="spec">Silent</span>
                        <span class="spec">Durable</span>
                    </div>
                    <p>Robust engines built for Indian conditions. Excellent load-taking capability with consistent performance.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="services">
        <div class="section-header fade-in">
            <h2>OUR SERVICES</h2>
            <p>Complete power solutions with expert support across India</p>
        </div>

        <div class="services-grid">
            <div class="service-card fade-in">
                <span class="service-badge">24 HRS</span>
                <span class="service-icon">🚨</span>
                <h3>Breakdown Service</h3>
                <p>Rapid response emergency repair service available 24 hours across all India. Our expert technicians reach your location swiftly with genuine spare parts.</p>
                <ul class="service-features">
                    <li>Pan India Coverage</li>
                    <li>Trained Technicians (10+ Years Exp)</li>
                    <li>Genuine Spare Parts</li>
                    <li>Quick Resolution Guaranteed</li>
                </ul>
            </div>

            <div class="service-card fade-in">
                <span class="service-icon">🔧</span>
                <h3>Annual Maintenance</h3>
                <p>Comprehensive AMC packages at comfortable prices to ensure your generator runs smoothly year-round without unexpected breakdowns.</p>
                <ul class="service-features">
                    <li>Scheduled Preventive Maintenance</li>
                    <li>Oil & Filter Changes</li>
                    <li>Performance Optimization</li>
                    <li>Priority Service Support</li>
                </ul>
            </div>

            <div class="service-card fade-in">
                <span class="service-icon">👨‍🔧</span>
                <h3>Expert Installation</h3>
                <p>Professional installation services for all brands with proper foundation, exhaust, and electrical connections as per manufacturer standards.</p>
                <ul class="service-features">
                    <li>Site Assessment</li>
                    <li>Professional Installation</li>
                    <li>Testing & Commissioning</li>
                    <li>Operator Training</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- Gallery Section -->
    <section class="gallery" id="gallery">
        <div class="section-header fade-in">
            <h2>GENERATOR GALLERY</h2>
            <p>Actual silent generators available in stock</p>
        </div>

        <div class="gallery-grid">
            <div class="gallery-item fade-in">
                <img src="https://kimi-web-img.moonshot.cn/img/asunsetevent.com/ea54279fbe374cd7f68673c9d145ea84ddd49d69.webp" alt="Cummins Silent Generator 150 KVA">
                <div class="gallery-overlay">
                    <h4>Cummins 150 KVA</h4>
                    <p>Silent Enclosure • Available in Stock</p>
                </div>
            </div>

            <div class="gallery-item fade-in">
                <img src="https://kimi-web-img.moonshot.cn/img/cdn.ade-power.com/9b2e66c58694875593e9d547a917e3fe86b5e9a2.jpg" alt="Cummins Silent Generator 33 KVA">
                <div class="gallery-overlay">
                    <h4>Cummins 33 KVA</h4>
                    <p>Compact Silent Model • Ready for Delivery</p>
                </div>
            </div>

            <div class="gallery-item fade-in">
                <img src="https://kimi-web-img.moonshot.cn/img/5.imimg.com/33ebca4298384eedbf6145913fcd17397396644d.png" alt="Ashok Leyland Generator">
                <div class="gallery-overlay">
                    <h4>Ashok Leyland 15 KVA</h4>
                    <p>Excel Techno Power Series</p>
                </div>
            </div>

            <div class="gallery-item fade-in">
                <img src="https://kimi-web-img.moonshot.cn/img/www.sunbeampower.com/cc0a64f51b9511ad14ab01f33ed4a67ce01d2e90.jpg" alt="Kirloskar 125 KVA">
                <div class="gallery-overlay">
                    <h4>Kirloskar 125 KVA</h4>
                    <p>Green Generator • Eco Friendly</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Why Choose Us -->
    <section class="features" id="why-us">
        <div class="section-header fade-in">
            <h2>WHY CHOOSE AHUAJA</h2>
            <p>Your trusted partner for power solutions across India</p>
        </div>

        <div class="features-grid">
            <div class="feature-item fade-in">
                <div class="feature-number">7+</div>
                <h4>Premium Brands</h4>
                <p>Authorized dealer of Cummins, Kirloskar, Tata, Mahindra, Escort, Eicher & Ashok Leyland</p>
            </div>
            <div class="feature-item fade-in">
                <div class="feature-number">24/7</div>
                <h4>Emergency Support</h4>
                <p>Round the clock breakdown service with technicians having 10+ years experience</p>
            </div>
            <div class="feature-item fade-in">
                <div class="feature-number">PAN</div>
                <h4>India Coverage</h4>
                <p>Sales and service network covering every state and major city in India</p>
            </div>
            <div class="feature-item fade-in">
                <div class="feature-number">AMC</div>
                <h4>Comfortable Pricing</h4>
                <p>Annual maintenance contracts at very reasonable rates with genuine parts</p>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="section-header fade-in">
            <h2>GET IN TOUCH</h2>
            <p>Ready to power your business? Contact us today for best quotes</p>
        </div>

        <div class="contact-container fade-in">
            <div class="contact-info">
                <h3>Contact Information</h3>
                
                <div class="contact-item">
                    <div class="contact-icon">📞</div>
                    <div class="contact-details">
                        <h4>Phone Numbers</h4>
                        <a href="tel:7017657454">70176 57454</a>
                        <a href="tel:9217157454">92171 57454</a>
                    </div>
                </div>

                <div class="contact-item">
                    <div class="contact-icon">✉️</div>
                    <div class="contact-details">
                        <h4>Email Address</h4>
                        <a href="mailto:ahujagenerators@gmail.com">ahujagenerators@gmail.com</a>
                    </div>
                </div>

                <div class="contact-item">
                    <div class="contact-icon">🕐</div>
                    <div class="contact-details">
                        <h4>Service Hours</h4>
                        <p>24 Hours Emergency Service<br>Pan India Coverage</p>
                    </div>
                </div>

                <div class="contact-item">
                    <div class="contact-icon">🏢</div>
                    <div class="contact-details">
                        <h4>Brands Available</h4>
                        <p>Cummins, Kirloskar, Tata, Mahindra,<br>Escort, Eicher, Ashok Leyland</p>
                    </div>
                </div>
            </div>

            <div class="contact-form">
                <form onsubmit="handleSubmit(event)">
                    <div class="form-group">
                        <label>Your Name *</label>
                        <input type="text" placeholder="Enter your full name" required>
                    </div>
                    <div class="form-group">
                        <label>Phone Number *</label>
                        <input type="tel" placeholder="Enter your phone number" required>
                    </div>
                    <div class="form-group">
                        <label>Brand Preference</label>
                        <select>
                            <option>Any Brand (Best Quote)</option>
                            <option>Cummins</option>
                            <option>Kirloskar</option>
                            <option>Tata</option>
                            <option>Mahindra</option>
                            <option>Escort</option>
                            <option>Eicher</option>
                            <option>Ashok Leyland</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>KVA Requirement</label>
                        <select>
                            <option>15-30 KVA</option>
                            <option>30-50 KVA</option>
                            <option>50-100 KVA</option>
                            <option>100-250 KVA</option>
                            <option>250-500 KVA</option>
                            <option>500-1000 KVA</option>
                            <option>1000+ KVA</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>Requirement Type</label>
                        <select>
                            <option>New Generator Purchase</option>
                            <option>Breakdown Service</option>
                            <option>AMC Contract</option>
                            <option>Spare Parts</option>
                            <option>Rental Generator</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>Message</label>
                        <textarea placeholder="Describe your requirements or site details..."></textarea>
                    </div>
                    <button type="submit" class="btn btn-primary" style="width: 100%; justify-content: center;">Send Inquiry Now →</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="footer-logo">
                <div class="footer-logo-icon">⚡</div>
                <div class="footer-logo-text">
                    AHUJA GENERATORS
                    <small>AUTHORIZED DEALER</small>
                </div>
            </div>
            
            <p class="footer-tagline">Powering India's Future with Silent Reliability</p>
            
            <div class="footer-brands">
                <span>Cummins</span> • 
                <span>Kirloskar</span> • 
                <span>Tata</span> • 
                <span>Mahindra</span> • 
                <span>Escort</span> • 
                <span>Eicher</span> • 
                <span>Ashok Leyland</span>
            </div>
            
            <div class="footer-contact">
                <a href="tel:7017657454">📞 70176 57454</a>
                <a href="tel:9217157454">📞 92171 57454</a>
                <a href="mailto:ahujagenerators@gmail.com">✉️ ahujagenerators@gmail.com</a>
            </div>
            
            <div class="copyright">
                © 2024 Ahuja Generators. All Rights Reserved. | Authorized Dealer of Silent Diesel Generators | Serving All Over India
            </div>
        </div>
    </footer>

    <script>
        // Scroll animations
        const observerOptions = {
            threshold: 0.1,
            rootMargin: "0px 0px -50px 0px"
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));

        // Smooth scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Form submission
        function handleSubmit(e) {
            e.preventDefault();
            alert('Thank you for your inquiry! Our team will contact you shortly.\n\nFor immediate assistance, call:\n70176 57454 or 92171 57454');
            e.target.reset();
        }

        // Mobile menu toggle
        function toggleMenu() {
            const nav = document.querySelector('.nav-links');
            if (nav.style.display === 'flex') {
                nav.style.display = 'none';
            } else {
                nav.style.display = 'flex';
                nav.style.position = 'absolute';
                nav.style.top = '100%';
                nav.style.left = '0';
                nav.style.width = '100%';
                nav.style.background = 'var(--dark)';
                nav.style.flexDirection = 'column';
                nav.style.padding = '2rem';
                nav.style.borderTop = '1px solid var(--accent)';
            }
        }

        // Counter animation
        function animateCounters() {
            const counters = document.querySelectorAll('.stat-number');
            counters.forEach(counter => {
                const target = counter.innerText;
                if (!isNaN(target)) {
                    let current = 0;
                    const increment = target / 50;
                    const timer = setInterval(() => {
                        current += increment;
                        if (current >= target) {
                            counter.innerText = target;
                            clearInterval(timer);
                        } else {
                            counter.innerText = Math.floor(current);
                        }
                    }, 30);
                }
            });
        }

        setTimeout(animateCounters, 500);
    </script>
</body>
</html>
