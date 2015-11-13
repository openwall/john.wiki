Here's how to do OpenMP or CPU fallback, with Jumbo & autoconf.

##OpenMP fallback
Here's how to do just OpenMP fallback (native)
```
./configure --disable-openmp && make -s clean && make -sj12 && mv ../run/john ../run/john-non-omp &&
./configure CPPFLAGS='-DJOHN_SYSTEMWIDE_EXEC="\".\"" -DOMP_FALLBACK -DOMP_FALLBACK_BINARY="\"john-non-omp\""' &&
make -s clean && make -sj12 && echo All Done
```
Then, you always run ../run/john but it will silently switch to john-non-omp when applicable, for better performance.

##CPU fallback
Here's how to build a CPU-fallback chain (with OpenMP fallback too) without JOHN_SYSTEMWIDE. For eg. heterogenous MPI clusters, this is required so you can just run "john" on all nodes regardless of what SIMD feature set it's got.
```sh
./configure --disable-native-tests --disable-openmp &&
make -s clean && make -sj12 &&
mv ../run/john ../run/john-sse2-non-omp &&
./configure --disable-native-tests CPPFLAGS='-DJOHN_SYSTEMWIDE_EXEC="\".\"" -DOMP_FALLBACK -DOMP_FALLBACK_BINARY="\"john-sse2-non-omp\""' &&
make -s clean && make -sj12 &&
mv ../run/john ../run/john-sse2 &&
./configure --disable-native-tests CPPFLAGS=-mavx --disable-openmp &&
make -s clean && make -sj12 &&
mv ../run/john ../run/john-avx-non-omp &&
./configure --disable-native-tests CPPFLAGS='-mavx -DJOHN_SYSTEMWIDE_EXEC="\".\"" -DOMP_FALLBACK -DOMP_FALLBACK_BINARY="\"john-avx-non-omp\"" -DCPU_FALLBACK -DCPU_FALLBACK_BINARY="\"john-sse2\""' &&
make -s clean && make -sj12 &&
mv ../run/john ../run/john-avx &&
./configure --disable-native-tests CPPFLAGS=-mxop --disable-openmp &&
make -s clean && make -sj12 &&
mv ../run/john ../run/john-xop-non-omp &&
./configure --disable-native-tests CPPFLAGS='-mxop -DJOHN_SYSTEMWIDE_EXEC="\".\"" -DOMP_FALLBACK -DOMP_FALLBACK_BINARY="\"john-xop-non-omp\"" -DCPU_FALLBACK -DCPU_FALLBACK_BINARY="\"john-avx\""' &&
make -s clean && make -sj12 &&
mv ../run/john ../run/john-xop &&
./configure --disable-native-tests CPPFLAGS=-mavx2 --disable-openmp &&
make -s clean && make -sj12 &&
mv ../run/john ../run/john-non-omp &&
./configure --disable-native-tests CPPFLAGS='-mavx2 -DJOHN_SYSTEMWIDE_EXEC="\".\"" -DOMP_FALLBACK -DOMP_FALLBACK_BINARY="\"john-non-omp\"" -DCPU_FALLBACK -DCPU_FALLBACK_BINARY="\"john-xop\""' &&
make -s clean && make -sj12 && echo All Done
```
The last line builds ../run/john for AVX2 and it can fallback to john-xop -> john-avx -> john-sse2 or to any of them with -non-omp. Works like a champ.
