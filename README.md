<<<<<<< HEAD
<<<<<<< HEAD
# ai-image-generato
=======
# AI-Image-Generato
>>>>>>> 84039486654c29a9c1d31656071f95f8acee0b88
=======
AI Text-to-Image Generator (Stable Version)
A streamlined web application built with Python and Streamlit that transforms text prompts into high-quality images using the Stability AI Stable Diffusion XL model via the Hugging Face Inference API.

 Features
Instant Generation: Convert descriptive text into visual art in seconds.

Stable Diffusion XL: Leverages the power of the SDXL-base-1.0 model for superior image detail.

Clean UI: A minimalist interface built with Streamlit for ease of use.

Secure Environment: Uses .env files to keep your API tokens private and secure.

 Tech Stack
Frontend: Streamlit

AI Model: Stable Diffusion XL 1.0

Language: Python 3.x

Library: huggingface_hub, python-dotenv, Pillow

 Installation & Setup
1. Clone the Repository
Bash
git clone https://github.com/your-username/ai-image-generator.git
cd ai-image-generator
2. Install Dependencies
Ensure you have Python installed, then run:

Bash
pip install streamlit huggingface_hub python-dotenv Pillow
3. Configure API Keys
Create a file named .env in the root directory and add your Hugging Face Access Token:

Plaintext
HUGGINGFACE_API_KEY=your_hf_token_here
Note: Make sure your token has "Read" permissions on Hugging Face.

 Usage
To launch the application, run the following command in your terminal:

Bash
streamlit run txt-to-img.py
Open the local URL provided in your terminal (usually http://localhost:8501).

Enter a descriptive prompt (e.g., "A futuristic city in the style of cyberpunk").

Click Generate Image and wait for the AI to work its magic!

 Project Structure
Plaintext
├── .env                # Private API Keys (DO NOT UPLOAD TO GITHUB)
├── .gitignore          # Files to be ignored by Git
├── README.md           # Project documentation
├── txt-to-img.py       # Main Python application script
└── requirements.txt    # List of required Python packages
>>>>>>> ff0a95c (Initial commit: Added AI Image Generator code, README, and requirements)
