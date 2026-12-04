# Mayshaafiya
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Maysha | Personal Portfolio</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Playfair+Display:wght@600;700;800&display=swap" rel="stylesheet">

<style>
:root {
    --ocean: #062B49;
    --blue: #1261A0;
    --sky: #55B8EC;
    --light: #B9E5FA;
    --ice: #F3FAFF;
    --white: #FFFFFF;
    --text: #15344D;
    --muted: #71879A;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: 'DM Sans', sans-serif;
    background: var(--ice);
    color: var(--text);
    overflow-x: hidden;
}

a {
    text-decoration: none;
    color: inherit;
}

/* NAVIGATION */

nav {
    width: 100%;
    position: fixed;
    top: 0;
    z-index: 1000;
    padding: 20px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: rgba(243,250,255,0.88);
    backdrop-filter: blur(15px);
    border-bottom: 1px solid rgba(18,97,160,0.1);
}

.logo {
    font-size: 22px;
    font-weight: 800;
    color: var(--ocean);
    letter-spacing: 1px;
}

.logo span {
    color: var(--sky);
}

.nav-links {
    display: flex;
    gap: 30px;
    list-style: none;
}

.nav-links a {
    font-size: 13px;
    font-weight: 700;
    color: var(--ocean);
    transition: .3s;
}

.nav-links a:hover {
    color: var(--sky);
}

.menu-btn {
    display: none;
    font-size: 25px;
    cursor: pointer;
    color: var(--ocean);
}

/* HERO */

.hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding: 130px 10% 80px;
    background:
        radial-gradient(circle at 85% 20%, #B9E5FA 0, transparent 32%),
        linear-gradient(120deg, #F3FAFF, #D9F0FC);
    position: relative;
    overflow: hidden;
}

.hero::before {
    content: "";
    position: absolute;
    width: 420px;
    height: 420px;
    border-radius: 50%;
    background: rgba(85,184,236,.15);
    right: -100px;
    bottom: -160px;
}

.hero-content {
    max-width: 750px;
    position: relative;
    z-index: 2;
}

.tag {
    display: inline-block;
    padding: 10px 18px;
    border-radius: 30px;
    background: white;
    color: var(--blue);
    font-size: 12px;
    font-weight: 800;
    letter-spacing: 2px;
    margin-bottom: 25px;
    box-shadow: 0 5px 20px rgba(6,43,73,.06);
}

.hero h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(48px, 8vw, 88px);
    line-height: 1.08;
    color: var(--ocean);
    margin-bottom: 20px;
}

.hero h1 span {
    color: var(--blue);
}

.hero p {
    font-size: 17px;
    line-height: 1.9;
    color: var(--muted);
    max-width: 580px;
}

.hero-buttons {
    display: flex;
    gap: 15px;
    margin-top: 35px;
    flex-wrap: wrap;
}

.btn {
    display: inline-block;
    padding: 15px 28px;
    border-radius: 8px;
    background: var(--ocean);
    color: white;
    font-size: 13px;
    font-weight: 700;
    transition: .3s;
}

.btn:hover {
    background: var(--blue);
    transform: translateY(-4px);
}

.btn-outline {
    background: transparent;
    border: 1px solid var(--blue);
    color: var(--blue);
}

.btn-outline:hover {
    color: white;
}

/* GENERAL SECTION */

section {
    padding: 100px 10%;
}

.section-label {
    color: var(--blue);
    text-transform: uppercase;
    letter-spacing: 3px;
    font-size: 11px;
    font-weight: 800;
    margin-bottom: 12px;
}

.section-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(32px, 5vw, 48px);
    color: var(--ocean);
    margin-bottom: 18px;
}

.section-description {
    color: var(--muted);
    line-height: 1.8;
    font-size: 15px;
}

/* ABOUT */

.about {
    background: white;
}

.about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 60px;
    align-items: center;
}

.about-visual {
    min-height: 360px;
    border-radius: 20px;
    background: linear-gradient(145deg, var(--ocean), var(--blue), var(--sky));
    display: flex;
    justify-content: center;
    align-items: center;
    position: relative;
    overflow: hidden;
}

.about-visual::before,
.about-visual::after {
    content: "";
    position: absolute;
    border: 1px solid rgba(255,255,255,.25);
    border-radius: 50%;
}

.about-visual::before {
    width: 300px;
    height: 300px;
}

.about-visual::after {
    width: 220px;
    height: 220px;
}

.initials {
    font-family: 'Playfair Display', serif;
    font-size: 100px;
    font-weight: 800;
    color: white;
    z-index: 2;
}

.about-text p {
    color: var(--muted);
    line-height: 1.9;
    margin-top: 15px;
    font-size: 15px;
}

/* EDUCATION */

.education {
    background: var(--ice);
}

.education-card {
    background: white;
    border-radius: 16px;
    padding: 35px;
    margin-top: 35px;
    border-left: 5px solid var(--sky);
    box-shadow: 0 10px 35px rgba(6,43,73,.05);
    transition: .3s;
}

