Multimodal Image + Text Analysis with OpenAI

This project demonstrates how to send both text and an image to an OpenAI multimodal model (such as gpt-4o-mini) and receive a response describing the image.

It allows you to:

📸 Analyze screenshots

🐞 Detect errors from UI screenshots

📊 Interpret charts or dashboards

🧾 Extract insights from visual content

🤖 Combine text prompts with images in a single request

🚀 What This Script Does

Connects to OpenAI using your API key

Reads an image file from your local machine

Sends both text + image to the model

Receives an AI-generated explanation

Prints the result in plain English

📦 Requirements

Install the OpenAI Python SDK:

pip install openai
🔐 Set Your API Key
Windows (PowerShell)
setx OPENAI_API_KEY "your_api_key_here"
macOS / Linux
export OPENAI_API_KEY="your_api_key_here"

Or directly pass it in the code:

client = OpenAI(api_key="YOUR_API_KEY_HERE")
🧠 Example Code
# 1. Import the OpenAI client
from openai import OpenAI

client = OpenAI(api_key="YOUR_API_KEY_HERE")

# 2. Read an image from disk (e.g., screenshot.png)
with open("screenshot.png", "rb") as f:
    image_bytes = f.read()

# 3. Ask a question about the image using text + image together
response = client.chat.completions.create(
    model="gpt-4o-mini",  # multimodal-capable model
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "text",
                    "text": "Please describe this screenshot and tell me the main error."
                },
                {
                    "type": "image",
                    "image": {
                        "data": image_bytes,
                        "mime_type": "image/png"
                    }
                }
            ]
        }
    ],
)

# 4. Print the model’s answer
print(response.choices[0].message.content[0].text)
🔎 How It Works (Step-by-Step)
1️⃣ Load Client

Connect to OpenAI using your API key.

client = OpenAI(api_key="YOUR_API_KEY_HERE")
2️⃣ Open Image File

Read your screenshot or photo as raw bytes.

with open("screenshot.png", "rb") as f:
    image_bytes = f.read()
3️⃣ Call the Model

Send both:

A text prompt (your question)

The image bytes

The model processes them together.

4️⃣ Model Thinks

The multimodal model:

Looks at the image

Reads your question

Understands both together

Generates a contextual answer

5️⃣ Print Answer

You see the explanation in plain English:

print(response.choices[0].message.content[0].text)
🖥️ Supported Image Types
Format	MIME Type
PNG	image/png
JPEG	image/jpeg
JPG	image/jpeg
🧩 Use Cases

Debugging UI errors from screenshots

Explaining system alerts

Reading graphs or dashboards

Reviewing design mockups

Document understanding

QA automation workflows

AI-powered support assistants

⚙️ Supported Models

Use any multimodal-capable model such as:

gpt-4o-mini

gpt-4o

🛡️ Best Practices

Keep image size reasonable (avoid huge files)

Use clear prompts for better results

Provide specific instructions (e.g., “identify the error code”)

Avoid sending sensitive information

📌 Summary

This script demonstrates how to:

✅ Combine text + image in one request
✅ Use multimodal AI models
✅ Analyze screenshots programmatically
✅ Get structured explanations
