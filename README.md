# C2LSH-Code for the following paper

Junhao Gan, Jianlin Feng, Qiong Fang, and Wilfred Ng. Locality-Sensitive Hashing Scheme Based on Dynamic Collision Counting. In: Proceedings of the ACM SIGMOD International Conference on Management of Data (acceptance rate: 48/289, 16.61%), SIGMOD 2012, pp. 541-552., Scottsdale, USA, May 20-24, 2012. Download: DataProcessor Source Code; C2LSH Source Code.

## Changes in this fork

- `source/` holds the files of `C2LSH_Source_Code.tar.gz`, which stays as the original distribution.
- The error probability delta can be set (`-delta`, default 0.01 as before). It was fixed in `Initialize()`.
- The approximation ratio `-c` accepts any integer of at least 2 (default 3 as before), not only 2 and 3.

Build with `g++ -std=gnu++98 -O3 -o c2lsh source/*.cpp`.
