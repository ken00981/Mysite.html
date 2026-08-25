<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Jhon Keniel | Portfolio</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: Arial, sans-serif;
            background: #050816;
            color: white;
            overflow-x: hidden;
        }

        /* Animated background */
        body::before {
            content: "";
            position: fixed;
            width: 500px;
            height: 500px;
            background: #00eaff;
            border-radius: 50%;
            filter: blur(180px);
            opacity: 0.15;
            top: -150px;
            left: -150px;
            z-index: -1;
        }

        body::after {
            content: "";
            position: fixed;
            width: 500px;
            height: 500px;
            background: #8a2be2;
            border-radius: 50%;
            filter: blur(180px);
            opacity: 0.15;
            bottom: -150px;
            right: -150px;
            z-index: -1;
        }

        /* Navigation */

        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 18px 8%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(5, 8, 22, 0.8);
            backdrop-filter: blur(10px);
            z-index: 1000;
            border-bottom: 1px solid rgba(255,255,255,0.1);
        }

        .logo {
            font-size: 24px;
            font-weight: bold;
            color: #00eaff;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 25px;
        }

        nav ul li a {
            text-decoration: none;
            color: white;
            transition: 0.3s;
        }

        nav ul li a:hover {
            color: #00eaff;
        }

        /* HOME */

        .hero {
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 100px 20px;
        }

        .hero-content {
            max-width: 800px;
        }

        .profile {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            border: 3px solid #00eaff;
            margin-bottom: 25px;
            object-fit: cover;

            box-shadow:
                0 0 20px #00eaff,
                0 0 50px rgba(0,234,255,0.4);

            animation: floating 3s ease-in-out infinite;
        }

        @keyframes floating {

            0%, 100% {
                transform: translateY(0);
            }

            50% {
                transform: translateY(-15px);
            }
        }

        .hero h1 {
            font-size: 55px;
            margin-bottom: 10px;
        }

        .hero h1 span {
            color: #00eaff;
            text-shadow: 0 0 20px #00eaff;
        }

        .typing {
            font-size: 22px;
            color: #aaa;
            margin-bottom: 30px;
        }

        .typing span {
            color: #00eaff;
        }

        .btn {
            display: inline-block;
            padding: 13px 28px;
            border: 1px solid #00eaff;
            border-radius: 30px;
            color: #00eaff;
            text-decoration: none;
            transition: 0.4s;
        }

        .btn:hover {
            background: #00eaff;
            color: #050816;
            box-shadow: 0 0 25px #00eaff;
            transform: translateY(-5px);
        }

        /* Sections */

        section {
            padding: 100px 10%;
        }

        .section-title {
            text-align: center;
            font-size: 38px;
            margin-bottom: 50px;
            color: #00eaff;
            text-shadow: 0 0 15px rgba(0,234,255,0.5);
        }

        /* ABOUT */

        .about-container {
            max-width: 900px;
            margin: auto;
            padding: 35px;
            border: 1px solid rgba(0,234,255,0.3);
            border-radius: 20px;
            background: rgba(255,255,255,0.04);
            backdrop-filter: blur(10px);
            transition: 0.4s;
        }

        .about-container:hover {
            transform: translateY(-8px);
            box-shadow: 0 0 30px rgba(0,234,255,0.15);
        }

        .about-container p {
            color: #ccc;
            font-size: 18px;
            line-height: 1.8;
            text-align: center;
        }

        /* INFO */

        .info-container {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 20px;
            margin-top: 30px;
        }

        .info-card {
            width: 220px;
            padding: 25px;
            text-align: center;
            background: rgba(255,255,255,0.04);
            border: 1px solid rgba(0,234,255,0.2);
            border-radius: 15px;
            transition: 0.4s;
        }

        .info-card:hover {
            transform: translateY(-10px) scale(1.03);
            border-color: #00eaff;
            box-shadow: 0 0 20px rgba(0,234,255,0.2);
        }

        .info-card h3 {
            color: #00eaff;
            margin-bottom: 8px;
        }

        .info-card p {
            color: #bbb;
        }

        /* SKILLS */

        .cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 25px;
        }

        .card {
            padding: 30px;
            text-align: center;
            background: rgba(255,255,255,0.04);
            border-radius: 18px;
            border: 1px solid rgba(255,255,255,0.1);
            transition: 0.4s;
        }

        .card:hover {
            transform: translateY(-12px);
            border-color: #00eaff;
            box-shadow: 0 0 25px rgba(0,234,255,0.2);
        }

        .icon {
            font-size: 45px;
            margin-bottom: 15px;
        }

        .card h3 {
            color: #00eaff;
            margin-bottom: 10px;
        }

        .card p {
            color: #aaa;
        }

        /* TERMINAL */

        .terminal {
            max-width: 800px;
            margin: 60px auto 0;
            background: #02040c;
            border: 1px solid #00eaff;
            border-radius: 12px;
            box-shadow: 0 0 25px rgba(0,234,255,0.15);
            overflow: hidden;
        }

        .terminal-top {
            background: #111827;
            padding: 10px 15px;
            color: #aaa;
        }

        .terminal-body {
            padding: 25px;
            font-family: monospace;
            color: #00eaff;
            line-height: 1.8;
        }

        .terminal-body .white {
            color: white;
        }

        /* GOAL */

        .goal {
            text-align: center;
        }

        .goal-box {
            max-width: 800px;
            margin: auto;
            padding: 40px;
            border-radius: 20px;
            border: 1px solid #00eaff;
            background: rgba(0,234,255,0.04);
            box-shadow: 0 0 30px rgba(0,234,255,0.1);
        }

        .goal-box h3 {
            font-size: 30px;
            color: #00eaff;
            margin-bottom: 15px;
        }

        .goal-box p {
            color: #bbb;
            font-size: 18px;
        }

        /* CONTACT */

        .contact {
            text-align: center;
        }

        .contact p {
            color: #aaa;
            margin: 10px;
        }

        .contact a {
            color: #00eaff;
            text-decoration: none;
        }

        /* FOOTER */

        footer {
            text-align: center;
            padding: 25px;
            background: #02040c;
            color: #777;
        }

        /* MOBILE */

        @media (max-width: 700px) {

            nav {
                flex-direction: column;
                gap: 10px;
            }

            nav ul {
                gap: 12px;
                font-size: 13px;
            }

            .hero h1 {
                font-size: 38px;
            }

            .typing {
                font-size: 18px;
            }

            section {
                padding: 80px 6%;
            }
        }

    </style>
