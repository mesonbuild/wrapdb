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

lame_rc = []
if host_machine.system() == 'windows'
  lame_rc = windows.compile_resources(
    'lame.rc',
    include_directories: mp3lame_includes,
  )
endif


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

lame_kwargs = {
  'include_directories': mp3lame_includes,
  'c_args': common_args,
  'link_whole': vector_libs,
  'install': true,
}
shared_kwargs = {
  'version': '0.0.0',
  'link_args': lame_ver_arg,
  'vs_module_defs': lame_def,
}
lame_shared_deps = [m_dep, clang_rt_dep, mpg123_shared_dep]
lame_static_deps = [m_dep, clang_rt_dep, mpg123_static_dep]

if build_both
  lamelib = shared_library(
    'mp3lame',
    lame_sources,
    lame_rc,
    dependencies: lame_shared_deps,
    kwargs: lame_kwargs + shared_kwargs,
  )
  # The static library reuses the shared one's objects, except on Windows
  # with the decoder: those were compiled to import libmpg123 from its DLL.
  split_static = host_machine.system() == 'windows' and mpg123_dep.found()
  lamelib_static = static_library(
    'mp3lame',
    split_static ? lame_sources : [],
    objects: split_static ? [] : lamelib.extract_objects(lame_sources),
    dependencies: lame_static_deps,
    kwargs: lame_kwargs,
  )
else
  lamelib = library(
    'mp3lame',
    lame_sources,
    lame_rc,
    dependencies: lame_shared_deps,
    kwargs: lame_kwargs + shared_kwargs,
  )
endif

# lame.h as <lame/lame.h> (the build tree's copy) and, as upstream's
# lame.pc has it, <lame.h> (the source tree's).
if build_both
  lame_shared_dep = declare_dependency(
    include_directories: lameinc,
    link_with: lamelib,
    dependencies: lame_shared_deps,
  )
  lame_static_dep = declare_dependency(
    include_directories: lameinc,
    link_with: lamelib_static,
    dependencies: lame_static_deps,
  )
  # The first override also answers dependency() without static:.
  foreach _name : ['mp3lame', 'lame']
    if both_prefer_static
      meson.override_dependency(
        _name,
        lame_static_dep,
        static: true,
      )
      meson.override_dependency(
        _name,
        lame_shared_dep,
        static: false,
      )
    else
      meson.override_dependency(
        _name,
        lame_shared_dep,
        static: false,
      )
      meson.override_dependency(
        _name,
        lame_static_dep,
        static: true,
      )
    endif
  endforeach
  lame_dep = both_prefer_static ? lame_static_dep : lame_shared_dep
else
  lame_dep = declare_dependency(
    include_directories: lameinc,
    link_with: lamelib,
    dependencies: lame_shared_deps,
  )
  meson.override_dependency('mp3lame', lame_dep)
  meson.override_dependency('lame', lame_dep)
endif

# lame.pc, as libmp3lame/lame.pc.in.
import('pkgconfig').generate(
  lamelib,
  name: 'lame',
  filebase: 'lame',
  description: 'high quality MPEG Audio Layer III (MP3) encoder library',
  subdirs: 'lame',
)
