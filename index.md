---
layout: default
title: "Anatomy, Concept, and Design Space of Blockchain Networks"
description: "A concept map, anatomy and 19-dimension design space for blockchain networks, applied to a real-world blockchain-at-edge case study."
---

<section class="hero">
  <div class="hero-inner">
    <p class="venue-badge">
      <span class="venue-name">2020 IEEE International Conference on Software Architecture (ICSA)</span>
      <span class="venue-sep">·</span>
      <span>pp. 125–134</span>
      <span class="venue-sep">·</span>
      <span>2020</span>
    </p>

    <h1 class="paper-title">Anatomy, Concept, and Design Space of Blockchain Networks</h1>

    <p class="authors">
      <span><strong>Nguyen Khoi Tran</strong><sup>1</sup></span>
      <span class="dot">·</span>
      <span><strong>M. Ali Babar</strong><sup>1,2</sup></span>
    </p>

    <p class="affiliations">
      <sup>1</sup> School of Computer Science, The University of Adelaide, Australia &nbsp;
      <sup>2</sup> Cyber Security Cooperative Research Centre, Australia
    </p>

    <div class="hero-actions">
      <a class="btn btn-primary" href="{{ '/assets/pdf/blockchain_design_space.pdf' | relative_url }}">⬇ Download PDF</a>
      <a class="btn btn-ghost" href="https://doi.org/10.1109/ICSA47634.2020.00020" rel="noopener">View on IEEE Xplore ↗</a>
    </div>
  </div>
</section>

<section class="section section--alt">
  <div class="container">
    <h2>TL;DR</h2>
    <p>
      Blockchain networks power a growing class of enterprise applications, but architects designing them
      face a fragmented vocabulary and no shared mental model of what a "blockchain network" actually is.
      This paper fixes that gap by contributing three artefacts built from an analysis of four major
      platforms (<strong>Ethereum, Hyperledger Fabric, Quorum, Corda</strong>): a
      <strong>concept map</strong> that organises blockchain terminology, an
      <strong>anatomy</strong> that decomposes a blockchain network into <strong>8 software modules</strong>
      and 3 node roles, and a <strong>design space</strong> with <strong>19 dimensions</strong>
      and <strong>51 choices</strong> across protocol and network clusters.
    </p>
    <p>
      We applied the design space to design and deploy a real blockchain network for an ad-hoc IoT
      infrastructure used in an emergency-response exercise — and the design space gave the process
      structure and surfaced the trade-offs systematically.
    </p>
  </div>
</section>

<section class="section">
  <div class="container">
    <h2>At a glance</h2>
    <div class="stat-grid">
      <div class="stat">
        <div class="stat-value">19</div>
        <div class="stat-label">design dimensions</div>
      </div>
      <div class="stat">
        <div class="stat-value">51</div>
        <div class="stat-label">alternative choices</div>
      </div>
      <div class="stat">
        <div class="stat-value">8</div>
        <div class="stat-label">software modules</div>
      </div>
      <div class="stat">
        <div class="stat-value">4</div>
        <div class="stat-label">blockchain platforms analysed</div>
      </div>
    </div>
  </div>
</section>

<section class="section section--alt">
  <div class="container">
    <h2>Research method</h2>
    <p>
      We analysed the documentation, whitepapers, and deployment guides of four prominent blockchain
      platforms — <strong>Ethereum, Hyperledger Fabric, Quorum, and Corda</strong> — chosen for their
      wide adoption and because most include enterprise-grade extensions. The analysis covered two
      angles: a <em>protocol-level</em> mapping of each platform's module structure onto the anatomy,
      and a <em>network-level</em> walk-through of the steps to deploy a private network of each
      platform to extract decisions about node mapping, deployment, discovery, and mining rights.
    </p>
    <p>
      The union of these decisions across all four platforms produced the design space. We then
      applied it as a checklist in a real-world case study: designing and deploying a blockchain
      network for an ad-hoc IoT infrastructure used in an emergency-response exercise in South
      Australia in December 2019.
    </p>
  </div>
</section>

