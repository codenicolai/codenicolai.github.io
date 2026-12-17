<script>
import { base } from "$app/paths";
import Seo from "$lib/components/Seo.svelte";
</script>

<Seo
  title="Thoughts"
  description="Notes on tech, JavaScript, system design, and leadership from Leonardo Nicolai."
  path="/thoughts"
/>

<main class="detail-container">
  <a href="{base}/" class="back-link">
    <svg class="back-icon" viewBox="0 0 640 640" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
      <path d="M169.4 297.4C156.9 309.9 156.9 330.2 169.4 342.7L361.4 534.7C373.9 547.2 394.2 547.2 406.7 534.7C419.2 522.2 419.2 501.9 406.7 489.4L237.3 320L406.6 150.6C419.1 138.1 419.1 117.8 406.6 105.3C394.1 92.8 373.8 92.8 361.3 105.3L169.3 297.3z"/>
    </svg>
    back
  </a>

  <h1 class="detail-title">Thoughts</h1>
  <p class="detail-subtitle">Notes on tech, Javascript, and the job.</p>

  <a href="{base}/thoughts/intuition-ui" class="post-item">
    <span class="post-tag">Web Components · AI</span>
    <h2 class="post-title">Intuition UI</h2>
    <p class="post-date">December 16, 2026</p>
  </a>


  <a href="{base}/thoughts/design-system-intro" class="post-item">
    <span class="post-tag">System Design</span>
    <h2 class="post-title">Getting started with system design</h2>
    <p class="post-date">August 29, 2026</p>
  </a>


  <a href="{base}/thoughts/game-mac-port" class="post-item">
    <span class="post-tag">AI</span>
    <h2 class="post-title">I ported a Windows game to Mac using Claude</h2>
    <p class="post-date">August 21, 2026</p>
  </a>


  <a href="{base}/thoughts/tech-lead" class="post-item">
    <span class="post-tag">Leadership</span>
    <h2 class="post-title">Becoming a tech lead when you were just writing code</h2>
    <p class="post-date">April 2, 2026</p>
  </a>


  <a href="{base}/thoughts/barrel-files" class="post-item">
    <span class="post-tag">React</span>
    <h2 class="post-title">The hidden cost of barrel files</h2>
    <p class="post-date">January 14, 2026</p>
  </a>


  <a href="{base}/thoughts/memoization-react" class="post-item">
    <span class="post-tag">React</span>
    <h2 class="post-title">Memoization in React: when it helps and when it just adds noise</h2>
    <p class="post-date">October 30, 2025</p>
  </a>


</main>

<style>
.detail-container {
  width: 40vw;
  margin: 2rem auto 5rem auto;
  display: flex;
  flex-direction: column;
}
@media (max-width: 768px) { .detail-container { width: 88vw; } }

.back-link { display: inline-flex; align-items: center; gap: 0.4rem; font-family: "Montserrat", sans-serif; font-size: 0.82rem; font-weight: 600; color: var(--color-text-muted); text-decoration: none; padding: 0.38rem 0.85rem 0.38rem 0.6rem; border-radius: 999px; border: 1px solid var(--color-border); background: transparent; transition: color 0.2s, border-color 0.2s, background 0.2s; margin-bottom: 1.5rem; align-self: flex-start; }
.back-link:hover {
  color: var(--color-text);
  border-color: var(--color-border);
  background: var(--color-tag-bg);
}
.back-icon { width: 12px; height: 12px; fill: currentColor; flex-shrink: 0; }

.detail-title {
  font-family: "Montserrat", sans-serif;
  font-size: 2rem;
  font-weight: 700;
  margin: 0 0 0.3rem 0;
  color: var(--color-text);
}
.detail-subtitle {
  font-family: "Montserrat", sans-serif;
  font-size: 0.9rem;
  color: var(--color-text-muted);
  margin: 0 0 3rem 0;
}

.post-item {
  display: flex;
  flex-direction: column;
  gap: 0.45rem;
  padding: 0.5rem 0.25rem;
  text-decoration: none;
  transition: transform 0.38s cubic-bezier(0.22, 0.61, 0.36, 1);
  will-change: transform;
  margin-bottom: 15px;
}
.post-item:hover {
  transform: scale(1.01);
  cursor: pointer;
}
.post-item:hover .post-title {
  text-decoration: underline;
}

.post-tag {
  font-family: "Montserrat", sans-serif;
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--color-sapphire);
}

.post-title {
  font-family: "Montserrat", sans-serif;
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--color-text-secondary);
  margin: 0;
  line-height: 1.4;
}

.post-date {
  font-family: "Montserrat", sans-serif;
  font-size: 0.8rem;
  color: var(--color-text-muted);
  margin: 0;
}

.divider {
  width: 100%;
  height: 1px;
  background: var(--color-border);
  margin: 1.5rem 0;
}
</style>
