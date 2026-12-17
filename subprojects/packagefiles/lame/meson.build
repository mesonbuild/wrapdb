# Meson build for LAME 4.1: the library, libmp3lame, and the lame program.
# Ported from WrapDB's lame 3.100 build to 4.1, which has new configure
# checks and vector routines and leaves MP3 decoding to libmpg123.  It
# follows LAME's configure.ac.

project(
  'lame',
  'c',
  version: '4.1',
  meson_version: '>=0.60.0',
  license: 'LGPL-2.0-or-later',
  default_options: ['warning_level=0'],
)

cc = meson.get_compiler('c')
cpu_family = host_machine.cpu_family()
gcc_syntax = cc.get_argument_syntax() == 'gcc'

cdata = configuration_data()

m_dep = cc.find_library(
  'm',
  required: false,
)

# util.c asks __builtin_cpu_supports() which vector routines the CPU can
# run, wherever the compiler has the builtin.  clang-cl has it, but its
# support code (__cpu_model) is in clang's runtime library, which the
# MSVC linker is not given: find it from clang-cl's resource directory.
clang_rt_dep = dependency(
  '',
  required: false,
)
if cc.get_id() == 'clang-cl' and cpu_family in ['x86', 'x86_64']
  _resource_dir = run_command(
    cc.cmd_array(),
    '/clang:-print-resource-dir',
    check: false,
  ).stdout().strip()
  _arch = cpu_family == 'x86' ? 'i386' : 'x86_64'
  # The two layouts of LLVM's runtime libraries: per OS, with the
  # architecture in the name, and per target triple.
  foreach _rt : [
    ['clang_rt.builtins-' + _arch, _resource_dir / 'lib' / 'windows'],
    ['clang_rt.builtins', _resource_dir / 'lib' / _arch + '-pc-windows-msvc'],
  ]
    if _resource_dir != '' and not clang_rt_dep.found()
      clang_rt_dep = cc.find_library(
        _rt[0],
        dirs: _rt[1],
        required: false,
      )
    endif
  endforeach
endif

# Headers and functions, as configure.ac checks them.  {{{

foreach h : [
  'alloca.h',
  'asm/hwcap.h',
  'dlfcn.h',
  'errno.h',
  'fcntl.h',
  'fenv.h',
  'fpu_control.h',
  'inttypes.h',
  'langinfo.h',
  'limits.h',
  'linux/soundcard.h',
  'machine/elf.h',
  'ncurses/termcap.h',
  'stdint.h',
  'stdio.h',
  'stdlib.h',
  'string.h',
  'strings.h',
  'sys/auxv.h',
  'sys/soundcard.h',
  'sys/stat.h',
  'sys/time.h',
  'sys/types.h',
  'sys/utime.h',
  'termcap.h',
  'unistd.h',
  'utime.h',
  'wchar.h',
]
  if cc.has_header(h)
    cdata.set('HAVE_' + h.underscorify().to_upper(), 1)
  endif
endforeach

foreach f, h : {
  'elf_aux_info': 'sys/auxv.h',
  'feenableexcept': 'fenv.h',
  'getauxval': 'sys/auxv.h',
  'gettimeofday': 'sys/time.h',
  'nl_langinfo': 'langinfo.h',
  'strnlen': 'string.h',
  'strtol': 'stdlib.h',
  'sysctlbyname': 'sys/sysctl.h',
  'utime': 'utime.h',
}
  _prefix = '#define _GNU_SOURCE 1\n#include <sys/types.h>\n#include <@0@>'.format(
    h,
  )
  if cc.has_function(
    f,
    prefix: _prefix,
    dependencies: m_dep,
  )
    cdata.set('HAVE_' + f.to_upper(), 1)
  endif
endforeach
if not cdata.has('HAVE_STRTOL')
  error('Need strtol() from stdlib.h')
endif

# alloca (AC_FUNC_ALLOCA).
_alloca_prefix = cdata.has('HAVE_ALLOCA_H') ? '#include <alloca.h>' : '#include <malloc.h>'
if cc.has_function(
  'alloca',
  prefix: _alloca_prefix,
)
  cdata.set('HAVE_ALLOCA', 1)
