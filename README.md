# mi-radar

Investigaciones en seguimiento de [Radar](https://github.com/jesusGoliat/radar).

- `researches/<slug>/config.yml`: petición, consultas, filtros y orden inicial de cada investigación.
- Rama `data`: mediciones semanales (JSONL), historia de estrellas, fichas y novedades. La escribe solo el job `commit`.
- Dashboard: https://jesusGoliat.github.io/mi-radar/
- Cada lunes (06:17 UTC) el workflow `radar-update` vuelve a medir, publica el dashboard y abre un issue con las novedades.
