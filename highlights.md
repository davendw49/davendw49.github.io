---
layout: homepage
title: Research Highlights
permalink: /highlights/
---

## Research Highlights

<p style="margin:0 0 12px;"><a href="{{ site.baseurl }}/">&larr; Back to homepage</a></p>

<div class="hl-group" id="physical-ai">🤖 Efficient Physical AI Systems</div>
<p style="font-size:.85em;line-height:1.5;margin:0 0 8px;opacity:.85;">VLA and world-action models on real robots and vehicles: four works with Li Auto, and an agentic manipulation testbed with Banbu.</p>
<div class="hl-grid hl-2">
    <div class="hl-card">
      <img class="hl-media" src="{{ site.baseurl }}/liauto/effvla.gif" alt="Efficient VLA running on edge hardware" loading="lazy">
      <h3>Efficient VLA <span class="hl-badge">CoRL 2026</span></h3>
      <p>A controlled, latency-aware study of modular VLA design. We identify where additional model capacity actually pays off, derive an efficient VLA recipe, and validate transfer from simulation to real robotic manipulation.</p>
      <p class="hl-links"><a href="https://arxiv.org/abs/2609.13984" target="_blank">arXiv</a></p>
    </div>
    <div class="hl-card">
      <img class="hl-media" src="{{ site.baseurl }}/img/hardware-codesign-overview.jpg" alt="Hardware co-design scaling laws: edge hardware on one side and model architecture choices on the other, meeting in a Pareto frontier of loss against latency" loading="lazy">
      <h3>Hardware Co-Design Scaling Laws <span class="hl-badge">NeurIPS 2026</span></h3>
      <p><em>Dancing in Fetters</em>: a scaling law from architecture to loss, coupled with roofline latency modelling, gives the Pareto frontier of on-device LLMs for a given chip. An architecture can then be chosen for a latency, memory, and energy budget in days, not months. RooflineBench diagnoses on-device inference against the hardware's limits.</p>
      <p class="hl-links"><a href="https://arxiv.org/abs/2602.10377" target="_blank">arXiv</a><span class="hl-item"><a href="https://arxiv.org/abs/2602.11506" target="_blank">RooflineBench</a><span class="hl-venue">DAI 2026</span></span></p>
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
      <img class="hl-media" src="{{ site.baseurl }}/liauto/effllm.png" alt="Hardware co-design scaling law for on-device models" loading="lazy">
      </div>
      <h3>Efficient Embodied AI for Intelligent Vehicles and Robots <span class="hl-badge">Industry</span></h3>
      <p>VLA policies, agent–executor systems, and hardware-aware deployment for real-world vehicle and robot platforms through industry collaboration with Li Auto.</p>
      <p class="hl-links"><span class="hl-item"><a href="https://arxiv.org/abs/2602.10377" target="_blank">Scaling Laws</a><span class="hl-venue">NeurIPS 2026</span></span><span class="hl-item"><a href="https://arxiv.org/abs/2609.13984" target="_blank">Efficient VLA</a><span class="hl-venue">CoRL 2026</span></span><span class="hl-item"><span class="hl-soon">Long-horizon VLA</span><span class="hl-venue">ICLR 2027</span></span><span class="hl-item"><a href="https://arxiv.org/abs/2612.20948" target="_blank">AdaptiveWAM</a><span class="hl-venue">Preprint</span></span></p>
    </div>
    <div class="hl-card">
      <div class="hl-media-row hl-fit">
        <img class="hl-media" src="{{ site.baseurl }}/img/homephysicalagent-dashboard.gif" alt="Agentic manipulation testbed: operations console with map, camera, and lidar during a task" loading="lazy">
        <img class="hl-media" src="{{ site.baseurl }}/img/homephysicalagent.gif" alt="Agentic manipulation testbed: the mobile robot carrying out the same task" loading="lazy">
      </div>
      <h3>Agentic Manipulation <span class="hl-badge">Banbu</span></h3>
      <p>An agentic manipulation testbed integrating VLA policies, SLAM/navigation, multimodal perception, and task-level agents on an untethered Jetson-powered mobile robot. We use it to study learned/classical skill composition, agent–executor feedback, and resource-aware autonomy in real environments.</p>
      <p class="hl-links"><a href="https://banbu.ai/" target="_blank">banbu.ai</a><span class="hl-badge">Ongoing</span></p>
    </div>
</div>

<p style="font-size:.85em;line-height:1.5;margin:10px 0 14px;"><strong>Platforms.</strong> <em>Agentic manipulation testbed</em>: a self-built wheeled home robot I lead the team on, NVIDIA Jetson Orin on board, lidar, camera, and microphones, ROS&nbsp;2 navigation, pretrained VLA plus agent loop, running untethered in a real home. With <a href="https://banbu.ai/" target="_blank">Banbu</a>, agentic execution in real manufacturing and factory scenarios. Also deployed on Raspberry Pi and consumer phones (PLM), and in-vehicle edge hardware (Li Auto).</p>

