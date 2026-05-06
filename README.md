# US 2024 Election — Social Media Analysis

**RMIT University · COSC2671 Social Media and Network Analytics · Group 23**

Analysis of social media discourse around the 2024 US presidential election (Trump vs. Kamala Harris) across Reddit and YouTube, covering sentiment analysis, topic modeling, and community network detection.

---

## Structure

```
├── Reddit Analysis/       # Reddit data, notebooks, and outputs
├── YouTube Analysis/      # YouTube data, notebooks, and outputs
├── Report/                # Group report, team task brief, individual reflection
├── .gitignore
└── README.md
```

---

## Reddit Analysis

Data collected from Reddit using the PRAW API.

- **Notebooks:** `trump_analysis.ipynb`, `kamala_analysis.ipynb`
- **Data:** `trump_reddit_data.json`, `kamala_reddit_data.json`
- **Techniques:**
  - Community detection (Louvain) on user interaction graphs
  - Sentiment analysis — overall, per community, and over time
  - Topic modeling (LDA, 5 topics per candidate)
  - Centrality measures (betweenness, eigenvector)
  - Ego network visualization for key users
  - Word clouds per detected community

---

## YouTube Analysis

Data collected via the YouTube Data API.

- **Notebooks:** `YouTubeDataExtractor.ipynb` (data collection), `youTubeDataAnalysis.ipynb` (analysis)
- **Data:** `youTubetrumpkamala.json`, `cleanedYouTubeDataTrumpKamala.json`
- **Techniques:**
  - VADER sentiment scoring
  - Term frequency analysis
  - Topic modeling
  - Word cloud generation
  - Comment interaction graph with community detection

---

## Running the Notebooks

1. Open any `.ipynb` file in Jupyter
2. Click **Run All Cells**

All required files are in the same directory as each notebook — no additional setup needed. Each cell can also be run independently.

**Dependencies:** `praw`, `nltk`, `vaderSentiment`, `networkx`, `matplotlib`, `wordcloud`, `sklearn`, `pandas`

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.11 | Core language |
| PRAW | Reddit API client |
| YouTube Data API | YouTube data extraction |
| VADER | Sentiment analysis |
| NetworkX | Graph construction and analysis |
| Louvain / python-louvain | Community detection |
| scikit-learn (LDA) | Topic modeling |
| wordcloud | Word cloud generation |
| matplotlib / seaborn | Visualization |

---

## Notes

- Reddit API credentials are hardcoded in `Reddit Analysis/redditClient.py` — replace with your own before running.
- Network graph exports (`.graphml`) are compatible with [Gephi](https://gephi.org/) for further visualization.
