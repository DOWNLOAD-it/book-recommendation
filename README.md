# Book recommendation

A Jupyter notebook that recommends books from reader ratings, using two kinds of collaborative filtering:

- **For a reader:** a matrix factorisation (`TruncatedSVD`, 50 components) of the user and book ratings.
- **For a book:** cosine similarity between books, to find titles rated in a similar way.

## Data

The notebook reads `Books.csv`, `Ratings.csv` and `Users.csv` from a `ds/` folder. They are not in this repository. The columns match the Book-Crossing dataset.

Ratings of 0 are dropped, then only readers with more than 50 ratings and books with at least 10 are kept. That leaves 53,293 ratings from 1,149 readers on 5,692 books, split 80/20 into training and test sets.

## Run it

```bash
pip install pandas numpy scikit-learn matplotlib pillow requests jupyter
jupyter notebook book-recommender.ipynb
```

## Limitation

The error scores (RMSE and MAE) are computed on a matrix where missing ratings count as 0, so they say little about how good the recommendations are.
