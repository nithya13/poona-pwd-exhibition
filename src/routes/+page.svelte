<script lang="ts">
  import { onMount } from 'svelte';

  const hero2Src = '/hero2.jpg'; // Match your exact filename in static/, e.g. /hero2.png

  const storySteps = [
    {
      title: 'Records',
      copy: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Integer nec odio. Praesent libero.',
      originX: '50%',
      originY: '50%',
      scale: 1
    },
    {
      title: 'Space',
      copy: 'Sed cursus ante dapibus diam. Sed nisi. Nulla quis sem at nibh elementum imperdiet.',
      originX: '20%',
      originY: '20%',
      scale: 1.65
    },
    {
      title: 'Agency',
      copy: 'Duis sagittis ipsum. Praesent mauris. Fusce nec tellus sed augue semper porta.',
      originX: '65%',
      originY: '80%',
      scale: 1.85
    }
  ];

  let activeStep = $state(0);

  const currentFocus = $derived(storySteps[activeStep] ?? storySteps[0]);

  onMount(() => {
    const stepElements = Array.from(document.querySelectorAll<HTMLElement>('[data-story-step]'));
    const observer = new IntersectionObserver(
      (entries) => {
        for (const entry of entries) {
          if (entry.isIntersecting) {
            const idx = Number(entry.target.getAttribute('data-story-step'));
            if (!Number.isNaN(idx)) {
              activeStep = idx;
            }
          }
        }
      },
      {
        rootMargin: '-35% 0px -35% 0px',
        threshold: 0.1
      }
    );

    for (const el of stepElements) {
      observer.observe(el);
    }

    return () => {
      observer.disconnect();
    };
  });
</script>

<header class="site-header">
  <div class="header-inner">
    <a href="#top" class="brand">Exhibition</a>
    <nav class="nav" aria-label="Primary">
      <a href="https://paha.site/">PAHA</a>
    </nav>
  </div>
</header>

<main>
  <!-- Section 1: Top image under transparent header -->
  <section id="top" class="top-section" aria-label="Top visual">
    <img src="/hero.jpg" alt="Top section image" class="top-image" />
  </section>

  <!-- Section 2: Unclipped tall image stays sticky across all story steps until footer -->
  <section id="story" class="story-section" aria-label="Zoom scrollytelling">
    <div class="sticky-stage">
      <div class="stage-viewport">
        <div
          class="zoom-wrapper"
          style={`transform: scale(${currentFocus.scale}); transform-origin: ${currentFocus.originX} ${currentFocus.originY};`}
        >
          <img src={hero2Src} alt="Tall story artwork" class="unclipped-image" />
        </div>
      </div>
    </div>

    <div class="story-steps">
      {#each storySteps as step, i}
        <article
          data-story-step={i}
          class="story-card"
          class:is-active={activeStep === i}
        >
          <span class="step-label">0{i + 1}</span>
          <h2>{step.title}</h2>
          <p>{step.copy}</p>
        </article>
      {/each}
    </div>
  </section>
</main>

<footer id="footer" class="site-footer">
  <div class="footer-inner">
    <p>Static footer — © 2026 Your Project Name</p>
  </div>
</footer>

<style>
  .site-header {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    z-index: 20;
    background: transparent;
    color: #ffffff;
  }

  .header-inner {
  max-width: 1120px;
  margin: 0 auto;
  padding: 1rem 1.5rem;
  margin-top: 1rem; /* Adjust up or down (e.g., 0.75rem or 1rem) */
  display: flex;
  align-items: center;
  justify-content: space-between;
}

  .brand,
  .nav a {
    color: inherit;
    text-decoration: none;
    text-shadow: 0 1px 8px rgba(0, 0, 0, 0.5);
  }

  .brand {
    font-family: 'Stardos Stencil', serif;
    font-size: clamp(1.75rem, 4vw, 2.75rem);
    font-weight: 700;
    line-height: 1.05;
    letter-spacing: 0.02em;
  }

  .nav {
    display: flex;
    gap: 1.5rem;
    font-size: 0.95rem;
    font-weight: 500;
  }

  .top-section {
    position: relative;
    width: 100%;
    height: 100vh;
    min-height: 540px;
    overflow: hidden;
    background: #111827;
  }

  .top-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }

  .story-section {
    position: relative;
    background: #0f172a;
    color: #f8fafc;
  }

  .sticky-stage {
    position: sticky;
    top: 0;
    z-index: 1;
    height: 100vh;
    width: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 4.5rem 1.5rem 1.5rem;
    overflow: hidden;
  }

  .stage-viewport {
    width: 100%;
    height: 100%;
    max-width: 900px;
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
  }

  .zoom-wrapper {
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: transform 0.75s cubic-bezier(0.22, 1, 0.36, 1), transform-origin 0.75s cubic-bezier(0.22, 1, 0.36, 1);
    will-change: transform, transform-origin;
  }

  .unclipped-image {
    max-width: 100%;
    max-height: 100%;
    width: auto;
    height: auto;
    object-fit: contain;
    display: block;
  }

  .story-steps {
    position: relative;
    z-index: 2;
    max-width: 560px;
    margin: -85vh auto 0;
    padding: 25vh 1.5rem 35vh;
    display: flex;
    flex-direction: column;
    gap: 55vh;
  }

  .story-card {
    background: rgba(15, 23, 42, 0.88);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 255, 255, 0.18);
    border-radius: 12px;
    padding: 1.5rem;
    opacity: 0.72;
    transition: opacity 0.25s ease, transform 0.25s ease, border-color 0.25s ease;
  }

  .story-card.is-active {
    opacity: 1;
    border-color: rgba(255, 255, 255, 0.5);
    transform: translateY(-4px);
  }

  .step-label {
    display: inline-block;
    font-size: 0.8rem;
    font-weight: 600;
    letter-spacing: 0.08em;
    opacity: 0.75;
    margin-bottom: 0.35rem;
  }

  .story-card h2 {
    font-size: 1.3rem;
    margin-bottom: 0.5rem;
  }

  .site-footer {
    position: relative;
    z-index: 15;
    background: #111827;
    color: #e5e7eb;
    border-top: 1px solid rgba(255, 255, 255, 0.1);
  }

  .footer-inner {
    max-width: 1120px;
    margin: 0 auto;
    padding: 1.5rem;
    text-align: center;
    font-size: 0.9rem;
  }
</style>