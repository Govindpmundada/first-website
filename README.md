<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kakehashi Advisory | Indo-Japan Strategic Corporate Consulting</title>
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@300;400;700&family=Plus+Jakarta+Sans:wght@300;400;600;800&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --primary: #0F172A; /* Slate navy */
            --accent-red: #BC1B21; /* Crimson red */
            --accent-blue: #1E3A8A; /* Corporate trust blue */
            --text-dark: #1E293B;
            --text-light: #64748B;
            --bg-light: #F8FAFC;
            --white: #FFFFFF;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Plus Jakarta Sans', 'Noto Sans JP', sans-serif;
            color: var(--text-dark);
            background-color: var(--bg-light);
            line-height: 1.6;
        }

        .container {
            max-width: 1140px;
            margin: 0 auto;
            padding: 0 24px;
        }

        /* Navigation */
        nav {
            background: var(--white);
            border-bottom: 1px solid #E2E8F0;
            position: sticky;
            top: 0;
            z-index: 100;
            padding: 20px 0;
        }

        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-weight: 800;
            font-size: 1.35rem;
            color: var(--primary);
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .logo span {
            color: var(--accent-red);
        }

        .logo-sub {
            display: block;
            font-size: 0.7rem;
            color: var(--text-light);
            letter-spacing: 1.5px;
            font-weight: 600;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text-dark);
            font-weight: 600;
            margin-left: 28px;
            font-size: 0.95rem;
            transition: color 0.2s ease;
        }

        .nav-links a:hover {
            color: var(--accent-red);
        }

        .nav-cta {
            background-color: var(--primary);
            color: var(--white) !important;
            padding: 10px 22px;
            border-radius: 4px;
            transition: background-color 0.2s ease !important;
        }

        .nav-cta:hover {
            background-color: var(--accent-red) !important;
        }

        /* Hero Section */
        header {
            background: radial-gradient(circle at top right, rgba(188, 27, 33, 0.04), transparent), var(--white);
            padding: 100px 0 120px 0;
            border-bottom: 1px solid #E2E8F0;
        }

        .hero-grid {
            display: grid;
            grid-template-columns: 1.2fr 0.8fr;
            gap: 60px;
            align-items: center;
        }

        .badge {
            background-color: rgba(188, 27, 33, 0.08);
            color: var(--accent-red);
            font-size: 0.85rem;
            font-weight: 700;
            padding: 6px 16px;
            border-radius: 30px;
            display: inline-block;
            margin-bottom: 24px;
            letter-spacing: 1px;
            text-transform: uppercase;
        }

        h1 {
            font-size: 3.4rem;
            line-height: 1.15;
            color: var(--primary);
            font-weight: 800;
            margin-bottom: 24px;
            letter-spacing: -1px;
        }

        h1 span {
            color: var(--accent-red);
        }

        .hero-desc {
            font-size: 1.15rem;
            color: var(--text-light);
            margin-bottom: 36px;
            max-width: 580px;
        }

        .hero-buttons {
            display: flex;
            gap: 16px;
        }

        .btn {
            display: inline-block;
            padding: 14px 28px;
            border-radius: 6px;
            font-weight: 600;
            text-decoration: none;
            transition: all 0.2s ease;
        }

        .btn-primary {
            background-color: var(--primary);
            color: var(--white);
        }

        .btn-primary:hover {
            background-color: var(--accent-red);
        }

        .btn-secondary {
            background-color: transparent;
            color: var(--primary);
            border: 2px solid var(--primary);
        }

        .btn-secondary:hover {
            background-color: var(--bg-light);
        }

        .hero-corporate-box {
            position: relative;
            background: linear-gradient(135deg, #1E3A8A 0%, #0F172A 100%);
            padding: 40px;
            border-radius: 12px;
            color: var(--white);
            box-shadow: 0 20px 40px rgba(15, 23, 42, 0.1);
        }

        .hero-corporate-box h3 {
            font-size: 1.5rem;
            margin-bottom: 8px;
            font-weight: 700;
        }

        .tagline-jp {
            font-family: 'Noto Sans JP', sans-serif;
            color: rgba(255, 255, 255, 0.7);
            font-size: 0.95rem;
            margin-bottom: 24px;
        }

        .metrics-list {
            list-style: none;
            border-top: 1px solid rgba(255, 255, 255, 0.15);
            padding-top: 20px;
        }

        .metrics-list li {
            margin-bottom: 12px;
            font-size: 0.95rem;
            display: flex;
            align-items: center;
        }

        .metrics-list li::before {
            content: "✓";
            color: #60A5FA;
            font-weight: bold;
            margin-right: 10px;
        }

        /* Sector Focus Banner */
        .sector-banner {
            background-color: var(--primary);
            color: var(--white);
            padding: 40px 0;
        }

        .sector-flex {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 20px;
        }

        .sector-title {
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            color: #94A3B8;
            font-weight: 700;
        }

        .sector-pills {
            display: flex;
            gap: 16px;
            flex-wrap: wrap;
        }

        .sector-pill {
            background-color: rgba(255, 255, 255, 0.08);
            border: 1px solid rgba(255, 255, 255, 0.15);
            padding: 8px 20px;
            border-radius: 4px;
            font-size: 0.95rem;
            font-weight: 600;
            color: var(--white);
        }

        /* Services Section */
        #services {
            padding: 100px 0;
            background-color: var(--bg-light);
        }

        .section-header {
            max-width: 650px;
            margin-bottom: 60px;
        }

        .section-header h2 {
            font-size: 2.25rem;
            color: var(--primary);
            font-weight: 800;
            margin-bottom: 16px;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 30px;
        }

        .service-card {
            background-color: var(--white);
            padding: 40px;
            border-radius: 8px;
            border: 1px solid #E2E8F0;
            transition: all 0.3s ease;
        }

        .service-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(15, 23, 42, 0.06);
            border-color: var(--accent-red);
        }

        .service-icon {
            width: 48px;
            height: 48px;
            background-color: rgba(188, 27, 33, 0.08);
            border-radius: 4px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--accent-red);
            font-weight: 800;
            font-size: 1.1rem;
            margin-bottom: 24px;
        }

        .service-card h3 {
            font-size: 1.25rem;
            margin-bottom: 12px;
            color: var(--primary);
            font-weight: 700;
        }

        .service-card p {
            font-size: 0.95rem;
            color: var(--text-light);
        }

        /* Corporate Leadership / About Section */
        #firm {
            padding: 100px 0;
            background-color: var(--white);
        }

        .grid-firm {
            display: grid;
            grid-template-columns: 1.1fr 0.9fr;
            gap: 60px;
            align-items: center;
        }

        .firm-text p {
            font-size: 1.05rem;
            color: var(--text-dark);
            margin-bottom: 24px;
        }

        /* Executive Leadership Profile Box */
        .leadership-card {
            background-color: var(--bg-light);
            border: 1px solid #E2E8F0;
            border-radius: 12px;
            padding: 36px;
            position: relative;
        }

        .leadership-badge {
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            color: var(--accent-red);
            font-weight: 800;
            margin-bottom: 8px;
            display: block;
        }

        .leadership-card h3 {
            font-size: 1.5rem;
            color: var(--primary);
            font-weight: 800;
        }

        .leadership-title {
            font-size: 0.95rem;
            color: var(--text-light);
            margin-bottom: 20px;
            font-weight: 600;
        }

        .cred-list {
            margin-top: 20px;
            border-top: 1px solid #E2E8F0;
            padding-top: 20px;
        }

        .cred-item {
            display: flex;
            align-items: flex-start;
            margin-bottom: 16px;
        }

        .cred-icon {
            font-size: 1.2rem;
            margin-right: 12px;
            line-height: 1;
        }

        .cred-info h4 {
            font-size: 0.95rem;
            color: var(--primary);
            font-weight: 700;
        }

        .cred-info p {
            font-size: 0.85rem;
            color: var(--text-light);
        }

        /* Contact Section */
        #contact {
            padding: 100px 0;
            background-color: var(--primary);
            color: var(--white);
            text-align: center;
        }

        #contact h2 {
            font-size: 2.25rem;
            font-weight: 800;
            margin-bottom: 16px;
        }

        #contact p {
            color: #94A3B8;
            max-width: 600px;
            margin: 0 auto 40px auto;
        }

        .contact-details {
            display: flex;
            justify-content: center;
            gap: 40px;
            flex-wrap: wrap;
            margin-bottom: 40px;
        }

        .contact-method {
            display: flex;
            align-items: center;
            font-size: 1.1rem;
            font-weight: 600;
        }

        .contact-method span {
            color: var(--accent-red);
            margin-right: 12px;
            font-size: 1.3rem;
        }

        .contact-method a {
            color: var(--white);
            text-decoration: none;
            transition: color 0.2s ease;
        }

        .contact-method a:hover {
            color: var(--accent-red);
        }

        /* Footer */
        footer {
            background-color: #0B0F19;
            color: #64748B;
            padding: 40px 0;
            text-align: center;
            font-size: 0.9rem;
            border-top: 1px solid #1E293B;
        }

        @media (max-width: 992px) {
            .hero-grid, .grid-firm {
                grid-template-columns: 1fr;
                gap: 40px;
            }
            h1 {
                font-size: 2.75rem;
            }
            .sector-flex {
                flex-direction: column;
                align-items: flex-start;
            }
        }

        @media (max-width: 600px) {
            .nav-links {
                display: none;
            }
            h1 {
                font-size: 2.25rem;
            }
            .hero-buttons {
                flex-direction: column;
            }
            .contact-details {
                flex-direction: column;
                gap: 20px;
            }
        }
    </style>
