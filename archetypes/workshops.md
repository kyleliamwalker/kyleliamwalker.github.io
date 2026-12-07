---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
date: {{ time.Now.Format "2006-01-02" }}  # date of the workshop
venue: ""  # short, e.g. "IEEE RoboSoft 2026"
location: ""  # e.g. "Kanazawa, Japan"
link: ""  # workshop website (or delete this line)
---