<div class="hl-group" id="agent-memory">🧠 Agent Memory Systems</div>
<p style="font-size:.85em;line-height:1.5;margin:0 0 8px;opacity:.85;">Agents that reuse context and memory instead of recomputing them, with the tools to evaluate them and to detect when they hallucinate.</p>
<div class="hl-grid hl-2">
    <div class="hl-card">
      <img class="hl-media" src="{{ site.baseurl }}/img/memorycraft-platform.png" alt="MemoryCraft platform: memory systems and agent frameworks enter through adapters around a fixed execution protocol, with every model call metered" loading="lazy">
      <h3>MemoryCraft <span class="hl-badge">Under revision</span></h3>
      <p>A controlled evaluation platform for agent memory: five memory systems, two agent frameworks, and four models answer the same 1,209 questions, with every token metered. Rankings shift when the agent, not the harness, issues retrieval.</p>
      <p class="hl-links"><a href="https://github.com/MemoryCraft-Team/OpenMemorycraft" target="_blank">Code</a><a href="https://memorycraft-team.github.io/Memorycraft-Page/" target="_blank">Project Page</a></p>
    </div>
    <div class="hl-card">
      <img class="hl-media" src="{{ site.baseurl }}/img/contextpilot.png" alt="ContextPilot system overview" loading="lazy">
      <h3>ContextPilot <span class="hl-badge">MLSys 2026</span></h3>
      <p>Fast long-context inference through context reuse: a context index finds overlapping context across users and turns, and ordering and de-duplication maximise KV-cache reuse. It cuts prefill latency by up to 3× while preserving reasoning quality.</p>
      <p class="hl-links"><a href="https://arxiv.org/abs/2511.03475" target="_blank">arXiv</a><a href="https://github.com/EfficientContext/ContextPilot" target="_blank">Code</a></p>
    </div>
    <div class="hl-card">
      <img class="hl-media" src="{{ site.baseurl }}/img/ds-agent.png" alt="DS-Agent case-based reasoning loop" loading="lazy">
      <h3>DS-Agent <span class="hl-badge">ICML 2024</span></h3>
      <p>An early LLM agent for end-to-end data science, and a forerunner of today's agent skills and memory: it retrieves expert Kaggle solutions as cases, revises them from execution feedback, and reuses the successful ones for low-cost deployment. With GPT-4 it reached a 100% success rate in development, and it raised the one-pass rate of weaker LLMs by 36% on average at $0.13 per run.</p>
      <p class="hl-links"><a href="https://arxiv.org/abs/2402.17453" target="_blank">arXiv</a><a href="https://github.com/guosyjlu/DS-Agent" target="_blank">Code</a><span class="hl-stats"><span><i class="fab fa-github"></i> 246 stars</span><span>300+ citations</span></span></p>
    </div>
    <div class="hl-card">
      <img class="hl-media" src="{{ site.baseurl }}/img/hallucination.png" alt="Uncertainty-based hallucination detection with keyword focus" loading="lazy">
      <h3>Hallucination Detection <span class="hl-badge">EMNLP 2023</span></h3>
      <p>Uncertainty-based hallucination detection for LLMs with keyword focus and history-aware propagation, improving detection without extra supervision.</p>
      <p class="hl-links"><a href="https://arxiv.org/abs/2311.13230" target="_blank">arXiv</a></p>
    </div>
</div>

<div class="hl-group" id="llms">⚡ Efficient LLMs &amp; Domain Foundation Models</div>
<p style="font-size:.85em;line-height:1.5;margin:0 0 8px;opacity:.85;">Efficient language models for edge devices, and domain foundation models for geoscience and optics.</p>
<div class="hl-grid hl-2">
    <div class="hl-card">
      <div class="hl-media-row">
        <img class="hl-media" src="{{ site.baseurl }}/plm/sample-1.gif" alt="PLM demo: interacting with objects in front of the device" loading="lazy">
        <img class="hl-media" src="{{ site.baseurl }}/plm/sample-2.gif" alt="PLM demo: the on-device model's screen output" loading="lazy">
      </div>
      <h3>PLM: Peripheral Language Model <span class="hl-badge">Preprint</span></h3>
      <p>A 1.8B language model co-designed with edge hardware: latent attention and sparse activations cut peak memory. It outperforms small language models trained on public data with the fewest activated parameters, and runs on consumer GPUs, phones, and Raspberry Pi.</p>
      <p class="hl-links"><a href="https://arxiv.org/abs/2503.12167" target="_blank">arXiv</a><a href="https://github.com/plm-team/PLM" target="_blank">Code</a><span class="hl-stats"><span>🤗 20k+ downloads</span></span></p>
    </div>
    <div class="hl-card">
      <img class="hl-media" src="{{ site.baseurl }}/img/gta.png" alt="GTA grouped-head latent attention compared with MHA, GQA, and MLA" loading="lazy">
      <h3>GTA: Efficient Attention <span class="hl-badge">Preprint</span></h3>
      <p>Grouped-head latent attention: attention maps are shared across head groups, and values are decoded from a compact latent. It cuts attention FLOPs by up to 62.5% against grouped-query attention, shrinks the KV cache by up to 70%, and doubles end-to-end inference speed.</p>
      <p class="hl-links"><a href="https://arxiv.org/abs/2506.17286" target="_blank">arXiv</a></p>
    </div>
    <div class="hl-card">
      <img class="hl-media" src="{{ site.baseurl }}/img/geo-foundation-models.png" alt="GAKG (CIKM 2021), K2 (WSDM 2024), and GeoGalactica (AI4X 2026)" loading="lazy">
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
</div>