.education-card:hover {
    transform: translateY(-5px);
}

.education-card h3 {
    font-size: 21px;
    color: var(--ocean);
    margin-bottom: 10px;
}

.education-card .level {
    color: var(--blue);
    font-size: 13px;
    font-weight: 800;
    margin-bottom: 20px;
}

.info-grid {
    display: grid;
    grid-template-columns: repeat(2,1fr);
    gap: 15px;
}

.info-item {
    background: var(--ice);
    padding: 16px;
    border-radius: 10px;
}

.info-item small {
    display: block;
    color: var(--muted);
    font-size: 11px;
    margin-bottom: 5px;
}

.info-item strong {
    color: var(--ocean);
    font-size: 14px;
}

/* INTERESTS */

.interests {
    background: white;
}

.interest-card {
    margin-top: 35px;
    padding: 35px;
    border-radius: 16px;
    background: linear-gradient(120deg, var(--ocean), var(--blue));
    color: white;
    max-width: 400px;
    transition: .3s;
}

.interest-card:hover {
    transform: translateY(-7px);
}

.interest-icon {
    font-size: 38px;
    margin-bottom: 20px;
}

.interest-card h3 {
    font-size: 22px;
    margin-bottom: 10px;
}

.interest-card p {
    font-size: 13px;
    color: var(--light);
    line-height: 1.8;
}

/* LEADERSHIP */

.leadership {
    background: var(--ice);
}

.leadership-card {
    margin-top: 35px;
    padding: 35px;
    background: white;
    border-radius: 16px;
    border-top: 4px solid var(--sky);
    box-shadow: 0 10px 35px rgba(6,43,73,.05);
    max-width: 550px;
}

.leadership-card h3 {
    color: var(--ocean);
    font-size: 22px;
    margin-bottom: 10px;
}

.leadership-card p {
    color: var(--muted);
    font-size: 14px;
}

/* CONTACT */

.contact {
    background: var(--ocean);
    color: white;
    text-align: center;
}

.contact .section-title {
    color: white;
}

.contact .section-description {
    color: var(--light);
    max-width: 500px;
    margin: auto;
}

.contact-grid {
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
    margin-top: 45px;
}

.contact-card {
    background: rgba(255,255,255,.08);
    border: 1px solid rgba(255,255,255,.15);
    padding: 25px;
    border-radius: 12px;
    min-width: 250px;
    transition: .3s;
}

.contact-card:hover {
    background: rgba(255,255,255,.16);
    transform: translateY(-5px);
}

.contact-card small {
    display: block;
    color: var(--light);
    margin-bottom: 10px;
    font-size: 12px;
}

.contact-card strong {
    font-size: 14px;
    color: white;
    overflow-wrap: anywhere;
}

/* FOOTER */

footer {
    background: #041D32;
    color: #9BB9CC;
    padding: 25px 10%;
    display: flex;
    justify-content: space-between;
    gap: 15px;
    flex-wrap: wrap;
    font-size: 12px;
}

footer span {
    color: white;
}

/* RESPONSIVE */

@media(max-width:768px) {
    nav {
        padding: 18px 6%;
    }

    .menu-btn {
        display: block;
    }

    .nav-links {
        display: none;
        position: absolute;
        top: 70px;
        left: 0;
        width: 100%;
        padding: 25px;
        background: white;
        flex-direction: column;
        gap: 22px;
        text-align: center;
        box-shadow: 0 10px 20px rgba(0,0,0,.05);
    }

    .nav-links.active {
        display: flex;
    }

    .hero {
        padding: 130px 7% 80px;
    }

    section {
        padding: 75px 7%;
    }

    .about-grid {
        grid-template-columns: 1fr;
        gap: 35px;
    }

    .about-visual {
        min-height: 270px;
    }

    .initials {
        font-size: 75px;
    }

    .info-grid {
        grid-template-columns: 1fr 1fr;
    }

    footer {
        text-align: center;
        justify-content: center;
    }
}

@media(max-width:420px) {
    .info-grid {
        grid-template-columns: 1fr;
    }

    .hero h1 {
        font-size: 47px;
    }
}
</style>
</head>

<body>

<!-- NAVIGATION -->

<nav>
    <a href="#home" class="logo">MAYSHA<span>.</span></a>

    <div class="menu-btn" onclick="toggleMenu()">☰</div>

    <ul class="nav-links" id="navLinks">
        <li><a href="#home" onclick="closeMenu()">Home</a></li>
        <li><a href="#about" onclick="closeMenu()">About</a></li>
        <li><a href="#education" onclick="closeMenu()">Education</a></li>
        <li><a href="#interests" onclick="closeMenu()">Interests</a></li>
        <li><a href="#leadership" onclick="closeMenu()">Leadership</a></li>
        <li><a href="#contact" onclick="closeMenu()">Contact</a></li>
    </ul>
