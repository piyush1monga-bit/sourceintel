# SourceIntel - Strategic Intelligence for Sourcing Leaders

**Strategic Intelligence for Sourcing Leaders**

A multi-agent AI system for strategic procurement analysis that connects geopolitical events to SKU-level cost impacts.

![SourceIntel](https://img.shields.io/badge/AI-Claude%20Sonnet%204-990f3d?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-d4af37?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Production-10b981?style=for-the-badge)

## 🎯 What It Does

SourceIntel uses three specialized AI agents to analyze procurement decisions from multiple strategic angles:

1. **🌍 Geopolitical Intelligence Agent** - Maps 2nd and 3rd order supply chain impacts from global events
2. **🧠 Behavioral Economics Agent** - Analyzes how customers will respond to price shocks and shortages  
3. **💰 Financial Strategy Agent** - Calculates specific actions and cost scenarios

### Example Analysis Flow

```
Input: Lactantia Whole Milk 4L (Canadian Companies perspective)

Agent 1 (Geopolitical):
"Strait of Hormuz blockade → Ammonia supply cut 30% → Fertilizer shortage → 
Wheat yields drop 15% → YOUR flour costs spike 40% in Q3"

Agent 2 (Behavioral):
"If dairy prices spike 25%, 18% of consumers will switch to plant-based alternatives"

Agent 3 (Financial):
"Lock 24-month contracts NOW at $X/unit. Estimated savings: $2.5M. 
Build 6-month strategic inventory to avoid Q3 shortage."
```

## ✨ Features

- **🔍 Live Web Search** - Agent 1 searches current news, geopolitical databases, and Polymarket prediction markets
- **📊 Interactive Dashboard** - Visual risk matrix, cost scenarios, and demand forecasts
- **💾 Local History** - All analyses saved in browser localStorage
- **🎯 Custom Analysis Angles** - Guide AI perspective with custom prompts (40-word limit enforced)
- **📋 Report Dedication** - Personalize reports for specific stakeholders (Name, Designation, Organization)
- **📄 PDF Export** - Export full intelligence reports with dedication
- **🌍 Stakeholder Perspectives** - Analyze from Canadian, US, North American, or Global company viewpoints
- **⚡ Real-time Probability Scoring** - Every insight tagged as [FACT], [INTERPRETATION], or [ASSUMPTION] with 0-100% probability
- **⏱️ Timeout Protection** - 5-minute timeout prevents infinite API hangs
- **🎨 Professional Branding** - Blend B color scheme (Burgundy #990f3d, Gold #d4af37, Cream #faf8f5)

## 🚀 Quick Start

### Prerequisites
- Anthropic API key ([get one here](https://console.anthropic.com))
- Modern web browser (Chrome, Firefox, Safari, Edge)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/sourceintel.git
   cd sourceintel
   ```

2. **Open in browser**
   - Simply open `index.html` in your web browser
   - No build process or dependencies required!

3. **Enter API key**
   - Click "Enter API Key" on first launch
   - Paste your Anthropic API key
   - Key is stored securely in browser localStorage

4. **Generate your first report**
   - Select a product category (Grocery, Household, Personal Care, or Custom Industry)
   - Choose subcategory, brand, and product
   - Select stakeholder location perspective
   - (Optional) Add Strategic Angle to guide AI analysis
   - (Optional) Add Report Dedication for specific stakeholder
   - Click "Generate Deep Intelligence Report"

## 📦 What's Included

### Product Categories

**Grocery** (14 subcategories, ~200 products)
- Tea & Coffee, Dairy & Eggs, Meat & Seafood, Frozen Foods, Bakery, Canned Goods, Snacks, Cereals, Condiments, Pasta & Rice, Soft Drinks, Bottled Water, Baking Supplies, Organic & Natural

**Household** (8 subcategories, ~100 products)  
- Laundry Care, Cleaning Supplies, Paper Products, Dish Care, Trash & Storage, Air Care, Batteries, Light Bulbs

**Personal Care** (9 subcategories, ~150 products)
- Hair Care, Oral Care, Body Wash & Soap, Deodorant, Skincare, Shaving & Grooming, Feminine Care, Baby Care, Vitamins & Supplements

**Custom Industry** (9 industries, ~250+ components)
- Energy (Nuclear, Solar, Wind, Oil & Gas)
- Manufacturing (Automation, Raw Materials)
- Semiconductors (Fabrication, Materials)
- Pharmaceuticals (API, Excipients)
- Automotive (EV Components, Powertrain)
- Aerospace (Aircraft, Materials)
- Defense (Systems)
- Agriculture (Fertilizers, Crop Protection)
- Construction (Cement, Steel, Aluminum)

## 🛠️ Tech Stack

- **Frontend**: React (JSX in single HTML file)
- **AI Model**: Claude Sonnet 4 (Anthropic API)
- **Search**: Web Search API integration
- **Prediction Markets**: Polymarket API
- **Storage**: Browser localStorage (no backend required)
- **Icons**: Lucide React icon library
- **Styling**: Tailwind-inspired utility classes (inline)

## 📖 Usage Examples

### Basic Analysis
```
1. Select "Grocery" → "Tea & Coffee" → "Nestle" → "Nescafe Gold Instant"
2. Choose "🇨🇦 Canadian Companies" perspective
3. Click "Generate Deep Intelligence Report"
4. Wait ~6 minutes for 3-agent analysis (120s delay between agents)
5. Review report with executive summary, risk assessment, recommendations
```

### Custom Analysis Angle
```
In the "Strategic Angle" field (appears when category selected), add:
"Focus on climate change scenarios and carbon footprint reduction"

Result: All 3 agents frame their analysis through ESG/climate lens
Word limit: 40 words maximum (enforced with real-time counter)
```

### Report Dedication
```
When you type in Strategic Angle, dedication fields appear:
- Name: "John Smith"
- Designation: "VP of Procurement"
- Organization: "Walmart Canada"

Dedication appears on report header and PDF export
```

### Exporting Results
```
- Click "📊 Interactive Dashboard" for visual charts (zero tokens)
- Click "📄 Export as PDF" to download full text report with dedication
- Access past analyses in "History" tab
```

## 🔬 How It Works

### The Three-Agent Architecture

**Agent 1: Geopolitical Intelligence (~2 min)**
- Searches web for current events, supply chain news
- Maps 2nd and 3rd order impacts
- Identifies raw material dependencies and choke points
- Web search enabled with 5-minute timeout protection

**Agent 2: Behavioral Economics (~2 min)**  
- Analyzes consumer/buyer response to shocks
- Forecasts demand shifts and price elasticity
- Considers substitute products and willingness-to-pay
- No web search (relies on Agent 1 context)

**Agent 3: Financial Strategy (~2 min)**
- Calculates cost scenarios (best/likely/worst case)
- Recommends specific procurement actions with ROI
- Provides risk matrix and hedging strategies
- No web search (synthesizes Agent 1 + 2)

### Token Management
- **Agent delays**: 120 seconds between each agent (rate limit safety)
- **Max tokens**: 8,000 per agent
- **Total cost**: ~19,600 tokens per full report (~$0.50 USD at Claude Sonnet 4 pricing)
- **Timeout**: 5-minute timeout per agent prevents infinite hangs

## 🌟 Advanced Features

### Probability Scoring System
Every insight is tagged with:
- `[FACT]` - Verifiable, sourced data (green)
- `[INTERPRETATION]` - Analysis based on facts (blue)  
- `[ASSUMPTION]` - Educated guess or projection (amber)
- **Probability %** - 0-100% likelihood assessment

### Polymarket Integration
Automatically fetches real-money prediction market odds for:
- Geopolitical conflicts
- Economic indicators
- Trade disruptions
- Regulatory changes

### Stakeholder Perspectives
Analysis is framed from YOUR company's viewpoint:
- **Canadian Companies**: CFIA, CER, Health Canada regulations
- **US Companies**: FDA, DOE, EPA, NRC regulations
- **North American**: USMCA trade flows, cross-border supply
- **Global**: Worldwide impacts from North American lens

### Timeout Protection
- 5-minute timeout on all API calls using Promise.race
- Prevents browser hangs from stuck web searches
- Graceful error messages guide users to simplify prompts

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

### Development Guidelines
- Keep the single-file architecture (no build process)
- Maintain Blend B color scheme (#990f3d burgundy, #d4af37 gold, #faf8f5 cream)
- Test with multiple SKUs across all categories
- Ensure mobile responsiveness
- Follow 40-word limit convention for all text inputs

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details

## 👤 Created By

**Piyush H Monga**  
Strategic Procurement Intelligence • AI-Powered Decision Tools

---

## 🙏 Acknowledgments

- Built with [Claude Sonnet 4](https://www.anthropic.com/claude) by Anthropic
- Icons from [Lucide](https://lucide.dev/)
- Prediction market data from [Polymarket](https://polymarket.com)

---

## 📊 File Structure

```
sourceintel/
├── README.md (this file)
├── LICENSE (MIT License)
├── .gitignore (standard ignores)
└── index.html (main app - single file, ~240KB)
```

---

## 🚀 Deployment

### GitHub Pages (Recommended)
```bash
# After pushing to GitHub:
# Settings → Pages → Deploy from main → index.html
# Live at: yourusername.github.io/sourceintel
```

### Local Testing
```bash
# Simply open index.html in browser
open index.html  # macOS
start index.html  # Windows
xdg-open index.html  # Linux
```

---

**⚡ Strategic Intelligence for Sourcing Leaders**
