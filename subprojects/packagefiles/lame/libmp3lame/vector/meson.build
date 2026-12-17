# The vector routines, one static library per tier, each built with its
# own flags (libmp3lame/vector/Makefile.am).
vector_sources = {
  'sse2': files(
    'xmm_calc_sfb_noise.c',
    'xmm_choose_table.c',
    'xmm_quantize_lines.c',
    'xmm_quantize_sub.c',
  ),
  'avx2': files('avx2_choose_table.c', 'avx2_quantize_lines.c'),
  'avx512': files('avx512_quantize_lines.c'),
  'neon': files('neon_choose_table.c'),
}

vector_libs = []
foreach _tier, _flags : vector_flags
  vector_libs += static_library(
    'lamevector' + _tier,
    vector_sources[_tier],
    include_directories: [include_directories('..'), lameinc, confinc],
    c_args: common_args + _flags,
    pic: true,
  )
endforeach
