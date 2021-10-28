This wiki shows the processing speed of daachorse and other pattern matching libraries.

# Experimental Setup

We use English and Japanese datasets for our experiments.

For the English dataset, we use *[The Adventures of Sherlock Holmes (by Arthur Conan Doyle)](https://www.gutenberg.org/ebooks/1661)*, available at Project Gutenberg, as the document to search, and the dictionary containing 100k words that is used by *fst* crate for benchmarking as search patterns.

For the Japanese dataset, we use *[I Am a Cat (by Soseki Natsume)](https://www.aozora.gr.jp/cards/000148/card789.html)*, available at Aozora Bunko, as the document to search, and [Unidic](https://ccd.ninjal.ac.jp/unidic/) containing 675k words as search patterns.

The following libraries are used for comparison:

* [aho-corasick](https://github.com/BurntSushi/aho-corasick) (v0.7.18, NFA/DFA)
* daachorse (v0.2.0, this library)

For the overlapping match experiment, we additionally compare the following libraries:

* [fst](https://github.com/BurntSushi/fst) (v0.4.7)
* [yada](https://github.com/takuyaa/yada) (v0.4.0)

## Non-Overlapping Match

We use the `find()` function provided by the library.

## Overlapping Match

For aho-corasick and daachorse, we use the `find_overlapping()` function provided by the library.
For fst and yada, we perform the common-prefix-search from all character positions in the target document as starting points.

# Results

## Non-Overlapping Match

| Library            | English [ms]| Japanese [ms] |
| ------------------ | -----------:| -------------:| 
| aho-corasick (NFA) |      13.423 |        15.705 |
| aho-corasick (DFA) |   **2.664** |         5.776 |
| daachorse          |       4.035 |     **2.352** |

## Overlapping Match

| Library            | English [ms] | Japanese [ms] |
| ------------------ | ------------:| -------------:| 
| aho-corasick (NFA) |       15.194 |        39.694 |
| aho-corasick (DFA) |    **3.115** |        17.641 |
| daachorse          |        4.507 |    **12.197** |
| fst                |       48.788 |        79.893 |
| yada               |        7.239 |        15.719 |
