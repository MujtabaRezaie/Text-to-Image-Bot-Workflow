# Text-to-Image-Bot-Workflow (n8n)

This workflow generates images from text descriptions using a Telegram bot and AI.

Users send a text prompt through Telegram describing the image they want. The workflow sends this prompt to an AI image generation model, which creates the image based on the description. The generated image is then returned to the user in Telegram.

If the user sends the start command, the bot provides instructions on how to use the service. Otherwise, every message is treated as a prompt for image generation.

The system is simple and fast, allowing users to create images in seconds from natural language input.

Requirements include n8n, Telegram Bot API, and OpenAI API.
