# JobDescGen – ASP.NET MVC Job Description Generator
> AI-powered · llama3.2 via Ollama · 100% local · No API key needed

---

## What it does
Generates two AI outputs from **6 free-text input fields**:

| Tab | Content |
|-----|---------|
| **Job Description** | About the Company · Role Overview · Key Responsibilities · What We Offer |
| **Job Requirements** | Education · Required Skills · Technical Skills · Preferred Qualifications · Personal Attributes |

---

## Input Fields (all text boxes)

| # | Field | Example |
|---|-------|---------|
| 1 | **Job Title** | Senior Software Engineer |
| 2 | **Employer Name** | Acme Corporation |
| 3 | **Job Location** | New York, NY / Remote / Hybrid |
| 4 | **Job Function** | Software Development |
| 5 | **Industry** | Information Technology |
| 6 | **Experience Level** | Mid-Level (3–5 years) |

---

## Quick Start

### 1 · Install prerequisites
- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- [Ollama](https://ollama.com/download)

### 2 · Set up Ollama + llama3.2
```bash
# Terminal window 1 – start Ollama server
ollama serve

# Terminal window 2 – pull the model (~2 GB, one-time)
ollama pull llama3.2
```

### 3 · Run the app
```bash
cd JobDescGen
dotnet restore
dotnet run
```

### 4 · Open in browser
```
http://localhost:5000
https://localhost:5001
```

---

## Project Structure
```
JobDescGen/
├── Controllers/
│   └── HomeController.cs        ← GET Index + POST Generate + Ollama calls
├── Models/
│   └── JobModels.cs             ← JobInputModel, JobOutputModel, OllamaRequest/Response
├── Views/
│   ├── Home/
│   │   └── Index.cshtml         ← 6 text inputs + tabbed AI output
│   ├── Shared/
│   │   └── _Layout.cshtml       ← Header #663399 · Breadcrumb · Footer
│   ├── _ViewImports.cshtml
│   └── _ViewStart.cshtml
├── wwwroot/
│   ├── css/site.css             ← All styles (bg #c8c8c8, purple theme)
│   └── js/site.js               ← Tabs · Copy · Loading spinner · Reset
├── appsettings.json
├── Program.cs
└── JobDescGen.csproj
```

---

## Design Specs

| Property | Value |
|----------|-------|
| Background | `#c8c8c8` gray |
| Header bar | `#663399` purple |
| Primary accent | `#663399` |
| Display font | Playfair Display |
| Body font | Source Sans 3 |
| AI model | llama3.2 |
| Ollama endpoint | `http://localhost:11434/api/generate` |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "Connection refused" | Run `ollama serve` |
| "model not found" | Run `ollama pull llama3.2` |
| Timeout | Model still loading — wait ~30s and retry |
| Slow first response | Normal — model loads into RAM on first call |