</head>
<body>

    <!-- Corporate Navigation -->
    <nav>
        <div class="container nav-container">
            <div class="logo">
                KAKEHASHI <span>ADVISORY</span>
                <span class="logo-sub">INDO-JAPAN STRATEGIC CONSULTING</span>
            </div>
            <div class="nav-links">
                <a href="#services">Services</a>
                <a href="#firm">About the Firm</a>
                <a href="#contact" class="nav-cta">Corporate Inquiry</a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <header>
        <div class="container hero-grid">
            <div>
                <span class="badge">Cross-Border Business Advisory</span>
                <h1>Bridging Indian & <span>Japanese Enterprise</span></h1>
                <p class="hero-desc">Expert consulting helping Indian and Japanese corporations navigate market entry, identify strategic partners, and execute cross-border deals with confidence.</p>
                <div class="hero-buttons">
                    <a href="#contact" class="btn btn-primary">Schedule Advisory Call</a>
                    <a href="#services" class="btn btn-secondary">Our Capabilities</a>
                </div>
            </div>
            
            <div class="hero-corporate-box">
                <h3>Cross-Border Synergy</h3>
                <p class="tagline-jp">日印ビジネス・コンサルティング</p>
                <ul class="metrics-list">
                    <li>Market entry roadmaps for high-growth sectors</li>
                    <li>N1 level executive deal negotiations</li>
                    <li>Rigorous compliance & regulatory alignment</li>
                    <li>In-depth stakeholder matchmaking</li>
                </ul>
            </div>
        </div>
    </header>

    <!-- Industrial Focus Banner -->
    <section class="sector-banner">
        <div class="container sector-flex">
            <div class="sector-title">Core Industry Expertise</div>
            <div class="sector-pills">
                <span class="sector-pill">Industrial Goods</span>
                <span class="sector-pill">Manufacturing</span>
                <span class="sector-pill">Energy & Transition</span>
                <span class="sector-pill">Automotive</span>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services">
        <div class="container">
            <div class="section-header">
                <h2>Our Advisory Capabilities</h2>
                <p style="color: var(--text-light); font-size: 1.1rem;">End-to-end strategic and operational support for cross-border expansion.</p>
            </div>

            <div class="services-grid">
                <div class="service-card">
                    <div class="service-icon">01</div>
                    <h3>Market Entry Strategy</h3>
                    <p>Tailored roadmaps for Indian companies expanding into Japan and Japanese conglomerates setting up commercial or manufacturing operations in India.</p>
                </div>

                <div class="service-card">
                    <div class="service-icon">02</div>
                    <h3>Business Matchmaking</h3>
                    <p>Connecting aligned corporate stakeholders, joint-venture partners, and local ecosystem leaders across both jurisdictions for sustainable partnerships.</p>
                </div>

                <div class="service-card">
                    <div class="service-icon">03</div>
                    <h3>Negotiation Support</h3>
                    <p>High-stakes cultural, strategic, and linguistic steering to eliminate friction, bridge boardroom expectations, and close complex agreements.</p>
                </div>

                <div class="service-card">
                    <div class="service-icon">04</div>
                    <h3>Legal & Compliance</h3>
                    <p>Navigating cross-border regulatory frameworks, statutory compliance, and corporate governance requirements in both markets.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Firm & Executive Leadership Section -->
    <section id="firm">
        <div class="container">
            <div class="grid-firm">
                <div class="firm-text">
                    <span class="badge">About The Firm</span>
                    <h2 style="font-size: 2.25rem; color: var(--primary); font-weight: 800; margin-bottom: 20px;">Dedicated to Indo-Japan Economic Synergy</h2>
                    
                    <p>Kakehashi Advisory was founded on a singular core mission: to serve as a high-precision bridge (*Kakehashi*) between the industrial powerhouse of India and the technological excellence of Japan.</p>
                    
                    <p>We specialize in dismantling the cultural, regulatory, and linguistic barriers that frequently impede cross-border trade. By combining deep domain knowledge in heavy industry with native-level linguistic execution, our firm enables corporations to execute cross-border strategies with speed and structural clarity.</p>
                </div>

                <!-- Executive Leadership Profile -->
                <div>
                    <div class="leadership-card">
                        <span class="leadership-badge">Executive Leadership</span>
                        <h3>Govind Mundada</h3>
                        <p class="leadership-title">Founder & Chief Executive Officer</p>
                        
                        <p style="font-size: 0.9rem; color: var(--text-dark);">Guiding the firm’s strategic vision and client advisory. Govind brings extensive specialized experience leading Japanese market initiatives across industrial, energy, and automotive corridors.</p>

                        <div class="cred-list">
                            <div class="cred-item">
                                <div class="cred-icon">🎓</div>
                                <div class="cred-info">
                                    <h4>M.Sc. Energy Transition & Governance</h4>
                                    <p>Advanced expertise in energy policy, trade, and sector transition.</p>
                                </div>
                            </div>

                            <div class="cred-item">
                                <div class="cred-icon">🇯🇵</div>
                                <div class="cred-info">
                                    <h4>B.A. Japanese & JLPT N1 Certified</h4>
                                    <p>Highest level of professional Japanese linguistic mastery.</p>
                                </div>
                            </div>

                            <div class="cred-item">
                                <div class="cred-icon">💼</div>
                                <div class="cred-info">
                                    <h4>5+ Years Market Mastery</h4>
                                    <p>Proven track record in cross-border trade facilitation.</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact">
        <div class="container">
            <h2>Initiate a Corporate Consultation</h2>
            <p>Connect with our advisory team to discuss market feasibility, partner matchmaking, or strategic expansion opportunities.</p>
            
            <div class="contact-details">
                <div class="contact-method">
                    <span>📞</span>
                    <a href="tel:+918421902826">+91 84219 02826</a>
                </div>
                <div class="contact-method">
                    <span>✉️</span>
                    <a href="mailto:Govindmundada38@gmail.com">Govindmundada38@gmail.com</a>
                </div>
            </div>

            <a href="mailto:Govindmundada38@gmail.com?subject=Corporate%20Inquiry%20-%20Kakehashi%20Advisory" class="btn btn-primary" style="background-color: var(--accent-red);">Submit Corporate Inquiry</a>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p>&copy; 2026 Kakehashi Advisory Services. All Rights Reserved. | Pune, India</p>
        </div>
    </footer>

</body>
</html>
