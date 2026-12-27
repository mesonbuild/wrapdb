project(
  'libtorrent',
  'cpp',
  version: '0.16.32',
  license: 'GPL-2.0-or-later AND LGPL-2.1-or-later',
  meson_version: '>=0.63.0',
  default_options: ['cpp_std=c++20', 'warning_level=1'],
)

if host_machine.system() in ['cygwin', 'windows']
  error('libtorrent is not supported on Windows')
endif

if get_option('b_ndebug') == 'false'
  add_project_arguments(
    '-DDEBUG',
    language: 'cpp',
  )
endif

cc = meson.get_compiler('cpp')

if cc.links(
  '#include <atomic>\nint main(){std::atomic<long long> b;return b.fetch_add(5);}',
)
  atomic_dep = dependency(
    '',
    required: false,
  )
else
  atomic_dep = cc.find_library('atomic')
endif

curl_dep = dependency('libcurl')
ssl_dep = dependency('libcrypto')
thread_dep = dependency('threads')
zlib_dep = dependency('zlib')

socket_deps = []
if host_machine.system() == 'sunos'
  socket_deps += cc.find_library('socket')
  socket_deps += cc.find_library('nsl')
endif

cdata = configuration_data()
cdata.set_quoted('VERSION', meson.project_version())
# From configure.ac. Update these with every release.
cdata.set_quoted('PEER_NAME', '-lt1020-')
cdata.set_quoted('PEER_VERSION', 'lt\\x10\\x20')
libtorrent_version = '62.0.0'

if cc.has_function_attribute('visibility:default')
  cdata.set('SUPPORT_ATTRIBUTE_VISIBILITY', 1)
endif

if get_option('instrumentation')
  cdata.set('LT_INSTRUMENTATION', 1)
endif

# Installed headers use this, so it has to match what applications define.
if host_machine.cpu_family() in [
  'loongarch64',
  'riscv32',
  'riscv64',
  'x86',
  'x86_64',
]
  cacheline_size = 64
else
  cacheline_size = 128
endif
cdata.set('LT_SMP_CACHE_BYTES', cacheline_size)

if cc.sizeof('long') == 8
  cdata.set('DEFAULT_ADDRESS_SPACE_SIZE', 32768)
else
  cdata.set('DEFAULT_ADDRESS_SPACE_SIZE', 1024)
endif

if cc.has_header_symbol('endian.h', 'be64toh')
  cdata.set('CUSTOM_ENDIAN_HEADER', '<endian.h>')
  cdata.set('custom_ntohll(x)', '(be64toh(x))')
elif cc.has_header_symbol(
  'sys/endian.h',
  'be64toh',
  prefix: '#include <sys/types.h>',
)
  cdata.set('CUSTOM_ENDIAN_HEADER', '<sys/endian.h>')
  cdata.set('custom_ntohll(x)', '(be64toh(x))')
elif cc.has_header('libkern/OSByteOrder.h')
  cdata.set('CUSTOM_ENDIAN_HEADER', '<libkern/OSByteOrder.h>')
  cdata.set('custom_ntohll(x)', '(OSSwapBigToHostInt64(x))')
else
  cdata.set('CUSTOM_ENDIAN_HEADER', '<stdint.h>')
  if host_machine.endian() == 'big'
    cdata.set('custom_ntohll(x)', '((uint64_t)(x))')
  else
    cdata.set('custom_ntohll(x)', '(__builtin_bswap64((uint64_t)(x)))')
  endif
endif

have_epoll = cc.has_header(
  'sys/epoll.h',
  required: get_option('epoll'),
)
# OpenBSD needs sys/time.h to be included before sys/event.h.
have_kqueue = cc.has_header_symbol(
  'sys/event.h',
  'kqueue',
  prefix: '#include <sys/types.h>\n#include <sys/time.h>',
  required: get_option('kqueue'),
)
if have_epoll
  cdata.set('USE_EPOLL', 1)
elif have_kqueue
  cdata.set('USE_KQUEUE', 1)
else
  error('Either epoll or kqueue is required')
endif

if cc.has_header(
  'sys/inotify.h',
  required: get_option('inotify'),
)
  cdata.set('USE_INOTIFY', 1)
endif

if cc.has_header_symbol(
  'sys/mman.h',
  'madvise',
  required: get_option('madvise'),
)
  cdata.set('USE_MADVISE', 1)
endif

if cc.has_header_symbol(
  'sys/mman.h',
  'mincore',
  required: get_option('mincore'),
)
  cdata.set('USE_MINCORE', 1)
  cdata.set10(
    'USE_MINCORE_UNSIGNED',
    cc.compiles(
      '''
      #include <sys/types.h>
      #include <sys/mman.h>
      void f() { mincore((char*)0, 0, (unsigned char*)0); }
      ''',
      name: 'mincore takes unsigned char*',
    ),
  )
endif

if cc.has_header_symbol('fcntl.h', 'posix_fadvise')
  cdata.set('USE_POSIX_FADVISE', 1)
endif

foreach f : [
  'accept4',
  'epoll_create1',
  'fallocate',
  'inotify_init1',
  'kqueue1',
  'pipe2',
  'posix_fallocate',
]
  if cc.has_function(f)
    cdata.set('HAVE_@0@'.format(f.to_upper()), 1)
  endif
endforeach

if get_option('execinfo').enabled()
  if cc.has_function('backtrace')
    execinfo_dep = dependency(
      '',
      required: false,
    )
  else
    execinfo_dep = cc.find_library('execinfo')
  endif
  cdata.set('HAVE_BACKTRACE', 1)
else
  execinfo_dep = cc.find_library(
    'execinfo',
    required: get_option('execinfo'),
  )
  if cc.has_function(
    'backtrace',
    required: get_option('execinfo'),
  ) or execinfo_dep.found()
    cdata.set('HAVE_BACKTRACE', 1)
  endif
endif

if cc.compiles('#include <pthread.h>\nint main(){pthread_setname_np("foo");}')
  cdata.set('HAS_PTHREAD_SETNAME_NP_DARWIN', 1)
elif cc.compiles(
  '#include <pthread.h>\nint main(){pthread_t t;pthread_setname_np(t,"foo");}',
)
  cdata.set('HAS_PTHREAD_SETNAME_NP_GENERIC', 1)
endif

# The default thread stack size of musl is too small.
if host_machine.system() == 'linux' and cc.get_define(
  '__GLIBC__',
  prefix: '#include <features.h>',
) == ''
  cdata.set('USE_PTHREAD_SETSTACKSIZE', 1)
  cdata.set('DEFAULT_PTHREAD_STACKSIZE', '(8 * 1024 * 1024)')
endif

configure_file(
  configuration: cdata,
  output: 'config.h',
)

subdir('src')

tests_opt = get_option('tests').disable_auto_if(meson.is_subproject())
cppunit_dep = dependency(
  'cppunit',
  required: tests_opt,
)
if cppunit_dep.found()
  subdir('test')
endif
