---
layout: home
title: Home
---

<style>
.intro-flex {
  display: flex;
  align-items: flex-start;
  gap: 35px;
  margin-bottom: 1rem;
}
.profile-block {
    flex: 0 0 auto;
    width: min(85vw, 300px);   /* was: width: 200px; */
}
.profile-block img {
  width: 100%;
  display: block;
}
.profile-affiliations {
  font-size: 0.85rem;
  line-height: 1.8;
  margin-top: 18px;
  text-align: center;
}
.profile-contact {
  font-size: 0.85rem;
  margin-top: 16px;
  text-align: center;
}
.profile-contact a {
    font-size: 0.95rem;
  text-decoration: none;
}
.profile-links {
  display: flex;
  justify-content: center;
  gap: 16px;
  margin-top: 12px;
}
.profile-links a {
  display: inline-flex;
  color: #555;
}
.profile-links a:hover {
  color: #c43e54;
}
.profile-links svg {
  width: 25px;
  height: 25px;
  fill: currentColor;
}
.intro-text {
  min-width: 0;
}
.intro-text > *:first-child {
  margin-top: 0;
}
.jmp-flex {
  display: flex;
  flex-direction: row;
  gap: 40px;
  align-items: flex-start;   /* top of image = top of the "Job Market Paper" heading */
  margin-bottom: 20px;
}
.jmp-text {
  flex: 1;
  min-width: 0;
}
.jmp-text > h2:first-child {
  margin-top: 0;             /* so the heading starts exactly at the top of the row */
}
.jmp-title {
  color: #211e29;
  font-size: 1.05rem;
  font-weight: bold;
  text-decoration: none;
}
.jmp-title:hover {
  color: #c43e54;
}
.jmp-flex img {
  width: 280px;
  flex-shrink: 0;
  display: block;
}
.section-break {
  clear: both;
  border: 0;
  border-top: 1px solid #ddd;
  margin-top: 4rem;
  margin-bottom: 2.5rem;
}
/* Highlighted video link in the presentations list */
.video-badge {
  color: #c43e54 !important;
  font-weight: 600;
  text-decoration: none;
  white-space: nowrap;
}
/* ---------- Research sections (publications, working papers, WIP) ---------- */
h2 {
  margin-top: 1.5rem;
  margin-bottom: 1.5rem;
}
hr {
  margin: 3.5rem 0 0;
  border: 0;
  border-top: 1px solid #e6e4e9;
}
.paper {
  margin-bottom: 1.5rem;
}
.paper:last-child {
  margin-bottom: 1em;
}
.paper-title {
  color: #211e29;
  font-size: 1.05rem;
  font-weight: 700;
}
a.paper-title {
  text-decoration: none;
  transition: color 0.15s ease;
}
a.paper-title:hover,
a.paper-title:focus-visible {
  color: #c43e54;
}
.paper-meta {
  font-size: 0.9rem;
  color: #555;
  margin: 0.35rem 0 0.8rem;
}
.paper-meta a {
  color: #555;
}
.paper-link {
  color: #c43e54 !important;   /* !important needed: the theme forces all links to dark grey */
  font-size: 0.9rem;
  text-decoration: none;
}
/* Collapsible abstract / presentations */
details.reveal {
  margin: 0.3rem 0 0;
}
details.reveal > summary {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  list-style: none;
  cursor: pointer;
  font-size: 0.85rem;
  color: #c43e54;
  padding: 0.2rem 0;
  user-select: none;
}
details.reveal > summary::-webkit-details-marker { display: none; }
details.reveal > summary::marker { content: ""; }
details.reveal > summary::before {
  content: "";
  flex: none;
  width: 0;
  height: 0;
  border-left: 5px solid currentColor;
  border-top: 4px solid transparent;
  border-bottom: 4px solid transparent;
  transition: transform 0.18s ease;
}
details.reveal[open] > summary::before {
  transform: rotate(90deg);
}
details.reveal > summary:focus-visible {
  outline: 2px solid #c43e54;
  outline-offset: 3px;
}
.reveal-body {
  font-size: 0.875rem;
  text-align: justify;
  margin: 0.55rem 0 0;
  padding-left: 1rem;
  border-left: 2px solid #ececf0;
}
.reveal-body + .reveal-body {
  margin-top: 0.4rem;
}
.reveal-body .label {
  color: #555;
}
@media (prefers-reduced-motion: reduce) {
  details.reveal > summary::before { transition: none; }
  a.paper-title { transition: none; }
}
/* Underline every link on hover so it is clear it is a link */
.intro-flex a:hover,
.jmp-flex a:hover,
.talks a:hover,
.paper a:hover {
  text-decoration: underline !important;
}
@media (max-width: 768px) {
  .intro-flex {
    flex-direction: column;
    align-items: center;
    gap: 1.5rem;
  }
  .profile-block {
    flex: 0 0 auto;
    width: 200px;
  }
  .jmp-flex {
    flex-direction: column !important;
  }
  .jmp-flex img {
    width: 100% !important;
  }
  .section-break {
    margin-top: 2.5rem;
  }
  .reveal-body {
    text-align: left;
  }
}
</style>

