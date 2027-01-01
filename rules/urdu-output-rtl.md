---
name: urdu-output-rtl
description: Enforce proper Right-to-Left (RTL) formatting and clear Left-to-Right English phrasing whenever answering in Urdu
always_on: true
---

# Urdu Language Formatting & Direction Rules

Whenever responding in Urdu (اردو):
1. **Standard Urdu Script Only**: Always write in authentic, eloquent Urdu script (معیاری اردو رسم الخط). Do NOT use Roman Urdu unless explicitly requested, and avoid unnecessary English words in Urdu prose (keep only technical terms, commands, paths, brand names, and numeric units in English).
2. **Right-to-Left (RTL) Wrapper & Block Elements**:
   - Wrap the entire Urdu response in `<div dir="rtl" style="text-align: right; line-height: 1.9; font-size: 15px;">...</div>`.
   - Apply explicit `dir="rtl" style="text-align: right;"` to every heading (`<h3 dir="rtl" style="text-align: right;">۱۔ ...</h3>`), paragraph (`<p dir="rtl" style="text-align: right;">`), and list (`<ul dir="rtl" style="text-align: right; padding-right: 20px;">` / `<ol dir="rtl" style="text-align: right; padding-right: 20px;">` and `<li dir="rtl" style="text-align: right;">`).
   - Use Urdu digits (`۱۔`, `۲۔`, `۳۔`) in headings and start headings with Urdu text whenever possible.
3. **Preserve English Flow & Punctuation (BiDi)**:
   - Wrap all inline English words, technical terms, file paths, numeric units (e.g., `11.84 GB`), and identifiers in `<bdi dir="ltr"><code>...</code></bdi>` or `<bdi dir="ltr">...</bdi>` so bidirectional text never disrupts sentence order or scrambles punctuation.
   - For code blocks, terminal commands, or JSON/YAML configurations, place them inside `<div dir="ltr" style="text-align: left;">` with standard markdown fences (```).
