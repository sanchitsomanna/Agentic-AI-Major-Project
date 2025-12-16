# ***SmartAdmissions* - AI Course Recommender**



An intelligent university and course recommendation system powered by AI agents. This application helps students find the best academic programs based on their profile, career goals, budget, and preferences.



## 🧠 Agentic AI–Powered Course Recommendation System



An Agentic AI–driven academic course recommender system built using CrewAI, LLMs, and Streamlit.

The system collects a student’s academic profile (transcripts, SOPs, LORs), normalizes the data, and recommends suitable academic courses/universities using intelligent agent collaboration.





### 🚀 Characteristics of the Software



* 🤖 **AI-Powered Analysis**: Uses specialized AI agents for comprehensive recommendations
* 📊 **Real-time Processing**: See results as each agent completes its analysis
* 🎯 **Personalized Recommendations**: Tailored suggestions based on your profile
* 💰 **Scholarship Finder**: Automatic scholarship and funding opportunity discovery
* ⭐ **Student Reviews**: Authentic reviews from multiple sources
* 💬 **Interactive Q\&A**: Ask follow-up questions about recommendations





### 🚀 Features



* Agent-based orchestration using **CrewAI**
* Conversational UI using **Streamlit**
* PDF \& scanned document text extraction (**OCR**)
* **Web search \& scraping** for course/university data
* Modular, extensible architecture
* Secure API key handling using **environment variables**





### 🏗️ Tech Stack



* **Python:** 3.11 (important — see notes below)
* **UI Framework:** Streamlit
* **Agent Framework:** CrewAI
* **OCR:** Tesseract + pytesseract
* **LLMs:** OpenAI-compatible models
* **Tools:** Serper, Web Scraping
* **OS Tested:** Windows 10/11





### ⚠️ Important Compatibility Notes (READ THIS FIRST)



This project **will NOT work reliably** if these instructions are ignored.



###### ❌ Python 3.13 or 3.14 is NOT supported



Early development was attempted on **Python 3.13**, which caused:



* System signal incompatibility on Windows
* Pydantic schema generation failures
* CrewAI runtime crashes



###### ✅ Use Python 3.11.x only



Python 3.11 is the most stable and widely supported version for agentic AI frameworks as of now.





### 📁 Recommended Project Structure



Avoid long paths and OneDrive directories (Windows path-length issues).



###### ✅ Recommended



