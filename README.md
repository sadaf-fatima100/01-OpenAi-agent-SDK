

---

````markdown
# Creating My Personal MathAgent AI

I created my own personal AI agent using the **OpenAI Agents SDK** in Google Colab.  
This agent acts as a **helpful math assistant** and can answer questions about math, reasoning, and AI logic.  
Anyone can use this same approach to create their own personal agent for any domain — coding, writing, tutoring, or research.

---

## 🚀 What is OpenAI Agents SDK?

The **OpenAI Agents SDK** is a Python library that allows you to build AI agents that can interact with large language models (LLMs) in a structured way.  

- It separates **behavior, intelligence, and execution**:
  - **Agent**: The AI “employee” that knows its role and instructions.
  - **Runner**: The “manager” that runs the agent and handles tasks.
  - **Model (LLM)**: The AI brain that does reasoning and generates responses.
  - **AsyncOpenAI / external client**: Connects the agent to the AI service over the internet.

This makes AI more flexible: the agent controls **what the AI should do**, while the model handles **thinking**.

---

## ⚙️ Step-by-Step Setup

### 1️⃣ Install Dependencies

```python
!pip install -Uq openai-agents nest_asyncio
````

### 2️⃣ Import Libraries

```python
import nest_asyncio
nest_asyncio.apply()  # Fixes async issues in Colab

from agents import Agent, Runner, AsyncOpenAI, OpenAIChatCompletionsModel, set_tracing_disabled
from google.colab import userdata
```

### 3️⃣ Set Your API Key

```python
gemini_api_key = userdata.get("GEMINI_API_KEY")
```

This key allows your agent to access Google Gemini AI services.

---

### 4️⃣ Disable Tracing (Optional)

```python
set_tracing_disabled(disabled=True)
```

Turns off extra logging for cleaner output.

---

### 5️⃣ Setup the External Client (API Client)

```python
external_client = AsyncOpenAI(
    api_key=gemini_api_key,
    base_url="https://generativelanguage.googleapis.com/v1beta/openai/"
)
```

**Explanation:**

* Think of this as the connection to the AI service.
* It knows **where to send requests** (Gemini service) and **who is allowed** (API key).
* The external client itself **does not think**, it just handles communication.

---

### 6️⃣ Select the LLM Model (Async Completion Model)

```python
llm_model = OpenAIChatCompletionsModel(
    model="gemini-2.5-flash",
    openai_client=external_client
)
```

**Explanation:**

* The **model** is the AI “brain” that generates answers.
* `openai_client` tells the model how to reach the AI service.
* Handles reasoning, answering questions, and generating text asynchronously.

---

### 7️⃣ Create Your Agent

```python
math_agent = Agent(
    name="MathAgent",
    instructions="You are a helpful math assistant.",
    model=llm_model
)
```

**Explanation:**

* The Agent adds **personality and instructions**.
* Tells the model how to behave (e.g., act like a math tutor).
* Can manage multiple steps or tools in the future.

---

## ✅ Async Runner (COLAB FIX)

```python
# -------------------------------
async def main():
    result = await Runner.run(
        math_agent,
        "Why learn math for AI Agents?"
    )

    print("\nCALLING AGENT\n")
    print(result.final_output)

# Run
await main()
```

**Explanation:**

* Colab runs an **async event loop**, so `await Runner.run()` is required instead of `run_sync()`.
* Runner executes the agent and returns the final output.

---

## 🔄 How Data Flows

1. **User** asks a question
2. **Runner** executes the agent
3. **Agent** attaches instructions/role to the question
4. **Model (LLM)** converts it into AI-compatible format
5. **AsyncOpenAI / external client** sends request to Gemini servers
6. **Gemini (LLM)** generates the answer
7. Response returns → Model → Agent → Runner → User

---

## 💡 Summary of Components

| Component                         | Role                                          |
| --------------------------------- | --------------------------------------------- |
| **Agent**                         | Controls behavior, role, and instructions     |
| **Runner**                        | Executes the agent and handles workflow       |
| **Model (LLM)**                   | AI brain that reasons and generates responses |
| **AsyncOpenAI / External Client** | Sends requests to the AI service              |

---

## ✅ Example Output

```text
Math is essential for AI agents because it helps them reason, calculate probabilities, and make logical decisions efficiently.
```

---

## 🔗 References

* [OpenAI Agents SDK Documentation](https://github.com/openai/openai-agents)
* [Google Gemini Models](https://developers.generativeai.google/)

````

