# 🚀 Nova AI Chatbot

A premium, unified AI interface for Chat and Image Generation.

## 🛠 Features
- **Modern UI**: Dark theme with glassmorphism, responsive sidebar, and smooth scroll.
- **Unified Chat**: Seamlessly chat with top models like DeepSeek-R1 via OpenRouter.
- **Image Generation**: Generate high-quality images directly in the chat using Stable Diffusion XL.
- **Smart Switching**: Toggle between "Chat" and "Generate Image" modes with a single click.

## 🔑 Setup Instructions

To get the chatbot working, you'll need to add your API keys to the `script.js` file.

1.  **OpenRouter API Key** (for text): 
    - [Sign up at OpenRouter](https://openrouter.ai/)
    - Go to [Keys](https://openrouter.ai/keys) and create a new key.
2.  **Hugging Face Token** (for images):
    - [Login to Hugging Face](https://huggingface.co/)
    - Go to [Settings > Access Tokens](https://huggingface.co/settings/tokens) and create a "Read" token.

### 📝 Edit `script.js`
Update the `CONFIG` object at the top of the file:
```javascript
const CONFIG = {
    OPENROUTER_API_KEY: "sk-or-v1-...", 
    HF_TOKEN: "hf_...", 
    TEXT_MODEL: "deepseek/deepseek-r1:free", 
    IMAGE_MODEL: "stabilityai/stable-diffusion-xl-base-1.0"
};
```

## 🌐 How to Run
Simply open the `index.html` file in any modern web browser!

## 📸 Demo Prompt
- **Chat Mode**: "Give me a recipe for apple pie."
- **Image Mode**: "A bowl of fresh red apples on a wooden table."
