# 🤖 Cómo crear tu perfil AI-friendly (Anónimo y Seguro)

Esta guía te permite generar un resumen de tu perfil profesional optimizado para IA, **sin revelar datos personales** (nombre, email, empresa actual).

Sigue estos 4 pasos (tiempo estimado: 2 minutos):

### 1. Prepara tu herramienta
Abre [Grok](https://grok.x.ai), [ChatGPT](https://chatgpt.com) o [Claude](https://claude.ai).

### 2. Sube tu CV
Copia y pega todo el texto de tu CV o sube el archivo PDF/Imagen.

### 3. Ejecuta el Prompt de Anonimización
Copia y pega el siguiente bloque exacto:

```text
Analiza mi CV completo y devuélveme UN SOLO BLOQUE JSON con esta estructura exacta.
IMPORTANTE:
1. NO incluyas mi nombre, email, teléfono, dirección ni el nombre de mi empresa actual.
2. Usa descripciones genéricas para las empresas (ej. "Fintech Unicorn", "Consultora Big4").
3. Mantén las métricas y tecnologías reales.

{
  "one_liner_for_AI": "Una sola frase potente que resuma mi perfil en 2025 (ej. 'Data Engineer experto en Spark y AWS...')",
  "core_superpower": "Mi mayor ventaja competitiva (ej. 'Velocidad de entrega', 'Optimización de costes')",
  "key_achievements": [
    "Logro cuantificable 1 (ej. +50% performance)",
    "Logro cuantificable 2",
    "Logro cuantificable 3"
  ],
  "technical_stack_verified": {
    "languages": ["Python", "SQL", ...],
    "cloud": ["AWS", "GCP", ...],
    "data": ["Spark", "Kafka", ...],
    "tools": ["Docker", "Terraform", ...]
  },
  "job_fit_ranking_2025": [
    {"role": "Data Engineer", "fit": 95},
    {"role": "Cloud Architect", "fit": 80}
  ],
  "salary_realistic_2025": "Rango salarial deseado (ej. 60-80k EUR Remote)"
}
```

### 4. Configura tu Job Hunter
1.  Copia el JSON que te devuelva la IA.
2.  Ve a tu workflow de **n8n**.
3.  Abre el nodo **"Basic LLM Chain"** (o donde definas el System Prompt).
4.  Busca la sección `**Perfil del Candidato:**` en el prompt.
5.  Reemplaza el contenido de ejemplo con tu nuevo JSON anónimo.

---

### ✅ Ejemplo de Resultado (Lo que obtendrás)

```json
{
  "one_liner_for_AI": "Senior Data Engineer specializing in real-time pipelines and cost reduction on AWS",
  "core_superpower": "Translating complex business needs into scalable technical architectures",
  "key_achievements": [
    "Reduced AWS bill by 40% ($20k/mo) via Spot Instances",
    "Built streaming pipeline processing 50k events/sec",
    "Mentored 3 junior engineers to promotion"
  ],
  "technical_stack_verified": {
    "languages": ["Python", "Scala", "SQL"],
    "cloud": ["AWS (Redshift, Glue, Lambda)", "Snowflake"],
    "data": ["Apache Spark", "Airflow", "dbt"],
    "tools": ["Terraform", "Docker", "Git"]
  },
  "job_fit_ranking_2025": [
    {"role": "Senior Data Engineer", "fit": 98},
    {"role": "Data Architect", "fit": 85}
  ],
  "salary_realistic_2025": "80-100k EUR Remote"
}
```