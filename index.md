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
.eal-venn .lab{font-size:12.5px;font-weight:600;}
.eal-venn .field{font-size:9px;font-weight:600;letter-spacing:.08em;text-transform:uppercase;opacity:.6;}
.eal-venn .core{font-size:16px;font-weight:700;}
.eal-venn .lab{font-size:15px;}
.hl-group{scroll-margin-top:16px;}
html{scroll-behavior:smooth;}
</style>

<div class="eal-row">
<div class="eal-text">
<p style="margin:0 0 6px;">I co-design models, systems, and hardware, in three directions:</p>
<ol style="margin:0 0 0 1.2em;padding:0;">
<li><strong>Efficient LLMs &amp; Agents.</strong> Scaling laws, compact models and attention, and agents that reuse context and memory.</li>
<li><strong>Efficient Physical AI &amp; Robotics.</strong> Efficient VLAs, bounded memory, and reusable adaptations for world-action models, on real robots and vehicles.</li>
<li><strong>AI for Science &amp; Computational Linguistics.</strong> Foundation models for geoscience and optics, and hallucination detection.</li>
</ol>
</div>
<div class="eal-col">
<svg class="eal-venn" viewBox="54 64 332 302" role="img" aria-label="Three research directions, efficient LLMs and agents, efficient physical AI and robotics, and AI for science and computational linguistics, meeting in model-system-hardware co-design">
  <circle class="c1" cx="158" cy="168" r="96"/>
  <circle class="c2" cx="282" cy="168" r="96"/>
  <circle class="c3" cx="220" cy="262" r="96"/>
  <a href="#efficient-llms-agents">
    <text class="lab" x="124" y="141">Efficient</text>
    <text class="lab" x="124" y="159">LLMs</text>
    <text class="lab" x="124" y="177">&amp; Agents</text>
  </a>
  <a href="#efficient-physical-ai-robotics">
    <text class="lab" x="316" y="141">Efficient</text>
    <text class="lab" x="316" y="159">Physical AI</text>
    <text class="lab" x="316" y="177">&amp; Robotics</text>
  </a>
  <a href="#ai-for-science-computational-linguistics">
    <text class="lab" x="220" y="295">AI for Science</text>
    <text class="lab" x="220" y="313">&amp; Computational</text>
    <text class="lab" x="220" y="331">Linguistics</text>
  </a>
  {% if site.codesign_post %}<a href="{{ site.codesign_post }}" target="_blank">{% endif %}
  <text class="core" x="220" y="209">Co-Design</text>
  {% if site.codesign_post %}</a>{% endif %}
</svg>
</div>

</div>


{% include news.md %}

## Selected Research Highlights

<style>
.hl-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:14px;margin:6px 0 10px;}
@media (max-width:760px){.hl-grid{grid-template-columns:repeat(2,minmax(0,1fr));}}
@media (max-width:480px){.hl-grid{grid-template-columns:1fr;}}
.hl-card{box-sizing:border-box;display:flex;flex-direction:column;border:1px solid rgba(128,128,128,.28);border-radius:10px;padding:12px 13px;background:rgba(128,128,128,.06);}
.hl-card h3{margin:0 0 5px;font-size:.95em;line-height:1.3;}
.hl-card p{margin:0 0 8px;font-size:.83em;line-height:1.45;}
.hl-media{width:100%;height:120px;border-radius:8px;object-fit:contain;display:block;margin-bottom:10px;background:transparent;}
.hl-media-row{display:flex;gap:6px;margin-bottom:10px;}
.hl-media-row .hl-media{height:120px;margin-bottom:0;flex:1;min-width:0;}
.hl-media-row.hl-fit{justify-content:center;}
.hl-media-row.hl-fit .hl-media{flex:0 1 auto;width:auto;min-width:0;}
.hl-card .hl-links{margin-top:auto;margin-bottom:0;padding-top:4px;display:flex;flex-wrap:wrap;align-items:center;gap:4px 10px;}
.hl-card .hl-links a{font-size:.85em;white-space:nowrap;}
.hl-card .hl-links .hl-soon{font-size:.85em;white-space:nowrap;opacity:.6;}
.hl-card .hl-links .hl-badge{margin-left:0;}
.hl-card .hl-links .hl-item{white-space:nowrap;}
.hl-card .hl-links .hl-venue{font-size:.68em;font-weight:600;letter-spacing:.03em;text-transform:uppercase;opacity:.6;margin-left:4px;}
.hl-stats{flex-basis:100%;display:flex;flex-wrap:wrap;gap:2px 10px;margin:2px 0 0;font-size:.78em;opacity:.8;}
.hl-stats span{white-space:nowrap;}
.hl-card.hl-wide{grid-column:1 / -1;flex-direction:row;align-items:center;gap:16px;}
.hl-card.hl-wide .hl-media{width:46%;max-width:420px;height:auto;max-height:190px;margin:0;flex:0 0 auto;}
.hl-card.hl-wide .hl-body{display:flex;flex-direction:column;flex:1 1 auto;min-width:0;}
.hl-card.hl-wide .hl-links{margin-top:6px;}
@media (max-width:760px){.hl-card.hl-wide{flex-direction:column;align-items:stretch;}.hl-card.hl-wide .hl-media{width:100%;max-width:none;}}
.hl-grid.hl-2{grid-template-columns:repeat(2,minmax(0,1fr));}
@media (max-width:480px){.hl-grid.hl-2{grid-template-columns:1fr;}}
.hl-group{margin:14px 0 6px;font-size:.95em;font-weight:700;letter-spacing:.01em;display:flex;align-items:center;gap:8px;}
.hl-group small{font-weight:400;opacity:.65;font-size:.85em;}
.hl-badge{display:inline-block;font-size:.7em;font-weight:600;letter-spacing:.03em;text-transform:uppercase;padding:1px 7px;border-radius:999px;background:rgba(128,128,128,.18);vertical-align:middle;margin-left:6px;}
</style>

