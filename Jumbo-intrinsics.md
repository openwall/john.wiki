```
$ gcc 2>/dev/null -E -nostdinc -D__SSE2__ sse-intrinsics.c | grep -hEo "_mm[^x][^(]+" | sed -r 's/[     ]+/\n/g' | sort -u

_mm_add_epi32
_mm_add_epi64
_mm_and_si128
_mm_andnot_si128
_mm_load_si128
_mm_or_si128
_mm_set1_epi32
_mm_set1_epi64x
_mm_set_epi64x
_mm_shuffle_epi32
_mm_shufflehi_epi16
_mm_shufflelo_epi16
_mm_slli_epi16
_mm_slli_epi32
_mm_slli_epi64
_mm_srli_epi16
_mm_srli_epi32
_mm_srli_epi64
_mm_store_si128
_mm_xor_si128
```
