This wiki shows the processing speed of daachorse and other pattern matching libraries.

# Experimental Setup

We use English and Japanese datasets for our experiments.

For the English dataset, we use *[The Adventures of Sherlock Holmes (by Arthur Conan Doyle)](https://www.gutenberg.org/ebooks/1661)*, available at Project Gutenberg, as the document to search, and the dictionary containing 100k words that is used by *fst* crate for benchmarking as search patterns.

For the Japanese dataset, we use *[I Am a Cat (by Soseki Natsume)](https://www.aozora.gr.jp/cards/000148/card789.html)*, available at Aozora Bunko, as the document to search, and [Unidic](https://ccd.ninjal.ac.jp/unidic/) containing 675k words as search patterns.

The following libraries are used for comparison:

* [aho-corasick](https://github.com/BurntSushi/aho-corasick) (v0.7.18, NFA/DFA)
* daachorse (v0.2.1, this library)

For the overlapping match experiment, we additionally compare the following libraries:

* [fst](https://github.com/BurntSushi/fst) (v0.4.7)
* [yada](https://github.com/takuyaa/yada) (v0.5.0)

## Non-Overlapping Match

We use the `find()` function provided by the library.

## Overlapping Match

For aho-corasick and daachorse, we use the `find_overlapping()` function provided by the library.
For fst and yada, we perform the common-prefix-search from all character positions in the target document as starting points.

# Results

## Non-Overlapping Match

| Library            | English [ms]| Japanese [ms] |
| ------------------ | -----------:| -------------:| 
| aho-corasick (NFA) |      13.526 |        15.985 |
| aho-corasick (DFA) |   **2.675** |         5.800 |
| daachorse          |       4.011 |     **2.370** |

## Overlapping Match

| Library            | English [ms] | Japanese [ms] |
| ------------------ | ------------:| -------------:| 
| aho-corasick (NFA) |       15.588 |        48.662 |
| aho-corasick (DFA) |    **3.127** |        18.357 |
| daachorse          |        4.531 |    **13.800** |
| fst                |       51.249 |        81.737 |
| yada               |        7.244 |        17.002 |
