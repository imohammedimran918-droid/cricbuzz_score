🏏 Cricbuzz Live Score Automation

A Python-based web automation project that uses Playwright to open the Cricbuzz website, capture the latest available live cricket score, and automatically save a screenshot of the webpage.

This project demonstrates browser automation, web scraping techniques, element handling, timeout management, and screenshot generation using Python.

🚀 Project Overview

The Cricbuzz Score Automation application automatically:

1. Opens the Cricbuzz website.
2. Launches a Chromium browser using Playwright.
3. Waits for the cricket score section to become visible.
4. Extracts the available score information.
5. Saves a full-page screenshot as "score.png".
6. Displays the extracted score in the terminal.

If no live match score is available within the specified timeout, the application displays an appropriate message.

✨ Features

- Browser Automation: Opens Cricbuzz using Playwright and Chromium.
- Live Score Extraction: Locates and extracts available cricket score information.
- Text Normalization: Removes unnecessary whitespace from extracted score text.
- Screenshot Capture: Automatically saves a full-page screenshot.
- Timeout Handling: Handles situations where a score is not available within the specified time.
- Error Handling: Handles navigation and browser automation errors.
- Headless Mode: Supports running the browser without displaying the browser window.
- Custom Configuration: Allows users to specify screenshot location and timeout duration.

🛠️ Technologies Used

- Python
- Playwright
- Chromium Browser
- Argparse
- pathlib
- sys

📁 Project Structure

Cricbuzz-Score-Automation/
│
├── main.py
├── score.png
├── requirements.txt
└── README.md

Note: "main.py" is the suggested filename for your Python script. Rename it in this structure if your actual filename is different. "score.png" is generated when the program runs.

⚙️ Installation and Setup

1. Clone the Repository

git clone YOUR_GITHUB_REPOSITORY_URL

2. Navigate to the Project Folder

cd Cricbuzz-Score-Automation

3. Create a Virtual Environment

python -m venv .venv

4. Activate the Virtual Environment

For Windows PowerShell:

.\.venv\Scripts\Activate.ps1

5. Install Playwright

pip install playwright

6. Install Chromium Browser

playwright install chromium

▶️ How to Run

Run the Python script:

python main.py

By default, Chromium opens in visible mode.

Run in Headless Mode

python main.py --headless

Specify Screenshot Location

python main.py --screenshot my_score.png

Customize Timeout

python main.py --timeout 20000

📸 Output

After successful execution:

- The Cricbuzz website opens in Chromium.
- The available cricket score is extracted and displayed in the terminal.
- A full-page screenshot is saved as "score.png".

Example terminal output:

India 185/4 (20 Overs)
Saved screenshot: score.png

The score above is only an illustrative example. Actual output depends on the live content available on Cricbuzz.

🧠 Key Learning Outcomes

Through this project, I learned:

- Automating browser activities using Python and Playwright.
- Navigating websites programmatically.
- Locating webpage elements using CSS selectors.
- Extracting text from web elements.
- Handling browser timeouts and exceptions.
- Capturing full-page screenshots.
- Using command-line arguments with argparse.
- Managing browser resources using proper cleanup.

🔮 Future Improvements

- Extract individual match details such as teams and overs.
- Support multiple live matches.
- Export extracted scores to Excel or CSV.
- Schedule automatic score checks.
- Send cricket score updates through email notifications.

👨‍💻 Author

Developed as part of my Python automation learning journey.

Project: Cricbuzz Live Score Automation
Language: Python
Automation Tool: Playwright

---

⭐ If you find this project useful, feel free to explore the repository!
