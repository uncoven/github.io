# github.io
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Art Portfolio</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background-color: #ffffff;
            color: #000000;
            line-height: 1.6;
        }

        header {
            padding: 60px 40px;
            max-width: 1200px;
            margin: 0 auto;
            border-bottom: 1px solid #e0e0e0;
        }

        h1 {
            font-size: 2.5rem;
            font-weight: 300;
            margin-bottom: 10px;
            letter-spacing: -1px;
        }

        .tagline {
            font-size: 1rem;
            color: #666;
            font-weight: 300;
        }

        nav {
            display: flex;
            gap: 40px;
            margin-top: 30px;
        }

        nav a {
            text-decoration: none;
            color: #000;
            font-size: 0.9rem;
            transition: color 0.3s ease;
        }

        nav a:hover {
            color: #666;
        }

        main {
            max-width: 1200px;
            margin: 0 auto;
            padding: 60px 40px;
        }

        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 40px;
            margin-bottom: 80px;
        }

        .artwork {
            aspect-ratio: 1;
            background-color: #f5f5f5;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            cursor: pointer;
            transition: transform 0.3s ease;
        }

        .artwork:hover {
            transform: scale(0.98);
        }

        .artwork img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .artwork-title {
            margin-top: 15px;
            font-size: 1rem;
            font-weight: 400;
        }

        .artwork-year {
            font-size: 0.85rem;
            color: #999;
            margin-top: 5px;
        }

        footer {
            border-top: 1px solid #e0e0e0;
            padding: 40px;
            text-align: center;
            color: #999;
            font-size: 0.9rem;
        }

        .contact {
            display: flex;
            gap: 20px;
            justify-content: center;
            margin-bottom: 20px;
        }

        .contact a {
            color: #000;
            text-decoration: none;
            transition: color 0.3s ease;
        }

        .contact a:hover {
            color: #666;
        }

        @media (max-width: 768px) {
            h1 {
                font-size: 1.8rem;
            }

            header {
                padding: 40px 20px;
            }

            main {
                padding: 40px 20px;
            }

            nav {
                gap: 20px;
                font-size: 0.85rem;
            }

            .gallery {
                gap: 30px;
            }
        }
    </style>
</head>
<body>
    <header>
        <h1>Your Name</h1>
        <p class="tagline">Artist & Creative</p>
        <nav>
            <a href="#work">Work</a>
            <a href="#about">About</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <main>
        <section id="work">
            <div class="gallery">
                <div>
                    <div class="artwork">
                        <img src="https://images.unsplash.com/photo-1578301978162-7aae4d755744?w=400&h=400&fit=crop" alt="Artwork 1">
                    </div>
                    <p class="artwork-title">Project Title One</p>
                    <p class="artwork-year">2025</p>
                </div>

                <div>
                    <div class="artwork">
                        <img src="https://images.unsplash.com/photo-1552188949-bee3f0f0e3a5?w=400&h=400&fit=crop" alt="Artwork 2">
                    </div>
                    <p class="artwork-title">Project Title Two</p>
                    <p class="artwork-year">2025</p>
                </div>

                <div>
                    <div class="artwork">
                        <img src="https://images.unsplash.com/photo-1561070791-2526d30994b5?w=400&h=400&fit=crop" alt="Artwork 3">
                    </div>
                    <p class="artwork-title">Project Title Three</p>
                    <p class="artwork-year">2024</p>
                </div>

                <div>
                    <div class="artwork">
                        <img src="https://images.unsplash.com/photo-1545887917-4ffcb5a5b0f5?w=400&h=400&fit=crop" alt="Artwork 4">
                    </div>
                    <p class="artwork-title">Project Title Four</p>
                    <p class="artwork-year">2024</p>
                </div>

                <div>
                    <div class="artwork">
                        <img src="https://images.unsplash.com/photo-1561070791-2526d30994b5?w=400&h=400&fit=crop" alt="Artwork 5">
                    </div>
                    <p class="artwork-title">Project Title Five</p>
                    <p class="artwork-year">2024</p>
                </div>

                <div>
                    <div class="artwork">
                        <img src="https://images.unsplash.com/photo-1552188949-bee3f0f0e3a5?w=400&h=400&fit=crop" alt="Artwork 6">
                    </div>
                    <p class="artwork-title">Project Title Six</p>
                    <p class="artwork-year">2023</p>
                </div>
            </div>
        </section>

        <section id="about" style="max-width: 600px; margin-bottom: 80px;">
            <h2 style="font-size: 1.5rem; margin-bottom: 20px; font-weight: 400;">About</h2>
            <p style="color: #555; margin-bottom: 15px;">
                Hi, I'm a creative artist focused on exploring visual storytelling through various mediums. 
                My work examines themes of [your theme] with an emphasis on minimalism and clean aesthetics.
            </p>
