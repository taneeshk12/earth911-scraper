# ♻️ Earth911 Recycling Facility Scraper

Scrapes recycling facilities from [Earth911](https://search.earth911.com/) and uses an LLM to turn their messy "materials accepted" lists into clean, structured JSON that follows a fixed material taxonomy.

**Selenium + BeautifulSoup → CSV → LangChain + Groq (Llama 3.1 8B) → JSON**

The included run collects the 10 facilities that accept **electronics** within 100 miles of ZIP 10001 (New York City). The output is in [`final_structured.json`](final_structured.json).

---

## How it works

| Step | Script | Output |
|---|---|---|
| 1. Collect facility links from the search results page | [`scraper.py`](scraper.py) | `facility_links.csv` |
| 2. Open each facility page and extract name, address, last update and materials | [`facility_extractor.py`](facility_extractor.py) | `facility_details.csv` |
| 3. Classify each facility's materials into the taxonomy with an LLM | [`llm_scraper.py`](llm_scraper.py) | `final_structured.json` |

Earth911 renders its results with JavaScript, so steps 1 and 2 use Selenium to load the full page before BeautifulSoup parses it.

### Using the LLM for classification

Material names on Earth911 are inconsistent ("Computers, Laptops, Tablets", "Li-ion batteries", …). Instead of keyword rules, `llm_scraper.py` sends each facility to Llama 3.1 8B (via Groq) with a LangChain `PromptTemplate` that contains:

- the fixed list of material categories (Electronics, Batteries, Textiles & Clothing, …) with example items for each, and
- the facility's raw name, address and materials,

and asks for JSON in the output schema below.

### Edge cases

- **Missing fields** (e.g. no street address) are left empty instead of stopping the run.
- **JavaScript-loaded content** is handled by waiting for Selenium to render the page.
- **Vague or unusual material names** are mapped to the closest taxonomy item by the LLM.

---

## Output format

```json
[
  {
    "business_name": "Green Earth Recyclers",
    "last_update_date": "2023-11-04",
    "street_address": "123 5th Ave, New York, NY 10001",
    "materials_category": ["Electronics", "Batteries"],
    "materials_accepted": [
      "Computers, Laptops, Tablets",
      "Cell Phones, Smartphones",
      "Lithium-ion Batteries"
    ]
  }
]
```

---

## Run it

Requires Python 3.10+, Chrome and a free [Groq API key](https://console.groq.com/).

```bash
pip install -r requirements.txt
echo "GROQ_API_KEY=your_key_here" > .env

python scraper.py              # → facility_links.csv
python facility_extractor.py   # → facility_details.csv
python llm_scraper.py          # → final_structured.json
```

To scrape a different material or area, change the `what=` and `where=` parameters of the URL in `scraper.py`.

## Stack

`Python` `Selenium` `BeautifulSoup` `LangChain` `Groq` `Llama 3.1`
