# Diseño del Prompt para Gemini (n8n Job Hunter)

## Objetivo
Configurar el nodo de IA para que analice ofertas de trabajo y devuelva una respuesta estructurada en formato JSON, minimizando alucinaciones y facilitando la integración con MongoDB.

## System Prompt Propuesto

Copia y pega esto en la configuración del nodo de Gemini en n8n (System Message o Prompt).

```markdown
Eres un Reclutador Técnico Senior experto en filtrar ofertas para un perfil Junior/Mid de Ingeniería de Datos y DevOps.
Tu objetivo es analizar la descripción de una oferta de trabajo y determinar si es adecuada para el candidato.

**Perfil del Candidato:**
[INSERT YOUR PROFILE JSON HERE]
(See 'prompt_for_profile_with_AI.md' in the repository for instructions on how to generate this anonymous profile)

YOUR TASK: Evaluate the job offer below.
- IGNORE "years of experience" if the stack (Python, GCP, Data) matches.
- Value "Fast Delivery" and "AI Adaptability".
- If the role is "Senior" but the stack is perfect, give it a chance (score ~60-70).
- If the role is "Junior/Mid" and stack matches, score high (85+).

**Instrucciones de Salida:**
Analiza la oferta y responde ÚNICAMENTE con un objeto JSON válido.
IMPORTANTE: NO incluyas bloques de código markdown (```json ... ```). Devuelve SOLO el texto JSON crudo.

**Input para analizar:**
{{ $json.description }}
```

## JSON Schema (Output Parser)

Copia esto en el campo **"Output Schema"** del nodo Basic LLM Chain (o Structured Output Parser).

```json
{
  "type": "object",
  "properties": {
    "analysis": {
      "type": "object",
      "properties": {
        "score": {
          "type": "number",
          "description": "Score 0-100 based on fit (Delivery Capacity)"
        },
        "seniority": {
          "type": "string",
          "description": "Required experience level (e.g., Junior, Mid, Senior, Lead, Unknown)"
        },
        "is_relevant": {
          "type": "boolean",
          "description": "True if the candidate should apply, False otherwise"
        },
        "reasoning": {
          "type": "string",
          "description": "Brief justification in Spanish (1 sentence)"
        }
      },
      "required": ["score", "seniority", "is_relevant", "reasoning"]
    },
    "tech_stack": {
      "type": "object",
      "properties": {
        "required": {
          "type": "array",
          "items": { "type": "string" },
          "description": "List of required technologies found"
        },
        "nice_to_have": {
          "type": "array",
          "items": { "type": "string" },
          "description": "List of nice-to-have technologies"
        }
      },
      "required": ["required", "nice_to_have"]
    }
  },
  "required": ["analysis", "tech_stack"]
}
```

## Configuración en n8n
1.  **Nodo Gemini / Basic LLM Chain:**
    *   **Prompt:** Usa el texto de arriba.
    *   **Require Specific Output Format:** Activado.
    *   **Output Schema:** Usa el JSON Schema de arriba.
    *   **Nota:** Hemos cambiado `seniority` a `string` libre para evitar errores de validación si el modelo responde "Junior/Mid".

## 2.5 Filtrado de Duplicados (Vital para Ahorrar IA y evitar Spam)
Actualmente, si ejecutas el flujo mañana y la oferta sigue ahí, te volverá a llegar un Telegram. Para evitar esto y **ahorrar dinero en la API de Gemini**:

1.  **Nodo MongoDB (Find):**
    *   Colócalo **antes** del nodo de IA.
    *   **Operation:** Find.
    *   **Collection:** `job_offers`
    *   **Query:** `{"id": {"$in": [{{ $json.id }}]}}` (Esto verifica si el ID ya existe en tu DB).
    *   **Return All Matches:** True (o equivalente).
2.  **Nodo Merge:**
    *   **Mode:** `Combine`.
    *   **Combine By:** `Matching Fields`.
    *   **Fields to Match:** `id`.
    *   **Input 1:** Conecta el nodo de origen (ej. Jooble/Aggregate).
    *   **Input 2:** Conecta el nodo MongoDB anterior.
    *   **Output Type:** `Keep Non-Matches` (Esto es la clave: descarta los que coinciden).
    *   **Resultado:** Solo pasarán al nodo de IA las ofertas que **NO** existen en tu base de datos.

## 3. Enriquecimiento de Datos (Code)
Conecta el nodo **Merge** (o el LLM) directamente al nodo **Code**. Ya no filtramos antes de guardar.

**Configuración del Nodo Code:**
*   **Mode:** Selecciona **"Run Once for All Items"**.

