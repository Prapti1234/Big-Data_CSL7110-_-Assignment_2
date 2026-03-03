# Big-Data_CSL7110-_-Assignment_2

This assignment implements k-grams, MinHashing, and Locality Sensitive Hashing (LSH) on text documents and the MovieLens 100k dataset.

---

## Contents

1. Question 1 – k-Grams and Exact Jaccard
2. Question 2 – MinHashing on Documents
3. Question 3 – LSH on Documents
4. Question 4 – MinHashing on MovieLens Dataset
5. Question 5 – LSH on MovieLens Dataset

---

## Requirements

- Python 3.x
- Google Colab or Jupyter Notebook
- MovieLens 100k dataset (ml-100k)

Libraries used:
- itertools
- numpy
- random
- collections
- time
- zipfile (if extracting dataset)

All libraries used are standard Python libraries.

---

## Question 1 – k-Grams

- Constructed:
  - Character 2-grams
  - Character 3-grams
  - Word 2-grams
- Computed exact Jaccard similarity for all document pairs.
- Reported 18 similarity values.

---

## Question 2 – MinHashing (Documents)

- Built MinHash signatures using 3-grams.
- Used t = 20, 60, 150, 300, 600 hash functions.
- Compared approximate similarity with exact Jaccard similarity.
- Evaluated accuracy vs runtime.

---

## Question 3 – LSH (Documents)

- Used t = 160 hash functions.
- Selected suitable banding parameters (b, r).
- Computed probability using S-curve formula:
  
  f(s) = 1 - (1 - s^b)^r

- Evaluated probability of candidate selection for all document pairs.

---

## Question 4 – MinHashing on MovieLens 100k

Dataset:
- 943 users
- 1682 movies

Steps:
- Built user → set of rated movies.
- Computed exact Jaccard similarity between all user pairs.
- Selected pairs with similarity ≥ 0.5.
- Generated MinHash signatures using:
  - 50 hash functions
  - 100 hash functions
  - 200 hash functions
- Computed False Positives and False Negatives.
- Reported averages over 5 runs.

---

## Question 5 – LSH on MovieLens 100k

- Applied LSH banding to MinHash signatures.
- Experiments performed for:

  - (t=50, r=5, b=10)
  - (t=100, r=5, b=20)
  - (t=200, r=5, b=40)
  - (t=200, r=10, b=20)

- Evaluated performance for thresholds:
  - 0.6
  - 0.8

- Reported average False Positives and False Negatives over 5 runs.

---

## How to Run

1. Open the notebook in Google Colab or Jupyter.
2. Upload:
   - D1.txt, D2.txt, D3.txt, D4.txt
   - ml-100k dataset files (especially u.data)
3. Run cells sequentially from top to bottom.
4. Outputs will display all required results.

---

## Notes

- All hash functions are randomly generated.
- Results may slightly vary across runs due to randomness.
- Multiple runs are averaged where required.
