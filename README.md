# YouTube Trending Videos Analysis

Attributed archive for studying a historical set of US trending-video entries.

## How it works

1. Load and explore the historical video metadata.
2. Visualize title length, views, and numeric correlations.
3. Count frequent title words and render exploratory plots rather than predicting future popularity.

## Run locally

**Stack:** Python, Jupyter Notebook, numpy, pandas, matplotlib, seaborn, wordcloud.

1. Open a local copy of the repository in a terminal.
2. Put an authorized `USvideos.csv` beside the notebook. Keep the data and generated results separate from the code archive.
3. Install the dependencies and start Jupyter:

   ```bash
   python -m pip install notebook numpy pandas matplotlib seaborn wordcloud
   jupyter notebook youtube-trending-videos-analysis.ipynb
   ```

4. Select the notebook you want to run, review any platform-specific paths or setup cells, then execute it from the top. Previously saved outputs are not required.

## Repository layout

- [`LICENSE`](LICENSE): License and its terms.
- [`youtube-trending-videos-analysis.ipynb`](youtube-trending-videos-analysis.ipynb): Project notebook.

## Scope

No videos, metadata rows, or saved figures are included. Any results apply to the historical sample, not all YouTube uploads.

## Source and license

Archived, code-only adaptation for exploring title lengths, views, correlations, and title word frequencies in a historical US trending-video dataset. This is a learning notebook, not an original analysis claim.

- [Abdeltawab Ali's Kaggle notebook](https://www.kaggle.com/code/abdeltawabali/youtube-trending-videos-analysis-with-python), archived here as an adaptation.
- The notebook substantially reproduces [YouTube Trending Videos Analysis by Ammar Alyousfi](https://www.kaggle.com/code/ammar111/youtube-trending-videos-analysis), published under Apache-2.0. This version expects a local `USvideos.csv` and contains a subset of the original analyses. See [LICENSE](LICENSE).

No datasets, video metadata, or saved plots and outputs are included. Obtain any input data independently under its source terms, then place `USvideos.csv` alongside the notebook. The Python cells were preserved from the Kaggle version and were not run.
