[portfolio.html](https://github.com/user-attachments/files/25659695/portfolio.html)
< ! DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title> KOTHA LIKITH| Portfolio</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background: #f4f6f9;
            color: #333;
            line-height: 1.6;
        }

        header {
            background: #111827;
            color: white;
            padding: 20px 0;
            text-align: center;
        }

        header h1 {
            font-size: 2.5rem;
        }

        header p {
            opacity: 0.8;
        }

        nav {
            margin-top: 10px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            font-weight: bold;
        }

        nav a:hover {
            color: #38bdf8;
        }

        section {
            padding: 60px 10%;
        }

        .section-title {
            font-size: 2rem;
            margin-bottom: 20px;
            color: #111827;
        }

        .about p {
            max-width: 700px;
        }

        .skills ul {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            list-style: none;
        }

        .skills li {
            background: #111827;
            color: white;
            padding: 8px 15px;
            border-radius: 20px;
            font-size: 0.9rem;
        }

        .projects {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }

        .project-card {
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: 0.3s;
        }

        .project-card:hover {
            transform: translateY(-5px);
        }

        .project-card h3 {
            margin-bottom: 10px;
        }

        footer {
            text-align: center;
            padding: 20px;
            background: #111827;
            color: white;
        }

        .contact a {
            color: #38bdf8;
            text-decoration: none;
        }

        @media(max-width: 768px) {
            section {
                padding: 40px 5%;
            }
        }
    </style>
</head>

<body>

<header>
    <h1> KOTHA LIKITH</h1>
    <p>Web Developer | Programmer | Tech Enthusiast</p>
    <nav>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
        <img src="LIKITH.jpeg" alt="LIKITH" style="height: 180px;">
    </nav>
</header>

<section id="about" class="about">
    <h2 class="section-title">About Me</h2>
    <p>
        I am a passionate developer who enjoys building modern and responsive websites.
        I love solving problems and continuously learning new technologies to improve my skills.
    </p>
</section>

<section id="skills" class="skills">
    <h2 class="section-title">Skills</h2>
    <ul>
        <li>HTML</li>
        <li>CSS</li>
        <li>JavaScript</li>
        <li>Python</li>
        <li>Git</li>
        <li>Responsive Design</li>
    </ul>
</section>

<section id="projects">
    <h2 class="section-title">Projects</h2>
    <div class="projects">
        <div class="project-card">
            <h3>Project One</h3>
            <p>A responsive website built using HTML and CSS.</p>
        </div>
        <div class="project-card">
            <h3>Project Two</h3>
            <p>A JavaScript application with interactive UI features.</p>
        </div>
        <div class="project-card">
            <h3>Project Three</h3>
            <p>A Python-based automation project.</p>
        </div>
    </div>
</section>

<section id="contact" class="contact">
    <h2 class="section-title">6304062649</h2>
    <p>Email: <a href="mailto:llikith253@gmail.com">llikith253@gmail.com</a></p>
    <p>LinkedIn: <a href="#"><https://www.linkedin.com/in/kotha-likith-9ba373245?utm_source=share_via&utm_content=profile&utm_medium=member_android/a></p>
    <p>GitHub: <a hr><div class="llikith253-hash"></div>com/</a></p>
</section>

<footer>
    <p>© 2026 LIKITH. All Rights Reserved.</p>
</footer>

</body>
</html>
