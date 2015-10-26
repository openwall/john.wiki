Here's how to build a fallback-chain without JOHN_SYSTEMWIDE.
```
./configure --disable-native-tests --disable-openmp --enable-mpi && make -s clean && make -sj12 &&
cp ../run/john /home/john/mpi/john-sse2-non-omp &&
./configure --disable-native-tests CPPFLAGS='-DJOHN_SYSTEMWIDE_EXEC="\".\"" -DOMP_FALLBACK -DOMP_FALLBACK_BINARY="\"john-sse2-non-omp\""' --enable-mpi && make -s clean && make -sj12 &&
cp ../run/john /home/john/mpi/john-sse2 &&
./configure --disable-native-tests CPPFLAGS=-mavx --disable-openmp --enable-mpi && make -s clean && make -sj12 &&
cp ../run/john /home/john/mpi/john-avx-non-omp &&
./configure --disable-native-tests CPPFLAGS='-mavx -DJOHN_SYSTEMWIDE_EXEC="\".\"" -DOMP_FALLBACK -DOMP_FALLBACK_BINARY="\"john-avx-non-omp\"" -DCPU_FALLBACK -DCPU_FALLBACK_BINARY="\"john-sse2\""' --enable-mpi && make -s clean && make -sj12 &&
cp ../run/john /home/john/mpi/john-avx &&
./configure --disable-native-tests CPPFLAGS=-mavx2 --disable-openmp --enable-mpi && make -s clean && make -sj12 &&
cp ../run/john /home/john/mpi/john-non-omp &&
./configure --disable-native-tests CPPFLAGS='-mavx2 -DJOHN_SYSTEMWIDE_EXEC="\".\"" -DOMP_FALLBACK -DOMP_FALLBACK_BINARY="\"john-non-omp\"" -DCPU_FALLBACK -DCPU_FALLBACK_BINARY="\"john-avx\""' --enable-mpi && make -s clean && make -sj12 && echo All Done
```