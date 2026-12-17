# The lame program (frontend/Makefile.am).  mp3rtp, which configure
# builds only on request, and mp3x, which needs GTK, are not built.
executable(
  'lame',
  'lame_main.c',
  'brhist.c',
  'console.c',
  'get_audio.c',
  'lametime.c',
  'main.c',
  'parse.c',
  'timestatus.c',
  c_args: common_args,
  include_directories: mp3lame_includes + [include_directories('.')],
  link_args: frontend_link_args,
  dependencies: [lame_dep, m_dep, iconv_dep, termcap_dep],
  install: true,
)
