# PWC AI Drone Agent 🤖🌾

An open-source AI-driven autonomous agent integration for the Roblox game **[Plant with Coding](https://www.roblox.com/games/122761763017872/)** (PWC). 

This project allows you to control your farming drone using natural language directly from the in-game chat. It serializes the live game state, consults a Large Language Model (Gemini or OpenAI) via the game's whitelisted HTTP module, and translates the AI's reasoning into a sequence of actionable drone commands.

---

## 🚀 How It Works

```mermaid
graph TD
    A[Player Chat Command] -->|"!bot plant wheat"| B(Main Listener Script)
    B -->|Trigger API Request| C(State Scraper)
    C -->|Collect X/Z, Inventory, Cash, Garden Scan| D(LLM Payload)
    D -->|HTTP Request| E[Gemini / OpenAI API]
    E -->|Structured JSON Action List| F(JSON Action Interpreter)
    F -->|Executes Commands| G[Drone Physical Actions]
    G -->|Report Status| H[Player Chat Notification]
```

1. **State Serialization:** The drone checks its position, player scrap (cash) balance, inventory capacity, current server weather, and scans the farm plot using the server-side `garden` module.
2. **AI Decision Making:** The environment data, system instructions, and your chat prompt are compiled and sent to Gemini or OpenAI.
3. **Structured Execution:** The LLM returns a structured JSON sequence of commands (e.g. `move`, `goto`, `plant`, `harvest`, `sellAll`).
4. **Interpreter Loop:** The drone's interpreter executes the actions one-by-one, pausing briefly to sync status, and outputs its "thought" and logs to the screen.

---

## 🛠️ Installation & Setup

To get this running on your drone in **Plant with Coding**:

### 1. Configure the AI Module
1. Open the [ai_agent.laum](ai_agent.laum) file.
2. Set your configuration at the top:
   ```lua
   agent.PROVIDER = "gemini" -- Options: "gemini" or "openai"
   agent.API_KEY = "YOUR_API_KEY_HERE"
   agent.MODEL = "gemini-2.5-flash" -- Or "gpt-4o-mini"
   ```

### 2. Add to Roblox In-Game Editor
1. In the PWC editor, create a **Module Script** (`.laum`) named `ai_agent.laum` and paste the contents of `ai_agent.laum` inside.
2. Create a **Normal Script** (`.lau`) named `main_agent.lau` and paste the contents of `main_agent.lau` inside.
3. Click **Exit and Save** at the top right of the editor.

---

## 🎮 How to Use

Equip the `main_agent.lau` script onto your drone and run it. The console/chat will alert you when it's listening.

Type in chat:
`!bot <your instruction>`

### Example Commands:
- `!bot sell all crops, buy 3 carrot seeds, move to 5,5 and plant them`
- `!bot scan the garden, find any fully grown crops, go to them and harvest them`
- `!bot check if it is raining, if not watering-can the current tile`

---

## 📁 Repository Structure

- `ai_agent.laum`: The module script carrying out state serialization, HTTP requests, and the action loop execution.
- `main_agent.lau`: The main runner script that binds to the `player.chatted` listener and passes instructions to the agent.
- `pwc_overview.md`: Comprehensive syntax guide and API reference for the LAU scripting language.

---

## ⚠️ Important Notices

- **API Limits:** public servers restrict HTTP traffic to 70 requests/minute (200 requests/minute on private servers). The agent is designed to run batch actions sequentially to save on API overhead.
- **Safety:** Do **not** commit your raw API key back to public GitHub repositories! 

---

## 📄 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

*Disclaimer: This project is an independent community development and is not officially affiliated with Roblox Corporation or the creators of Plant with Coding.*
