# Meson build for libmpg123, following mpg123's CMake build
# (ports/cmake) and using its config.h template.  Only the decoder
# library is built: not libout123, libsyn123 or the programs.

project(
  'mpg123',
  'c',
  version: '1.34.1',
  meson_version: '>=0.63.0',
  license: 'LGPL-2.1-only',
  default_options: ['c_std=c99', 'warning_level=0'],
)

cc = meson.get_compiler('c')
cpu_family = host_machine.cpu_family()
is_windows = host_machine.system() == 'windows'
gcc_syntax = cc.get_argument_syntax() == 'gcc'
fs = import('fs')

# The library's version comes from its API version, as in
# ports/cmake/cmake/read_api_version.cmake: 0.<API version>.<patch level>.
_mpg123_h = fs.read('src/include/mpg123.h')
_api = _mpg123_h.split('#define MPG123_API_VERSION ')[1].split('\n')[0].strip()
_patch = _mpg123_h.split('#define MPG123_PATCHLEVEL ')[1].split('\n')[0].strip()
mpg123_soversion = '0'
mpg123_libversion = '0.@0@.@1@'.format(_api, _patch)

cdata = configuration_data()

# Checks, as ports/cmake/src/CMakeLists.txt makes them.  {{{

foreach h : [
  'dirent.h',
  'dlfcn.h',
  'inttypes.h',
  'langinfo.h',
  'locale.h',
  'sched.h',
  'signal.h',
  'strings.h',
  'sys/ioctl.h',
  'sys/resource.h',
  'sys/select.h',
  'sys/signal.h',
  'sys/stat.h',
  'sys/time.h',
  'sys/types.h',
  'sys/wait.h',
  'unistd.h',
  'windows.h',
]
  cdata.set('HAVE_' + h.underscorify().to_upper(), cc.has_header(h))
endforeach
cdata.set('HAVE_TERMIOS', cc.has_header('termios.h'))

m_dep = cc.find_library(
  'm',
  required: false,
)

foreach f : [
  'atoll',
  'clock_gettime',
  'ctermid',
  'execvp',
  'fork',
  'nl_langinfo',
  'random',
  'setlocale',
  'setpriority',
  'strerror',
  'strerror_l',
  'strtok_r',
  'strtok_s',
  'uselocale',
]
  cdata.set('HAVE_' + f.to_upper(), cc.has_function(f))
endforeach

_off_t_size = cc.sizeof(
  'off_t',
  prefix: '#include <sys/types.h>',
)
if _off_t_size < 8
  cdata.set('LFS_LARGEFILE_64', cc.has_function('lseek64'))
  if cdata.get('LFS_LARGEFILE_64')
    cdata.set(
      'HAVE_O_LARGEFILE',
      cc.compiles(
        '''#define _LARGEFILE64_SOURCE
           #include <fcntl.h>
           int main(void) { return open("/foo", O_RDONLY|O_LARGEFILE); }''',
        name: 'O_LARGEFILE',
      ),
    )
  endif
endif
_large_off_t = '''#include <sys/types.h>
#define LARGE_OFF_T ((((off_t) 1 << 31) << 31) - 1 + (((off_t) 1 << 31) << 31))
int off_t_is_large[
    (LARGE_OFF_T % 2147483629 == 721 && LARGE_OFF_T % 2147483647 == 1) ? 1 : -1];
int main(void) { return 0; }'''
if not cc.compiles(
  _large_off_t,
  name: 'off_t is 64 bits',
)
  cdata.set(
    'LFS_SENSITIVE',
    cc.compiles(
      '#define _FILE_OFFSET_BITS 64\n' + _large_off_t,
      name: 'off_t is 64 bits with _FILE_OFFSET_BITS',
    ),
  )
endif

cdata.set('WORDS_BIGENDIAN', host_machine.endian() == 'big')
cdata.set(
  'ASMALIGN_BALIGN',
  cc.compiles(
    '__asm__(".balign 4"); int main(void) { return 0; }',
    name: '.balign',
  ),
)
cdata.set(
  'ASMALIGN_EXP',
  cc.compiles(
    '__asm__(".align 3"); int main(void) { return 0; }',
    name: '.align takes a power of 2',
  ),
)
cdata.set('ASMALIGN_BYTE', not cdata.get('ASMALIGN_EXP'))
cdata.set(
  'CCALIGN',
  cc.compiles(
    'int main(void) { __attribute__((aligned(16))) float var; return 0; }',
    name: 'aligned attribute',
  ),
)

