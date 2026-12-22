# NutriAI

**A multimodal food recognition and nutritional estimation application.**

NutriAI turns a food photograph into a structured, ingredient-level nutritional breakdown. It combines image analysis, multi-stage LLM inference, targeted user clarification, and external nutrition data to estimate portions, calories, protein, carbohydrates, and fat for individual food items.

The original project used Gemini 1.5 Pro, OpenCV, prompt engineering, and AWS hosting. The implementation in this repository is a later refactor that uses Gemini 2.5 Flash-Lite, Pillow, a modular Python pipeline, and deterministic nutrition calculations grounded in USDA FoodData Central.

## Problem

A photograph alone cannot reliably establish every detail of a meal. Cooking methods, added oils, ingredient variants, serving sizes, and branded products can all affect the nutritional estimate. NutriAI addresses this by combining visual inference with targeted questions and a separate nutrition calculation stage, rather than treating the first model prediction as the final answer.

## How it works

```mermaid
flowchart TD
    A[Food photograph] --> B[Image validation and preparation]
    B --> C[Gemini multimodal inference]
    C --> D[Structured dish and ingredient estimates]
    D --> E{Clarification needed?}
    E -->|Yes| F[User answers and LLM refinement]
    E -->|No| G[Portion verification and resolution]
    F --> G
    G --> H[Ingredient normalization and USDA lookup]
    H --> I[Deterministic nutrient calculations]
    I --> J[Validation and structured JSON]
    J --> K[Streamlit results and session logging]
```

1. **Image analysis:** Accept a JPEG or PNG photograph and identify the dish, its constituent ingredients, estimated serving weight, and important uncertainties using Gemini.
2. **Multi-stage inference:** Ask targeted clarification questions about preparation, ingredients, or product variants. Incorporate the answers into a revised ingredient estimate and verify quantities when needed.
3. **Portion resolution:** Convert serving descriptions and explicit weights into gram-based quantities using user inputs, known serving sizes, and category-specific heuristics.
4. **Nutrition grounding:** Normalize ingredient names, retrieve corresponding USDA FoodData Central records, and use Tavily web search when relevant to branded products or ambiguous ingredients.
5. **Deterministic calculation:** Scale nutrition data to estimated ingredient weights and aggregate results. The LLM handles recognition, refinement, and explanations rather than arithmetic.
6. **Structured output:** Validate and return item-level nutritional values, source attribution, and relevant warnings.

## Engineering highlights

- **Multimodal inference:** Integrates image and text inputs in a single workflow, with separate stages for recognition and clarification.
- **Prompt engineering:** Uses dedicated prompt templates, few-shot examples, explicit output contracts, and impact-based clarification questions.
- **Structured JSON:** Defines strict Pydantic schemas for ingredients, initial vision estimates, and refinement updates. Includes JSON repair and a constrained retry path for malformed responses.
- **Tool orchestration:** Connects Gemini function calls to external web search and separates the LLM inference layer from deterministic nutrition lookup.
- **Traceability:** Tracks ingredient identities, quantity provenance, USDA FoodData Central identifiers, model configuration, and session metadata.
- **Reliability:** Implements image-input validation, cached estimates, ingredient deduplication, portion sanity checks, and nutrition consistency checks.

## Example structured output

A simplified, illustrative excerpt from the final nutrition response:

```json
{
  "breakdown": [
    {
      "item": "cooked chicken breast",
      "calories": 165,
      "protein_grams": 31,
      "carbs_grams": 0,
      "fat_grams": 4
    },
    {
      "item": "cooked white rice",
      "calories": 130,
      "protein_grams": 3,
      "carbs_grams": 28,
      "fat_grams": 0
    }
  ]
}
```

The full application response also includes attribution, validation results, and an explanation of assumptions.

## Technology stack

| Component | Technology |
| --- | --- |
| Original multimodal model | Gemini 1.5 Pro |
| Current configured model | Gemini 2.5 Flash-Lite |
| Computer vision / image handling | OpenCV (original prototype), Pillow (current repository) |
| Inference and validation | Python, Google Generative AI SDK, Pydantic |
| Nutrition data | USDA FoodData Central, Tavily |
| User interface | Streamlit |
| Persistence and caching | SQLite, local caches |
| Original deployment | AWS |

The historical Gemini configuration is available in the [initial implementation](https://github.com/anirudhparakala/NutriAi/blob/a9185c32d1/app.py). The current model is configured in [config/model_config.py](config/model_config.py). The original OpenCV implementation and AWS deployment configuration are not included in this repository.

## Repository structure

```text
NutriAi/
├── config/
│   ├── llm_prompts/         # Vision and refinement prompt templates
│   └── model_config.py      # Model and generation settings
├── core/
│   ├── image_io.py          # Image validation and preparation
│   ├── vision_estimator.py  # Multimodal recognition
│   ├── qa_manager.py        # Multi-stage refinement
│   ├── portion_resolver.py  # Portion resolution
│   ├── nutrition_lookup.py  # Deterministic nutrition pipeline
│   ├── schemas.py           # Typed JSON contracts
│   ├── json_repair.py       # Response parsing and repair
│   └── validators.py        # Sanity and consistency checks
├── integrations/            # USDA, web search, SQLite, analytics
├── tests/                   # Unit and integration tests
├── ui/
│   └── app.py               # Streamlit entry point
└── requirements.txt
```

The repository also includes meal history, a conversational analytics interface, and an optional WHOOP integration.

## Run locally

The application targets Python 3.11.

```bash
git clone https://github.com/anirudhparakala/NutriAi.git
cd NutriAi
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create `.streamlit/secrets.toml` in the repository root:

```toml
GEMINI_API_KEY = "your_gemini_api_key"
TAVILY_API_KEY = "your_tavily_api_key"
USDA_API_KEY = "your_usda_api_key"
```

An `OPENAI_API_KEY` is additionally required for the separate chatbot feature. Keep all API keys out of version control.

Start the application from the repository root:

```bash
streamlit run ui/app.py
```

Upload a food image, review the initial ingredient estimates, answer any clarifying questions, and view the final breakdown.

## Testing

The repository contains tests for schema validation, JSON repair, nutrition lookup, portion refinement, input formats, and end-to-end integration.

```bash
python test_schemas.py
python -m pytest tests/test_phase2_grounding.py -v
```

## Limitations

Food recognition and portion estimation from a single image are inherently uncertain. Ingredients hidden from view, ambiguous serving sizes, and unavailable nutrition records can affect results. Missing USDA matches may produce fallback values, so estimates and warnings should be interpreted together. The application is intended for informational estimation, not clinical nutrition assessment.

---

Developed by [Anirudh Parakala](https://github.com/anirudhparakala).
