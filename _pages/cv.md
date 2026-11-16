---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
  - /cv.html
  - /profile.html
---

{% include base_path %}

Education
======

* **Apr 2023 – Present:** Nara Medical University, School of Medicine (M.D. program) — GPA 4.0
* **Apr 2020 – Mar 2022:** Kyoto University and Heidelberg University — Joint Degree Master of Arts in Transcultural Studies — GPA 4.0<br>Graduate School of Letters, Kyoto University (supervisor: Mitsuyo Wada-Marciano) and Faculty of Philosophy, Heidelberg University (supervisor: Monica Juneja)
* **Apr 2017 – Mar 2020:** University of Tokyo, Faculty of Letters — B.A. in French Literature (supervisor: Kan Nozaki) — GPA 3.7
* **Aug 2018 – Jun 2019:** Stockholm University, Cinema Studies (exchange year)
* **Jan 2018 – Mar 2018:** University of Otago, Language Program
* **Apr 2015 – Mar 2017:** University of Tokyo, College of Arts and Sciences, Natural Sciences II — GPA 3.2

Research experience
======

* **Apr 2026 – Present:** Nara Institute of Science and Technology (NAIST), Division of Information Science — Research Intern
* **Jul 2025 – Present:** Nara Medical University, Department of Psychiatry — Research Assistant
* **Jan 2025 – Mar 2025:** Waseda University, Asahi Laboratory — Research Clerkship

Professional experience
======

* **Apr 2026 – Present:** Matsuo Institute, Inc. — Lecturer / Teaching Assistant
* **Feb 2026 – Present:** Matsuo Institute, Inc. — Data Scientist (joint research projects)
* **Apr 2024 – Present:** University of Tokyo, Matsuo–Iwasawa Laboratory — Lecturer / Teaching Assistant
* **Apr 2024 – Present:** Nagase Brothers Inc. — Data Scientist / Content Producer
* **Apr 2022 – Apr 2023:** The Japan Foundation — Career-track staff

Teaching
======

* **Apr 2026 – Present:** *Fundamentals of Data Processing with Python* — Matsuo Institute, Inc.
* **Oct 2024 – Present:** *Fundamentals of Data Processing with Python* — University of Tokyo, Matsuo–Iwasawa Laboratory

Publications
======

<ul>
{% assign pubs = site.publications | sort: "date" | reverse %}
{% for post in pubs %}
  {% assign last_char = post.authors | slice: -1 %}
  <li>{% include entry-authors.html authors=post.authors %}{% unless last_char == "." %}.{% endunless %} ({{ post.date | date: "%Y" }}). “{{ post.title }}.” <i>{{ post.venue }}</i>{% if post.details %}, {{ post.details }}{% endif %}.{% if post.language %} (In {{ post.language }}.){% endif %}{% if post.paperurl %} <a href="{{ post.paperurl }}">Link</a>{% endif %}</li>
{% endfor %}
</ul>

Presentations
======

<ul>
{% assign talks = site.talks | sort: "date" | reverse %}
{% for post in talks %}
  {% assign last_char = post.authors | slice: -1 %}
  <li>{% include entry-authors.html authors=post.authors %}{% unless last_char == "." %}.{% endunless %} ({{ post.date | date: "%B %Y" }}). “{{ post.title }}.” <i>{{ post.venue }}</i>{% if post.location and post.location != "" %}, {{ post.location }}{% endif %}. {{ post.type }}{% if post.invited %}, invited{% endif %}{% if post.language %}, in {{ post.language }}{% endif %}.{% if post.award %} <strong>{{ post.award }}.</strong>{% endif %}</li>
{% endfor %}
</ul>

Research grants
======

* **Jun 2026 – Mar 2027:** HUMAI Program, The Nippon Foundation — *Development of an LLM-based motivational interviewing training system and empirical evaluation of its educational effectiveness* (principal investigator) — JPY 350,000
* **Feb 2026 – Mar 2027:** Foundation for the Fusion of Science and Technology (FOST) — *Development and evaluation of training materials for motivational interviewing using large language models* (with Kazuki Okumura and Takashi Okada) — JPY 150,000
* **Aug 2025 – Mar 2026:** HUMAI Program, The Nippon Foundation — *Development of training materials for psychotherapy using large language models* (principal investigator) — JPY 280,000

Scholarships
======

* **Apr 2026 – Mar 2027:** G-7 Scholarship Foundation scholarship — JPY 960,000
* **Apr 2025 – Mar 2029:** Vertex Green Foundation scholarship for human resource development — JPY 2,400,000
* **Jan 2025 – Mar 2025:** Nara Medical University scholarship for a research clerkship at Waseda University — JPY 300,000
* **Apr 2020 – Mar 2022:** Japan Student Services Organization (JASSO) — half exemption from loan repayment for outstanding academic achievement — JPY 1,000,000
* **Jan 2021 – Sep 2021:** JASSO scholarship for study abroad — JPY 800,000
* **Aug 2018 – Jun 2019:** ASEM-DUO Fellowship for study abroad — EUR 5,000
* **Aug 2018 – Jun 2019:** JASSO scholarship for study abroad — JPY 800,000

Awards
======

* **Aug 2026:** Sponsor Award (Retrieva Award), 21st Young Researcher Association for NLP Studies Symposium (YANS 2026)
* **Mar 2024:** Outstanding Completion Award, GCI 2023 Winter (data science course of the Matsuo–Iwasawa Laboratory, University of Tokyo)
* **Dec 2023:** Winner of Competition 2, GCI 2023 Winter
* **Aug 2023:** AI Award, MAP Hackathon

International programs
======

* **Jul 2025 – Nov 2025:** Japan–China Youth Friendship Exchange Program, Cabinet Office, Government of Japan — participant

Professional memberships
======

* **Jan 2026 – Present:** The Association for Natural Language Processing (ANLP), Japan
* **Apr 2025 – Present:** The Japanese Society for Artificial Intelligence (JSAI)

Languages
======

* **Japanese:** Native
* **English:** Proficient — EIKEN Grade 1; IELTS 7.0
* **French:** Advanced — DELF B2
* **German, Chinese:** Basic

Skills
======

* **Programming:** Python, SQL
* **Libraries and frameworks:** NumPy, pandas, scikit-learn, PyTorch, Transformers, LangGraph, Streamlit
* **LLM techniques:** fine-tuning, retrieval-augmented generation (RAG)

Certifications
======

* **2024:** Fundamental Information Technology Engineer Examination (Japanese national IT qualification)
* **2024:** JDLA Deep Learning for ENGINEER (E-Certification), Japan Deep Learning Association
* **2023:** Japan Statistical Society Certificate, Grade 2 (with distinction)
* **2022:** Certified Personal Information Protection Professional (Japan)