<div class="hl-group" id="efficient-llms-agents">⚡ Efficient LLMs &amp; Agents</div>
<div class="hl-grid">
    <div class="hl-card">
      <div class="hl-media-row">
        <img class="hl-media" src="./plm/sample-1.gif" alt="PLM demo: interacting with objects in front of the device" loading="lazy">
        <img class="hl-media" src="./plm/sample-2.gif" alt="PLM demo: the on-device model's screen output" loading="lazy">
      </div>
      <h3>Hardware Co-Design Scaling Laws <span class="hl-badge">NeurIPS 2026</span> &amp; PLM <span class="hl-badge">Preprint</span></h3>
      <p>Pareto-optimal scaling laws that choose architectures under latency, memory, and energy constraints (<em>Dancing in Fetters</em>), PLM, a 1.8B peripheral language model co-designed with edge hardware, GTA, a grouped-head latent attention that cuts attention FLOPs and KV-cache size, and RooflineBench for benchmarking on-device LLMs.</p>
      <p class="hl-links"><a href="https://arxiv.org/abs/2602.10377" target="_blank">Scaling Laws</a><a href="https://arxiv.org/abs/2503.12167" target="_blank">PLM</a><a href="https://github.com/plm-team/PLM" target="_blank">Code</a><a href="https://arxiv.org/abs/2506.17286" target="_blank">GTA</a><a href="https://arxiv.org/abs/2602.11506" target="_blank">RooflineBench</a><span class="hl-stats"><span>🤗 13k+ downloads</span><span class="hl-badge" style="margin-left:0">DAI 2026</span></span></p>
    </div>
    <div class="hl-card">
      <div class="hl-media-row">
        <img class="hl-media" src="./img/memorycraft-platform.png" alt="MemoryCraft platform: memory systems and agent frameworks enter through adapters around a fixed execution protocol, with every model call metered" loading="lazy">
        <img class="hl-media" src="./img/contextpilot.png" alt="ContextPilot system overview" loading="lazy">
      </div>
      <h3>MemoryCraft <span class="hl-badge">Under revision</span> &amp; ContextPilot <span class="hl-badge">MLSys 2026</span></h3>
      <p>Long-context agents, from memory to inference: MemoryCraft is a controlled evaluation platform for agent memory, running five memory systems in two agent frameworks with four models on the same 1,209 questions, and it shows how rankings shift when the agent, not the harness, issues retrieval; ContextPilot cuts prefill cost through context reuse, ordering, and deduplication.</p>
      <p class="hl-links"><a href="https://github.com/MemoryCraft-Team/OpenMemorycraft" target="_blank">MemoryCraft Code</a><a href="https://memorycraft-team.github.io/Memorycraft-Page/" target="_blank">MemoryCraft Page</a><a href="https://arxiv.org/abs/2511.03475" target="_blank">ContextPilot</a></p>
    </div>
    <div class="hl-card">
      <img class="hl-media" src="./img/ds-agent.png" alt="DS-Agent case-based reasoning loop" loading="lazy">
      <h3>DS-Agent <span class="hl-badge">ICML 2024</span></h3>
      <p>An early LLM agent for end-to-end data science, and a forerunner of today's agent skills and memory: it retrieves expert Kaggle solutions as cases, revises them from execution feedback, and reuses the successful ones for low-cost deployment. With GPT-4 it reached a 100% success rate in development, and it raised the one-pass rate of weaker LLMs by 36% on average at $0.13 per run.</p>
      <p class="hl-links"><a href="https://arxiv.org/abs/2402.17453" target="_blank">arXiv</a><a href="https://github.com/guosyjlu/DS-Agent" target="_blank">Code</a><span class="hl-stats"><span><i class="fab fa-github"></i> 246 stars</span><span>300+ citations</span></span></p>
    </div>
