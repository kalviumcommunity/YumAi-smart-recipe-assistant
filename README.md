# YumAI Smart Recipe Assistant

**Your AI-powered home cooking companion**

YumAI helps you discover recipes from ingredients you already have using a compact AI chatbot.

## Features

* **Ingredient Input**: Enter ingredients you have at home.
* **Recipe Suggestions**: Uses RAG to find and generate recipe ideas.
* **JSON Output**: Returns recipes in easy-to-parse JSON.
* **Function Calling**: Fetches detailed steps when requested.
---

## 🔧 How It Works

1. **RAG Retrieval**

   * FAISS retrieves top 3 similar recipes using ingredient embeddings.
2. **Gemini API Generation**

   * Google Gemini generates recipe suggestions in strict JSON format.
3. **Function Calling**

   * When user wants steps, YumAI calls `get_recipe_details(name)` for full instructions.

### 🔄 JSON Structure

```json
{
  "recipes": [
    {"name": "Pasta", "ingredients": ["pasta", "tomato", "basil"]}
  ],
  "action": "none" | "get_details"
}
```

---

Enter pantry ingredients → get recipe JSON → ask for full steps if needed.
