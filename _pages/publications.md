---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---
Peer-reviewed publications, most recent first. My work is also on [Google Scholar](https://scholar.google.com/citations?user=HZIrgUUAAAAJ&hl=en) and [ORCID](https://orcid.org/0000-0002-2417-3331).

{% include base_path %}

{% for post in site.publications reversed %}
  {% include archive-single.html %}
{% endfor %}