endif

if cc.sizeof('long double') > cc.sizeof('double')
  cdata.set('HAVE_LONG_DOUBLE', 1)
  cdata.set('HAVE_LONG_DOUBLE_WIDER', 1)
endif
if host_machine.endian() == 'big'
  cdata.set('WORDS_BIGENDIAN', 1)
endif
cdata.set('STDC_HEADERS', 1)
if cdata.has('HAVE_SYS_TIME_H')
  cdata.set('TIME_WITH_SYS_TIME', 1)
endif

# AC_USE_SYSTEM_EXTENSIONS.
foreach _ext : [
  '_ALL_SOURCE',
  '_DARWIN_C_SOURCE',
  '_GNU_SOURCE',
  '_HPUX_ALT_XOPEN_SOCKET_API',
  '_NETBSD_SOURCE',
  '_OPENBSD_SOURCE',
  '_POSIX_PTHREAD_SEMANTICS',
  '__STDC_WANT_IEC_60559_ATTRIBS_EXT__',
  '__STDC_WANT_IEC_60559_BFP_EXT__',
  '__STDC_WANT_IEC_60559_DFP_EXT__',
  '__STDC_WANT_IEC_60559_EXT__',
  '__STDC_WANT_IEC_60559_FUNCS_EXT__',
  '__STDC_WANT_IEC_60559_TYPES_EXT__',
  '__STDC_WANT_LIB_EXT2__',
  '__STDC_WANT_MATH_SPEC_FUNCS__',
  '_TANDEM_SOURCE',
  '__EXTENSIONS__',
]
  cdata.set(_ext, 1)
endforeach

# }}}

# LAME's own settings, at configure's defaults.  {{{

cdata.set('LAME_LIBRARY_BUILD', 1)
# --enable-ieeehack is off by default.
cdata.set('TAKEHIRO_IEEE754_HACK', 0)
if cpu_family in ['x86', 'x86_64', 'ppc']
  cdata.set('USE_FAST_LOG', 1)
endif

mpg123_dep = dependency(
  'libmpg123',
  version: '>=1.26.0',
  required: get_option('decoder'),
)
if mpg123_dep.found()
  cdata.set('HAVE_MPG123', 1)
endif

# With default_library=both, dependency('mp3lame', static: true) gives
# the static library and static: false the shared one, each linking the
# same kind of libmpg123; without static:, the one default_both_libraries
# (Meson 1.6) asks for.
build_both = get_option('default_library') == 'both'
both_prefer_static = false
if build_both and meson.version().version_compare('>=1.6.0')
  both_prefer_static = get_option('default_both_libraries') == 'static'
endif
mpg123_shared_dep = mpg123_dep
mpg123_static_dep = mpg123_dep
if build_both and mpg123_dep.found()
  mpg123_shared_dep = dependency(
    'libmpg123',
    version: '>=1.26.0',
    static: false,
  )
  mpg123_static_dep = dependency(
    'libmpg123',
    version: '>=1.26.0',
    static: true,
  )
endif

cdata.set_quoted('PACKAGE', meson.project_name())
cdata.set_quoted('PACKAGE_NAME', meson.project_name())
cdata.set_quoted('PACKAGE_TARNAME', meson.project_name())
cdata.set_quoted('PACKAGE_VERSION', meson.project_version())
cdata.set_quoted('VERSION', meson.project_version())
cdata.set_quoted('PACKAGE_BUGREPORT', 'lame-dev@lists.sourceforge.net')
cdata.set_quoted('PACKAGE_URL', '')
cdata.set_quoted(
  'PACKAGE_STRING',
  '@0@ @1@'.format(meson.project_name(), meson.project_version()),
)

# }}}

# Vector routines.  {{{
#
# As configure.ac: each tier is built where the compiler can build it, with
# the same probe, first as is and then with the tier's own flags for its
# files alone; which tier runs is decided per CPU at run time.  With MSVC
# the probes pass without flags, as configMS.h assumes.

