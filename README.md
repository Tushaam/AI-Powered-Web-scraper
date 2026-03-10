# AI-Powered-Web-scraper
The AI powered system fetches the "about us" section information for any input company/website name into concise JSON file formats.
### ✨ Key Features
* **AI-Powered Parsing:** Utilizes LLM orchestration to identify core business entities without manual CSS mapping.
* **Stealth Engine:** Implements custom browser headers and noise-reduction logic to bypass basic bot detection and reduce token costs.
* **Strict Schema Enforcement:** Uses **Pydantic** to ensure all output is 100% valid JSON, ready for immediate database insertion.
* **Token Efficiency:** Automatically strips script, style, and nav tags to focus the AI solely on meaningful business text.

## 🛠️ Tech Stack
* **Language:** Python 3.10+
* **AI Model:** Google Gemini 2.5 Flash
* **Scraping:** BeautifulSoup4 & Requests (mimicking Chrome 145)
* **Validation:** Pydantic (v2)