# CMake's defaults.
cdata.set('ACCURATE_ROUNDING', true)
cdata.set('GAPLESS', true)
cdata.set('IEEE_FLOAT', true)
cdata.set('USE_NEW_HUFFTABLE', true)
cdata.set('FRAME_INDEX', true)
cdata.set('WITH_SEEKTABLE', 1000)
cdata.set('DYNAMIC_BUILD', get_option('default_library') != 'static')
cdata.set('WANT_WIN32_UNICODE', is_windows)
cdata.set('HAVE_WIN32_FIFO', is_windows)
if cc.get_argument_syntax() == 'msvc'
  cdata.set('STDERR_FILENO', '(_fileno(stderr))')
  cdata.set('STDIN_FILENO', '(_fileno(stdin))')
  cdata.set('STDOUT_FILENO', '(_fileno(stdout))')
endif

cdata.set('PROJECT_NAME', meson.project_name())
cdata.set('PROJECT_VERSION', meson.project_version())
cdata.set('DEFAULT_OUTPUT_MODULES', '')
cdata.set('CMAKE_SHARED_MODULE_SUFFIX', is_windows ? '.dll' : '.so')
cdata.set('CMAKE_INSTALL_LIBDIR', get_option('libdir'))
cdata.set('MPG123_SIZEOF_OFF_T', _off_t_size)

configure_file(
  input: 'ports/cmake/src/config.cmake.h.in',
  output: 'config.h',
  configuration: cdata,
  format: 'cmake',
)

# }}}

# Decoders.  {{{
#
# As CMake: the x86-64 and AArch64 assembly decoders, chosen per CPU at
# run time, with GCC and Clang; elsewhere, and with MSVC (whose assembly
# CMake builds only with yasm), the generic C one.

lib_src = 'src/libmpg123/'
platform_defs = ['OPT_GENERIC']
platform_sources = []
if gcc_syntax and cpu_family == 'x86_64'
  platform_defs = [
    'OPT_MULTI',
    'OPT_X86_64',
    'OPT_AVX',
    'OPT_GENERIC',
    'OPT_GENERIC_DITHER',
  ]
  foreach f : [
    'dct36_x86_64.S',
    'dct64_x86_64_float.S',
    'synth_x86_64_float.S',
    'synth_x86_64_s32.S',
    'synth_stereo_x86_64_float.S',
    'synth_stereo_x86_64_s32.S',
    'dct36_avx.S',
    'dct64_avx_float.S',
    'synth_stereo_avx_float.S',
    'synth_stereo_avx_s32.S',
    'getcpuflags_x86_64.S',
    # ACCURATE_ROUNDING
    'synth_x86_64_accurate.S',
    'synth_stereo_x86_64_accurate.S',
    'synth_stereo_avx_accurate.S',
    'dither.c',
  ]
    platform_sources += lib_src + f
  endforeach
elif gcc_syntax and cpu_family == 'aarch64'
  platform_defs = [
    'OPT_MULTI',
    'OPT_GENERIC',
    'OPT_GENERIC_DITHER',
    'OPT_NEON64',
  ]
  foreach f : [
    'dct36_neon64.S',
    'dct64_neon64_float.S',
    'synth_neon64_float.S',
    'synth_neon64_s32.S',
    'synth_stereo_neon64_float.S',
    'synth_stereo_neon64_s32.S',
    'check_neon.S',
    # ACCURATE_ROUNDING
    'synth_neon64_accurate.S',
    'synth_stereo_neon64_accurate.S',
    'dither.c',
    'getcpuflags_arm.c',
  ]
    platform_sources += lib_src + f
  endforeach
endif

# }}}

lib_sources = []
foreach f : [
  'parse.c',
  'frame.c',
  'format.c',
  'dct64.c',
  'equalizer.c',
  'id3.c',
  'optimize.c',
  'readers.c',
  'tabinit.c',
  'libmpg123.c',
  'index.c',
  'icy.c',
  'icy2utf8.c',
  'layer1.c',
  'layer2.c',
  'layer3.c',
  'ntom.c',
  'synth_8bit.c',
  'synth.c',
  'synth_s32.c',
  'synth_real.c',
  'stringbuf.c',
  'feature.c',
  'lfs_wrap.c',
]
  lib_sources += lib_src + f
endforeach
lib_sources += ['src/compat/compat.c', 'src/compat/compat_str.c']

lib_args = ['-DHAVE_CONFIG_H', '-DREAL_IS_FLOAT']
foreach d : platform_defs
  lib_args += '-D' + d
endforeach
# The assembly addresses its data PIC-style where PIC is defined
# (mangle.h); Meson builds both kinds of library position-independent.
if not is_windows
  lib_args += '-DPIC'
endif
if is_windows
  lib_args += '-D_CRT_SECURE_NO_WARNINGS'
endif