_target_attr = '''
#if defined (__GNUC__) && ((__GNUC__ > 4) || ((__GNUC__ == 4) && (__GNUC_MINOR__ >= 2)))
#define TIER_TARGET __attribute__((target("@0@")))
#else
#define TIER_TARGET
#endif
'''

_sse2_probe = '#include <xmmintrin.h>\n' + _target_attr.format('sse2') + '''
static float probe_out;
TIER_TARGET static void probe(void)
{
    __m128 v = _mm_set_ps(1.f, 2.f, 3.f, 4.f);
    _mm_store_ss(&probe_out, _mm_sqrt_ps(_mm_mul_ps(v, v)));
}
int main(void) { probe(); return 0; }
'''

_avx2_probe = '#include <immintrin.h>\n' + _target_attr.format('avx2') + '''
static const float probe_tbl[8] = { 0, 1, 2, 3, 4, 5, 6, 7 };
static int probe_i;
static float probe_f;
TIER_TARGET static void probe(void)
{
    __m256i i = _mm256_set1_epi32(1);
    __m256i m = _mm256_max_epi16(_mm256_packs_epi32(i, i), _mm256_setzero_si256());
    probe_i = _mm256_extract_epi16(m, 0);
    _mm_store_ss(&probe_f, _mm256_castps256_ps128(_mm256_i32gather_ps(probe_tbl, i, 4)));
}
int main(void) { probe(); return 0; }
'''

_avx512_probe = '#include <immintrin.h>\n' + _target_attr.format(
  'avx512f,avx512vl,avx512bw,avx512dq',
) + '''
static const float probe_tbl[16] = {
    0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15
};
static const int probe_itbl[16] = {
    0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15
};
static int probe_i;
static float probe_f;
TIER_TARGET static void probe(void)
{
    __m512i i = _mm512_set1_epi32(1);
    __m512i g = _mm512_i32gather_epi32(i, probe_itbl, 4);
    __mmask16 m = _mm512_cmpgt_epu32_mask(i, _mm512_setzero_si512());
    __m512i p = _mm512_packs_epi32(g, g);
    probe_i = _mm512_reduce_max_epi32(p) + (int) m;
    _mm_store_ss(&probe_f,
                 _mm512_castps512_ps128(_mm512_i32gather_ps(i, probe_tbl, 4)));
}
int main(void) { probe(); return 0; }
'''

_neon_probe = '''
#include <arm_neon.h>
static int probe_out;
static void probe(const int *p, int xlen)
{
    int32x4_t v = vmulq_s32(vld1q_s32(p), vdupq_n_s32(xlen));
    int32x4_t c = vdupq_n_s32(0);
    int32x2_t h;
    c = vsubq_s32(c, vreinterpretq_s32_u32(vcgtq_s32(v, vdupq_n_s32(14))));
    v = vminq_s32(v, vdupq_n_s32(15));
    h = vpadd_s32(vget_low_s32(v), vget_high_s32(v));
    probe_out = vget_lane_s32(h, 0) + vgetq_lane_s32(c, 0);
}
int main(void) { probe((const int *) 0, 16); return 0; }
'''

# [name, probe, flags to try after none, config define], lowest tier first.
vector_tiers = []
if cpu_family in ['x86', 'x86_64']
  vector_tiers = [
    ['sse2', _sse2_probe, [['-msse2']], 'HAVE_SSE2_INTRINSICS'],
    ['avx2', _avx2_probe, [['-mavx2']], 'HAVE_AVX2_INTRINSICS'],
    [
      'avx512',
      _avx512_probe,
      [['-mavx512f', '-mavx512vl', '-mavx512bw', '-mavx512dq']],
      'HAVE_AVX512_INTRINSICS',
    ],
  ]
elif cpu_family in ['aarch64', 'arm']
  vector_tiers = [
    [
      'neon',
      _neon_probe,
      cpu_family == 'arm' ? [
        ['-mfpu=neon'],
        ['-mfpu=neon', '-mfloat-abi=softfp'],
      ] : [],
      'HAVE_NEON_INTRINSICS',
    ],
  ]
