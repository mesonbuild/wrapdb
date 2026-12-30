project(
  'verdictan',
  'c',
  version: '0.1.2',
  license: 'MIT',
  meson_version: '>=0.56.0',
  default_options: ['c_std=c11'],
)

curl_dep = dependency('libcurl')
verdictan_lib = static_library(
  'verdictan',
  'c/verdictan.c',
  'c/bindings.c',
  dependencies: curl_dep,
  install: true,
)

install_headers(
  'c/verdictan.h',
  subdir: 'verdictan/c',
)
install_headers(
  'cpp/verdictan.hpp',
  subdir: 'verdictan/cpp',
)

verdictan_dep = declare_dependency(
  link_with: verdictan_lib,
  dependencies: curl_dep,
  include_directories: include_directories('c', 'cpp'),
)
meson.override_dependency('verdictan', verdictan_dep)

import('pkgconfig').generate(
  verdictan_lib,
  description: 'C and C++ clients for the Verdictan gateway and API',
  url: 'https://verdictan.com/docs/api/',
  subdirs: ['verdictan/c', 'verdictan/cpp'],
  requires: 'libcurl',
)
