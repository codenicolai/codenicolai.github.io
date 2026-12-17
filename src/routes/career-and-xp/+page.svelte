<script>
import { base } from "$app/paths";
import Seo from "$lib/components/Seo.svelte";

const certifications = [
	{
		name: "Claude Certified",
		issuer: "Anthropic",
		description:
			"Certified on building and integrating with Claude, Anthropic's AI models.",
		logo: "anthropic.svg",
		url: "https://academy.claude.com/verify/84ba4a0b1492a85d3033c71e86aaf478",
	},
	{
		name: "English C1 Advanced",
		issuer: "EF SET",
		description:
			"C1 (Advanced) English proficiency, certified by the EF SET English Certificate.",
		logo: "efset.svg",
		url: "https://cert.efset.org/pt/4w9K8g",
	},
	{
		name: "Gestão eficaz de projetos e equipes",
		issuer: "Santander Open Academy",
		description:
			"Project and team management course by Santander Open Academy.",
		logo: "santander.png",
		url: null,
	},
];
</script>

<Seo
  title="Career & XP"
  description="Career timeline, roles, experience, education, and certifications of Leonardo Nicolai, from intern to Technical Lead."
  path="/career-and-xp"
/>

<main class="detail-container">
  <a href="{base}/" class="back-link">
    <svg class="back-icon" viewBox="0 0 640 640" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
      <path d="M169.4 297.4C156.9 309.9 156.9 330.2 169.4 342.7L361.4 534.7C373.9 547.2 394.2 547.2 406.7 534.7C419.2 522.2 419.2 501.9 406.7 489.4L237.3 320L406.6 150.6C419.1 138.1 419.1 117.8 406.6 105.3C394.1 92.8 373.8 92.8 361.3 105.3L169.3 297.3z"/>
    </svg>
    back
  </a>

  <h1 class="detail-title">Career &amp; XP</h1>

  <!-- Experience -->
  <section class="section">
    <h2 class="section-title">Experience</h2>

    <div class="timeline">
      <div class="timeline-item">
        <a class="timeline-logo" href="https://dynamox.net" target="_blank" rel="noopener noreferrer" aria-label="Dynamox website">
          <img src="{base}/logos/dynamox.png" alt="Dynamox logo" />
        </a>
        <div class="timeline-body">
          <div class="timeline-header">
            <span class="company">Dynamox</span>
            <span class="role">Software Engineer</span>
            <span class="period">Sep 2026 – Present</span>
          </div>
          <p class="timeline-desc">Works on an alerting platform with around 120 million published alerts, building FastAPI and Node.js services on Google Cloud with BigQuery, Spanner, Kafka and Redis. Migrated a MongoDB collection to Spanner and set up AI agents integrated through MCP servers.</p>
        </div>
      </div>

      <div class="timeline-item">
        <a class="timeline-logo" href="https://atlasgov.com" target="_blank" rel="noopener noreferrer" aria-label="Atlas Governance website">
          <img src="{base}/logos/atlas-governance.jpeg" alt="Atlas Governance logo" />
        </a>
        <div class="timeline-body">
          <div class="timeline-header">
            <span class="company">Atlas Governance</span>
            <span class="role">Technical Lead</span>
            <span class="period">Jun 2022 – Aug 2026 · Remote</span>
          </div>
          <p class="timeline-desc">Led a team of 6 developers and QAs on a shareholder-management platform handling datasets of up to 500K shareholders, owning discovery, estimates, and delivery. Delivered 3 AI-powered integrations, translation, transcription, and summarization.</p>
        </div>
      </div>

      <div class="timeline-item">
        <a class="timeline-logo" href="https://porter.com.br" target="_blank" rel="noopener noreferrer" aria-label="Porter Group website">
          <img src="{base}/logos/porter-group.jpeg" alt="Porter Group logo" />
        </a>
        <div class="timeline-body">
          <div class="timeline-header">
            <span class="company">Porter Group</span>
            <span class="role">Software Engineer</span>
            <span class="period">Nov 2020 – Jun 2022 · Florianópolis, Brazil</span>
          </div>
          <p class="timeline-desc">Maintained real-time WebSocket systems for a monitoring platform and built a UI component library to standardize code across applications.</p>
        </div>
      </div>

      <div class="timeline-item">
        <a class="timeline-logo" href="https://sanarmed.com" target="_blank" rel="noopener noreferrer" aria-label="Sanar website">
          <img src="{base}/logos/sanar.jpeg" alt="Sanar logo" />
        </a>
        <div class="timeline-body">
          <div class="timeline-header">
            <span class="company">Sanar</span>
            <span class="role">Software Engineer</span>
            <span class="period">Apr 2020 – Aug 2020 · Remote</span>
          </div>
          <p class="timeline-desc">Set up the initial tech stack and developed CRUD features integrated with GraphQL APIs, including media upload handling.</p>
        </div>
      </div>

      <div class="timeline-item">
        <a class="timeline-logo" href="https://www.sponte.com.br" target="_blank" rel="noopener noreferrer" aria-label="Sponte website">
          <img src="{base}/logos/sponte.png" alt="Sponte logo" />
        </a>
        <div class="timeline-body">
          <div class="timeline-header">
            <span class="company">Sponte</span>
            <span class="role">Software Engineer</span>
            <span class="period">Feb 2019 – Apr 2020 · Dois Vizinhos, Brazil</span>
          </div>
          <p class="timeline-desc">Contributed to a UI component library and integrated backend APIs, with a focus on code quality through integration testing.</p>
        </div>
      </div>

      <div class="timeline-item last">
        <a class="timeline-logo" href="https://www.codengage.com" target="_blank" rel="noopener noreferrer" aria-label="Codengage website">
          <img src="{base}/logos/codengage.jpg" alt="Codengage logo" />
        </a>
        <div class="timeline-body">
          <div class="timeline-header">
            <span class="company">Codengage</span>
            <span class="role">Intern</span>
            <span class="period">Oct 2018 – Feb 2020 · Dois Vizinhos, Brazil</span>
          </div>
          <p class="timeline-desc">Helped build a PWA UI, added a GraphQL integration to an existing API, and wrote unit and integration tests.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Education -->
  <section class="section">
    <h2 class="section-title">Education</h2>
    <div class="timeline">
      <div class="timeline-item last">
        <a class="timeline-logo" href="https://www.utfpr.edu.br" target="_blank" rel="noopener noreferrer" aria-label="UTFPR website">
          <img src="{base}/logos/utfpr.svg" alt="UTFPR logo" />
        </a>
        <div class="timeline-body">
          <div class="timeline-header">
            <span class="company">UTFPR</span>
            <span class="role">Bachelor's Degree in Computer Science</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Certifications -->
  <section class="section">
    <h2 class="section-title">Certifications</h2>
    <div class="cert-list">
      {#each certifications as cert}
        <svelte:element this={cert.url ? "a" : "div"} class="cert-row" href={cert.url} target={cert.url ? "_blank" : undefined} rel={cert.url ? "noopener noreferrer" : undefined}>
          <span class="cert-logo">
            <img src="{base}/logos/{cert.logo}" alt="{cert.issuer} logo" />
          </span>
          <span class="cert-info">
            <span class="cert-header">
              <span class="cert-name">{cert.name}</span>
              <span class="cert-issuer">{cert.issuer}</span>
            </span>
            <span class="cert-description">{cert.description}</span>
          </span>
        </svelte:element>
      {/each}
    </div>
  </section>

  <!-- Events & Talks -->
  <section class="section last-section">
    <h2 class="section-title">Events &amp; Talks</h2>

    <article class="event">
      <div class="event-header">
        <span class="event-logo">
          <img src="{base}/logos/tdc.png" alt="TDC logo" />
        </span>
        <h3 class="event-title">TDC Innovation — Florianópolis</h3>
        <p class="event-date">2023</p>
      </div>

      <p class="body-text">Attended TDC Innovation in Florianópolis, one of the largest developer conferences in Brazil.</p>
    </article>
  </section>
</main>

<style>
.detail-container {
  width: 40vw;
  margin: 2rem auto 4rem auto;
  display: flex;
  flex-direction: column;
}
@media (max-width: 768px) {
  .detail-container { width: 88vw; }
}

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
  margin: 0 0 2.5rem 0;
  color: var(--color-text);
}

