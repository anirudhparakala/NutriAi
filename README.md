# NutriAI

**Multimodal AI for intelligent food recognition and nutritional estimation.**

NutriAI is an AWS-deployed application that transforms food images into structured, ingredient-level nutritional estimates. It combines computer vision, multi-stage LLM inference, contextual reasoning, and external nutrition data to identify individual food items and estimate their nutritional composition.

**Project stack:** Gemini 1.5 Pro · OpenCV · AWS · Prompt Engineering · Python · Streamlit · Pydantic · USDA FoodData Central

## Key Features

- **Multimodal food recognition:** Analyzes meal photographs to identify dishes, individual ingredients, and estimated portion sizes.
- **Intelligent refinement:** Generates targeted questions about cooking methods, ingredient variations, and serving sizes to refine initial predictions.
- **Multi-stage inference:** Separates visual recognition, contextual refinement, portion resolution, and nutritional calculation into specialized processing stages.
- **Nutrition grounding:** Retrieves external nutrition data and calculates ingredient-level calories and macronutrients based on estimated portions.
- **Structured JSON outputs:** Produces machine-readable nutritional breakdowns with schema validation, source attribution, and consistency checks.

## System Architecture

```mermaid
flowchart TD
    A[Food Image] --> B[Image Processing]
    B --> C[Gemini Multimodal Inference]
    C --> D[Ingredient and Portion Estimation]
    D --> E[Contextual Clarification]
    E --> F[Portion Resolution]
    F --> G[External Nutrition Data]
    G --> H[Deterministic Nutrient Calculation]
    H --> I[Validated JSON Output]
    I --> J[Interactive Results]
```

## Engineering Highlights

- **Prompt engineering:** Specialized prompts and few-shot examples guide visual recognition and conversational refinement, with explicit JSON output contracts.
- **LLM orchestration:** Coordinates multiple inference stages and tool calls to retrieve relevant information about ambiguous, branded, or restaurant food items.
- **Type-safe data pipeline:** Uses Pydantic models, JSON repair, and constrained retries to handle inconsistent model responses.
- **Deterministic computation:** Separates LLM-driven recognition from nutritional arithmetic, using USDA data and Python calculations to produce the final estimates.
- **Performance and reliability:** Implements image-based caching, ingredient deduplication, portion validation, and source tracking across the pipeline.

## Example Output

```json
{
  "breakdown": [
    {
      "item": "Grilled chicken breast",
      "calories": 248,
      "protein_grams": 47,
      "carbs_grams": 0,
      "fat_grams": 5
    },
    {
      "item": "Cooked rice",
      "calories": 195,
      "protein_grams": 4,
      "carbs_grams": 42,
      "fat_grams": 0
    }
  ]
}
```

Illustrative output. The application also returns source attribution and validation results.

## Project Structure

| Module | Responsibility |
| --- | --- |
| `core/vision_estimator.py` | Multimodal image analysis |
| `core/qa_manager.py` | Multi-stage inference and refinement |
| `core/portion_resolver.py` | Ingredient quantity resolution |
| `core/nutrition_lookup.py` | Nutrition grounding and calculation |
| `core/schemas.py` | Structured data contracts |
| `core/validators.py` | Output validation |
| `config/llm_prompts/` | Specialized LLM prompts |
| `integrations/` | External APIs and persistence |
| `ui/app.py` | Interactive application |

## Run Locally

```bash
git clone https://github.com/anirudhparakala/NutriAi.git
cd NutriAi
pip install -r requirements.txt
streamlit run ui/app.py
```

Configure the Gemini, Tavily, and USDA API keys in `.streamlit/secrets.toml` before launching the application.

---

Developed by [Anirudh Parakala](https://github.com/anirudhparakala).
