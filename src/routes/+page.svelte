<script lang="ts">
  import { onMount } from 'svelte';

  const storySteps = [
    {
      title: 'Chapter I: The Wide View',
      copy: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.'
    },
    {
      title: 'Chapter II: Closing In',
      copy: 'Sed nisi. Nulla quis sem at nibh elementum imperdiet. Duis sagittis ipsum. Praesent mauris. Fusce nec tellus sed augue.'
    },
    {
      title: 'Chapter III: Deep Detail',
      copy: 'Semper porta. Mauris massa. Vestibulum lacinia arcu eget nulla. Class aptent taciti sociosqu ad litora torquent.'
    }
  ];

  let storySection: HTMLElement;
  let activeStep = $state(0);
  let zoomScale = $state(1);

  onMount(() => {
    const updateScrollZoom = () => {
      if (!storySection) return;
      const rect = storySection.getBoundingClientRect();
      const scrollable = Math.max(storySection.offsetHeight - window.innerHeight, 1);
      const progress = Math.min(Math.max(-rect.top / scrollable, 0), 1);

      // Smoothly zoom from 1.0x up to 1.45x as the user scrolls through the section
      zoomScale = 1 + progress * 0.45;
    };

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

    updateScrollZoom();
    window.addEventListener('scroll', updateScrollZoom, { passive: true });
    window.addEventListener('resize', updateScrollZoom, { passive: true });

    return () => {
      observer.disconnect();
      window.removeEventListener('scroll', updateScrollZoom);
      window.removeEventListener('resize', updateScrollZoom);
    };
  });
</script>

<header class="site-header">
  <div class="header-inner">
    <a href="#top" class="brand">Site Title</a>
    <nav class="nav" aria-label="Primary">
      <a href="#top">Top</a>
      <a href="#story">Story</a>
      <a href="#footer">Footer</a>
    </nav>
  </div>
</header>

<main>
  <!-- Section 1: Top image section under transparent header -->
  <section id="top" class="top-section" aria-label="Top visual">
    <img src="/hero.jpg" alt="Uploaded top section image" class="top-image" />
    <div class="top-overlay">
      <p>Scroll down to explore</p>
    </div>
  </section>

  <!-- Section 2: Zoom + scrollytelling -->
  <section id="story" bind:this={storySection} class="story-section" aria-label="Zoom scrollytelling">
    <div class="sticky-stage">
      <div class="zoom-canvas" style={`transform: scale(${zoomScale.toFixed(3)});`}>
        <img src="/hero.jpg" alt="Zooming scene detail" class="zoom-image" />
      </div>
      <div class="stage-scrim"></div>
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
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .brand {
    color: inherit;
    text-decoration: none;
    font-weight: 700;
    letter-spacing: 0.02em;
    text-shadow: 0 1px 8px rgba(0, 0, 0, 0.45);
  }

  .nav {
    display: flex;
    gap: 1.5rem;
  }

  .nav a {
    color: inherit;
    text-decoration: none;
    font-size: 0.95rem;
    font-weight: 500;
    text-shadow: 0 1px 8px rgba(0, 0, 0, 0.45);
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

  .top-overlay {
    position: absolute;
    inset: auto 0 2rem 0;
    display: flex;
    justify-content: center;
    color: #ffffff;
    font-size: 0.95rem;
    letter-spacing: 0.04em;
    text-shadow: 0 1px 8px rgba(0, 0, 0, 0.6);
  }

  .story-section {
    position: relative;
    background: #0f172a;
    color: #f8fafc;
    padding-bottom: 4rem;
  }

  .sticky-stage {
    position: sticky;
    top: 0;
    height: 100vh;
    width: 100%;
    overflow: hidden;
  }

  .zoom-canvas {
    width: 100%;
    height: 100%;
    transform-origin: center center;
    will-change: transform;
  }

  .zoom-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }

  .stage-scrim {
    position: absolute;
    inset: 0;
    background: linear-gradient(
      to bottom,
      rgba(15, 23, 42, 0.25),
      rgba(15, 23, 42, 0.55)
    );
    pointer-events: none;
  }

  .story-steps {
    position: relative;
    z-index: 10;
    max-width: 640px;
    margin: -75vh auto 0;
    padding: 0 1.5rem 2rem;
    display: flex;
    flex-direction: column;
    gap: 45vh;
  }

  .story-card {
    background: rgba(15, 23, 42, 0.84);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 255, 255, 0.16);
    border-radius: 12px;
    padding: 1.5rem;
    opacity: 0.65;
    transition: opacity 0.25s ease, transform 0.25s ease, border-color 0.25s ease;
  }

  .story-card.is-active {
    opacity: 1;
    border-color: rgba(255, 255, 255, 0.45);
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
    font-size: 1.35rem;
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