<section class="section">
  <div class="container">
    <h2>Main conceptual contribution</h2>
    <p>
      The paper contributes a vocabulary and a structural model for thinking about blockchain
      networks. The <strong>concept map</strong> organises the roles, data structures, and developers
      that interact with a blockchain network — separating <em>network developers</em>, <em>blockchain
      developers</em>, and <em>application developers</em>, and relating nodes, clients, protocols,
      ledgers, smart contracts, and distributed applications.
    </p>
    <figure class="figure">
      <img src="{{ '/assets/figures/bc_concept_map.png' | relative_url }}" alt="A concept map of blockchain concepts and the developer roles that interact with them">
      <figcaption>
        Concept map of blockchain: nodes, clients, protocols, ledgers, smart contracts, and the three
        developer roles that work with them.
      </figcaption>
    </figure>

    <p>
      The <strong>anatomy</strong> adopts a replicated state-machine perspective and decomposes a
      blockchain network into <strong>8 software modules</strong>:
      <em>State Machine, Virtual Machine, Consensus, Validator, Wallet, Identity Manager,
      Authentication &amp; Authorisation, Privacy Preserving</em>. It also models the physical
      structure in terms of three node roles — <em>full</em>, <em>lightweight</em>, and
      <em>remote</em> nodes.
    </p>
    <figure class="figure">
      <img src="{{ '/assets/figures/anatomy.png' | relative_url }}" alt="Anatomy of a blockchain network: 8 software modules on top, 3 node roles on the bottom">
      <figcaption>
        Anatomy of a blockchain network — the 8 software modules that make up the protocol stack and
        the 3 node roles that host them.
      </figcaption>
    </figure>
  </div>
</section>

<section class="section section--alt">
  <div class="container">
    <h2>The design space</h2>
    <p>
      The design space contains <strong>19 dimensions</strong> with <strong>51 alternative
      choices</strong>, organised into two clusters. The <strong>protocol cluster</strong> covers
      decisions that shape the blockchain protocol itself (state model, virtual machine, consensus,
      validator, identity, authentication, privacy). The <strong>network cluster</strong> covers
      decisions about how the network is deployed and operated (full/lightweight/remote node
      decisions, network interfaces, node communication).
    </p>

    <div class="finding">
      <h3>Protocol cluster — 8 dimensions in 3 sub-groups</h3>
      <figure class="figure figure--small">
        <img src="{{ '/assets/figures/design_space_module.png' | relative_url }}" alt="Module-level design decisions for a blockchain protocol: state-machine, consensus, and enterprise extensions">
        <figcaption>
          Protocol decisions: state-machine options (state model, smart contract model, VM,
          validator), consensus protocol, and enterprise extensions (identity, authentication,
          privacy).
        </figcaption>
      </figure>
    </div>

    <div class="finding">
      <h3>Network cluster — 11 dimensions in 5 sub-groups</h3>
      <figure class="figure figure--small">
        <img src="{{ '/assets/figures/design_space_physical.png' | relative_url }}" alt="Physical-level design decisions for a blockchain network: full, lightweight, remote, interface, and communication decisions">
        <figcaption>
          Network decisions: full/lightweight/remote node mapping and deployment, network-interface
          type and placement, and peer communication / node discovery.
        </figcaption>
      </figure>
    </div>
  </div>
</section>

