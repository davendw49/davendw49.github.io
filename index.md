---
layout: homepage
---

## About Me

I work on **efficient large language models** and on extending them into **efficient physical AI**: hardware-aware architecture, scaling laws, efficient inference, and long-context agents, applied to VLA models and embodied agents on robots. My earlier work was in NLP and foundation-model training, including the first generation of geoscience LLMs. My goal is to build deployable AI systems under real limits on compute, memory, latency, and energy, through **model–system–hardware co-design**.

Currently, I am a Senior Research Fellow at UCL in the [SOFAIR Lab](https://www.sofair.uk), working with [Prof. David Barber](https://profiles.ucl.ac.uk/9842-david-barber). I also hold a lecturer-grade teaching appointment in the Department of Linguistics at UCL, where I am the module lead for [Advanced Computational Linguistics (PLIN0072)](https://www.ucl.ac.uk/module-catalogue/modules/advanced-computational-linguistics-PLIN0072) in 2026–2027, responsible for its design, delivery, and assessment. Prior to joining UCL, I was a Research Fellow at the Bayes Centre, University of Edinburgh, working in collaboration with [Prof. Luo Mai](https://luomai.github.io/) and [Prof. Jeff Pan](https://knowledge-representation.org/j.z.pan/). I also serve as a Visiting Research Fellow at Li Auto. Before that, I was a Research Assistant at the Hong Kong University of Science and Technology (Guangzhou), where I worked with Prof. *Jun Wang*, Prof. *Lei Chen*, and Prof. *Lionel M. Ni*. I obtained my Ph.D. at Shanghai Jiao Tong University, where I was fortunate to be supervised by Prof. *Weinan Zhang*, Prof. *Luoyi Fu*, and Prof. *Xinbing Wang*. During my Ph.D., I interned with the Data Team at TikTok and worked as an Applied Scientist Intern at Amazon Shanghai AI Lab. In 2021, I was selected for the *Wenjun Wu Honored Ph.D. Class*.

## Research

<style>
.eal-row{display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:10px 22px;margin:0;}
.eal-text{flex:1 1 340px;min-width:240px;}
.eal-col{flex:0 1 230px;min-width:200px;display:flex;justify-content:center;}
@media (min-width:700px){.eal-col{margin:-18px 0;}}
.eal-venn{width:100%;max-width:230px;height:auto;display:block;font-family:inherit;}
.eal-venn .c1{fill:rgba(66,133,244,.16);} .eal-venn .c2{fill:rgba(52,168,83,.16);} .eal-venn .c3{fill:rgba(234,120,40,.16);}
.eal-venn circle{stroke:rgba(128,128,128,.35);stroke-width:1;}
.eal-venn text{fill:currentColor;text-anchor:middle;}
.eal-venn a{cursor:pointer;color:inherit;}
.eal-venn a text{fill:currentColor;}
.eal-venn a .lab,.eal-venn a .core{text-decoration:underline;text-underline-offset:2px;}
.eal-venn a:hover text{opacity:.75;}
.eal-venn .lab{font-size:19px;font-weight:600;}
.eal-venn .field{font-size:9px;font-weight:600;letter-spacing:.08em;text-transform:uppercase;opacity:.6;}
.eal-venn .core{font-size:20px;font-weight:700;}
</style>

<div class="eal-row">
<div class="eal-text">
<p style="margin:0 0 3px;">I co-design models, systems, and hardware, in three directions:</p>
<ol style="margin:0 0 3px 1.2em;padding:0;">
<li><strong>Efficient Physical AI Systems.</strong> Efficient VLAs, bounded memory, and reusable adaptations, with scaling laws that fit the model to the chip, on real robots and devices.</li>
<li><strong>Agent Memory Systems.</strong> Agents that reuse context and memory instead of recomputing them, and how to evaluate and trust them.</li>
<li><strong>Efficient LLMs &amp; Domain Foundation Models.</strong> Compact on-device models and efficient attention, and foundation models for geoscience and optics.</li>
</ol>
</div>
<div class="eal-col">
<svg class="eal-venn" viewBox="54 64 332 302" role="img" aria-label="Three research directions, efficient physical AI systems, agent memory systems, and efficient LLMs and domain foundation models, meeting in model-system-hardware co-design">
  <circle class="c1" cx="150" cy="164" r="92"/>
  <circle class="c2" cx="290" cy="164" r="92"/>
  <circle class="c3" cx="220" cy="266" r="92"/>
  <a href="{{ site.venn_links.physical_ai | default: 'https://www.cdeng.net/note/' }}" target="_blank">
    <text class="lab" x="130" y="150">Physical AI</text>
    <text class="lab" x="130" y="172">Systems</text>
  </a>
  <a href="{{ site.venn_links.agent_memory | default: 'https://www.cdeng.net/note/' }}" target="_blank">
    <text class="lab" x="310" y="150">Agent Memory</text>
    <text class="lab" x="310" y="172">Systems</text>
  </a>
  <a href="{{ site.venn_links.efficient_llms | default: 'https://www.cdeng.net/note/' }}" target="_blank">
    <text class="lab" x="220" y="302">Efficient LLMs &amp;</text>
    <text class="lab" x="220" y="324">Domain Models</text>
  </a>
  {% if site.codesign_post %}<a href="{{ site.codesign_post }}" target="_blank">{% endif %}
  <text class="core" x="220" y="213">Co-Design</text>
  {% if site.codesign_post %}</a>{% endif %}
</svg>
</div>

</div>


{% include news.md %}

## Selected Research Highlights [<a href="{{ site.baseurl }}/highlights/">All Highlights</a>]

<div class="hl-grid">
    <div class="hl-card">
      <div class="hl-media-row hl-fit">
        <img class="hl-media" src="./liauto/effvla.gif" alt="An efficient VLA policy controlling a robot arm" loading="lazy">
        <img class="hl-media" src="./img/homephysicalagent.gif" alt="The agentic manipulation testbed with Banbu: a mobile robot carrying out a task" loading="lazy">
      </div>
      <h3>Efficient Physical AI Systems</h3>
      <p>VLA and world-action models on real robots and vehicles: four works with Li Auto, and an agentic manipulation testbed with Banbu.</p>
      <ul class="hl-works">
        <li><a href="https://arxiv.org/abs/2602.10377" target="_blank">Scaling Laws</a><span class="hl-venue">NeurIPS 2026</span></li>
        <li><a href="https://arxiv.org/abs/2609.13984" target="_blank">Efficient VLA</a><span class="hl-venue">CoRL 2026</span></li>
        <li><span class="hl-soon">Long-horizon VLA</span><span class="hl-venue">ICLR 2027</span></li>
        <li><a href="https://arxiv.org/abs/2612.20948" target="_blank">AdaptiveWAM</a><span class="hl-venue">Preprint</span></li>
        <li><a href="https://banbu.ai/" target="_blank">Agentic Manipulation</a><span class="hl-venue">Banbu</span></li>
      </ul>
      <p class="hl-links"><a href="{{ site.baseurl }}/highlights/#physical-ai">All works &rarr;</a></p>
    </div>
    <div class="hl-card">
      <img class="hl-media" src="./img/memorycraft-platform.png" alt="MemoryCraft platform: memory systems and agent frameworks enter through adapters around a fixed execution protocol, with every model call metered" loading="lazy">
      <h3>Agent Memory Systems</h3>
      <p>Agents that reuse context and memory instead of recomputing them, with the tools to evaluate them and to detect when they hallucinate.</p>
      <ul class="hl-works">
        <li><a href="https://memorycraft-team.github.io/Memorycraft-Page/" target="_blank">MemoryCraft</a><span class="hl-venue">Under revision</span></li>
        <li><a href="https://arxiv.org/abs/2511.03475" target="_blank">ContextPilot</a><span class="hl-venue">MLSys 2026</span></li>
        <li><a href="https://arxiv.org/abs/2402.17453" target="_blank">DS-Agent</a><span class="hl-venue">ICML 2024</span></li>
        <li><a href="https://arxiv.org/abs/2311.13230" target="_blank">Hallucination Detection</a><span class="hl-venue">EMNLP 2023</span></li>
      </ul>
      <p class="hl-links"><a href="{{ site.baseurl }}/highlights/#agent-memory">All works &rarr;</a></p>
    </div>
    <div class="hl-card">
      <div class="hl-media-row">
        <img class="hl-media" src="./plm/sample-1.gif" alt="PLM demo: interacting with objects in front of an edge device" loading="lazy">
        <img class="hl-media" src="./img/geo-foundation-models.png" alt="GAKG, K2, and GeoGalactica" loading="lazy">
      </div>
      <h3>Efficient LLMs &amp; Domain Foundation Models</h3>
      <p>Efficient language models for edge devices, and domain foundation models for geoscience and optics.</p>
      <ul class="hl-works">
        <li><a href="https://arxiv.org/abs/2503.12167" target="_blank">PLM</a><span class="hl-venue">Preprint</span></li>
        <li><a href="https://arxiv.org/abs/2306.05064" target="_blank">K2</a><span class="hl-venue">WSDM 2024</span></li>
        <li><a href="https://arxiv.org/abs/2401.00434" target="_blank">GeoGalactica</a><span class="hl-venue">AI4X 2026</span></li>
        <li><a href="https://opg.optica.org/abstract.cfm?uri=OFC-2026-Th4C.1" target="_blank">Optics GPT</a><span class="hl-venue">OFC 2026</span></li>
      </ul>
      <p class="hl-links"><a href="{{ site.baseurl }}/highlights/#llms">All works &rarr;</a></p>
    </div>
</div>


{% include publications.md %}

{% include teaching.md %}

{% include services.md %}

## Funding

- **Bayes Centre Strategy and Innovation Fellowship**, University of Edinburgh, 2025
- **Wenjun Wu AI Honour PhD Scholarship**, Shanghai Jiao Tong University, 2021

{% include talks.md %}
