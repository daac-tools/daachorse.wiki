This wiki shows the experimental results of time and memory for daachorse and other pattern matching libraries.

# Experimental Setup

## Datasets

We used the following two types of datasets for our experiments:

 - **Word100K**
   - Pattern: 100K English word used in *[fst](https://github.com/BurntSushi/fst)* crate for benchmarking.
   - Text: *[The Adventures of Sherlock Holmes (by Arthur Conan Doyle)](https://www.gutenberg.org/ebooks/1661)* available at Project Gutenberg.
 - **Unidic**
   - Pattern: 675K Japanese words from [Unidic](https://ccd.ninjal.ac.jp/unidic/).
   - Text: *[I Am a Cat (by Soseki Natsume)](https://www.aozora.gr.jp/cards/000148/card789.html)* available at Aozora Bunko.

## Implementations

We compared the following Aho-Corasick implementations:

* [aho-corasick](https://github.com/BurntSushi/aho-corasick) (v0.7.18)
  * NFA
  * DFA
* daachorse (v0.4.0, this library)
  * bytewise
  * charwise

In addition, we compared the following pattern matching automaton implementations:

* [fst](https://github.com/BurntSushi/fst) (v0.4.7)
* [yada](https://github.com/takuyaa/yada) (v0.5.0)

## Machine

The following is the specification of the used machine:

 - CPU: Intel(R) Core(TM) i7-8086K CPU @ 4.00GHz
 - Memory: 64GiB
 - OS: CentOS Linux release 7.5.1804 (Core)

# Experimental Result

The benchmark code can be found [here](https://github.com/legalforce-research/daachorse/tree/main/bench).

## Overlapping Match

We measured the elapsed time to perform `find_overlapping()` provided by the Aho-Corasick implementations. For fst and yada, we performed common prefix searches from all positions in the target text.

| Library              | Word100K [ms] | Unidic [ms] |
|----------------------|--------------:|------------:|
| aho-corasick (NFA)   |          14.0 |        35.0 |
| aho-corasick (DFA)   |       **3.6** |        23.1 |
| daachorse (bytewise) |           4.1 |        11.7 |
| daachorse (charwise) |           4.7 |     **6.9** |
| fst                  |          35.2 |        56.5 |
| yada                 |           5.9 |        12.6 |

## Non-Overlapping Shortest Match

We measured the elapsed time to perform `find_iter()` provided by the Aho-Corasick implementations.

| Library              | Word100K [ms] | Unidic [ms] |
|----------------------|--------------:|------------:|
| aho-corasick (NFA)   |          12.4 |        12.1 |
| aho-corasick (DFA)   |       **3.1** |         5.3 |
| daachorse (bytewise) |           3.8 |         2.0 |
| daachorse (charwise) |           4.2 |     **1.5** |

## Non-Overlapping Longest Match

We measured the elapsed time to perform `leftmost_find_iter()` (resp. `find_iter()`) with the `MatchKind::LeftmostLongest` specification provided by daachorse (resp. aho-corasick).

| Library              | Word100K [ms] | Unidic [ms] |
|----------------------|--------------:|------------:|
| aho-corasick (NFA)   |          14.2 |        29.3 |
| aho-corasick (DFA)   |       **3.8** |        17.3 |
| daachorse (bytewise) |           4.5 |         8.5 |
| daachorse (charwise) |           4.8 |     **4.9** |

## Non-Overlapping Leftmost-First Match

We measured the elapsed time to perform `leftmost_find_iter()` (resp. `find_iter()`) with the `MatchKind:: LeftmostFirst` specification provided by daachorse (resp. aho-corasick).

| Library              | Word100K [ms] | Unidic [ms] |
|----------------------|--------------:|------------:|
| aho-corasick (NFA)   |          13.1 |        12.7 |
| aho-corasick (DFA)   |       **3.6** |         6.1 |
| daachorse (bytewise) |           4.1 |         2.9 |
| daachorse (charwise) |           4.6 |     **2.2** |

## Memory usage

We measured the memory usage reported by `heap_bytes()` provided by the Aho-Corasick implementations. For fst and yada, we measured the data buffer size obtained by their constructors.

| Library              | Word100K [MiB] | Unidic [MiB] |
|----------------------|---------------:|-------------:|
| aho-corasick (NFA)   |           12.8 |         63.5 |
| aho-corasick (DFA)   |          763.8 |      2,664.2 |
| daachorse (bytewise) |            8.3 |         34.7 |
| daachorse (charwise) |           10.7 |         28.8 |
| fst                  |        **1.0** |      **2.8** |
| yada                 |            2.9 |          9.4 |
