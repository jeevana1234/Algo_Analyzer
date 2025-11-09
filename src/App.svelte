<script>
  import { cubicOut, cubicInOut } from 'svelte/easing';
  const SECTIONS = [
    {
      id: 'skills',
      heading: 'Core Skills & Tech',
      items: [
        { label: 'Selenium WebDriver (Java)', icon: '/icons/selenium.svg' },
        { label: 'TestNG', icon: '/icons/testng.svg' },
        { label: 'MEAN Stack', icon: '/icons/angular.svg' },
        { label: 'Azure DevOps', icon: '/icons/azure.svg' },
        { label: 'CI/CD Pipelines', icon: '/icons/devops.svg' }
      ]
    },
    {
      id: 'projects',
      heading: 'Projects & Highlights',
      items: [
        {
          label: 'Automated Registration Flow',
          description: 'Selenium + TestNG suite for demo.automationtesting.in',
          link: 'https://demo.automationtesting.in/Register.html'
        },
        {
          label: 'Reusable Utility Toolkit',
          description: 'enterTextSelfHeal, clickSH, wait wrappers'
        },
        {
          label: 'Azure CI/CD Pipeline',
          description: 'End-to-end automation with quality gates'
        }
      ]
    },
    {
      id: 'value',
      heading: 'Why Hire Me?',
      items: [
        { label: 'Fast-learning fresher with industry exposure' },
        { label: 'Obsessed with clean, reliable automation' },
        { label: 'Always upskilling (e.g. Spring Boot)' }
      ]
    }
  ];

  const CONTACT = {
    email: 'jeevanapriyammaddela@gmail.com',
    linkedin: 'linkedin.com/in/jeevanapriyamaddela'
  };

  const BRAND = {
    primary: '#0066ff',
    secondary: '#00dbc8',
    dark: '#0c1024',
    light: '#f4f8ff'
  };

  const timings = {
    intro: [0, 5],
    skills: [5, 15],
    projects: [15, 30],
    value: [30, 38],
    outro: [38, 45]
  };

  const music = {
    title: 'Corporate Tech Pulse',
    composer: 'StudioSonic',
    license: 'Royalty-free (Pixabay ID: 131638)'
  };

  const FRAME_STEPS = [
    { label: '0 – Intro Pulse', cue: 'Scale nameplate in with glow' },
    { label: '5 – Skills Timeline', cue: 'Swipe cards with parallax icons' },
    { label: '15 – Project Storyboard', cue: 'Use faux browser frames with captions' },
    { label: '30 – Value Slide', cue: 'Minimal slide, bullet pop-in' },
    { label: '38 – Call to Action', cue: 'Reveal contact info, fade out logo' }
  ];
</script>

