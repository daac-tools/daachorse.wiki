This wiki shows the experimental results of time and memory for daachorse and other pattern-matching libraries.

# Experimental Setup

## Datasets

We used the following two types of datasets for our experiments:

 - **Word100, 5K, 15K**
   - Patterns: English words used in the *[aho-corasick](https://github.com/BurntSushi/aho-corasick)* crate for benchmarking.
   - Text: *[The Adventures of Sherlock Holmes (by Arthur Conan Doyle)](https://www.gutenberg.org/ebooks/1661)* available at Project Gutenberg.
 - **Word100K**
   - Patterns: 100K English words used in the *[fst](https://github.com/BurntSushi/fst)* crate for benchmarking.
   - Text: *[The Adventures of Sherlock Holmes (by Arthur Conan Doyle)](https://www.gutenberg.org/ebooks/1661)* available at Project Gutenberg.
 - **UniDic**
   - Patterns: 675K Japanese words from [UniDic](https://clrd.ninjal.ac.jp/unidic/en).
   - Text: *[I Am a Cat (by Soseki Natsume)](https://www.aozora.gr.jp/cards/000148/card789.html)* available at Aozora Bunko.

## Implementations

We compared the following Aho-Corasick implementations:

* [aho-corasick](https://github.com/BurntSushi/aho-corasick) (v1.1.4)
  * NFA (`.kind(None)`)
  * DFA (`.kind(Some(AhoCorasickKind::DFA))`)
* daachorse (v1.0.0, this library)
  * bytewise
  * charwise

In addition, we compared the following pattern matching automaton implementations:

* [fst](https://github.com/BurntSushi/fst) (v0.4.7)
* [yada](https://github.com/takuyaa/yada) (v0.5.1)

## Machine

The following is the specification of the used machine:

 - CPU: 12th Gen Intel® Core™ i7-1270P × 16
 - Memory: 32GiB
 - OS: Ubuntu 25.10

# Experimental Result

The benchmark code can be found [here](https://github.com/legalforce-research/stringmatch-bench).

## Overlapping Match

We measured the execution time [ms] of the `find_overlapping()` function provided by each Aho-Corasick implementation. For fst and yada, we performed common prefix searches from all positions in the target text.

| Library                  | Words100 | Words5K  | Words15K | Words100K | UniDic   |
| ------------------------ | --------:| --------:| --------:| ---------:| --------:|
| aho-corasick (NFA)       |     1.25 |     5.65 |     5.94 |      7.90 |    25.39 |
| aho-corasick (DFA)       | **1.18** | **2.34** | **3.09** |      5.45 |    27.03 |
| daachorse (bytewise u64) |     4.30 |     4.39 |     4.32 |      4.94 |    14.95 |
| daachorse (bytewise u32) |     4.28 |     4.36 |     4.34 |      5.05 |    14.82 |
| daachorse (charwise u64) |     4.13 |     3.99 |     3.71 |      3.67 | **7.85** |
| daachorse (charwise u32) |     4.33 |     3.94 |     3.62 |  **3.59** |     7.94 |
| fst                      |    17.61 |    23.78 |    26.31 |     35.97 |    61.21 |
| yada                     |     3.91 |     5.68 |     5.81 |      6.50 |    13.75 |

## Non-Overlapping Shortest Match

We measured the execution time [ms] of the `find_iter()` function provided by each Aho-Corasick implementation.

| Library                  | Words100 | Words5K  | Words15K | Words100K | UniDic   |
| ------------------------ | --------:| --------:| --------:| ---------:| --------:|
| aho-corasick (NFA)       | **0.88** |     5.34 |     5.63 |      6.93 |    11.08 |
| aho-corasick (DFA)       |     0.90 | **1.79** | **2.45** |      4.33 |    11.43 |
| daachorse (bytewise u64) |     4.48 |     4.54 |     4.51 |      4.54 | **1.12** |
| daachorse (bytewise u32) |     4.43 |     5.16 |     4.52 |      4.49 |     1.46 |
| daachorse (charwise u64) |     4.10 |     4.09 |     3.67 |  **3.46** |     1.44 |
| daachorse (charwise u32) |     4.18 |     4.29 |     3.73 |  **3.50** |     1.43 |

## Non-Overlapping Leftmost-Longest Match

We measured the execution time [ms] of the `leftmost_find_iter()` function (resp. `find_iter()`) with the `MatchKind::LeftmostLongest` specification provided by daachorse (resp. aho-corasick).

| Library                  | Words100 | Words5K  | Words15K | Words100K | UniDic   |
| ------------------------ | --------:| --------:| --------:| ---------:| --------:|
| aho-corasick (NFA)       | **0.88** |     5.34 |     5.63 |      6.93 |    11.08 |
| aho-corasick (DFA)       |     0.90 | **1.79** | **2.45** |      4.33 |    11.43 |
| daachorse (bytewise u64) |     4.48 |     4.54 |     4.51 |      4.54 | **1.12** |
| daachorse (bytewise u32) |     4.43 |     5.16 |     4.52 |      4.49 |     1.46 |
| daachorse (charwise u64) |     4.10 |     4.09 |     3.67 |  **3.46** |     1.44 |
| daachorse (charwise u32) |     4.18 |     4.29 |     3.73 |  **3.50** |     1.43 |

## Non-Overlapping Leftmost-First Match

We measured the execution time [ms] of the `leftmost_find_iter()` function (resp. `find_iter()`) with the `MatchKind:: LeftmostFirst` specification provided by daachorse (resp. aho-corasick).

| Library                  | Words100 | Words5K  | Words15K | Words100K | UniDic   |
| ------------------------ | --------:| --------:| --------:| ---------:| --------:|
| aho-corasick (NFA)       |     4.05 |     6.29 |     7.11 |     10.17 |    10.32 |
| aho-corasick (DFA)       | **0.55** | **1.04** | **1.30** |      2.33 |     3.45 |
| daachorse (bytewise u64) |     3.15 |     3.25 |     3.18 |      3.34 | **1.53** |
| daachorse (bytewise u32) |     3.15 |     3.25 |     3.19 |      3.34 | **1.53** |
| daachorse (charwise u64) |     2.79 |     2.68 |     2.40 |      2.24 |     1.57 |
| daachorse (charwise u32) |     2.73 |     2.65 |     2.35 |  **2.20** |     1.58 |

## Memory usage

We measured the memory usage [MiB] reported by `heap_bytes()` provided by the Aho-Corasick implementations. For fst and yada, we measured the data buffer size obtained by their constructors.

| Library                  |   Word100 |    Word5K | Word15K | Word100K |  UniDic |
| ------------------------ | ---------:| ---------:| -------:| --------:| -------:|
| aho-corasick (NFA)       |     0.071 |     0.667 |     1.5 |     12.8 |    63.5 |
| aho-corasick (DFA)       |     0.276 |    17.268 |    44.0 |    763.4 |  2664.2 |
| daachorse (bytewise u64) |     0.013 |     0.445 |     1.1 |      9.0 |    30.7 |
| daachorse (bytewise u32) |     0.013 |     0.426 |     1.0 |      8.6 |    28.2 |
| daachorse (charwise u64) |     0.016 |     0.568 |     1.4 |     11.6 |    27.8 |
| daachorse (charwise u32) |     0.016 |     0.549 |     1.3 |     11.2 |    25.3 |
| fst                      | **0.001** | **0.109** | **0.1** |  **1.0** | **2.8** |
| yada                     |     0.005 |     0.346 |     0.3 |      2.9 |     9.4 |