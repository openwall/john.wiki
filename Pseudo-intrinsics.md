#Core
Name    | SSE2  | AVX2   | MIC  | Notes
------- | ----- | ------ | ---- | ------------
vst(dst, ofs, src) | _mm_store_epi32(dst, src) | _mm256_store_epi32(dst, src) | _mm512_store_epi32(dst, src) | 