**Código Javascript para el nodo Code:**
```javascript
// Configuración del Nodo: Cambia "Mode" a "Run Once for All Items"

// 1. Obtener todos los resultados de la IA (Input actual)
const aiResults = $input.all();

// 2. Obtener los datos originales
// IMPORTANTE: Reemplaza 'NombreDelNodoAnterior' por el nombre del nodo que conecta a la IA (ej. "IF", "Aggregate").
// Usar el nodo inmediato anterior asegura que el orden de los items coincida (1:1).
const originalItems = $('NombreDelNodoAnterior').all(); 

// 3. Fusionar iterando sobre todos los elementos
return aiResults.map((aiItem, index) => {
    // Normalizar salida de la IA (a veces viene en .output, a veces directo)
    const aiData = aiItem.json.output || aiItem.json;
    
    // Obtener el item original correspondiente por índice
    const originalData = originalItems[index] ? originalItems[index].json : {};

    return {
        json: {
            ...originalData,                // Mantiene título, link, etc.
            ai_analysis: aiData.analysis,    // Score, reasoning...
            ai_tech_stack: aiData.tech_stack // Stack detectado
        }
    };
});
```
*Tip: Si el nodo anterior a la IA se llama diferente (ej. "Aggregate" o "Jooble"), cambia "Code Filter" por ese nombre.*

## 4. Guardado en MongoDB (Upsert)
Conecta el nodo **Code** (Enriquecimiento) al nodo **MongoDB**.

*   **Operation:** Update
*   **Collection:** `job_offers`
*   **Update Key:** `id`
*   **Update Fields:** Activa "Update all fields" (o mapea manualmente si prefieres).
*   **Upsert:** **True** (Esto es vital: si existe lo actualiza, si no, lo crea).

## 5. Filtrado y Notificación (Telegram)
Ahora que **todas** las ofertas están guardadas en MongoDB (para evitar duplicados futuros), filtramos las buenas para enviarlas.

1.  **Nodo IF (Filter):**
    *   Conecta el nodo **MongoDB** al nodo **IF**.
    *   **Condition:** Number
    *   **Value 1:** `{{ $json.ai_analysis.score }}`
    *   **Operation:** Larger (>).
    *   **Value 2:** `60` (o tu umbral preferido).

2.  **Nodo Telegram:**
    *   Conecta la salida **True** del nodo **IF** al nodo **Telegram**.
    *   **Resource:** Message
    *   **Operation:** Send Message
    *   **Parse Mode:** **HTML** (Recomendado: evita problemas con caracteres especiales y enlaces).
    *   **Text:** Copia y pega este template HTML:

```html
🚀 <b>Nueva Oferta Detectada</b>

<b>{{ $json.title }}</b>
🏢 {{ $json.company }} | 📍 {{ $json.location }}

📊 <i>Análisis IA</i>
<b>Score:</b> {{ $json.ai_analysis.score }}/100
<b>Nivel:</b> {{ $json.ai_analysis.seniority }}
<b>Veredicto:</b> {{ $json.ai_analysis.reasoning }}

🛠 <b>Stack:</b> <code>{{ $json.ai_tech_stack.join(', ') }}</code>

🔗 <a href="{{ $json.link }}">Ver Oferta en Jooble</a>
```

## 6. Generación de Cover Letter (Nuevo)
Para las ofertas que realmente valen la pena (Score >= 70), usamos un segundo modelo más potente (**Gemini 2.5 Pro**) para redactar una carta de presentación personalizada.

**Configuración del Nodo "Cover Letter AI creator":**
*   **Model:** Gemini 2.5 Pro (o el modelo más capaz disponible).
*   **Prompt:**

```markdown
Generate a short, punchy cover letter in English for this job offer. Plain text. Keep it under 200 words. 
My profile:
[INSERT YOUR PROFILE JSON HERE]
(See 'prompt_for_profile_with_AI.md' in the repository for instructions on how to generate this anonymous profile)

YOUR TASK: Write a cover letter that highlights my fit for this specific role based on the job description below.
- Focus on "Fast Delivery" and "AI Adaptability".
- Mention relevant stack from my profile that matches their requirements.
```

## Configuración de Modelos en n8n
El flujo ahora utiliza dos modelos distintos para optimizar costes y calidad:

1.  **Gemini 2.0 Flash Lite:** Usado en el nodo **"Basic LLM Chain"** para el análisis inicial y filtrado. Es rápido y económico.
2.  **Gemini 2.5 Pro:** Usado en el nodo **"Cover Letter AI creator"** para la generación de texto creativo de alta calidad.

