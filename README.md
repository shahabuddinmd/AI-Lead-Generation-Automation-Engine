# 🎯 AI Lead Generation & Business Research Automation Engine (n8n + Apify + Gemini)

An end-to-end automated B2B lead generation and AI enrichment pipeline built with **n8n**, **Apify (Google Maps Scraper)**, **Google Gemini AI**, and **Google Sheets**.

Triggered via an API Webhook, this workflow scrapes targeted local businesses based on niche and location, filters out permanently or temporarily closed establishments, uses an AI research agent to generate personalized outreach talking points for every lead, logs structured data into Google Sheets, and returns an instant webhook confirmation.

---

## 🚀 Key Features

* **Webhook-Driven API Architecture:** Accepts dynamic `POST` requests containing `query` (business niche), `location` (city/region), and `numberOfResults` to trigger on-demand lead scraping.
* **Automated Google Maps Scraping (Apify):** Integrates with Apify's Google Maps Actor to extract business names, websites, formatted/unformatted phone numbers, full addresses, review counts, and Google Maps URLs.
* **Smart Lead Qualification & Filtering:** Automatically filters out `permanentlyClosed` and `temporarilyClosed` businesses so sales teams only contact active prospects.
* **Batch Processing Loop:** Uses n8n's `Split In Batches` node to iterate through scraped leads reliably without hitting API rate limits.
* **AI Outreach Research Agent (Gemini):** Analyzes each business profile to generate 3–5 concise, single-sentence personalized talking points (reputation, specialties, local insights) ready for cold emails or cold calls.
* **Automated CRM Logging:** Appends clean, enriched lead records directly into a structured **Google Sheets** database in real time.

---

## 🛠️ Tech Stack & Integrations

* **Workflow Orchestration:** n8n (Webhook, Filter, Split In Batches, AI Agent)
* **Web Scraping Engine:** Apify (`Run an Actor` & `Get dataset items`)
* **LLM & Research Intelligence:** Google Gemini Chat Model
* **Database / CRM Storage:** Google Sheets (`Append row in sheet`)

---

## ⚙️ How It Works

1. **Webhook Trigger:** An external app, frontend form, or CRM sends a `POST` payload:
   ```json
   {
     "query": "Dental Clinic",
     "location": "Austin, TX",
     "numberOfResults": 20
   }
   ```
2. **Lead Extraction:** The **Apify Actor** crawls Google Maps for matching businesses and fetches the resulting dataset.
3. **Data Hygiene:** The **Filter** node removes any business marked as permanently or temporarily closed.
4. **AI Enrichment Loop:** Each valid lead passes through the **Gemini AI Agent**, which generates short, high-converting icebreakers/talking points for sales outreach.
5. **Storage & Response:** Enriched leads (Name, Domain, Phone, Address, Reviews, Map URL, AI Summary) are saved to **Google Sheets**, and a confirmation response is sent back to the webhook caller.

---

## 📦 Setup & Installation

1. **Import Workflow:** Download `workflow.json` from this repository and import it into your n8n workspace.
2. **Configure Credentials:**
   * **Apify API:** Connect your Apify API token in the `Run an Actor` and `Get dataset items` nodes.
   * **Google Gemini API:** Add your Google AI Studio credentials to the `Google Gemini Chat Model` node.
   * **Google Sheets OAuth2:** Connect your Google account and select your target spreadsheet (`Name`, `Domain`, `phone`, `address`, `review`, `mapdetails`, `summary`).
3. **Activate & Test:** Activate the workflow and send a test `POST` request to your n8n Production Webhook URL.

---

### 👨‍💻 Built By
**MD SHAHABUDDIN**  
*AI Automation & Custom AI Agent Specialist*  
[GitHub](https://github.com/shahabuddinmd) | [LinkedIn](https://www.linkedin.com/in/shahabuddin-md)
