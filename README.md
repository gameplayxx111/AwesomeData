# 🚀 Awesome Public Datasets — Documentation & Project Portal

A modern, production-ready web portal for discovering and exploring the [awesome-public-datasets](https://github.com/awesomedata/awesome-public-datasets) repository — one of GitHub's most-starred data collections with **74,000+ stars**.

---

## ✨ Features

- **Hero Section** — Clear one-sentence value proposition with animated category pills
- **Stats Banner** — Animated counters (700+ datasets, 40+ categories, 74K stars)
- **Feature Grid** — 8-card grid showcasing quality badges, search, global sourcing, auto-updates
- **Live Dataset Explorer** — Search, filter by category, filter by status (Active/Fix Me), grouped by topic
- **Quick Start Guide** — 4-step walkthrough + code snippets in Python, R, cURL, and JavaScript with copy-to-clipboard
- **Category Grid** — Browse all 12 topic categories with dataset counts and status indicators
- **Dark Mode Optimized** — Built natively dark with Tailwind CSS
- **Fully Responsive** — Mobile-first layout, works on all screen sizes

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **React 19 + TypeScript** | Component architecture, type safety |
| **Vite** | Ultra-fast bundler & dev server |
| **Tailwind CSS v4** | Utility-first styling, dark theme |
| **Framer Motion** | Page animations, hover effects, scroll-triggered reveals |
| **Lucide React** | Consistent icon system |

---

## 📁 Project Structure

```
awesome-datasets-portal/
├── public/
├── src/
│   ├── components/
│   │   ├── Navbar.tsx          # Sticky nav with mobile menu
│   │   ├── Hero.tsx            # Landing hero with animated badges
│   │   ├── StatsBanner.tsx     # Animated count-up statistics
│   │   ├── Features.tsx        # 8-card feature grid
│   │   ├── DatasetExplorer.tsx # Interactive search & filter explorer
│   │   ├── QuickStart.tsx      # Code snippets with copy-to-clipboard
│   │   ├── CategoryGrid.tsx    # Topic-based category browser
│   │   └── Footer.tsx          # Links and attribution
│   ├── data/
│   │   └── datasets.ts         # All dataset data & quick-start snippets
│   ├── App.tsx                 # Root component
│   ├── main.tsx                # React entry point
│   └── index.css               # Global styles
├── index.html                  # HTML template with ad scripts
├── netlify.toml                # Netlify deployment config
├── vite.config.ts
├── tailwind.config.ts
└── package.json
```

---

## 🚀 Deploy to Netlify in Under 5 Minutes

### Option 1: Deploy via Netlify UI (Recommended)

1. **Fork or clone this repository** to your GitHub account.

2. **Go to [app.netlify.com](https://app.netlify.com)** and click **"Add new site" → "Import an existing project"**.

3. **Connect your GitHub** account and select this repository.

4. **Configure build settings:**
   ```
   Build command:  npm run build
   Publish directory: dist
   Node version:   18 (or higher)
   ```

5. **Click "Deploy site"** — Netlify will build and publish automatically.

6. Your site is live! 🎉 You'll get a URL like `https://your-site.netlify.app`.

---

### Option 2: Deploy via Netlify CLI

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login to Netlify
netlify login

# Clone and install dependencies
git clone <your-repo-url>
cd awesome-datasets-portal
npm install

# Build the project
npm run build

# Deploy to Netlify
netlify deploy --prod --dir=dist
```

---

### Option 3: One-Click Deploy

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/awesomedata/awesome-public-datasets)

---

## 💻 Local Development

```bash
# Clone the repository
git clone <your-repo-url>
cd awesome-datasets-portal

# Install dependencies
npm install

# Start development server
npm run dev

# Open in browser
open http://localhost:5173
```

---

## 🔧 Configuration

### Environment Variables
No environment variables are required. All data is baked in statically.

### Netlify Configuration (`netlify.toml`)
The included `netlify.toml` handles:
- Build command and publish directory
- SPA routing redirects (all routes → `index.html`)
- Security headers (X-Frame-Options, CSP, etc.)
- Asset caching (1-year cache for JS/CSS/images)

---

## 📊 Data Architecture

All dataset data lives in `src/data/datasets.ts` as typed TypeScript objects:

```typescript
export interface Dataset {
  name: string;
  description: string;
  url: string;
  status: 'ok' | 'fixme';  // Mirrors apd-core validation
}

export interface Category {
  id: string;
  name: string;
  emoji: string;
  color: string;
  datasets: Dataset[];
}
```

To add new datasets, simply extend the `categories` array in `src/data/datasets.ts`.

---

## 🤝 Contributing

1. **Add datasets** → Edit `src/data/datasets.ts`
2. **Fix links** → Update the `url` field and set `status: 'ok'`
3. **New categories** → Add a new object to the `categories` array
4. **UI improvements** → Edit the component files in `src/components/`

For adding datasets to the original repository, contribute to [apd-core](https://github.com/awesomedata/apd-core).

---

## 📄 License

MIT License — See [LICENSE](https://github.com/awesomedata/awesome-public-datasets/blob/master/LICENSE) for details.

Data belongs to the respective dataset authors and providers.

---

## 🙏 Credits

- Original dataset curation: [awesomedata](https://github.com/awesomedata) organization
- Incubated at [OMNILab](http://omnilab.sjtu.edu.cn/), Shanghai Jiao Tong University
- Part of the [BaiYuLan Open AI community](https://github.com/Bai-Yu-Lan)
- Inspired by [sindresorhus/awesome](https://github.com/sindresorhus/awesome)