</nav>

<!-- HOME -->

<header class="hero" id="home">
    <div class="hero-content">

        <div class="tag">WELCOME TO MY PORTFOLIO</div>

        <h1>Hello, I'm<br>
            <span>MST Motiya</span><br>
            Jahan Maysha.
        </h1>

        <p>
            A Class XI Business Studies student at
            Rajshahi Cantonment Public School & College.
            Passionate about learning, leadership and
            exploring the world through books.
        </p>

        <div class="hero-buttons">
            <a href="#about" class="btn">Explore My Profile ↗</a>
            <a href="#contact" class="btn btn-outline">Contact Me</a>
        </div>

    </div>
</header>

<!-- ABOUT -->

<section class="about" id="about">

    <div class="about-grid">

        <div class="about-visual">
            <div class="initials">MM</div>
        </div>

        <div class="about-text">

            <div class="section-label">01 / ABOUT ME</div>

            <h2 class="section-title">A Little About Myself</h2>

            <p>
                I'm MST Motiya Jahan Maysha, currently
                studying in Class XI at Rajshahi
                Cantonment Public School & College.
            </p>

            <p>
                I believe in continuous learning,
                personal development and discovering
                new perspectives. I enjoy reading
                horror books and exploring different
                ideas beyond academics.
            </p>

            <p>
                My journey is about learning,
                growing and making every experience
                meaningful.
            </p>

        </div>

    </div>

</section>

<!-- EDUCATION -->

<section class="education" id="education">

    <div class="section-label">02 / ACADEMIC JOURNEY</div>

    <h2 class="section-title">Education Background</h2>

    <p class="section-description">
        Every step in education is another opportunity
        to learn and grow.
    </p>

    <div class="education-card">

        <div class="level">HIGHER SECONDARY EDUCATION</div>

        <h3>Rajshahi Cantonment Public School & College</h3>

        <p class="section-description">
            Currently studying in Class XI
            | Business Studies
        </p>

        <br>

        <div class="info-grid">

            <div class="info-item">
                <small>CLASS</small>
                <strong>XI</strong>
            </div>

            <div class="info-item">
                <small>ROLL</small>
                <strong>427</strong>
            </div>

            <div class="info-item">
                <small>GROUP</small>
                <strong>Business Studies</strong>
            </div>

            <div class="info-item">
                <small>FORM</small>
                <strong>Shimul</strong>
            </div>

            <div class="info-item">
                <small>HOUSE</small>
                <strong>Jamuna</strong>
            </div>

        </div>

    </div>

</section>

<!-- INTERESTS -->

<section class="interests" id="interests">

    <div class="section-label">03 / BEYOND ACADEMICS</div>

    <h2 class="section-title">Personal Interests</h2>

    <p class="section-description">
        Things I enjoy exploring in my free time.
    </p>

    <div class="interest-card">

        <div class="interest-icon">📖</div>

        <h3>Horror Book Reading</h3>

        <p>
            Fascinated by mysterious stories,
            suspenseful plots and the imaginative
            world of horror literature.
        </p>

    </div>

</section>

<!-- LEADERSHIP -->

<section class="leadership" id="leadership">

    <div class="section-label">04 / EXPERIENCE & LEADERSHIP</div>

    <h2 class="section-title">Leadership & Organizations</h2>

    <p class="section-description">
        Learning through responsibility and practical experience.
    </p>

    <div class="leadership-card">

        <h3>Trainer</h3>

        <p style="color:#1261A0;font-weight:700;margin-bottom:15px;">
            TM Agro and Fisheries
        </p>

        <p>
            Associated with TM Agro and Fisheries
            as a Trainer, contributing through
            knowledge sharing and learning.
        </p>

    </div>

</section>

<!-- CONTACT -->

<section class="contact" id="contact">

    <div class="section-label" style="color:#55B8EC;">
        05 / GET IN TOUCH
    </div>

    <h2 class="section-title">Let's Connect.</h2>

    <p class="section-description">
        Have a question or want to connect?
        Feel free to reach out.
    </p>

    <div class="contact-grid">

        <a class="contact-card"
           href="https://wa.me/8801827474835"
           target="_blank">

            <small>WHATSAPP</small>
            <strong>01827474835 ↗</strong>

        </a>

        <a class="contact-card"
           href="mailto:mayshaaislam@gmail.com">

            <small>EMAIL ADDRESS</small>
            <strong>mayshaaislam@gmail.com ↗</strong>

        </a>

    </div>

</section>

<!-- FOOTER -->

<footer>

    <p>© 2026 <span>MST Motiya Jahan Maysha</span></p>

    <p>Designed with purpose. Built with passion.</p>

</footer>

<!-- JAVASCRIPT -->

<script>

function toggleMenu() {
    document.getElementById("navLinks")
        .classList.toggle("active");
}

function closeMenu() {
    document.getElementById("navLinks")
        .classList.remove("active");
}

</script>

</body>
</html>