/* Sections */
.section { margin-bottom: 3rem; }
.section.last-section { margin-bottom: 0; }
.section-title {
  font-family: "Montserrat", sans-serif;
  font-size: 1rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--color-text-muted);
  margin: 0 0 1.5rem 0;
  padding-bottom: 0.5rem;
  border-bottom: 1px solid var(--color-border);
}

/* Timeline */
.timeline { display: flex; flex-direction: column; }
.timeline-item {
  display: flex;
  gap: 1.25rem;
  position: relative;
  padding-bottom: 2rem;
}
.timeline-item:not(.last)::before {
  content: '';
  position: absolute;
  left: 17px;
  top: 38px;
  bottom: 0;
  width: 1px;
  background: var(--color-border);
}
.timeline-logo {
  width: 36px;
  height: 36px;
  border-radius: 9px;
  background: #ffffff;
  border: 1px solid var(--color-border);
  flex-shrink: 0;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  z-index: 1;
  cursor: pointer;
  transition: transform 0.2s, border-color 0.2s;
}
.timeline-logo:hover {
  transform: scale(1.06);
}
.timeline-logo img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}
.timeline-body { flex: 1; }
.timeline-header {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 0.5rem;
  margin-bottom: 0.6rem;
}
.company {
  font-family: "Montserrat", sans-serif;
  font-size: 1rem;
  font-weight: 700;
  color: var(--color-text-secondary);
}
.role {
  font-family: "Montserrat", sans-serif;
  font-size: 0.9rem;
  color: var(--color-text-muted);
  font-style: italic;
}
.period {
  font-family: "Montserrat", sans-serif;
  font-size: 0.78rem;
  color: var(--color-text-muted);
  margin-left: auto;
}
.timeline-desc {
  font-family: "Montserrat", sans-serif;
  font-size: 0.9rem;
  color: var(--color-text-secondary);
  line-height: 1.6;
  margin: 0;
}

