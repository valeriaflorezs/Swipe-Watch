# Swipe & Watch: Movie Recommender with k-NN and Graphs

**English** · [Español](README.es.md)

Streamlit web app that recommends movies by combining a Tinder-style **swipe** interface, a **weighted bipartite graph** of user–genre affinity and the **k-Nearest Neighbors** algorithm. Built for the Discrete Mathematics course, with a focus on graph theory applied to explainable recommendations.

**Live demo:** <https://swipe-and-watch.streamlit.app/> · [Project poster](Swipe&Watch_poster.pdf)

## How it works

**Phase 1: affinity modeling with graphs**

1. The user likes or dislikes popular movies from the TMDB API.
2. A bipartite graph links the user node to genre nodes.
3. Each like adds 1 to the weight of the edge between the user and every genre of that movie.
4. The result is an affinity matrix and a graph where thicker edges mean stronger preferences.

**Phase 2: recommendations with k-NN**

1. Training set: the liked movies, as binary genre vectors.
2. Test set: candidate movies the user has not seen.
3. Euclidean distance between each candidate and each liked movie: √Σ(Aᵢ − Bᵢ)².
4. The *K* = 5 nearest liked movies are found; candidates close to the user's likes are recommended.

## Tech stack

| Component | Technology |
|---|---|
| Web app | Python, Streamlit |
| Recommendation | k-Nearest Neighbors with Euclidean distance |
| Data modeling | Weighted bipartite graph (affinity matrix) |
| Data source | The Movie Database (TMDB) API |
| Visualization and data | NetworkX, Matplotlib, pandas, NumPy, Pillow |

## Getting started

```bash
pip install -r requirements.txt
streamlit run app.py   # http://localhost:8501
```

To deploy, connect the repository to Streamlit Community Cloud; it installs `requirements.txt` and runs `app.py`.

## Related project

[Graph NetworkX Affinity Model](https://github.com/valeriaflorezs/Graph-NetworkX-Affinity-Model): the first, desktop version of the affinity graph.

## Author

**Valeria Florez Sarmiento** · [GitHub](https://github.com/valeriaflorezs)
