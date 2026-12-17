<script>
import { base } from "$app/paths";
import Seo from "$lib/components/Seo.svelte";

const viteConfig = `// vite.config.ts
import intuition from 'intuition-ui/vite';

export default defineConfig({
  plugins: [react(), intuition()] // or vue(), sveltekit()
});`;

const results = [
  { label: "No docs", value: 3 },
  { label: "Raw manifest", value: 41 },
  { label: "Generated docs", value: 74 },
];
</script>

<Seo
  title="Intuition UI"
  description="Intuition UI, my undergrad thesis: Web Components written once, idiomatic in React, Vue and Svelte, with AI docs that took LLM-generated code from 3% to 74% correct."
  path="/thoughts/intuition-ui"
  image="/thoughts/intuition-ui-frameworks.jpg"
  type="article"
/>

<main class="detail-container">
  <a href="{base}/thoughts" class="back-link">
    <svg class="back-icon" viewBox="0 0 640 640" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
      <path d="M169.4 297.4C156.9 309.9 156.9 330.2 169.4 342.7L361.4 534.7C373.9 547.2 394.2 547.2 406.7 534.7C419.2 522.2 419.2 501.9 406.7 489.4L237.3 320L406.6 150.6C419.1 138.1 419.1 117.8 406.6 105.3C394.1 92.8 373.8 92.8 361.3 105.3L169.3 297.3z"/>
    </svg>
    back
  </a>

  <span class="post-tag">Web Components · AI</span>
  <h1 class="post-title">Intuition UI</h1>
  <p class="post-date">December 16, 2026</p>

  <p class="post-body">My undergrad thesis is finally done, and for once it's something I actually use: Intuition UI, a small library of web components that works the same way in React, Vue and Svelte, and that AI tools can use without making things up.</p>

  <p class="post-body">It started with two annoyances. The first: component libraries usually belong to one framework. If you want the same button in Vue or Svelte, someone has to port it by hand, and those ports slowly drift apart.</p>

  <p class="post-body">The second is AI. More and more UI code is written by a model, but a brand-new library isn't in its training data. So it guesses, and a guessed API looks fine right up until you run it.</p>

  <p class="post-body">So the idea is simple: write each component once, and describe it once, in a single file. Everything else is generated from that file: the version for your framework, the types, and a short set of docs written for AI tools. Nothing is maintained twice, so nothing drifts.</p>

  <p class="post-body">Getting started is one plugin in your Vite config:</p>

  <pre><code>{viteConfig}</code></pre>

  <p class="post-body">After that, you write the code the way your framework likes it, and you get the exact same result:</p>

  <figure class="post-image">
    <img src="{base}/thoughts/intuition-ui-frameworks.jpg" alt="The same radio group and select written in React with onChange, in Vue with v-model and in Svelte with bind:value, each next to its production build, which looks identical in all three" />
    <figcaption>Same components in React, Vue and Svelte, each written the way that framework likes it. The rendered result is identical.</figcaption>
  </figure>

  <p class="post-body">It's light, too. The whole library is around 13 kB gzipped, the framework layer adds about 1 kB on top, and you can even drop it into a plain HTML page straight from a CDN.</p>

  <p class="post-body">The part I was most curious about was the AI side, so I put it to the test. Seven models (Claude, GPT-5 and Gemini) got the same small tasks, like a sign-up form or a FAQ with a modal, in all three frameworks. Sometimes with no docs, sometimes with the raw description file, sometimes with the generated docs. An answer only counted if it compiled and actually worked in the browser.</p>

  <figure class="chart" aria-label="Share of correct answers by documentation given to the model">
    {#each results as r}
      <div class="chart-row">
        <span class="chart-label">{r.label}</span>
        <div class="chart-track"><div class="chart-bar" style="width: {r.value}%"></div></div>
        <span class="chart-value">{r.value}%</span>
      </div>
    {/each}
    <figcaption>Answers that were fully correct, out of 126 per condition.</figcaption>
  </figure>

  <p class="post-body">With no docs, the models made things up most of the time. With the generated docs, just one answer out of 126 used something that doesn't exist. Same models, same prompts, only better reading material. My takeaway: if AI is going to write code with your library, the docs you write for it are part of your API.</p>

  <p class="post-body">It's not magic, though. Web components cost a bit more to create than plain HTML elements, so a list with thousands of rows will feel it. On a normal screen, it's a couple of milliseconds. And since I wrote the test tasks myself, I'd love to see someone else try to break it.</p>

  <p class="post-body">It's on npm as <code>intuition-ui</code>, MIT licensed. <a href="https://www.npmjs.com/package/intuition-ui" target="_blank" rel="noopener noreferrer" class="post-link">npm</a> · <a href="https://github.com/codenicolai/intuition" target="_blank" rel="noopener noreferrer" class="post-link">GitHub →</a></p>
</main>

<style>
.detail-container {
  width: 40vw;
  margin: 2rem auto 5rem auto;
  display: flex;
  flex-direction: column;
  gap: 1.15rem;
}
@media (max-width: 768px) { .detail-container { width: 88vw; } }

.back-link { display: inline-flex; align-items: center; gap: 0.4rem; font-family: "Montserrat", sans-serif; font-size: 0.82rem; font-weight: 600; color: var(--color-text-muted); text-decoration: none; padding: 0.38rem 0.85rem 0.38rem 0.6rem; border-radius: 999px; border: 1px solid var(--color-border); background: transparent; transition: color 0.2s, border-color 0.2s, background 0.2s; margin-bottom: 0.5rem; align-self: flex-start; }
.back-link:hover {
  color: var(--color-text);
  border-color: var(--color-border);
  background: var(--color-tag-bg);
}
.back-icon { width: 12px; height: 12px; fill: currentColor; flex-shrink: 0; }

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
  font-size: 1.9rem;
  font-weight: 700;
  margin: 0;
  line-height: 1.3;
  color: var(--color-text);
}