</div>

<div class="hl-group" id="efficient-physical-ai-robotics">🤖 Efficient Physical AI &amp; Robotics</div>
<div class="hl-grid">
    <div class="hl-card">
      <img class="hl-media" src="./liauto/effvla.gif" alt="Efficient VLA running on edge hardware" loading="lazy">
      <h3>Efficient VLA <span class="hl-badge">CoRL 2026</span></h3>
      <p>A controlled, latency-aware study of modular VLA design. We identify where additional model capacity actually pays off, derive an efficient VLA recipe, and validate transfer from simulation to real robotic manipulation.</p>
      <p class="hl-links"><a href="https://arxiv.org/abs/2609.13984" target="_blank">arXiv</a></p>
    </div>
    <div class="hl-card">
      <div class="hl-media-row hl-fit">
        <img class="hl-media" src="./img/homephysicalagent-dashboard.gif" alt="Agentic manipulation testbed: operations console with map, camera, and lidar during a task" loading="lazy">
        <img class="hl-media" src="./img/homephysicalagent.gif" alt="Agentic manipulation testbed: the mobile robot carrying out the same task" loading="lazy">
      </div>
      <h3>Agentic Manipulation <span class="hl-badge">Banbu</span></h3>
      <p>An agentic manipulation testbed integrating VLA policies, SLAM/navigation, multimodal perception, and task-level agents on an untethered Jetson-powered mobile robot. We use it to study learned/classical skill composition, agent–executor feedback, and resource-aware autonomy in real environments.</p>
      <p class="hl-links"><a href="https://banbu.ai/" target="_blank">banbu.ai</a><span class="hl-badge">Ongoing</span></p>
    </div>
    <div class="hl-card">
      <div class="hl-media-row hl-fit">
      <svg class="hl-media" viewBox="0 0 96 120" role="img" aria-label="Agent, VLA policy, and vehicle or robot platform in a feedback loop">
        <defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="3.5" markerHeight="3.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="rgba(128,128,128,.7)"/></marker></defs>
        <g fill="rgba(128,128,128,.10)" stroke="rgba(128,128,128,.45)" stroke-width="1.2">
          <rect x="6" y="4" width="84" height="28" rx="7"/><rect x="6" y="46" width="84" height="28" rx="7"/><rect x="6" y="88" width="84" height="28" rx="7"/>
        </g>
        <g stroke="rgba(128,128,128,.7)" stroke-width="1.2" marker-end="url(#arr)">
          <line x1="43" y1="33.5" x2="43" y2="44.5"/><line x1="53" y1="44.5" x2="53" y2="33.5"/>
          <line x1="43" y1="75.5" x2="43" y2="86.5"/><line x1="53" y1="86.5" x2="53" y2="75.5"/>
        </g>
        <g fill="currentColor" font-size="9.5" font-weight="600" text-anchor="middle">
          <text x="48" y="22">Task-level Agent</text>
          <text x="48" y="64">VLA Policy</text>
          <text x="48" y="101">Vehicle / Robot</text><text x="48" y="111">Platform</text>
        </g>
      </svg>
      <img class="hl-media" src="./liauto/effllm.png" alt="Hardware co-design scaling law for on-device models" loading="lazy">
      </div>
      <h3>Efficient Embodied AI for Intelligent Vehicles and Robots <span class="hl-badge">Industry</span></h3>
      <p>VLA policies, agent–executor systems, and hardware-aware deployment for real-world vehicle and robot platforms through industry collaboration with Li Auto.</p>
      <p class="hl-links"><span class="hl-item"><a href="https://arxiv.org/abs/2602.10377" target="_blank">Scaling Laws</a><span class="hl-venue">NeurIPS 2026</span></span><span class="hl-item"><a href="https://arxiv.org/abs/2609.13984" target="_blank">Efficient VLA</a><span class="hl-venue">CoRL 2026</span></span><span class="hl-item"><span class="hl-soon">Long-horizon VLA</span><span class="hl-venue">ICLR 2027</span></span><span class="hl-item"><a href="https://arxiv.org/abs/2612.20948" target="_blank">AdaptiveWAM</a><span class="hl-venue">Preprint</span></span></p>
    </div>
