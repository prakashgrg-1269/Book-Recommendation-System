# Hybrid Book Recommendation System

A book recommendation system that takes one book a reader already likes and suggests ten similar books. It uses K-Nearest Neighbours (KNN) with cosine similarity on two kinds of data: the tags that describe each book and the ratings given by other readers.

> **Status:** Research and design are complete. The application has not been built yet.

## How it works

1. **Prepare the data (runs once).** Clean the tag scores, subtract each reader's average from their ratings, and save the 50 nearest books for every book.
2. **Take a book from the reader.** If it is not in the dataset, ask for another one.
3. **Find similar books.** Look up the nearest books by tags and by ratings.
4. **Combine the scores.**

   ```
   final score = α × tag score + (1 - α) × rating score
   ```

   The starting value is α = 0.5, so both sides count equally.
5. **Show the top ten books**, with the tags they share with the chosen book.

A book with no usable ratings can still get suggestions from its tags alone.

## Dataset

The project uses the [Book Genome dataset](https://grouplens.org/datasets/book-genome/) from GroupLens.

| Item | Amount |
|---|---|
| Books | 9,374 |
| Tags | 727 |
| Star ratings (1 to 5) | 5,152,656 |

The dataset is not included in this repository because of its size (1.4 GB zip). Download it from the link above. It is licensed for non-commercial use only (CC BY-NC 3.0).

Files used:

| File | Purpose |
|---|---|
| `raw/metadata.json` | Book titles and authors |
| `raw/ratings.json` | Star ratings |
| `scores/tagdl.csv` | Tag scores for each book |

## Planned tools

- Python
- pandas
- scikit-learn
- Streamlit

## Testing plan

The system will be tested with Precision@10 and compared with:

- a list of popular books
- tags only
- ratings only

Different values of K and α will also be tried.

## Roadmap

- [x] Review existing research
- [x] Design the solution (pseudocode, flowchart and state transition diagram)
- [ ] Clean the dataset
- [ ] Build the recommender
- [ ] Build the user interface
- [ ] Test and compare the results

## Reference

Kotkov, D., Medlar, A., Maslov, A., Satyal, U. R., Neovius, M. and Glowacka, D. (2022) "The Tag Genome Dataset for Books", *Proceedings of the 2022 ACM SIGIR Conference on Human Information Interaction and Retrieval*, pp. 353-357. https://doi.org/10.1145/3498366.3505833

## Author

Prakash Gurung, BIT student at Informatics College Pokhara

This project is coursework for the Artificial Intelligence module (CU6051NP).