# Export the API, ^mpg123_, as the autotools build does with libtool's
# -export-symbols-regex.  Neither upstream build marks a DLL's exports:
# with MSVC, mpg123.h's MPG123_EXPORT does, plus /EXPORT for the three
# functions it leaves unmarked; MinGW's linker exports everything.
# The arguments for the shared library only.
shared_args = []
lib_link_args = []
if host_machine.system() == 'darwin'
  lib_link_args += '-Wl,-exported_symbol,_mpg123_*'
elif cc.get_argument_syntax() == 'msvc'
  shared_args += '-DBUILD_MPG123_DLL'
  foreach f : ['mpg123_distversion', 'mpg123_libversion', 'mpg123_position64']
    lib_link_args += '/EXPORT:' + f
  endforeach
elif not is_windows
  mpg123_map = configure_file(
    output: 'libmpg123.map',
    command: [
      import('python').find_installation(),
      '-c',
      'import sys; open(sys.argv[1], "w").write("{ global: mpg123_*; local: *; };\\n")',
      '@OUTPUT@',
    ],
  )
  lib_link_args += cc.get_supported_link_arguments(
    '-Wl,--version-script=' + meson.current_build_dir() / 'libmpg123.map',
  )
endif
if cc.get_argument_syntax() == 'msvc'
  lib_args += '/wd4996'
endif

lib_deps = [m_dep]
if is_windows
  lib_deps += cc.find_library('shlwapi')
endif

incs = include_directories(
  '.',
  'src',
  'src/include',
  'src/libmpg123',
  'src/compat',
)
lib_kwargs = {
  'include_directories': incs,
  'dependencies': lib_deps,
  'install': true,
}
shared_kwargs = {
  'link_args': lib_link_args,
  'version': mpg123_libversion,
  'soversion': mpg123_soversion,
}

# With default_library=both, dependency('libmpg123', static: true) gives
# the static library and static: false the shared one; without static:,
# the one default_both_libraries (Meson 1.6) asks for.  Programs using
# the DLL import its functions (LINK_MPG123_DLL); with MSVC the static
# library is compiled again without the DLL's exports (BUILD_MPG123_DLL).
default_library = get_option('default_library')
build_both = default_library == 'both'
both_prefer_static = false
if build_both and meson.version().version_compare('>=1.6.0')
  both_prefer_static = get_option('default_both_libraries') == 'static'
endif
split_static = shared_args.length() > 0
shared_dep_args = is_windows ? ['-DLINK_MPG123_DLL'] : []

if build_both
  libmpg123 = shared_library(
    'mpg123',
    lib_sources + platform_sources,
    c_args: lib_args + shared_args,
    kwargs: lib_kwargs + shared_kwargs,
  )
  libmpg123_static = static_library(
    'mpg123',
    split_static ? lib_sources + platform_sources : [],
    objects: split_static ? [] : libmpg123.extract_all_objects(
      recursive: false,
    ),
    c_args: lib_args,
    kwargs: lib_kwargs,
  )
else
  libmpg123 = library(
    'mpg123',
    lib_sources + platform_sources,
    c_args: lib_args + (default_library == 'shared' ? shared_args : []),
    kwargs: lib_kwargs + shared_kwargs,
  )
endif

install_headers('src/include/mpg123.h', 'src/include/fmt123.h')

mpg123_inc = include_directories('src/include')
if build_both
  mpg123_shared_dep = declare_dependency(
    link_with: libmpg123,
    include_directories: mpg123_inc,
    compile_args: shared_dep_args,
  )
  mpg123_static_dep = declare_dependency(
    link_with: libmpg123_static,
    include_directories: mpg123_inc,
  )
  # The first override also answers dependency() without static:.
  if both_prefer_static
    mpg123_dep = mpg123_static_dep
    meson.override_dependency(
      'libmpg123',
      mpg123_static_dep,
      static: true,
    )
    meson.override_dependency(
      'libmpg123',
      mpg123_shared_dep,
      static: false,
    )
  else
    mpg123_dep = mpg123_shared_dep
    meson.override_dependency(
      'libmpg123',
      mpg123_shared_dep,
      static: false,
    )
    meson.override_dependency(
      'libmpg123',
      mpg123_static_dep,
      static: true,
    )
  endif
else
  mpg123_dep = declare_dependency(
    link_with: libmpg123,
    include_directories: mpg123_inc,
    compile_args: default_library == 'shared' ? shared_dep_args : [],
  )
  meson.override_dependency('libmpg123', mpg123_dep)
endif

pkg = import('pkgconfig')
pkg.generate(
  libmpg123,
  name: 'libmpg123',
  filebase: 'libmpg123',
  description: 'An optimised MPEG Audio decoder',
)
