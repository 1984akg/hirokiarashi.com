---
permalink: /
title: "About"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am a medical student at Nara Medical University. My interests lie at the intersection of **medicine**, **AI and natural language processing**, and **the humanities**.

I came to medicine from the humanities because I wanted a profession in which clinical practice and research go together. Within medicine, I am interested in psychiatry and in medical informatics, including the digital and AI transformation of healthcare more broadly.

Natural language processing handles language with computers; literature and the humanities work with language itself; and psychiatry, like medicine at large, is full of language—the interview, the diagnosis, the record. Language is the thread that runs through my path, and I hope to follow it toward **human-centered healthcare**.

## Research interests

* **Medical AI and clinical NLP:** LLM-based training tools for clinicians; structuring free-text psychiatric records
* **AI safety:** safety benchmarks for mental health applications; security of LLM agents
* **Psychiatry and public health:** motivational interviewing, social prescribing, autism and social connectedness

## News

{% for item in site.data.news limit:6 -%}
* **{{ item.date }}:** {{ item.text }}
{% endfor %}

More on the [Research]({{ site.baseurl }}/research/) and [Projects]({{ site.baseurl }}/portfolio/) pages, or see my [CV]({{ site.baseurl }}/cv/).

## Contact

I am happy to hear from researchers and clinicians working on AI for mental health, clinical NLP, or AI safety. The best way to reach me is by [email](mailto:{{ site.author.email }}).