<main>
  <section class="hero" aria-label="Opening sequence">
    <div class="hero__glow"></div>
    <div class="hero__content">
      <p class="hero__greeting">Hi, I’m</p>
      <h1 class="hero__name">Jeevana Priya Maddela</h1>
      <p class="hero__title">Automation Test Engineer&nbsp;|&nbsp;MEAN Stack&nbsp;|&nbsp;DevOps</p>
      <p class="hero__duration">30–45 sec recruitment-ready video reel</p>
    </div>
    <div class="hero__timer" aria-hidden="true">
      {#each Object.entries(timings) as [key, [start, end]]}
        <div class="timer__block">
          <span class="timer__label">{key}</span>
          <span class="timer__range">{start}s – {end}s</span>
        </div>
      {/each}
    </div>
  </section>

  <section class="storyboard" aria-label="Storyboard overview">
    <h2>Motion beats to hit</h2>
    <div class="storyboard__grid">
      {#each FRAME_STEPS as step, index}
        <article class="storyboard__card" style={`--delay:${index * 80}ms`}>
          <span class="storyboard__timestamp">{step.label}</span>
          <p>{step.cue}</p>
        </article>
      {/each}
    </div>
  </section>

  <section class="skills" aria-label="Skills and technology">
    <header>
      <h2>Skills &amp; Tech Stack</h2>
      <p>Swipe or stagger each badge to the beat.</p>
    </header>
    <div class="skills__marquee">
      {#each SECTIONS[0].items as item}
        <div class="skill" role="group">
          <img src={item.icon} alt={item.label} loading="lazy" />
          <span>{item.label}</span>
        </div>
      {/each}
    </div>
  </section>

  <section class="projects" aria-label="Projects and achievements">
    <header>
      <h2>{SECTIONS[1].heading}</h2>
      <p>Use animated browser frames and code overlays.</p>
    </header>
    <div class="projects__grid">
      {#each SECTIONS[1].items as project}
        <article class="project-card" aria-label={project.label}>
          <div class="project-card__media">
            <div class="mock-browser">
              <span></span><span></span><span></span>
            </div>
          </div>
          <div class="project-card__info">
            <h3>{project.label}</h3>
            {#if project.description}<p>{project.description}</p>{/if}
            {#if project.link}
              <a class="project-card__link" href={project.link} target="_blank" rel="noopener noreferrer">Open reference ↗</a>
            {/if}
          </div>
        </article>
      {/each}
    </div>
  </section>

  <section class="value" aria-label="Value proposition">
    <h2>{SECTIONS[2].heading}</h2>
    <ul>
      {#each SECTIONS[2].items as point}
        <li>{point.label}</li>
      {/each}
    </ul>
  </section>

  <section class="outro" aria-label="Closing details">
    <div class="outro__content">
      <h2>Let’s build quality together!</h2>
      <p>Contact</p>
      <a href={`mailto:${CONTACT.email}`} class="outro__link">{CONTACT.email}</a>
      <a href={`https://${CONTACT.linkedin}`} class="outro__link" target="_blank" rel="noopener noreferrer">{CONTACT.linkedin}</a>
    </div>
    <div class="outro__notes">
      <h3>Production notes</h3>
      <ul>
        <li>Color palette: {BRAND.primary}, {BRAND.secondary}, {BRAND.dark}, {BRAND.light}</li>
        <li>Typography: Headings – Montserrat bold; Body – Inter regular</li>
        <li>Transitions: Fade-up, scale-in, and directional wipes synced to music beat</li>
        <li>Music cue: “{music.title}” by {music.composer} ({music.license})</li>
      </ul>
    </div>
  </section>
</main>

<style>
  :global(body) {
    margin: 0;
    font-family: 'Inter', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    background: radial-gradient(circle at top, #0c1024, #020409);
    color: white;
    min-height: 100vh;
  }

  main {
    padding: clamp(1.5rem, 3vw, 3rem) clamp(1.5rem, 5vw, 4rem) 5rem;
    display: flex;
    flex-direction: column;
    gap: clamp(2rem, 8vw, 4rem);
  }

  section {
    position: relative;
    border-radius: 24px;
    padding: clamp(1.5rem, 4vw, 3rem);
    background: rgba(12, 16, 36, 0.75);
    backdrop-filter: blur(12px);
    border: 1px solid rgba(0, 219, 200, 0.15);
    box-shadow: 0 18px 48px rgba(0, 0, 0, 0.4);
    overflow: hidden;
  }

  h1, h2, h3 {
    margin: 0;
    font-family: 'Montserrat', 'Inter', sans-serif;
    letter-spacing: 0.03em;
  }

  p {
    margin: 0;
    line-height: 1.6;
  }

  .hero {
    display: grid;
    gap: 1.5rem;
    position: relative;
  }

  .hero__glow {
    position: absolute;
    inset: -40% -40% auto -40%;
    height: 120%;
    background: radial-gradient(circle at top left, #00dbc8, transparent 60%);
    opacity: 0.6;
    animation: pulse 6s ease-in-out infinite;
    z-index: 0;
  }

  .hero__content {
    position: relative;
    z-index: 1;
    display: grid;
    gap: 0.6rem;
  }

  .hero__greeting {
    font-size: clamp(1rem, 1.8vw, 1.25rem);
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: #00dbc8;
  }

  .hero__name {
    font-size: clamp(2rem, 5vw, 3.6rem);
    font-weight: 800;
  }

  .hero__title {
    font-size: clamp(1.1rem, 2.2vw, 1.5rem);
    color: rgba(255, 255, 255, 0.8);
  }

  .hero__duration {
    font-size: clamp(0.95rem, 1.6vw, 1.1rem);
    color: rgba(255, 255, 255, 0.65);
  }

  .hero__timer {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
    gap: 1rem;
    position: relative;
    z-index: 1;
  }

  .timer__block {
    background: rgba(0, 102, 255, 0.08);
    border: 1px solid rgba(0, 219, 200, 0.2);
    border-radius: 1rem;
    padding: 1rem;
    text-transform: uppercase;
    letter-spacing: 0.08em;
  }

  .timer__label {
    display: block;
    font-size: 0.75rem;
    color: rgba(255, 255, 255, 0.6);
  }

  .timer__range {
    display: block;
    font-size: 1.1rem;
    font-weight: 600;
    color: white;
  }

  .storyboard {
    background: linear-gradient(135deg, rgba(0, 102, 255, 0.15), rgba(0, 219, 200, 0.05));
  }

  .storyboard h2 {
    margin-bottom: 1.5rem;
  }

  .storyboard__grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 1rem;
  }

  .storyboard__card {
    position: relative;
    padding: 1.2rem;
    border-radius: 18px;
    background: rgba(12, 16, 36, 0.85);
    border: 1px solid rgba(0, 219, 200, 0.12);
    transform: translateY(20px);
    opacity: 0;
    animation: rise 0.8s forwards;
    animation-delay: var(--delay);
  }

  .storyboard__timestamp {
    display: block;
    font-size: 0.85rem;
    letter-spacing: 0.1em;
    color: #00dbc8;
    margin-bottom: 0.75rem;
  }

  .skills header {
    margin-bottom: 1.5rem;
  }

  .skills__marquee {
    display: flex;
    gap: 1rem;
    flex-wrap: wrap;
  }

  .skill {
    background: rgba(0, 102, 255, 0.12);
    border: 1px solid rgba(0, 219, 200, 0.25);
    border-radius: 18px;
    padding: 1rem 1.4rem;
    display: grid;
    gap: 0.6rem;
    place-items: center;
    width: min(220px, 100%);
    transition: transform 0.25s ease-out, box-shadow 0.25s;
  }

  .skill:hover,
  .skill:focus-visible {
    transform: translateY(-6px) scale(1.02);
    box-shadow: 0 18px 32px rgba(0, 102, 255, 0.25);
  }

  .skill img {
    width: 54px;
    height: 54px;
  }

  .skill span {
    text-align: center;
    font-weight: 600;
  }

  .projects__grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 1.2rem;
  }

  .project-card {
    background: rgba(12, 16, 36, 0.9);
    border: 1px solid rgba(0, 219, 200, 0.12);
    border-radius: 20px;
    padding: 1.5rem;
    display: grid;
    gap: 1rem;
    transition: transform 0.3s ease-out;
  }

  .project-card:hover,
  .project-card:focus-visible {
    transform: translateY(-8px);
  }

  .project-card__media {
    width: 100%;
    aspect-ratio: 16 / 9;
    border-radius: 16px;
    background: linear-gradient(135deg, rgba(0, 219, 200, 0.2), rgba(0, 102, 255, 0.2));
    position: relative;
    overflow: hidden;
  }

  .mock-browser {
    position: absolute;
    inset: 0;
    border-radius: inherit;
    background: rgba(10, 14, 28, 0.8);
    border: 1px solid rgba(255, 255, 255, 0.06);
    display: flex;
    align-items: flex-start;
    padding: 0.5rem 0.8rem;
    gap: 0.4rem;
  }

  .mock-browser span {
    width: 12px;
    height: 12px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.2);
  }

  .project-card__info h3 {
    font-size: 1.1rem;
    font-weight: 600;
  }

  .project-card__info p {
    color: rgba(255, 255, 255, 0.75);
    font-size: 0.95rem;
  }

  .project-card__link {
    margin-top: 0.5rem;
    display: inline-flex;
    align-items: center;
    gap: 0.3rem;
    color: #00dbc8;
    font-weight: 600;
    text-decoration: none;
  }

  .project-card__link:hover,
  .project-card__link:focus-visible {
    color: white;
  }

  .value ul {
    list-style: none;
    display: grid;
    gap: 1rem;
    margin-top: 1.5rem;
  }

  .value li {
    background: rgba(0, 102, 255, 0.1);
    border-left: 4px solid #00dbc8;
    padding: 1rem 1.2rem;
    font-weight: 600;
    letter-spacing: 0.02em;
  }

  .outro {
    display: grid;
    gap: clamp(1.5rem, 4vw, 3rem);
  }

  .outro__content {
    display: grid;
    gap: 0.75rem;
  }

  .outro__link {
    color: #00dbc8;
    text-decoration: none;
    font-weight: 600;
  }

  .outro__link:hover,
  .outro__link:focus-visible {
    color: white;
  }

  .outro__notes ul {
    list-style: none;
    display: grid;
    gap: 0.75rem;
    margin-top: 1rem;
  }

  @keyframes pulse {
    0%, 100% { opacity: 0.35; }
    50% { opacity: 0.8; }
  }

  @keyframes rise {
    to {
      transform: translateY(0);
      opacity: 1;
    }
  }

  @media (min-width: 900px) {
    .outro {
      grid-template-columns: 1.2fr 1fr;
      align-items: start;
    }
  }

  @media (max-width: 720px) {
    section {
      padding: 1.5rem;
    }
    .skills__marquee {
      justify-content: center;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .storyboard__card,
    .skill,
    .project-card {
      animation: none;
      transition: none;
    }
    .hero__glow {
      animation: none;
    }
  }
</style>