endif

# tier name: its compiler flags, for the tiers that can be built.  The x86
# tiers are cumulative: a wider one only where the one below it works.
vector_flags = {}
foreach _spec : vector_tiers
  _tier = _spec[0]
  if _tier in ['avx2', 'avx512'] and 'sse2' not in vector_flags
    continue
  endif
  _flags = []
  _ok = cc.compiles(
    _spec[1],
    name: _tier + ' intrinsics',
  )
  if not _ok and gcc_syntax
    foreach _try : _spec[2]
      if not _ok and cc.compiles(
        _spec[1],
        args: _try,
        name: _tier + ' intrinsics with ' + ' '.join(_try),
      )
        _ok = true
        _flags = _try
      endif
    endforeach
  endif
  if _ok
    vector_flags += {
      _tier: _flags,
    }
    cdata.set(_spec[3], 1)
  endif
endforeach

# }}}

# The lame program.  {{{

tools_opt = get_option('tools')
iconv_dep = dependency(
  '',
  required: false,
)
termcap_dep = dependency(
  '',
  required: false,
)
frontend_link_args = []
if tools_opt.allowed()
  # iconv, for ID3 tags in the locale's encoding (AM_ICONV).
  iconv_dep = dependency(
    'iconv',
    required: false,
  )
  if iconv_dep.found()
    cdata.set('HAVE_ICONV', 1)
    _iconv_const_test = '''
#include <iconv.h>
size_t iconv(iconv_t, const char **, size_t *, char **, size_t *);
int main(void) { return 0; }
'''
    cdata.set(
      'ICONV_CONST',
      cc.compiles(
        _iconv_const_test,
        dependencies: iconv_dep,
        name: 'iconv() takes a const input buffer',
      ) ? 'const' : '',
    )
  endif

  # The termcap interface, from the first of termcap, curses and ncurses
  # that provides it, as configure.ac probes it.
  _termcap_test = '''
#if defined(HAVE_NCURSES_TERMCAP_H)
# include <ncurses/termcap.h>
#elif defined(HAVE_TERMCAP_H)
# include <termcap.h>
#else
# include <curses.h>
# include <term.h>
#endif
int main(void) {
    char termcap_buffer[2048];
    char *area = termcap_buffer;
    if (tgetent(termcap_buffer, "vt100") == 1) {
        (void) tgetnum("li");
        (void) tgetstr("ce", &area);
    }
    return 0;
}
'''
  _termcap_args = []
  foreach _h : ['ncurses/termcap.h', 'termcap.h']
    if cdata.has('HAVE_' + _h.underscorify().to_upper())
      _termcap_args += '-DHAVE_' + _h.underscorify().to_upper()
    endif
  endforeach
  if host_machine.system() != 'windows'
    foreach _lib : ['termcap', 'curses', 'ncurses']
      if not termcap_dep.found()
        _dep = cc.find_library(
          _lib,
          required: false,
        )
        if _dep.found() and cc.links(
          _termcap_test,
          args: _termcap_args,
          dependencies: _dep,
          name: 'termcap interface in -l' + _lib,
        )
          termcap_dep = _dep
          cdata.set('HAVE_TERMCAP', 1)
        endif
      endif
    endforeach
  endif

  # MinGW's Unicode command line: wmain.
  if host_machine.system() == 'windows' and gcc_syntax
    frontend_link_args += '-municode'
  endif
endif

# }}}

configure_file(
  input: 'config.h.meson',
  output: 'config.h',
  configuration: cdata,
)

common_args = ['-DHAVE_CONFIG_H']
subdir('include/lame')
lameinc = include_directories('include')
confinc = include_directories('.')

windows = import('windows')

subdir('libmp3lame')
if tools_opt.allowed()
  subdir('frontend')
endif


summary(
  {
    'Vector routines': vector_flags.keys().length() > 0 ? ' '.join(
      vector_flags.keys(),
    ) : 'none',
    'libmpg123 decoder': mpg123_dep.found(),
  },
  section: 'LAME',
)