</head>

<body>

    <!-- NAVIGATION -->

    <nav>

        <div class="logo">
            JK.
        </div>

        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#skills">Skills</a></li>
            <li><a href="#hobbies">Hobbies</a></li>
            <li><a href="#goal">Goal</a></li>
        </ul>

    </nav>


    <!-- HOME -->

    <section class="hero" id="home">

        <div class="hero-content">

            <!--
            Replace profile.jpg with your own picture.
            Put profile.jpg in the same folder as this HTML file.
            -->

            <img
                src="profile.jpg"
                alt="Jhon Keniel"
                class="profile"
            >

            <h1>
                Hi, I'm <span>Jhon Keniel</span>
            </h1>

            <p class="typing">
                Senior High School Student |
                <span>Future IT Support</span>
            </p>

            <a href="#about" class="btn">
                Explore My Portfolio
            </a>

        </div>

    </section>


    <!-- ABOUT -->

    <section id="about">

        <h2 class="section-title">
            About Me
        </h2>

        <div class="about-container">

            <p>
                Hello! My name is Jhon Keniel P. Dela Torre.
                I am a Senior High School student who is interested
                in computers and technology. I enjoy learning new
                things and exploring how computers work.

                <br><br>

                During my free time, I like to draw and play games
                on my PC. My dream is to become an IT Support
                professional and develop my skills in troubleshooting
                computers and helping people solve technical problems.
            </p>

        </div>


        <div class="info-container">

            <div class="info-card">

                <h3>🎓 Education</h3>

                <p>
                    Senior High School Student
                </p>

            </div>


            <div class="info-card">

                <h3>📍 From</h3>

                <p>
                    Bulacan, Philippines
                </p>

            </div>


            <div class="info-card">

                <h3>💻 Career</h3>

                <p>
                    Future IT Support
                </p>

            </div>

        </div>

    </section>


    <!-- SKILLS -->

    <section id="skills">

        <h2 class="section-title">
            My Skills
        </h2>

        <div class="cards">

            <div class="card">

                <div class="icon">💻</div>

                <h3>Computer Skills</h3>

                <p>
                    I am interested in computers, hardware,
                    software, and technology.
                </p>

            </div>


            <div class="card">

                <div class="icon">🔧</div>

                <h3>Problem Solving</h3>

                <p>
                    I enjoy figuring out problems and finding
                    possible solutions.
                </p>

            </div>


            <div class="card">

                <div class="icon">🎨</div>

                <h3>Creativity</h3>

                <p>
                    Drawing helps me develop my creativity
                    and imagination.
                </p>

            </div>


            <div class="card">

                <div class="icon">📚</div>

                <h3>Learning</h3>

                <p>
                    I am always interested in learning new
                    things about technology.
                </p>

            </div>

        </div>


        <!-- COMPUTER TERMINAL -->

        <div class="terminal">

            <div class="terminal-top">
                ● ● ● &nbsp; Terminal
            </div>

            <div class="terminal-body">

                <div>
                    > whoami
                </div>

                <div class="white">
                    Jhon Keniel P. Dela Torre
                </div>

                <div>
                    > status
                </div>

                <div class="white">
                    Senior High School Student
                </div>

                <div>
                    > future_career
                </div>

                <div class="white">
                    IT Support
                </div>

                <div>
                    > interests
                </div>

                <div class="white">
                    Drawing | PC Gaming | Technology
                </div>

                <div>
                    > system.status
                </div>

                <div class="white">
                    Learning... ██████████ 100%
                </div>

            </div>

        </div>

    </section>


    <!-- HOBBIES -->

    <section id="hobbies">

        <h2 class="section-title">
            My Hobbies
        </h2>

        <div class="cards">

            <div class="card">

                <div class="icon">🎨</div>

                <h3>Drawing</h3>

                <p>
                    I enjoy drawing and creating different
                    kinds of artwork.
                </p>

            </div>


            <div class="card">

                <div class="icon">🎮</div>

                <h3>PC Gaming</h3>

                <p>
                    I like playing PC games during my
                    free time.
                </p>

            </div>


            <div class="card">

                <div class="icon">🖥️</div>

                <h3>Technology</h3>

                <p>
                    I enjoy learning about computers and
                    different technologies.
                </p>

            </div>

        </div>

    </section>


    <!-- GOAL -->

    <section class="goal" id="goal">

        <h2 class="section-title">
            My Future Goal
        </h2>

        <div class="goal-box">

            <h3>💻 Future IT Support</h3>

            <p>
                My dream is to become an IT Support professional.
                I want to improve my knowledge of computer hardware,
                software, troubleshooting, and technology so I can
                help people solve their computer-related problems.
            </p>

        </div>

    </section>


    <!-- CONTACT -->

    <section class="contact">

        <h2 class="section-title">
            Contact Me
        </h2>

        <p>
            Want to know more about me?
        </p>

        <p>
            Email:
            <a href="mailto:your-email@example.com">
                your-email@example.com
            </a>
        </p>

    </section>


    <!-- FOOTER -->

    <footer>

        <p>
            © 2026 Jhon Keniel P. Dela Torre
        </p>

        <p>
            Built with HTML & CSS 💻
        </p>

    </footer>

</body>
</html>