<div class="intro-flex">

  <div class="profile-block">
    <img src="assets/img/photoLP_s.jpg" alt="Luc Paluskiewicz">
    <div class="profile-affiliations">
      Paris School of Economics<br>
      Collège de France<br>
      EHESS
    </div>
    <div class="profile-contact">
      <a href="mailto:luc.paluskiewicz@psemail.eu">luc.paluskiewicz[at]psemail.eu</a><br>
    </div>
    <div class="profile-links">
      <a href="https://scholar.google.com/citations?user=194d6voAAAAJ&hl=fr&oi=ao" title="Google Scholar" aria-label="Google Scholar" target="_blank" rel="noopener">
        <svg viewBox="0 0 24 24" role="img"><path d="M12 3 1 9l11 6 9-4.91V17h2V9L12 3zM5 13.18v4L12 21l7-3.82v-4L12 17l-7-3.82z"/></svg>
      </a>
      <a href="https://lucpaluskiewicz.github.io/Luc_PALUSKIEWICZ_CV_En.pdf" title="Curriculum Vitae" aria-label="Curriculum Vitae" target="_blank" rel="noopener">
        <svg viewBox="0 0 24 24" role="img"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8l-6-6zm2 16H8v-2h8v2zm0-4H8v-2h8v2zm-3-5V3.5L18.5 9H13z"/></svg>
      </a>
    </div>
  </div>

  <div class="intro-text" markdown="1">

