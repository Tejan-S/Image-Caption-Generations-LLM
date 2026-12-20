# Image-Caption-Generations-LLM
Python-based image caption generator that uses a Large Language Model (LLM) to automatically describe images in simple, human-like sentences. Final-year project.

# 🖼️ Image Caption Generator using LLM

A Python web application that generates human-like captions for images using the **BLIP** vision-language model. It also lets you ask questions about an image, enhance image contrast, and chat with a local LLM (**LLaMA 2 7B**) through **Ollama**. This was my final-year project.

![Python](https://img.shields.io/badge/python-3670A0?style=flat-square&logo=python&logoColor=ffdd54) ![Flask](https://img.shields.io/badge/flask-%23000.svg?style=flat-square&logo=flask&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=flat-square&logo=PyTorch&logoColor=white) ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=flat-square&logo=javascript&logoColor=%23F7DF1E)

---

## ✨ Features

- 🖼️ **Image captioning:** upload an image and get a detailed natural-language description
- ❓ **Image Q&A (Visual Question Answering):** ask a question about the uploaded image and get an answer
- ✨ **Image enhancer:** improve the contrast of an image and download the result
- 🤖 **AI chatbot:** chat with a locally running LLM (LLaMA 2 7B) with no external API key needed
- 🔌 **REST API endpoints** for captioning and Q&A

---

## 📸 Screenshots

### Home Page: Image Captioning & Q&A
Upload an image, click **Generate Description** to get its caption, and view the conversation in Chat History.

<img width="1596" height="677" alt="Screenshot 2026-12-20 184404" src="https://github.com/user-attachments/assets/4f400ba5-36e4-4e05-945f-781dca1d377c" />

<br><br>

### Image Enhancer
Upload an image and click **Enhance Image** to improve its quality.

<img width="880" height="558" alt="Screenshot 2026-12-20 184345" src="https://github.com/user-attachments/assets/c5713f4e-c48c-4a22-925f-06b9a811f323" />

<br><br>

### AI Chatbot
Choose a model (LLaMA 2 7B) and chat with the AI by typing a message.

<img width="1055" height="487" alt="Screenshot 2026-12-20 184321" src="https://github.com/user-attachments/assets/d150bd5b-0cd3-4152-aa2e-23715abe3ee8" />

<br><br>

### Image Captioning & Visual Q&A
Upload an image to get a caption, then ask questions about it. Here the model describes the photo as "two kittens sitting on a slide in a playground" and answers questions about the colour, count and background.
<img width="1919" height="1079" alt="Screenshot 2025-05-19 231915" src="https://github.com/user-attachments/assets/29f501d3-25dc-4f39-a247-203b40c8558e" />

<br><br>

### AI Chatbot: LLaMA 2 (7B)
Chat with a locally running LLM and choose the model from the dropdown. Here the model replies to a greeting and answers a general question.

<img width="1919" height="1079" alt="Screenshot 2025-05-19 231026" src="https://github.com/user-attachments/assets/07cf108c-6de1-419e-987c-a29c503fbc75" />

## 🧠 How It Works

1. The user uploads an image on the web page.
2. The **BLIP** model looks at the image and generates a caption.
3. For questions about the image, the **BLIP VQA** model reads the image and the question, then answers.
4. For chat, the message is sent to **LLaMA 2** running locally through **Ollama**, and the reply is shown on the page.
5. For enhancement, **Pillow** increases the image contrast and saves the new image.

---

## 🛠️ Tech Stack

| Part | Used |
|---|---|
| Language | Python |
| Web framework | Flask |
| Image captioning model | `Salesforce/blip-image-captioning-large` (BLIP) |
| Image Q&A model | `Salesforce/blip-vqa-base` (BLIP VQA) |
| Chatbot LLM | LLaMA 2 (7B) via Ollama |
| Libraries | PyTorch, Transformers, Pillow, OpenCV, NumPy, Requests |
| Frontend | HTML, CSS, JavaScript |

---

## 📁 Project Structure

```
image-caption-generator-llm/
├── app.py
├── requirements.txt
├── templates/
│   ├── index.html
│   ├── enhance.html
│   └── chat.html
├── screenshots/
│   ├── home-page.png
│   ├── image-enhancer.png
│   └── ai-chatbot.png
└── README.md
```

The `uploads/` and `enhanced/` folders are created automatically when the app runs.

---

## 🚀 How to Run

### Requirements
- Python 3.9 or later
- An internet connection for the first run (the BLIP models are downloaded from Hugging Face, which can take some time)

### Step 1: Clone the repository
```
git clone https://github.com/Tejan-S/image-caption-generator-llm.git
cd image-caption-generator-llm
```

### Step 2: Create a virtual environment (recommended)
```
python -m venv venv
venv\Scripts\activate
```
On Mac or Linux, use `source venv/bin/activate` instead.

### Step 3: Install PyTorch (CPU version)
```
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu
```

### Step 4: Install the other libraries
```
pip install -r requirements.txt
```

### Step 5: Set up the LLM (for the chatbot)
1. Download and install Ollama from [https://ollama.com/download](https://ollama.com/download)
2. Open a terminal and download the model:
```
ollama pull llama2:7b
```
3. (Optional) Test the model in the terminal:
```
ollama run llama2
```

### Step 6: Start the app
```
python app.py
```

### Step 7: Open it in your browser
Go to [http://localhost:5000](http://localhost:5000)

| Page | Address |
|---|---|
| Home (captioning and Q&A) | `/` |
| Image enhancer | `/enhance` |
| AI chatbot | `/chat_page` |

---

## 🔌 API Endpoints

| Method | Endpoint | What it does |
|---|---|---|
| POST | `/api/generate_caption` | Send an `image` and get its caption |
| POST | `/api/ask` | Send an `image` and a `question` and get an answer |
| POST | `/upload` | Upload an image and get the enhanced image link |
| POST | `/chat` | Send a `message` and a `model` and get the LLM reply |

---

## 🔮 Future Improvements

- Caption short video clips frame by frame
- Support more enhancement options (brightness, sharpness)
- Add support for more Ollama models in the chatbot
- Deploy the app online

---

## 👤 Author

**Tejan S**
- LinkedIn: [tejan-s](https://www.linkedin.com/in/tejan-s)
- Email: reachtejan@gmail.com