<section class="section">
  <div class="container">
    <h2>What the case study showed</h2>
    <p>
      We applied the design space to design and deploy a blockchain network for an ad-hoc IoT
      infrastructure used in an emergency-response exercise. The infrastructure comprised battery-
      powered <em>Raspberry Pi 3</em> gateways collecting sensor data over Bluetooth Low Energy,
      and an <em>Intel NUC</em> aggregator coordinating the gateways and archiving data. The
      resulting blockchain network ran directly on this infrastructure — no remote servers — using
      Go-Ethereum 1.9.7 with Proof-of-Authority consensus, full nodes on every gateway and
      aggregator, and IPC interfaces on gateways plus JSON-RPC on the aggregator.
    </p>
    <figure class="figure">
      <img src="{{ '/assets/figures/case_study_architecture.png' | relative_url }}" alt="Architecture of the blockchain-enabled ad-hoc IoT infrastructure designed in the case study">
      <figcaption>
        Architecture of the case-study network: gateways running full Ethereum nodes and the
        aggregator exposing RPC for the block explorer and Prometheus monitoring.
      </figcaption>
    </figure>

    <div class="finding">
      <h3>Observations from applying the design space</h3>
      <div class="finding-grid">
        <div class="finding-item"><span class="num">8×</span><span class="lbl">rise in <strong>disk write rate</strong> on gateways (to 20.8 kbps average) — the only substantial overhead</span></div>
        <div class="finding-item"><span class="num">+57&nbsp;MB</span><span class="lbl">average <strong>memory consumption</strong> increase (192 → 249 MB) per gateway</span></div>
        <div class="finding-item"><span class="num">~7.3%</span><span class="lbl">average <strong>CPU load</strong> — essentially unchanged before and after the blockchain was added</span></div>
      </div>
    </div>

    <p style="margin-top:1.5rem;">
      The design space worked as a checklist: it gave structure to the design process and kept
      trade-off analyses focused on one decision at a time. The PoA consensus choice was decisive —
      it let us run full nodes on the battery-powered gateways (solving the resource constraint) and
      kept the network operational during network segmentation, satisfying the resilience
      requirement. Familiarity with Ethereum was the tie-breaker after we excluded Corda (no ARM
      support), Quorum (also lacked ARM evidence at the time), and Fabric (slow start and low
      throughput on Raspberry Pis).
    </p>
  </div>
</section>

<section class="section section--alt">
  <div class="container">
    <h2>Limitations</h2>
    <p>
      The design space does not capture interactions between dimensions explicitly — for example,
      the PoA consensus choice indirectly made full-node deployment on gateways feasible. Some
      platforms (notably Hyperledger Fabric) decompose full nodes further into peers and orderers,
      opening finer-grained decisions not captured here. The case study's architects were also the
      paper's authors, which limits the validity of the process observations — though we
      constrained the design to use only concepts reported in the paper and publicly available
      platform documentation to mitigate the bias.
    </p>
  </div>
</section>

<section class="section">
  <div class="container">
    <h2>Abstract</h2>
    <p>
      Blockchain technologies have been increasingly adopted by enterprises to increase operational
      efficiency and enable new business models. These enterprise blockchain applications generally
      run on dedicated blockchain networks due to regulations and security requirements. The design
      process of these networks involves many decisions and trade-offs that impact security,
      governance, and performance of applications that run on them. The challenge is further
      exacerbated by the lack of a common architecture and concept map to communicate about
      blockchain networks, as blockchain technologies tend to use different concepts and architecture.
      This paper presents a concept map, an anatomy and the principal dimensions of the design space
      of blockchain networks. We applied the proposed design space in a case study about designing
      and deploying a blockchain network for an ad-hoc IoT infrastructure. We found that the design
      space brought structure to the design process and the analysis of design alternatives. The
      presented concept map, anatomy and design space are intended to help improve the blockchain
      network design practice and lay a foundation for future research on the design process and
      deployment automation of blockchain networks.
    </p>
  </div>
</section>

<section class="section section--alt">
  <div class="container">
    <h2>Cite this paper</h2>
    <p>BibTeX entry (verbatim from the paper repo's <code>BIBTEX</code> file):</p>
<pre class="bibtex"><code>@inproceedings{tran2020anatomy,
  title={Anatomy, concept, and design space of blockchain networks},
  author={Tran, Nguyen Khoi and Babar, M Ali},
  booktitle={2020 IEEE international conference on software architecture (ICSA)},
  pages={125--134},
  year={2020},
  organization={IEEE}
}</code></pre>

    <p class="doi-line">
      DOI: <a href="https://doi.org/10.1109/ICSA47634.2020.00020" rel="noopener">10.1109/ICSA47634.2020.00020</a>
    </p>
  </div>
</section>