/* Certifications */
.cert-list {
  display: flex;
  flex-direction: column;
}
.cert-row {
  display: flex;
  align-items: center;
  gap: 0.85rem;
  padding: 0.9rem 0;
  text-decoration: none;
}
a.cert-row {
  cursor: pointer;
}
.cert-logo {
  width: 36px;
  height: 36px;
  border-radius: 9px;
  background: #ffffff;
  border: 1px solid var(--color-border);
  flex-shrink: 0;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 5px;
}
.cert-logo img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}
.cert-info {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
  min-width: 0;
}
.cert-header {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 0.4rem;
}
.cert-name {
  font-family: "Montserrat", sans-serif;
  font-size: 0.85rem;
  font-weight: 700;
  color: var(--color-text-secondary);
  line-height: 1.3;
}
.cert-issuer {
  font-family: "Montserrat", sans-serif;
  font-size: 0.75rem;
  color: var(--color-text-muted);
}
.cert-description {
  font-family: "Montserrat", sans-serif;
  font-size: 0.78rem;
  color: var(--color-text-muted);
  line-height: 1.4;
}

/* Events */
.event {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
}

.event-header {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.65rem;
}

.event-logo {
  width: 28px;
  height: 28px;
  border-radius: 8px;
  background: #ffffff;
  border: 1px solid var(--color-border);
  flex-shrink: 0;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 4px;
}

.event-logo img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.event-title {
  font-family: "Montserrat", sans-serif;
  font-size: 1rem;
  font-weight: 700;
  color: var(--color-text-secondary);
  margin: 0;
}

.event-date {
  font-family: "Montserrat", sans-serif;
  font-size: 0.78rem;
  color: var(--color-text-muted);
  margin: 0 0 0 auto;
}

.body-text {
  font-family: "Montserrat", sans-serif;
  font-size: 0.9rem;
  color: var(--color-text-secondary);
  line-height: 1.6;
  margin: 0;
}

</style>