.post-date {
  font-family: "Montserrat", sans-serif;
  font-size: 0.8rem;
  color: var(--color-text-muted);
  margin: -0.4rem 0 0.8rem 0;
}

.post-body {
  font-family: "Montserrat", sans-serif;
  font-size: 0.97rem;
  color: var(--color-text-secondary);
  line-height: 1.85;
  margin: 0;
}

.post-link {
  color: var(--color-sapphire);
  font-weight: 600;
  text-decoration: none;
}
.post-link:hover {
  text-decoration: underline;
}

code {
  font-family: "Courier New", monospace;
  font-size: 0.88em;
  background: var(--color-tag-bg);
  color: var(--color-tag-text);
  padding: 0.1em 0.4em;
  border-radius: 4px;
}

pre {
  margin: 0;
  padding: 1rem 1.2rem;
  background: var(--color-tag-bg);
  border: 1px solid var(--color-border);
  border-radius: 10px;
  overflow-x: auto;
}
pre code {
  display: block;
  padding: 0;
  background: none;
  font-size: 0.82rem;
  line-height: 1.6;
  white-space: pre;
}

.post-image {
  margin: 0.5rem 0;
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
}
.post-image img {
  width: 100%;
  height: auto;
  border-radius: 12px;
  border: 1px solid var(--color-border);
  display: block;
}
.post-image figcaption,
.chart figcaption {
  font-family: "Montserrat", sans-serif;
  font-size: 0.78rem;
  color: var(--color-text-muted);
  text-align: center;
}

.chart {
  margin: 0.5rem 0;
  padding: 1.2rem 1.3rem;
  border: 1px solid var(--color-border);
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}
.chart-row {
  display: grid;
  grid-template-columns: 8.5rem 1fr 2.8rem;
  align-items: center;
  gap: 0.8rem;
  font-family: "Montserrat", sans-serif;
}
.chart-label {
  font-size: 0.82rem;
  color: var(--color-text-secondary);
}
.chart-track {
  height: 0.7rem;
  background: var(--color-tag-bg);
  border-radius: 999px;
  overflow: hidden;
}
.chart-bar {
  height: 100%;
  min-width: 0.4rem;
  background: var(--color-sapphire);
  border-radius: 999px;
}
.chart-value {
  font-size: 0.85rem;
  font-weight: 700;
  color: var(--color-text);
  text-align: right;
}
@media (max-width: 768px) {
  .chart-row { grid-template-columns: 6.5rem 1fr 2.5rem; gap: 0.5rem; }
}
</style>
