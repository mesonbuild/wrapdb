test_incdirs = include_directories('.', '..', '../src')

test_common = static_library(
  'test_common',
  'main.cc',
  'helpers/mock_function.cc',
  'helpers/network.cc',
  'helpers/progress_listener.cc',
  'helpers/protectors.cc',
  'helpers/test_fixture.cc',
  'helpers/test_main_thread.cc',
  'helpers/test_thread.cc',
  'helpers/tracker_test.cc',
  include_directories: test_incdirs,
  dependencies: [cppunit_dep, execinfo_dep],
)

tests = {
  'protocol': files(
    'protocol/test_buffered_messages.cc',
    'protocol/test_download_slot_rotation.cc',
    'protocol/test_extensions.cc',
    'protocol/test_idle_peers.cc',
    'protocol/test_peer_redial.cc',
    'protocol/test_pex_added6.cc',
    'protocol/test_pex_unroutable.cc',
    'protocol/test_upload_slot_rotation.cc',
  ),
  'torrent_net': files(
    'torrent/net/test_address_info.cc',
    'torrent/net/test_fd.cc',
    'torrent/net/test_socket_address.cc',
    'torrent/net/test_socket_address_key.cc',
  ),
  'torrent_runtime': files(
    'torrent/runtime/test_download_manager.cc',
    'torrent/runtime/test_network_config.cc',
    'torrent/runtime/test_network_manager.cc',
    'torrent/runtime/test_socket_manager.cc',
  ),
  'torrent_utils': files(
    'torrent/utils/directory_events_test.cc',
    'torrent/utils/test_extents.cc',
    'torrent/utils/test_limited_vector.cc',
    'torrent/utils/test_linked_unordered_set.cc',
    'torrent/utils/test_log.cc',
    'torrent/utils/test_log_buffer.cc',
    'torrent/utils/test_option_strings.cc',
    'torrent/utils/test_queue_buckets.cc',
    'torrent/utils/test_rate.cc',
    'torrent/utils/test_thread_base.cc',
    'torrent/utils/test_uri_parser.cc',
  ),
  'torrent': files(
    'torrent/object_static_map_test.cc',
    'torrent/object_stream_test.cc',
    'torrent/object_test.cc',
    'torrent/object_test_utils.cc',
    'torrent/test_connection_list.cc',
    'torrent/test_dht_controller.cc',
    'torrent/test_dht_router.cc',
    'torrent/test_string_utf8.cc',
    'torrent/test_torrent.cc',
    'torrent/test_tracker_controller.cc',
    'torrent/test_tracker_controller_features.cc',
    'torrent/test_tracker_controller_requesting.cc',
    'torrent/test_tracker_list.cc',
    'torrent/test_tracker_list_features.cc',
    'torrent/test_tracker_timeout.cc',
  ),
  'data': files(
    'data/test_block.cc',
    'data/test_chunk.cc',
    'data/test_chunk_list.cc',
    'data/test_file_manager.cc',
    'data/test_hash_check_queue.cc',
    'data/test_hash_queue.cc',
  ),
  'net': files(
    'net/test_curl_get.cc',
    'net/test_event_fd.cc',
    'net/test_listen.cc',
    'net/test_udns_parse.cc',
    'net/test_udns_resolver.cc',
    'net/test_udns_stdrr.cc',
  ),
  'tracker': files(
    'tracker/test_tracker_http.cc',
    'tracker/test_udp_router.cc',
  ),
  'misc': files(
    'dht/test_dht_announce_walk.cc',
    'dht/test_dht_bucket.cc',
    'dht/test_dht_ipv6.cc',
    'protocol/test_pex_added6.cc',
    'protocol/test_protocol_buffer.cc',
    'protocol/test_request_list.cc',
    'rak/ranges_test.cc',
  ),
}

# This defines its own versions of internal symbols, which conflict with the real
# ones in a static library.
if get_option('default_library') != 'static'
  tests += {
    'data': tests['data'] + files('data/test_file_list.cc'),
  }
endif

# The static libraries provide the internal symbols that libtorrent does not
# export.
foreach name, sources : tests
  test(
    name,
    executable(
      'test_@0@'.format(name),
      sources,
      include_directories: test_incdirs,
      link_with: [libtorrent, torrent_other, torrent_torrent],
      link_whole: test_common,
      dependencies: [
        atomic_dep,
        cppunit_dep,
        curl_dep,
        execinfo_dep,
        socket_deps,
        ssl_dep,
        thread_dep,
        zlib_dep,
      ],
    ),
    timeout: 300,
  )
endforeach
