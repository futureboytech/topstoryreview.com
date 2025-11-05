# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

TopStoryReview.com is an automated news aggregation website that updates hourly with trending stories from around the world. The site is completely automated via GitHub Actions, fetching data from an external API and generating a static Jekyll site hosted on GitHub Pages.

## Commands

### Local Development

Since this is a Jekyll/GitHub Pages project with Jupyter notebooks for data processing:

```bash
# Install Python dependencies for local testing
pip install jupyter nbconvert pandas requests feedparser textblob

# Run the main data fetch and build script locally
jupyter nbconvert --execute run.ipynb --to notebook --inplace

# Preview the Jekyll site locally (requires Ruby/Jekyll)
bundle exec jekyll serve

# Execute the alternative update notebook
jupyter nbconvert --execute update.ipynb --to notebook --inplace
```

### Testing Changes

There is no formal test suite. To verify changes:

1. Execute the Jupyter notebook locally to ensure it runs without errors
2. Check that `index.md` is generated correctly with proper HTML content
3. Verify JSON files contain expected data structure
4. The GitHub Actions workflow will validate changes via PR

## Architecture

### Data Flow Pipeline

1. **External API** → Fetches data from `https://analysis.castromedia.org/analysis/news-topics/`
2. **Jupyter Processing** → `run.ipynb` processes JSON and generates markdown
3. **Jekyll Build** → GitHub Pages automatically builds from `index.md`
4. **Client Enhancement** → JavaScript in `global.js` adds interactivity

### Key Files

- **`run.ipynb`**: Primary data fetching and processing notebook that generates `index.md`
- **`template.md`**: Template with placeholders ({TOP1H}, {TOP24H}, {TOP7D}, {ALL1H}, {ALL24H}, {ALL7D}, {TIME}) for building index
- **`assets/js/global.js`**: Client-side functionality for filtering, time formatting, charts, and tables
- **`.github/workflows/update.yml`**: Automated hourly update workflow

### Data Structure

All JSON files contain arrays of story objects:
```json
{
  "title": "string",
  "link": "url",
  "source": "string (e.g., 'nyt', 'nypost')",
  "pubdate": "YYYY-MM-DD-HH-MM-SS +0000",
  "score": "number"
}
```

### Frontend Stack

- Bootstrap 5.3.3 (dark theme)
- jQuery 3.7.1
- Chart.js 3.9.1 (data visualization)
- DataTables 2.3.1 & TableSorter 2.32.0 (table functionality)
- Font Awesome 6.6.0 (icons)

### Archive System

Historical snapshots are stored in `archive/` as timestamped markdown files (e.g., `2025-11-04-15-00-00.md`). The archive index at `archive/index.md` is auto-generated.

## Development Guidelines

Follow the Vibe Style Guide (`styleguide.txt`):
- One operation per line
- Functions under 20 lines
- Descriptive naming
- 4-space indentation
- 80-100 character line length

## Automated Workflow

The site updates automatically every hour:
1. GitHub Actions triggers at the top of each hour
2. Executes `run.ipynb` to fetch and process data
3. Creates a PR with changes
4. Auto-merges with squash method
5. Jekyll rebuilds the site on GitHub Pages

Manual trigger available via GitHub Actions "workflow_dispatch".