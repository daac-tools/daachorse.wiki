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
 - **cl100k_base, o200k_base**
   - Patterns: Token sets of [tiktoken](https://github.com/openai/tiktoken) used in some of OpenAI's generative AI models.
   - Text: *[I Am a Cat (by Soseki Natsume)](https://www.aozora.gr.jp/cards/000148/card789.html)* available at Aozora Bunko.
 - **UniDic**
   - Patterns: 675K Japanese words from [UniDic](https://clrd.ninjal.ac.jp/unidic/en).
   - Text: *[I Am a Cat (by Soseki Natsume)](https://www.aozora.gr.jp/cards/000148/card789.html)* available at Aozora Bunko.

## Implementations

We compared the following Aho-Corasick implementations:

* [aho-corasick](https://github.com/BurntSushi/aho-corasick) (v1.1.4)
  * NFA (`.kind(None)`)
  * DFA (`.kind(Some(AhoCorasickKind::DFA))`)
* daachorse (v2.0.0, this library)
  * bytewise
  * charwise

In addition, we compared the following pattern matching implementations:

* [crawdad](https://github.com/daac-tools/crawdad)(v0.4.0)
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

| Library                  | Words100 | Words5K  | Words15K | Words100K | cl100k_base | o200k_base | UniDic   |
| ------------------------ | --------:| --------:| --------:| ---------:| --------:| --------:| --------:|
| aho-corasick (NFA) | **0.95** | 4.73 | 5.04 | 6.19 | 14.87 | 16.93 | 20.55 |
| aho-corasick (DFA) | 0.95 | **1.90** | **2.44** | 4.58 | 10.20 | 11.58 | 23.46 |
| daachorse (bytewise, u32) | 4.07 | 4.06 | 3.97 | 4.33 | 6.30 | 6.35 | 11.11 |
| daachorse (bytewise, u64) | 4.32 | 4.12 | 3.98 | 4.14 | **6.20** | **6.29** | 11.45 |
| daachorse (charwise, u32) | 3.46 | 3.31 | 3.02 | **2.81** | N/A | N/A | 6.44 |
| daachorse (charwise, u64) | 3.38 | 3.39 | 2.97 | 2.82 | N/A | N/A | 6.34 |
| crawdad (trie) | 4.12 | 5.19 | 5.11 | 5.23 | N/A | N/A | **6.17** |
| crawdad (mptrie) | 5.35 | 5.99 | 6.00 | 5.90 | N/A | N/A | 7.39 |
| yada | 3.22 | 4.79 | 4.91 | 5.44 | N/A | N/A | 11.52 |
| fst | 21.95 | 28.80 | 32.23 | 42.10 | 58.17 | 69.30 | 71.61 |

* Since cl100k_base and o200k_base contain non-Unicode, some libraries do not support them. Additionally, while yada supports byte sequence patterns, it has been omitted due to an error.

## Non-Overlapping Shortest Match

We measured the execution time [ms] of the `find_iter()` function provided by each Aho-Corasick implementation.

| Library                  | Words100 | Words5K  | Words15K | Words100K | cl100k_base | o200k_base | UniDic   |
| ------------------------ | --------:| --------:| --------:| ---------:| --------:| --------:| --------:|
| aho-corasick (NFA) | **0.69** | 4.47 | 4.78 | 5.66 | 17.25 | 16.84 | 9.01 |
| aho-corasick (DFA) | 0.70 | **1.45** | **1.95** | 3.58 | 18.80 | 18.86 | 9.37 |
| daachorse (bytewise, u32) | 3.29 | 3.65 | 3.58 | 3.56 | 1.31 | 1.33 | 1.27 |
| daachorse (bytewise, u64) | 3.40 | 4.05 | 4.02 | 3.77 | **1.29** | **1.30** | 1.25 |
| daachorse (charwise, u32) | 3.38 | 3.26 | 2.98 | **2.69** | N/A | N/A | 1.19 |
| daachorse (charwise, u64) | 3.41 | 3.38 | 2.95 | 2.73 | N/A | N/A | **1.18** |

## Non-Overlapping Leftmost-Longest Match

We measured the execution time [ms] of the `leftmost_find_iter()` function (resp. `find_iter()`) with the `MatchKind::LeftmostLongest` specification provided by daachorse (resp. aho-corasick).

| Library                  | Words100 | Words5K  | Words15K | Words100K | cl100k_base | o200k_base | UniDic   |
| ------------------------ | --------:| --------:| --------:| ---------:| --------:| --------:| --------:|
| aho-corasick (NFA) | 0.73 | 4.29 | 4.59 | 5.85 | 10.72 | 11.16 | 15.55 |
| aho-corasick (DFA) | **0.71** | **1.46** | **1.96** | 4.17 | 10.49 | 10.86 | 21.41 |
| daachorse (bytewise, u32) | 3.80 | 3.68 | 3.74 | 4.23 | 5.68 | 6.04 | 9.05 |
| daachorse (bytewise, u64) | 3.67 | 3.88 | 3.75 | 4.18 | **5.67** | **6.00** | 9.03 |
| daachorse (charwise, u32) | 3.32 | 3.27 | 2.93 | 2.99 | N/A | N/A | **5.35** |
| daachorse (charwise, u64) | 3.36 | 3.29 | 3.03 | **2.94** | N/A | N/A | 5.37 |

## Non-Overlapping Leftmost-First Match

We measured the execution time [ms] of the `leftmost_find_iter()` function (resp. `find_iter()`) with the `MatchKind:: LeftmostFirst` specification provided by daachorse (resp. aho-corasick).

| Library                  | Words100 | Words5K  | Words15K | Words100K | cl100k_base | o200k_base | UniDic   |
| ------------------------ | --------:| --------:| --------:| ---------:| --------:| --------:| --------:|
| aho-corasick (NFA) | **0.74** | 4.41 | 4.99 | 5.61 | 17.54 | 17.25 | 7.85 |
| aho-corasick (DFA) | 0.74 | **1.53** | **1.96** | 3.77 | 18.24 | 17.75 | 8.45 |
| daachorse (bytewise, u32) | 3.71 | 4.00 | 3.80 | 3.95 | 4.01 | **3.97** | 3.09 |
| daachorse (bytewise, u64) | 3.65 | 3.78 | 3.90 | 4.10 | **3.99** | 4.13 | 2.98 |
| daachorse (charwise, u32) | 3.35 | 3.24 | 2.97 | **2.80** | N/A | N/A | 2.75 |
| daachorse (charwise, u64) | 3.29 | 3.26 | 2.99 | 2.83 | N/A | N/A | **2.72** |

## Memory usage

We measured the memory usage [MiB] reported by `heap_bytes()` provided by the Aho-Corasick implementations. For fst and yada, we measured the data buffer size obtained by their constructors.

| Library                  | Words100 | Words5K  | Words15K | Words100K | cl100k_base | o200k_base | UniDic   |
| ------------------------ | --------:| --------:| --------:| ---------:| --------:| --------:| --------:|
| aho-corasick (NFA)       |     0.228 |     0.507 |     1.1 |      9.7 | 6.8 | 13.1 | 38.5 |
| aho-corasick (DFA)       |     0.228 |    15.871 |    37.3 |    637.5 | 203.5 | 396.0 | 1775.3 |
| daachorse (bytewise u64) |     0.013 |     0.445 |     1.1 |      9.0 | 6.2 | 12.2 | 30.7 |
| daachorse (bytewise u32) |     0.013 |     0.426 |     1.0 |      8.6 | 5.8 | 11.4 | 28.2 |
| daachorse (charwise u64) |     0.016 |     0.568 |     1.4 |     11.6 | N/A | N/A | 27.8 |
| daachorse (charwise u32) |     0.016 |     0.549 |     1.3 |     11.2 | N/A | N/A | 25.3 |
| fst                      | **0.001** | **0.109** | **0.1** |  **1.0** | **0.7** | **1.4** |**2.8** |
| yada                     |     0.005 |     0.346 |     0.3 |      2.9 | N/A | N/A |  9.4 |

# Summary

These experimental results show that daachorse operates more efficiently than other libraries in situations with a very large number of search patterns.
This characteristic is particularly effective for applications such as string tokenization using word or feature dictionaries.
Although experimental results may vary depending on the execution environment, this characteristic is supported by verification from multiple users.