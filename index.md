---
layout: default
title: AI-Powered Innovative Toolkit for Cybersecurity Hubs
description: AI-PITCH is developing a comprehensive suite of AI-powered tools for operational cyberdefence teams, with a particular focus on national and enterprise Security Operations Centres.
---
<section class="hero">
  <div class="hero-orb orb-one"></div><div class="hero-orb orb-two"></div>
  <div class="container hero-grid">
    <div class="hero-copy"><p class="eyebrow light">A European cybersecurity initiative</p><h1>AI-Powered Innovative Toolkit <em>for Cybersecurity Hubs.</em></h1><p class="hero-lead">AIPITCH is building a comprehensive suite of AI-powered tools to support the essential services delivered by operational cyberdefence teams.</p><div class="hero-actions"><a class="button" href="#about">Discover the project</a><a class="text-link" href="#work">Explore the toolkit <span>→</span></a></div></div>
    <figure class="hero-visual"><img src="{{ '/assets/images/aipitch-automotive-research.jpg' | relative_url }}" alt="A researcher working on automotive technology beside the AIPITCH and European Union project logos"></figure>
  </div>
  <div class="container hero-meta"><div><strong>European</strong><span>collaboration</span></div><div><strong>AI-powered</strong><span>innovation</span></div><div><strong>Operational</strong><span>cybersecurity</span></div><div><strong>Implementation period</strong><span>January 1, 2025 – December 31, 2027 (36 months)</span></div></div>
</section>

{% if site.posts.size > 0 %}
<section class="latest-news pale" aria-labelledby="latest-news">
  <div class="container">
    <div class="section-heading">
      <h2 id="latest-news">Latest news</h2>
      <a class="source-link" href="{{ '/news/' | relative_url }}">All news <span aria-hidden="true">→</span></a>
    </div>
    <div class="latest-news-grid">
      {% for post in site.posts limit:2 %}
      <article class="news-card">
        <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %-d, %Y" }}</time>
        <h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
        <p>{{ post.excerpt | strip_html | normalize_whitespace | escape }}</p>
      </article>
      {% endfor %}
    </div>
  </div>
</section>
{% endif %}

<section id="about" class="section intro"><div class="container split"><div><p class="eyebrow">The toolkit</p><h2>Cyber threats evolve.<br>Defence must evolve faster.</h2></div><div class="prose"><p class="lead"><strong>AI-Powered Innovative Toolkit for Cybersecurity Hubs (AIPITCH)</strong> will provide a comprehensive set of practical, AI-powered tools for operational teams responsible for cyberdefence.</p><p>The project focuses especially on Security Operations Centres with national responsibility. Its integrated toolkit will also support teams protecting other constituencies—including enterprise SOCs—so they can strengthen key services, turn diverse signals into actionable intelligence and respond more effectively.</p><a class="source-link" href="https://science.nask.pl/en/research-areas/projects/12456" rel="noopener" target="_blank">View the project profile at NASK <span>↗</span></a></div></div></section>

<section id="objectives" class="section pale"><div class="container"><p class="eyebrow">Our objectives</p><div class="section-heading"><h2>Research with a clear route<br>to real-world impact.</h2><p>From better intelligence to practical validation, the project connects advanced research with the day-to-day needs of national and enterprise cyberdefence teams.</p></div><div class="cards"><article><span class="card-no">01</span><div class="icon icon-eye">◉</div><h3>Detect earlier</h3><p>Apply AI methods to recognise evolving cyber threats and patterns across complex information sources.</p></article><article><span class="card-no">02</span><div class="icon">⌁</div><h3>Connect intelligence</h3><p>Transform fragmented technical evidence into structured, useful knowledge for analysts and response teams.</p></article><article><span class="card-no">03</span><div class="icon">◇</div><h3>Strengthen operations</h3><p>Support informed decisions and more effective delivery of essential cyberdefence services.</p></article><article><span class="card-no">04</span><div class="icon">◎</div><h3>Build trust</h3><p>Keep transparency, human oversight and responsible European AI principles embedded throughout the work.</p></article></div></div></section>

<section id="work" class="section work"><div class="container work-grid"><div class="work-panel"><div class="mesh"></div><p>From signal</p><strong>to an integrated<br>toolkit</strong><div class="pipeline"><span>DATA</span><i></i><span>AI</span><i></i><span>ACTION</span></div></div><div><p class="eyebrow">The AIPITCH toolkit</p><h2>Designed for cyberdefence operations.</h2><div class="steps"><div><b>01</b><h3>Research</h3><p>Develop and assess AI techniques that address the needs of operational cybersecurity teams.</p></div><div><b>02</b><h3>Integrate</h3><p>Bring complementary expertise, data sources and tools into one comprehensive toolkit.</p></div><div><b>03</b><h3>Validate</h3><p>Evaluate capabilities with national SOCs and for the operational realities of other cyberdefence teams.</p></div><div><b>04</b><h3>Share</h3><p>Enable national and enterprise SOCs to benefit from the toolkit and strengthen cyber resilience across Europe.</p></div></div><a class="button projects-button" href="{{ '/projects/' | relative_url }}">Explore our contributions</a></div></div></section>

<section id="consortium" class="section consortium"><div class="container"><div class="section-heading"><div><p class="eyebrow">The consortium</p><h2>European expertise,<br>one shared ambition.</h2></div><p>NASK PIB is the leader of the consortium, and it is made up of the organizations:</p></div><ul class="partner-list"><li><strong>CIRCL/ LHC</strong><span>Computer Incident Response Center Luxembourg, Luxembourg</span></li><li><strong>Shadowserver Foundation</strong><span>Stichting The Shadowserver Foundation Europe, Netherlands</span></li><li><strong>NCBJ</strong><span>National Center for Nuclear Research, Poland</span></li><li><strong>ABI LAB</strong><span>Centre of Research and Innovation for Banks, Italy</span></li></ul><p class="consortium-budget">The project’s budget is almost <strong>€8 million</strong>.</p></div></section>

<section class="cta"><div class="container"><p class="eyebrow light">Follow our progress</p><h2>Building a safer digital Europe,<br>one signal at a time.</h2><a class="button button-light" href="mailto:contact@aipitch.eu">Contact the project</a></div></section>
