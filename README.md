
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Fatemeh Mahdavi Khah | Clinical Psychology</title>
<meta name="description" content="Academic website of Fatemeh Mahdavi Khah, with interests in clinical psychology, neuropsychology and psychophysiology.">

<style>
:root {
  --navy: #1c304b;
  --cream: #f5f3ed;
  --text: #30343b;
  --muted: #727983;
  --line: #e7e5df;
  --accent: #9b8465;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  background: #fff;
  color: var(--text);
  font-family: Arial, Helvetica, sans-serif;
  font-size: 15px;
  line-height: 1.8;
}

a {
  color: var(--navy);
  text-decoration: none;
}

a:hover {
  color: var(--accent);
  text-decoration: underline;
}

header {
  background: var(--navy);
  color: white;
  padding: 19px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 15px;
}

.logo {
  font-family: Georgia, serif;
  font-size: 21px;
  letter-spacing: 1px;
}

nav {
  display: flex;
  flex-wrap: wrap;
  gap: 24px;
}

nav a {
  color: #f2f3f5;
  font-size: 13px;
}

nav a:hover {
  color: #d9c9aa;
  text-decoration: none;
}

.container {
  max-width: 1050px;
  margin: 0 auto;
  padding: 0 45px;
}

.hero {
  background: var(--cream);
  padding: 85px 0 75px;
  border-bottom: 1px solid var(--line);
}

.eyebrow {
  color: var(--accent);
  text-transform: uppercase;
  letter-spacing: 3px;
  font-size: 11px;
  font-weight: 600;
}

h1 {
  font-family: Georgia, serif;
  font-weight: normal;
  color: var(--navy);
  font-size: clamp(42px, 6vw, 66px);
  line-height: 1.15;
  margin: 20px 0 14px;
}

.position {
  font-size: 17px;
  color: #596477;
}

.hero-description {
  max-width: 720px;
  margin-top: 23px;
  color: #626b77;
  font-size: 15px;
}

.quick-links {
  display: flex;
  flex-wrap: wrap;
  gap: 22px;
  margin-top: 27px;
  font-size: 13px;
  font-weight: 600;
}

.quick-links a {
  border-bottom: 1px solid #b7aa96;
  padding-bottom: 3px;
}

section {
  padding: 55px 0;
  border-bottom: 1px solid var(--line);
  scroll-margin-top: 20px;
}

h2 {
  color: var(--navy);
  font-family: Georgia, serif;
  font-size: 28px;
  font-weight: normal;
  margin-bottom: 19px;
}

h3 {
  color: var(--navy);
  font-size: 17px;
  font-weight: 600;
  margin: 24px 0 5px;
}

section p {
  max-width: 800px;
  color: #606873;
  margin-bottom: 13px;
}

.interest-list {
  margin: 8px 0 0 20px;
  color: #606873;
}

.interest-list li {
  padding: 3px 0;
}

.item {
  margin: 24px 0;
}

.item-title {
  color: var(--navy);
  font-weight: 600;
}

.item-meta {
  color: var(--muted);
  font-size: 13px;
}

.item-description {
  margin-top: 7px;
}

.empty-note {
  color: var(--muted);
  font-style: italic;
}

.contact-links {
  display: flex;
  flex-wrap: wrap;
  gap: 25px;
  margin-top: 18px;
}

footer {
  background: var(--navy);
  color: #dfe4eb;
  padding: 30px 7%;
  text-align: center;
  font-size: 12px;
}

@media(max-width: 650px) {
  header {
    flex-direction: column;
  }

  nav {
    justify-content: center;
    gap: 13px;
  }

  .container {
    padding: 0 24px;
  }

  .hero {
    padding: 65px 0;
  }

  section {
    padding: 42px 0;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">FMK.</div>

  <nav>
    <a href="#about">About Me</a>
    <a href="#research">Research Interests</a>
    <a href="#publications">Publications</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<div class="hero">
  <div class="container">

    <div class="eyebrow">Academic Website</div>

    <h1>Fatemeh Mahdavi Khah</h1>

    <div class="position">
      Clinical Psychology | Research Interests
    </div>

    <p class="hero-description">
      Welcome to my academic website.
      I am interested in clinical psychology,
      neuropsychology, and the study of psychological
      and physiological processes.
    </p>

    <div class="quick-links">
      <a href="#about">About Me</a>
      <a href="#research">Research</a>
      <a href="#projects">Projects</a>
      <a href="#contact">Contact</a>
    </div>

  </div>
</div>

<main class="container">

  <section id="about">
    <h2>About Me</h2>

    <p>
      My academic background is in Clinical Psychology.
      I am interested in understanding human behavior,
      psychological processes, and mental health through
      scientific and research-based approaches.
    </p>

    <p>
      This website serves as an overview of my academic
      interests, research activities, and professional
      development.
    </p>
  </section>

  <section id="research">
    <h2>Research Interests</h2>

    <p>
      My primary areas of interest include:
    </p>

    <ul class="interest-list">
      <li>Clinical Psychology</li>
      <li>Neuropsychology</li>
      <li>Neuroscience</li>
      <li>Psychophysiology</li>
      <li>Mind–Body Interactions</li>
    </ul>
  </section>

  <section id="publications">
    <h2>Publications</h2>

    <p class="empty-note">
      Academic publications will be listed here.
    </p>
  </section>

  <section id="projects">
    <h2>Projects</h2>

    <div class="item">
      <div class="item-title">
        Academic and Research Projects
      </div>

      <p class="item-description">
        This section will feature research projects,
        academic work, and ongoing scientific activities.
      </p>
    </div>
  </section>

  <section id="contact">
    <h2>Contact</h2>

    <p>
      For academic inquiries, professional networking,
      and research-related communication, please connect
      with me through the following platforms.
    </p>

    <div class="contact-links">
      <a href="https://www.linkedin.com/"
         target="_blank" rel="noopener">
        LinkedIn
      </a>

      <a href="https://orcid.org/"
         target="_blank" rel="noopener">
        ORCID
      </a>

      <a href="https://github.com/fatemehmahdavikhah"
         target="_blank" rel="noopener">
        GitHub
      </a>
    </div>
  </section>

</main>

<footer>
  Fatemeh Mahdavi Khah · Academic Website · 2026
</footer>

</body>
</html>
