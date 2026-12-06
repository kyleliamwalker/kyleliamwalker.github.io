---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
date: {{ time.Now.Format "2006-01-02" }}  # the date shown in the news list
location: ""  # e.g. "London, UK" (or delete this line)
---

Write a short post here, or delete this line and leave the rest empty to list the item without its own page.
