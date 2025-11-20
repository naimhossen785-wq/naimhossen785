<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Card-Based Website</title>
    <style>
        /* Reset and Base Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f5f7fa;
            color: #333;
            line-height: 1.6;
        }

        /* Header Styles */
        header {
            background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
            color: white;
            padding: 2rem 0;
            text-align: center;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
        }

        header h1 {
            font-size: 2.5rem;
            margin-bottom: 0.5rem;
        }

        header p {
            font-size: 1.1rem;
            opacity: 0.9;
            max-width: 600px;
            margin: 0 auto;
        }

        /* Navigation Styles */
        nav {
            background-color: white;
            padding: 1rem 0;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        nav ul {
            display: flex;
            justify-content: center;
            list-style: none;
            max-width: 1200px;
            margin: 0 auto;
        }

        nav li {
            margin: 0 1rem;
        }

        nav a {
            text-decoration: none;
            color: #444;
            font-weight: 500;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            transition: all 0.3s ease;
        }

        nav a:hover {
            background-color: #f0f5ff;
            color: #2575fc;
        }

        /* Main Content Styles */
        main {
            max-width: 1200px;
            margin: 2rem auto;
            padding: 0 1rem;
        }

        .section-title {
            text-align: center;
            margin-bottom: 2rem;
            color: #333;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 60px;
            height: 4px;
            background: linear-gradient(to right, #6a11cb, #2575fc);
            margin: 0.5rem auto;
            border-radius: 2px;
        }

        /* Card Container */
        .cards-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 2rem;
            margin-bottom: 3rem;
        }

        /* Card Styles */
        .card {
            background-color: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 12px 20px rgba(0, 0, 0, 0.15);
        }

        .card-img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }

        .card-content {
            padding: 1.5rem;
        }

        .card-title {
            font-size: 1.3rem;
            margin-bottom: 0.5rem;
            color: #333;
        }

        .card-description {
            color: #666;
            margin-bottom: 1rem;
            font-size: 0.95rem;
        }

        .card-meta {
            display: flex;
            justify-content: space-between;
            color: #888;
            font-size: 0.85rem;
            margin-bottom: 1rem;
        }

        .card-button {
            display: inline-block;
            background: linear-gradient(to right, #6a11cb, #2575fc);
            color: white;
            padding: 0.6rem 1.2rem;
            border-radius: 4px;
            text-decoration: none;
            font-weight: 500;
            transition: all 0.3s ease;
        }

        .card-button:hover {
            opacity: 0.9;
            transform: translateY(-2px);
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
        }

        /* Footer Styles */
        footer {
            background-color: #2c3e50;
            color: white;
            padding: 2rem 0;
            text-align: center;
        }

        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 1rem;
        }

        .footer-links {
            display: flex;
            justify-content: center;
            margin: 1rem 0;
        }

        .footer-links a {
            color: #ddd;
            margin: 0 1rem;
            text-decoration: none;
            transition: color 0.3s ease;
        }

        .footer-links a:hover {
            color: white;
        }

        .copyright {
            margin-top: 1rem;
            color: #aaa;
            font-size: 0.9rem;
        }

        /* Responsive Styles */
        @media (max-width: 768px) {
            nav ul {
                flex-direction: column;
                align-items: center;
            }
            
            nav li {
                margin: 0.3rem 0;
            }
            
            .cards-container {
                grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            }
        }

        @media (max-width: 480px) {
            header h1 {
                font-size: 2rem;
            }
            
            .cards-container {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <header>
        <h1>Card-Based Website</h1>
        <p>Showcasing content in an organized and visually appealing way</p>
    </header>

    <nav>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#portfolio">Portfolio</a></li>
            <li><a href="#blog">Blog</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

    <main>
        <section id="services">
            <h2 class="section-title">Our Services</h2>
            <div class="cards-container">
                <!-- Card 1 -->
                <div class="card">
                    <img src="https://via.placeholder.com/400x200/6a11cb/ffffff?text=Web+Design" alt="Web Design" class="card-img">
                    <div class="card-content">
                        <h3 class="card-title">Web Design</h3>
                        <p class="card-description">Create beautiful, responsive websites that work perfectly on all devices and screen sizes.</p>
                        <div class="card-meta">
                            <span>Starting at $499</span>
                            <span>2-4 weeks</span>
                        </div>
                        <a href="#" class="card-button">Learn More</a>
                    </div>
                </div>

                <!-- Card 2 -->
                <div class="card">
                    <img src="https://via.placeholder.com/400x200/2575fc/ffffff?text=Development" alt="Development" class="card-img">
                    <div class="card-content">
                        <h3 class="card-title">Development</h3>
                        <p class="card-description">Build robust web applications with modern frameworks and best practices.</p>
                        <div class="card-meta">
                            <span>Starting at $999</span>
                            <span>4-8 weeks</span>
                        </div>
                        <a href="#" class="card-button">Learn More</a>
                    </div>
                </div>

                <!-- Card 3 -->
                <div class="card">
                    <img src="https://via.placeholder.com/400x200/2c3e50/ffffff?text=SEO+Optimization" alt="SEO Optimization" class="card-img">
                    <div class="card-content">
                        <h3 class="card-title">SEO Optimization</h3>
                        <p class="card-description">Improve your website's visibility on search engines and drive more organic traffic.</p>
                        <div class="card-meta">
                            <span>Starting at $299/mo</span>
                            <span>Ongoing</span>
                        </div>
                        <a href="#" class="card-button">Learn More</a>
                    </div>
                </div>
            </div>
        </section>

        <section id="portfolio">
            <h2 class="section-title">Our Portfolio</h2>
            <div class="cards-container">
                <!-- Card 1 -->
                <div class="card">
                    <img src="https://via.placeholder.com/400x200/3498db/ffffff?text=E-commerce+Site" alt="E-commerce Site" class="card-img">
                    <div class="card-content">
                        <h3 class="card-title">E-commerce Platform</h3>
                        <p class="card-description">A fully-featured online store with payment processing and inventory management.</p>
                        <div class="card-meta">
                            <span>Completed: Jan 2023</span>
                        </div>
                        <a href="#" class="card-button">View Project</a>
                    </div>
                </div>

                <!-- Card 2 -->
                <div class="card">
                    <img src="https://via.placeholder.com/400x200/2ecc71/ffffff?text=Mobile+App" alt="Mobile App" class="card-img">
                    <div class="card-content">
                        <h3 class="card-title">Fitness Tracking App</h3>
                        <p class="card-description">A mobile application for tracking workouts, nutrition, and fitness goals.</p>
                        <div class="card-meta">
                            <span>Completed: Mar 2023</span>
                        </div>
                        <a href="#" class="card-button">View Project</a>
                    </div>
                </div>

                <!-- Card 3 -->
                <div class="card">
                    <img src="https://via.placeholder.com/400x200/e74c3c/ffffff?text=Corporate+Site" alt="Corporate Site" class="card-img">
                    <div class="card-content">
                        <h3 class="card-title">Corporate Website</h3>
                        <p class="card-description">A professional website for a financial services company with client portal.</p>
                        <div class="card-meta">
                            <span>Completed: May 2023</span>
                        </div>
                        <a href="#" class="card-button">View Project</a>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <footer>
        <div class="footer-content">
            <h3>Card-Based Website</h3>
            <div class="footer-links">
                <a href="#home">Home</a>
                <a href="#services">Services</a>
                <a href="#portfolio">Portfolio</a>
                <a href="#blog">Blog</a>
                <a href="#contact">Contact</a>
            </div>
            <p class="copyright">&copy; 2023 Card-Based Website. All rights reserved.</p>
        </div>
    </footer>

    <script>
        // Simple JavaScript for smooth scrolling
        document.querySelectorAll('nav a').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                const targetElement = document.querySelector(targetId);
                
                window.scrollTo({
                    top: targetElement.offsetTop - 80,
                    behavior: 'smooth'
                });
            });
        });

        // Add animation to cards when they come into view
        const observerOptions = {
            root: null,
            rootMargin: '0px',
            threshold: 0.1
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);

        // Apply initial styles and observe cards
        document.querySelectorAll('.card').forEach(card => {
            card.style.opacity = '0';
            card.style.transform = 'translateY(20px)';
            card.style.transition = 'opacity 0.5s ease, transform 0.5s ease';
            observer.observe(card);
        });
    </script>
</body>
</html># naimhossen785
