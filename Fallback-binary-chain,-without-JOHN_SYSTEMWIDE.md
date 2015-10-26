Here's how to build a fallback-chain without JOHN_SYSTEMWIDE. For eg. heterogenous MPI clusters, this is required so you can just run "john" on all nodes regardless of what SIMD feature set it's got.
```sh
./configure --disable-native-tests --disable-openmp --enable-mpi &&
make -s clean && make -sj12 &&
mv ../run/john ../run/john-sse2-non-omp &&
./configure --disable-native-tests CPPFLAGS='-DJOHN_SYSTEMWIDE_EXEC="\".\"" -DOMP_FALLBACK -DOMP_FALLBACK_BINARY="\"john-sse2-non-omp\""' --enable-mpi &&
make -s clean && make -sj12 &&
mv ../run/john ../run/john-sse2 &&
./configure --disable-native-tests CPPFLAGS=-mavx --disable-openmp --enable-mpi &&
make -s clean && make -sj12 &&
mv ../run/john ../run/john-avx-non-omp &&
./configure --disable-native-tests CPPFLAGS='-mavx -DJOHN_SYSTEMWIDE_EXEC="\".\"" -DOMP_FALLBACK -DOMP_FALLBACK_BINARY="\"john-avx-non-omp\"" -DCPU_FALLBACK -DCPU_FALLBACK_BINARY="\"john-sse2\""' --enable-mpi &&
make -s clean && make -sj12 &&
mv ../run/john ../run/john-avx &&
./configure --disable-native-tests CPPFLAGS=-mxop --disable-openmp --enable-mpi &&
make -s clean && make -sj12 &&
mv ../run/john ../run/john-xop-non-omp &&
./configure --disable-native-tests CPPFLAGS='-mxop -DJOHN_SYSTEMWIDE_EXEC="\".\"" -DOMP_FALLBACK -DOMP_FALLBACK_BINARY="\"john-xop-non-omp\"" -DCPU_FALLBACK -DCPU_FALLBACK_BINARY="\"john-avx\""' --enable-mpi &&
make -s clean && make -sj12 &&
mv ../run/john ../run/john-xop &&
./configure --disable-native-tests CPPFLAGS=-mavx2 --disable-openmp --enable-mpi &&
make -s clean && make -sj12 &&
mv ../run/john ../run/john-non-omp &&
./configure --disable-native-tests CPPFLAGS='-mavx2 -DJOHN_SYSTEMWIDE_EXEC="\".\"" -DOMP_FALLBACK -DOMP_FALLBACK_BINARY="\"john-non-omp\"" -DCPU_FALLBACK -DCPU_FALLBACK_BINARY="\"john-xop\""' --enable-mpi &&
make -s clean && make -sj12 && echo All Done
```