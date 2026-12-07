---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
date: {{ time.Now.Format "2006-01-02" }}  # only the year is shown; newest first
summary: ""  # one line, e.g. "£1k · attendance at IROS 2022, Kyoto"
---

Optional longer description. If you write one, the title links to its own page.
