# 📊 Teaser – JSON to HTML Slide Generator  
converts json file to html

This project provides an automated pipeline to **convert JSON input into validated HTML slides** with snapshots. It uses **LLM-powered generation** with support for multiple providers (Google, OpenAI, Anthropic).  

---

## 📂 Project Structure  

```bash
  poc/
  ├── go/ # Go-related (not covered here)
  └── python/
  ├── grounding_tool/ # Other utility (not relevant here)
  ├── list_enrichment/ # Other utility (not relevant here)
  ├── scrape/ # Other utility (not relevant here)
  └── teaser/ # Main working directory
  ├── aston_json/ # Input JSON files
  │ ├── aston.json
  │ └── swastik.json
  │
  ├── output_slides/ # Generated HTML slides + PNG snapshots
  │ ├── slide_2_attempt.html
  │ ├── slide_2_attempt.png
  │ └── ...
  │
  ├── config.py # Stores prompts for LLM conversion
  ├── helper.py # Helper functions
  ├── main.py # Main execution file
  ├── to_pdf.py # Export slides to PDF
  └── .env # API keys (Google, OpenAI, Anthropic)
```

---

##🛠️ Files Overview
```bash
main.py → Main entry point (argument parsing, execution flow)

config.py → Stores prompts for LLM slide generation

helper.py → Utility/helper functions

to_pdf.py → Convert generated HTML slides into PDFs
```

## ⚙️ Setup  

1. Navigate to the `teaser` folder:  
   ```bash
   cd poc/python/teaser
   ```
2.Export your API key(s):
   ```bash
export GOOGLE_API_KEY="YOUR_API_KEY" (currently being used)
export OPENAI_API_KEY="YOUR_API_KEY"
export ANTHROPIC_API_KEY="YOUR_API_KEY"
```

3.Install dependencies(not required):
  ```bash
pip install -r requirements.txt
```

## 🚀 Usage
Run the pipeline with:
  ```bash
python main.py <json_file_path> -p <provider> [provider options]
```

Examples:
1. Generate all slides from a JSON file:
   ```bash
   python main.py aston_json/swastik.json -p google
   ```

2.Generate only a specific slide (e.g., Slide 3):
   ```bash
python main.py aston_json/swastik.json -p google --slide_number 3
   ```

##📌 Command-Line Arguments
   ```bash
| Argument          | Description                                                                  | Default        |
| ----------------- | ---------------------------------------------------------------------------- | -------------- |
| `json_path`       | Path to input JSON file (e.g., `aston_json/swastik.json`)                    | —              |
| `-p, --provider`  | AI provider to use: `google`, `anthropic`, `openai`                          | google         |
| `--slide_number`  | Generate only the specified slide number (`1, 2, 3, 4`). Run all if omitted. | all            |
| `-o, --output`    | Output directory for generated slides                                        | output\_slides |
| `--max-attempts`  | Maximum validation attempts per slide                                        | 3              |
| `-v, --verbosity` | Verbosity level: `low`, `medium`, `high`                                     | medium         |
| `--reasoning`     | AI reasoning level: `low`, `medium`, `high`                                  | medium         |

 ```

## Prompts that are modified
```bash
### FOOTER REQUIREMENT (STRICT)
At the very bottom of the slide, include a fixed footer bar (full width). The footer must follow this exact structure:

- **Left side:** the official KPMG logo:  
  `<img src="https://nextgeneration.vc/wp-content/uploads/2018/07/kpmg-logo.png" alt="KPMG Logo" height="65">`

- **Middle (centered absolutely):** the classification text in **bold**(this must be just below copyright disclaimer):  
  `Document Classification: KPMG Confidential`

- **Immediately to the Right of the logo,(in the same horizontal line)** place the copyright disclaimer (the copyright disclaimer must stay in one line if possible):  
  `"© 2024 KPMG India Services LLP, an Indian limited liability company and a member firm of the KPMG network of independent member firms affiliated with KPMG International Cooperative (“KPMG International”), a Swiss entity. All rights reserved."`

## Footer Styling Rules:
**1. Specific Content to Use**
    - **Logo Image:**
    - `src`: `https://nextgeneration.vc/wp-content/uploads/2018/07/kpmg-logo.png`
    - `alt`: `KPMG Logo`
    - **Disclaimer Text:**
    - `© 2024 KPMG India Services LLP, an Indian limited liability company and a member firm of the KPMG network of independent member firms affiliated with KPMG International Cooperative (“KPMG International”), a Swiss entity. All rights reserved.`
    - **Classification Text:**
    - `Document Classification: KPMG Confidential`

**2. Layout and Positioning**
    - **Primary Layout:** Use **Flexbox** (`display: flex`, `justify-content: space-between`) to position the logo on the left and the disclaimer on the right.
    - **Center Element:** Use **CSS absolute positioning** (`left: 50%`, `transform: translateX(-50%)`) for the classification text to ensure it's perfectly centered.
    - **Overall Behavior:** The footer must be **fixed to the bottom of the viewport**.

**3. Element Styling**
    - **Logo:** Image height must be `65px`.
    - **Disclaimer Text:** Font size `12px`, color `#666666`, and must stay on a **single line** (`white-space: nowrap`).
    - **Classification Text:** Font size `13px`, `font-weight: bold`, and color `#000000`.

---

### DATA VISUALIZATION & COMPONENTS
-   **Charts:** Use **Chart.js** loaded from a CDN and also most importantly for every graph generate  the exact **plottings** on the graphs only,***do not create a separate HTML container, section, or list to display the plotting data. All data values must appear only on the chart.***
    -   **Aspect Ratio:** Time-series and bar charts should have a landscape orientation (width > height).
    -  Don't use any different background colors on components or the elements themselves.
    -  No 3D effects, gradients, or shadows on charts.
    -  Use bullet points to label data.
    -  No color pills or background color on labels or cards.
    -  Every bar/line/point will **show its numeric value on the chart**. Use *datalabels plugin* from CDN.
```








