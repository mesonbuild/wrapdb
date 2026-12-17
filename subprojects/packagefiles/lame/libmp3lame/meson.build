subdir('vector')

lame_sources = files(
  'bitstream.c',
  'encoder.c',
  'fft.c',
  'gain_analysis.c',
  'id3tag.c',
  'lame.c',
  'mpglib_interface.c',
  'newmdct.c',
  'presets.c',
  'psymodel.c',
  'quantize.c',
  'quantize_pvt.c',
  'reservoir.c',
  'set_get.c',
  'tables.c',
  'takehiro.c',
  'util.c',
  'vbrquantize.c',
  'VbrTag.c',
  'version.c',
)

mp3lame_includes = [include_directories('.'), lameinc, confinc]

if host_machine.system() == 'windows'
  lame_sources += windows.compile_resources(
    'lame.rc',
    include_directories: mp3lame_includes,
  )
endif

lame_deps = [m_dep, clang_rt_dep, mpg123_dep]

lame_def = configure_file(
  input: '../include/lame.def',
  output: 'lame.def',
  command: [find_program('fix_def.py'), '@INPUT@', '@OUTPUT@'],
)

lame_ver = configure_file(
  input: '../include/libmp3lame.sym',
  output: 'libmp3lame.ver',
  command: [find_program('sym2ver.py'), '@INPUT@', '@OUTPUT@'],
)
lame_ver_arg = cc.get_supported_link_arguments(
  '-Wl,--version-script=' + meson.current_build_dir() / 'libmp3lame.ver',
)

lamelib = library(
  'mp3lame',
  lame_sources,
  version: '0.0.0',
  include_directories: mp3lame_includes,
  c_args: common_args,
  link_args: lame_ver_arg,
  link_whole: vector_libs,
  vs_module_defs: lame_def,
  dependencies: lame_deps,
  install: true,
)

# lame.h as <lame/lame.h> (the build tree's copy) and, as upstream's
# lame.pc has it, <lame.h> (the source tree's).
lame_dep = declare_dependency(
  include_directories: lameinc,
  link_with: lamelib,
  dependencies: lame_deps,
)
meson.override_dependency('mp3lame', lame_dep)
meson.override_dependency('lame', lame_dep)

# lame.pc, as libmp3lame/lame.pc.in.
import('pkgconfig').generate(
  lamelib,
  name: 'lame',
  filebase: 'lame',
  description: 'high quality MPEG Audio Layer III (MP3) encoder library',
  subdirs: 'lame',
)
