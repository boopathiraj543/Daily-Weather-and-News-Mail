# Daily Weather and News Email Automation 🌦️📰

## 📌 Project Overview

Daily Weather and News Email Automation is a Python-based project that automatically collects weather information and the latest news headlines and sends them directly to your Gmail inbox.

The project provides weather updates for Coimbatore and the top 2 India news headlines and top 2 international news headlines.

## ✨ Features

- 🌤️ Fetches real-time weather information.
- 🌡️ Displays current temperature and feels-like temperature.
- 💧 Shows humidity and precipitation.
- 🌧️ Provides daily rain probability.
- 🌅 Displays sunrise and sunset timings.
- 🇮🇳 Fetches the top 2 India news headlines.
- 🌍 Fetches the top 2 international news headlines.
- 📰 Extracts news titles, sources, summaries, and links.
- 📧 Sends emails automatically using Gmail SMTP.
- ⏰ Supports scheduled email delivery.
- 🔄 Handles request failures with retry logic.
- 📱 Supports HTML and plain-text email formats.

## 🛠️ Technologies Used

- Python
- Requests
- Open-Meteo API
- Google News RSS
- BBC News RSS
- The Hindu RSS
- SMTP
- HTML
- Python-dotenv

## 📂 Project Structure

```text
Daily-Weather-and-News-Mail/
│
├── app.py
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

## 📦 Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Daily-Weather-and-News-Mail.git
```

### Step 2: Open the Project Folder

```bash
cd Daily-Weather-and-News-Mail
```

### Step 3: Install Required Packages

```bash
pip install -r requirements.txt
```

## 🔐 Environment Variables

Create a `.env` file in the project directory.

```env
GMAIL_ADDRESS=your_email@gmail.com
GMAIL_APP_PASSWORD=your_gmail_app_password
MAIL_TO=receiver_email@gmail.com

SEND_AT=08:00
```

**Note:** Use a Gmail App Password instead of your regular Gmail password. Enable Google's 2-Step Verification to generate an App Password.

## 📋 Requirements

Add the following packages to `requirements.txt`:

```text
requests
python-dotenv
```

Other modules used in this project are included in Python's standard library.

## ▶️ Run the Project

```bash
python app.py
```

## 📧 Email Output

The email contains:

1. Current weather conditions.
2. Temperature and humidity.
3. Rain probability and wind speed.
4. Sunrise and sunset timings.
5. Top 2 India news headlines.
6. Top 2 international news headlines.
7. News summaries and original article links.

## 🌐 APIs and News Sources

- Weather API: https://open-meteo.com/
- Google News RSS: https://news.google.com/
- BBC News RSS: https://feeds.bbci.co.uk/news/world/rss.xml
- The Hindu RSS: https://www.thehindu.com/news/national/feeder/default.rss

## 🔒 Security

- Gmail credentials are stored in environment variables.
- Never upload your `.env` file to GitHub.
- Add `.env` to `.gitignore`.

## 🚀 Future Improvements

- Support multiple cities.
- Add more news categories.
- Create a web-based dashboard.
- Add weather alerts.
- Improve email design.
- Automate daily execution using Task Scheduler.

## 👨‍💻 Author

Developed using Python as a Daily Weather and News Email Automation project.

## 📜 License

This project is open-source and available for learning and educational purposes.