I am a PhD candidate in Economics at [Paris School of Economics (PSE)](https://www.parisschoolofeconomics.eu/) and [Collège de France](https://www.college-de-france.fr/fr). I am supervised by [Philippe Aghion](https://www.philippeaghion.com/) and affiliated with the [Farhi Innovation Lab](https://www.farhi-innovation-lab.fr/).

**I am on the 2026-2027 economics academic job market.**

My research interests lie in the Economics of Science and Innovation and in Political Economy. My main focus is on how political institutions shape innovation, especially how political pressures affect academics' production of ideas.

In 2025, I was a visiting scholar at the Department of Applied Economics of the Universitat Autonoma de Barcelona (hosted by [Riccardo Turati](https://sites.google.com/view/riccardoturati)), and the University of Munich LMU (hosted by [Fabian Waldinger](https://www.fabianwaldinger.com/)). During the Spring term 2026 I visited the University of Warwick (hosted by [Sascha O. Becker](https://www.sobecker.de/)).

Since 2023, I co-organize the [Brown Bag Economics of Innovation Seminar](https://www.parisschoolofeconomics.eu/evenements/brown-bag-economics-of-innovation-seminar/), which is a joint seminar between the Collège de France and INSEAD. Feel free to contact me if you would like to present.


  </div>
</div>

<hr class="section-break">

<div class="jmp-flex">

<div class="jmp-text">
<h2 id="job-market-paper">Job Market Paper</h2>

<a class="jmp-title" href="https://lucpaluskiewicz.github.io/publications/LucPaluskiewicz_JMP.pdf" target="_blank" rel="noopener">How to Silence Researchers? Evidence from Illiberal Policies in Hungary</a>
<p style="font-size: 0.9rem; color: #555; margin-top: 0.3rem; margin-bottom: 0.5rem;"> with <a href="https://raphaelwargon.github.io/" style="color: #555; text-decoration: none;">Raphaël Wargon</a>
<a href="https://lucpaluskiewicz.github.io/publications/LucPaluskiewicz_JMP.pdf" target="_blank" rel="noopener" style="color:#c43e54; font-size: 0.9rem; text-decoration: none;">[Last version]</a>
</p>

<p><u><strong>Abstract</strong></u></p>
<p style="font-size: 0.95rem; text-align: justify;">
Does political pressure on academics reduce the production of ideas? We study this question in Hungary after the election of Viktor Orbán in 2010, which started a lasting decline in academic freedom. Combining rich national research repositories and international bibliometric data, we compare, in a difference-in-differences design, researchers likely to be perceived as political opponents, based on their pre-2010 institutional affiliations and research topics, with neutral researchers. After 2010, perceived opponents publish 18% fewer papers and far fewer papers in top journals. We explain this loss by a decline in their number of co-authors, not by funding. These academics respond strongly by leaving the country, by expressing dissent against the government, mainly in English, or by self-censoring in their Hungarian-language work. Individual-level cross-country comparisons with Slovenia and Croatia show that all Hungarian researchers, not only perceived political opponents, shift their publications toward lower-ranked national-language journals and are more likely to leave the country.
</p>
</div>

<img src="assets/img/ceu_network.png" alt="Job market paper figure">

</div>

<p class="talks" style="font-size: 0.95rem; margin-bottom: 0.4rem;"><u>Presentations:</u> Innovation Seminar (LMU), Brown Bag Seminar in Innovation Economics (Collège de France and INSEAD), Applied Young Economists Webinar (AYEW), Political Economy & Public Economics Reading Group (University of Warwick), 2026 EAYE Annual Meeting, 2nd EUI ECO PhD Workshop (co-author), BSE Summer Forum Economics of Science and Innovation, CERGIC Internal Seminar, 8th International Conference on European Economics and Politics, <span style="font-weight: 600;">NBER Summer Institute 2026 Science of Science Funding</span> <a class="video-badge" href="https://youtu.be/8q3WXSysa-4?t=26204" target="_blank" rel="noopener">[&#127909; Recorded talk]</a>, EEA 2026 Annual Meeting, Micro and Macro Perspective of the Labor Market Virtual Workshop (Duke University), 11th ZEW Conference on the Economics of Innovation and Patenting, Internal Seminar LED (Paris 8), Internal Seminar (Collège de France).</p>

<p class="talks" style="font-size: 0.95rem;"><u>Media:</u> <a href="https://cepr.org/voxeu/columns/illiberal-penalty-what-political-pressure-does-science" target="_blank" rel="noopener" class="video-badge" style="white-space: normal;">The illiberal penalty: What political pressure does to science</a> (VoxEU / CEPR)</p>

---
## Publications

<div class="paper">
<a class="paper-title" href="https://onlinelibrary.wiley.com/doi/10.1111/iere.70107" target="_blank" rel="noopener">Scientific Isolation? The Consequences of Trump's China Initiative on Chinese Research</a>, <em>International Economic Review</em>
<p class="paper-meta">with <a href="https://www.philippeaghion.com/">Philippe Aghion</a>, Céline Antonin, <a href="https://davidstro.github.io/">David Strömberg</a>, <a href="https://xuepingsun.github.io/">Xueping Sun</a>, <a href="https://raphaelwargon.github.io/">Raphaël Wargon</a> and Karolina Westin <a class="paper-link" href="https://onlinelibrary.wiley.com/doi/10.1111/iere.70107" target="_blank" rel="noopener">Link</a></p>
<details class="reveal"><summary>Abstract</summary><p class="reveal-body">The 2018 China Initiative by the Trump administration complicated procedures and reduced funding for US-China research collaborations. Using Scopus data, we analyze its impact on Chinese research. We find that the China Initiative significantly lowered the average quality of both the publications and the co-authors of Chinese researchers with prior US collaborations compared to Chinese researchers with prior European collaborations. We estimate that the China Initiative reduced yearly citations for affected Chinese researchers by 6 percent. The effect was stronger for high-productivity Chinese researchers in US-dominated fields, especially when their US co-authors played a leading role.</p></details>
</div>
---
## Working Papers 

<div class="paper">
<a class="paper-title" href="https://lucpaluskiewicz.github.io/publications/The%20Life%20Cycle%20of%20Ideas.pdf" target="_blank" rel="noopener">The Life Cycle of Ideas and the Continuous Renewal of Science</a>
<p class="paper-meta">with <a href="https://www.philippeaghion.com/">Philippe Aghion</a>, <a href="https://sites.google.com/site/abergeaudeco">Antonin Bergeaud</a>, <a href="http://www.gder.info/">Gaétan de Rassenfosse</a> and <a href="https://raphaelwargon.github.io/">Raphaël Wargon</a> <a class="paper-link" href="https://lucpaluskiewicz.github.io/publications/The%20Life%20Cycle%20of%20Ideas.pdf" target="_blank" rel="noopener">[NBER version]</a></p>
<details class="reveal"><summary>Abstract</summary><p class="reveal-body">Despite exponential growth in scientific output, growing evidence suggests that breakthroughs are becoming harder to find, raising fears of long-run stagnation. Here, we reconcile these competing views by tracking the evolution of research topics across 70 years and 2.9 million papers in two structurally opposite disciplines: capital-intensive chemistry and labor-intensive economics. In both disciplines, most topics gain importance, reach a peak, and subsequently decline in their share of publications. However, their absolute output continues to grow, while text-based indicators show little decline in novelty or influence during the decades following a topic's emergence. New, enduring combinations of topics also continue to appear at a broadly stable rate. Together, these findings reveal a general mechanism of scientific renewal: while individual research lines inevitably mature and lose relative prominence, science as a whole sustains its vitality through continuous expansion and recombinant innovation. That these dynamics hold across disciplines at opposite ends of the funding spectrum points to a fundamental feature of how knowledge evolves.</p></details>
<details class="reveal"><summary>Presentations</summary><p class="reveal-body"><span class="label">Past:</span> Brown Bag Seminar in Innovation Economics (Collège de France and INSEAD), 11th Monash-Paris-Warwick-Zurich-CEPR Text-As-Data Workshop, NBER SI 2026 Science of Science Funding.</p></details>
</div>

<div class="paper">
<a class="paper-title" href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6674478" target="_blank" rel="noopener">The Political Legacy of Displacement: Evidence from the Spanish Republican Exile</a>
<p class="paper-meta">with <a href="https://cristinaaranzana.github.io/">Cristina Aranzana</a> <a class="paper-link" href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6674478" target="_blank" rel="noopener">[Working Paper]</a></p>
<details class="reveal"><summary>Abstract</summary><p class="reveal-body">This paper studies the long-run political consequences of forced displacement when refugees carry distinct political ideas. Following the collapse of the Spanish Republic in 1939, 500,000 left-leaning refugees fled into France, where they were allocated across internment camps. Municipalities exposed to a camp shifted towards the Communist Party, participated more in the Resistance, and reoriented their associative life. Drawing on new individual-level data, we show that refugees remained concentrated near the camps. The political legacy persists, with exposed municipalities showing lower support for the far right today, and is reactivated when the memory of the exile becomes more salient.</p></details>
<details class="reveal"><summary>Presentations</summary><p class="reveal-body"><span class="label">Past:</span> Congrès de l'Association Française d'Histoire Economique, UB PhD Seminar, Barcelona Applied PhD Seminar, 8th Economics and Politics Workshop, IEB Internal Work-in-Progress Seminar, UBHPE Workshop, BSE PhD Jamboree 2026, 4th Junior Workshop on The Economics of Migration, 10th International PhD Meeting in Economics, 6th Discrimination and Diversity Workshop, 5th Women in Political Economics Workshop 2026.</p><!--<p class="reveal-body"><span class="label">Upcoming:</span> </p>--></details>
</div>

---

## Work in Progress

<div class="paper">
<span class="paper-title">The Price of Property Right: Innovation in Soviet Union and Russia</span>
<p class="paper-meta">with <a href="https://fedorboboshin.github.io/">Fedor Boboshin</a> and <a href="https://sites.google.com/view/econjaecho/home">Jae Cho</a></p>
</div>

<div class="paper">
<span class="paper-title">The Downside of Gender Electoral Policies: Strategic Party Behaviour in Brazil</span>
<p class="paper-meta">with <a href="https://mariajosegonzalezfuentes.github.io/">María José González-Fuentes</a></p>
<details class="reveal"><summary>Abstract</summary><p class="reveal-body">Can party behaviour explain why gender equality policies fail to increase women's political representation? Using data from seven municipal elections, we show that Brazilian political parties undermine gender quotas and funding requirements by strategically placing female candidates in races where they expect weak performance while reserving "sure" races for men. Despite national-level compliance requirements, weak enforcement at the municipal level enables this strategic distribution across localities based on electoral competitiveness.</p></details>
<details class="reveal"><summary>Presentations</summary><p class="reveal-body"><span class="label">Past:</span> 3rd ENS de Lyon – University of Bologna PhD Workshop, 8th Economics and Politics Workshop, CERGIC Internal Seminar, Gender Gaps Conference 2024, PSE-GPET Internal Seminar.</p><!--<p class="reveal-body"><span class="label">Upcoming:</span> </p>--></details>
</div>