</div>

<p style="font-size:.85em;line-height:1.5;margin:10px 0 14px;"><strong>Platforms.</strong> <em>Agentic manipulation testbed</em>: a self-built wheeled home robot I lead the team on, NVIDIA Jetson Orin on board, lidar, camera, and microphones, ROS&nbsp;2 navigation, pretrained VLA plus agent loop, running untethered in a real home. With <a href="https://banbu.ai/" target="_blank">Banbu</a>, agentic execution in real manufacturing and factory scenarios. Also deployed on Raspberry Pi and consumer phones (PLM), and in-vehicle edge hardware (Li Auto).</p>

<div class="hl-group" id="ai-for-science-computational-linguistics">💬 AI for Science &amp; Computational Linguistics</div>
<div class="hl-grid">
    <div class="hl-card">
      <img class="hl-media" src="./img/geo-foundation-models.png" alt="GAKG (CIKM 2021), K2 (WSDM 2024), and GeoGalactica (AI4X 2024)" loading="lazy">
      <h3>GeoGalactica / K2 / GAKG <span class="hl-badge">WSDM · AI4X · CIKM</span></h3>
      <p>First-generation LLM foundation models for science, covering data acquisition, pre-training, SFT, and RL.</p>
      <p class="hl-links"><a href="https://arxiv.org/abs/2401.00434" target="_blank">GeoGalactica</a><a href="https://arxiv.org/abs/2306.05064" target="_blank">K2</a><a href="https://gakg.acemap.info/" target="_blank">GAKG</a><span class="hl-stats"><span><i class="fab fa-github"></i> 314 stars</span><span>🤗 2.9k downloads</span></span></p>
    </div>
    <div class="hl-card">
      <svg class="hl-media" viewBox="0 0 300 120" role="img" aria-label="Optics GPT: an 8B foundation model for optics, used for DSP generation, OSNR estimation, and autonomous fault repair">
        <g fill="rgba(128,128,128,.10)" stroke="rgba(128,128,128,.45)" stroke-width="1.2">
          <rect x="68" y="8" width="164" height="44" rx="10"/>
          <rect x="6" y="80" width="88" height="32" rx="8"/><rect x="106" y="80" width="88" height="32" rx="8"/><rect x="206" y="80" width="88" height="32" rx="8"/>
        </g>
        <g stroke="rgba(128,128,128,.6)" stroke-width="1.2" fill="none"><path d="M150 52 V66 M50 80 V66 H250 V80 M150 66 V80"/></g>
        <g fill="currentColor" text-anchor="middle">
          <text x="150" y="28" font-size="13" font-weight="700">Optics GPT</text>
          <text x="150" y="43" font-size="8.5" opacity=".65" letter-spacing=".06em">8B · VERTICALLY PRE-TRAINED</text>
          <g font-size="9.5" font-weight="600"><text x="50" y="100">DSP generation</text><text x="150" y="100">OSNR estimation</text><text x="250" y="100">Fault repair</text></g>
        </g>
      </svg>
      <h3>Optics GPT <span class="hl-badge">OFC 2026</span></h3>
      <p>The first vertically pre-trained foundation model for optics and optical communications: an 8B model, trained in three stages, that outperforms GPT-4o and DeepSeek-R1 on specialised benchmarks and runs on-premise.</p>
      <p class="hl-links"><a href="https://opg.optica.org/abstract.cfm?uri=OFC-2026-Th4C.1" target="_blank">Paper</a></p>
    </div>
    <div class="hl-card">
      <img class="hl-media" src="./img/hallucination.png" alt="Uncertainty-based hallucination detection with keyword focus" loading="lazy">
      <h3>Hallucination Detection <span class="hl-badge">EMNLP 2023</span></h3>
      <p>Uncertainty-based hallucination detection for LLMs with keyword focus and history-aware propagation, improving detection without extra supervision.</p>
      <p class="hl-links"><a href="https://arxiv.org/abs/2311.13230" target="_blank">arXiv</a></p>
    </div>
</div>


{% include publications.md %}

{% include teaching.md %}

{% include services.md %}

## Funding

- **Bayes Centre Strategy and Innovation Fellowship**, University of Edinburgh, 2025
- **Wenjun Wu AI Honour PhD Scholarship**, Shanghai Jiao Tong University, 2021

{% include talks.md %}