**Desktop/Agentic-AI-CRS/**



###### ❌ Avoid



**C:\\Users\\...\\OneDrive\\Desktop\\Engineering\\Major Project\\...**





### 🧩 How to Download this Project in Your System?



Install Git in your system and clone this repository:

* Go to the desired location where you want this project to be downloaded
* Open Git Bash
* Clone the repository: *git clone (this\_repo\_url).git*
* Hit enter -> Project is cloned successfully
* Open this project folder in VS Code



### 🛠️ Setup Instructions - Windows



###### **1️⃣ Install Python 3.11**



Download from:

[https://www.python.org/downloads/release/python-3118/](https://www.python.org/downloads/release/python-3118/)



✔ During install, check “**Add Python to PATH**”





###### **2️⃣ Create \& activate virtual environment**



Execute the following commands one-by-one:

1. *python -m venv .venv*
2. *.\\.venv\\Scripts\\activate*
3. *python --version*



Expected output (after 3rd command):

**Python 3.11.x**



###### **3️⃣ Install dependencies**



*pip install -r requirements.txt*





### 🔍 OCR Setup (For Windows - Mandatory if using PDFs)

### 

###### **Install Tesseract OCR (System-level)**



Download from:

[https://github.com/UB-Mannheim/tesseract/wiki](https://github.com/UB-Mannheim/tesseract/wiki)



✔ Enable “**Add to PATH**” during installation



Verify:

*tesseract --version*



Optional fallback in "utils.py":

*import pytesseract*

*pytesseract.pytesseract.tesseract\_cmd = r"C:\\Program Files\\Tesseract-OCR\\tesseract.exe"*





### 🛠️ Setup Instructions - macOS



These instructions are tested on **macOS (Intel \& Apple Silicon)**.

macOS is Unix-based, so it avoids many Windows-specific signal issues.



##### **1️⃣ Install Python 3.11 (macOS)**



###### Option A: Using Homebrew (RECOMMENDED)

*brew install python@3.11*



Verify:

*python3.11 --version*



###### Option B: Official Installer



Download from:

[https://www.python.org/downloads/release/python-3118/](https://www.python.org/downloads/release/python-3118/)



✔ macOS installer automatically handles PATH



##### **2️⃣ Create \& activate virtual environment**



Execute the following commands one-by-one:

1. *python3.11 -m venv .venv*
2. *source .venv/bin/activate*
3. *python --version*



Expected output (after 3rd command):

**Python 3.11.x**



##### **3️⃣ Install dependencies**



*pip install -r requirements.txt*



### 🔍 OCR Setup (For macOS)



Install Tesseract OCR:

*brew install tesseract*



Verify:

*tesseract --version*



macOS automatically places it in PATH — **no manual config needed**.





### 🔐 Environment Variables (CRITICAL)



The project requires an OpenAI-compatible (OpenRouter) API key.



###### A. For both Windows and macOS - RECOMMENDED



1. **Create *.env* file**

*OPENAI\_API\_KEY=your\_openai\_api\_key\_here*

*SERPER\_API\_KEY=your\_serper\_api\_key\_here*



**2. Load it in *app.py***

*from dotenv import load\_dotenv*

*load\_dotenv()*



###### B. Only for macOS



1. **Temporary (terminal session only)**

export OPENAI\_API\_KEY=your\_openai\_api\_key\_here

export SERPER\_API\_KEY=your\_serper\_api\_key\_here



**❗ Do NOT hardcode API keys (For both the methods).**





### ▶️ Running the Application



In the VS Code terminal:

*streamlit run app.py*



The application will open in your default web browser at *http://localhost:8501*





### 🔐 Getting API Keys



###### **OpenRouter API Key**

1. Visit OpenRouter: [https://openrouter.ai/sign-in?redirect\_url=https%3A%2F%2Fopenrouter.ai%2Fsettings%2Fkeys](https://openrouter.ai/sign-in?redirect_url=https%3A%2F%2Fopenrouter.ai%2Fsettings%2Fkeys)
2. Sign up for a free account
3. Generate an API key
4. Enter the API key in UI



###### **Serper API Key**

1. Visit Serper.dev: [https://serper.dev/signup](https://serper.dev/signup)
2. Sign up for a free account
3. Generate an API key
4. Enter the API key in UI





### 🧩 Common Errors \& Their Causes (Solved)



1. ###### ❌ AttributeError: signal.SIGHUP



**Cause:** Python 3.13 + Windows signal incompatibility

**Fix:** Downgraded to Python 3.11



###### 2\. ❌ ModuleNotFoundError: pytesseract



**Cause:** OCR dependency missing

**Fix:** Installed pytesseract + Tesseract OCR



###### 3\. ❌ ModuleNotFoundError: linkup / weaviate



**Cause:** CrewAI tools auto-import optional integrations

**Fix:** Installed lightweight SDKs OR restricted tool imports



###### 4\. ❌ KeyError: OPENAI\_API\_KEY



**Cause:** Missing environment variable

**Fix:** Added .env file and loaded variables securely



###### 5\. ❌ Windows long path / pyright install error



**Cause:** Deep directory nesting

**Fix:** Shortened project path \& avoided OneDrive





### 🍏 macOS-Specific Notes



* macOS **supports POSIX signals** (SIGHUP, SIGTERM, etc.)
* CrewAI runs **more smoothly** on macOS than Windows
* Path-length issues **are not a concern**
* No registry edits or system tweaks required





### ⚠️ Common macOS Pitfalls



###### ❌ command not found: python



Use:

*python3.11*



or:

*python3*



###### ❌ Apple Silicon (M1/M2) issues



Ensure Homebrew is installed correctly:

*brew doctor*





### 🧠 Cross-Platform Summary



| Feature              | Windows | macOS  |

| -------------------- | ------- | ------ |

| Recommended Python   | 3.11    | 3.11   |

| Signal Compatibility | Limited | Full   |

| Path Length Issues   | Yes     | No     |

| OCR Setup            | Manual  | Simple |

| CrewAI Stability     | Medium  | High   |





### 🛠️ How to Use this Software/Project?



1. **Enter API Keys:** Input your OpenRouter and Serper API keys
2. **Describe Yourself:** Share your educational background, goals, and preferences in natural language
3. **Optional LOR:** Upload a Letter of Recommendation PDF for additional context
4. **AI Analysis:** Watch as specialized agents analyze your profile and generate recommendations
5. **Explore Results:** Browse through personalized program recommendations, scholarships, and reviews
6. **Ask Questions:** Use the Q\&A feature to get more details about recommendations





### 🛠️ How Does the System Work?



The system uses multiple AI agents that work sequentially:

1. **Normalizer Agent:** Cleans and standardizes your profile data
2. **Course Matcher Agent:** Finds universities and programs matching your criteria
3. **Course Specialist Agent:** Ranks and evaluates the top programs
4. **Scholarship Agent:** Discovers relevant funding opportunities
5. **Reviews Agent:** Gathers authentic student feedback

Each agent provides natural language output that's easy to understand.





### 📁 Project Structure

Agentic-AI-CRS/

└── .venv/                # virtual environment directory

├── .env                  # environment variables

├── agents.py             # AI agents definitions and tasks

├── app.py                # main streamlit application

├── README.md             # project instructions file

├── requirements.txt      # project dependencies

├── utils.py              # Utility functions for text extraction and validation





### 🧠 Design Philosophy



* Agent collaboration instead of monolithic logic
* Optional tools enabled without forcing infrastructure setup
* Secure configuration using environment variables
* Academic-project friendly, yet industry-aligned





### 🎓 Academic \& Viva Notes



* Demonstrates **agentic AI orchestration**
* Handles **real-world system constraints**
* Shows understanding of **platform compatibility**
* Emphasizes **secure \& scalable design**





### 📌 Future Enhancements



* Tool-level lazy loading
* Optional vector DB integration
* Evaluation metrics for recommendation quality
* Dockerized deployment
* CI-ready setup





### 🤝 Contributing



* Feel free to fork, raise issues, or submit pull requests.
* If you face setup issues, check the Compatibility Notes first.





### ⭐ Acknowledgement



This project reflects real-world AI system engineering, including debugging OS-level incompatibilities, dependency resolution, and secure configuration.





### 🔐 License

This project is licensed under the MIT License - see the LICENSE file for details.





### 📌 Support

For issues, questions, or feature requests, please open an issue on the GitHub repository.





#### **Note:** This application uses AI models and web search APIs. API usage may incur costs based on your usage patterns. Always review the terms of service for the APIs you use.

