---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
date: {{ time.Now.Format "2006-01-02" }}  # date of the workshop
venue: ""  # e.g. conference name
location: ""  # e.g. "Yokohama, Japan"
link: ""  # workshop website (or delete this line)
---
