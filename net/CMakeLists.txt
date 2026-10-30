# VoidHammer/net — the family's networking: reaching devices, the sync engine,
# the radios. Moved here from Void Maiz on 2026-10-17 (okf/concepts/networking.md).
#
# Two targets, exactly the two Void Maiz had, with the same sources and flags:
#
#   voidhammer_reach   sockets, LAN facts, the multicast lock, the radio holiday
#                      and its loopback stand-in. Needs nothing of the family.
#                      (was voidmaiz_lan, plus radio.cpp from the voidmaiz base)
#   voidhammer_net     the sync engine over Void Palabra (Network, LanSession,
#                      RnsSession, the radio bridge). Needs `voidmaiz` (the Core
#                      wrapper and presence it carries) and Palabra.
#                      (was voidmaiz_net)
#
# NOT STANDALONE YET. It is built from Void Maiz's CMakeLists (which adds it when
# ../VoidHammer exists and keeps `voidmaiz_lan` / `voidmaiz_net` as aliases), or
# from a host that adds Void Maiz. A standalone Void Hammer build comes with the
# application. The code keeps its maiz:: names for now (okf Q10).
cmake_minimum_required(VERSION 3.20)
project(voidhammer_net CXX C)

if(NOT TARGET voidmaiz)
  message(FATAL_ERROR "voidhammer_net is built from Void Maiz's CMakeLists (it needs the `voidmaiz` target); "
                      "configure Void Maiz, or a host that adds it.")
endif()
# cJSON: one copy per process, Void Maiz's (byte-identical to Void Core's and Palabra's).
if(NOT VOIDMAIZ_VENDOR_DIR)
  message(FATAL_ERROR "VOIDMAIZ_VENDOR_DIR is not set (Void Maiz sets it before adding this directory)")
endif()

# ── reaching a device ────────────────────────────────────────────────────────
add_library(voidhammer_reach STATIC src/lan.cpp src/radio.cpp src/radio_loopback.cpp)
target_include_directories(voidhammer_reach PUBLIC include)
target_compile_features(voidhammer_reach PUBLIC cxx_std_20)
if(WIN32)
  target_link_libraries(voidhammer_reach PUBLIC iphlpapi ws2_32)
endif()
if(ANDROID)
  # the radio holiday's and the multicast lock's JNI (MaizActivity, MaizRadio:
  # the APK's Java still ships from Void Maiz's android/java)
  target_link_libraries(voidhammer_reach PUBLIC android log)
endif()
if(NOT MSVC)
  target_compile_options(voidhammer_reach PRIVATE -Wall -Wextra)
endif()

# ── the sync engine (Void Palabra) ───────────────────────────────────────────
set(VOIDHAMMER_HAVE_NET OFF)
set(VOIDHAMMER_HAVE_RNS OFF)
if(TARGET voidpalabra)
  add_library(voidhammer_net STATIC src/net.cpp src/lanlink.cpp)
  target_include_directories(voidhammer_net PUBLIC include PRIVATE "${VOIDMAIZ_VENDOR_DIR}")
  target_link_libraries(voidhammer_net PUBLIC voidmaiz voidhammer_reach voidpalabra::voidpalabra)
  target_compile_definitions(voidhammer_net PRIVATE CJSON_HIDE_SYMBOLS)
  if(TARGET voidpalabra_reticulum AND (NOT DEFINED MAIZ_RETICULUM OR MAIZ_RETICULUM))
    target_sources(voidhammer_net PRIVATE src/rnslink.cpp src/rnsradio.cpp)
    target_link_libraries(voidhammer_net PUBLIC voidpalabra::reticulum)
    # the old name first: hosts test it
    target_compile_definitions(voidhammer_net PUBLIC VOIDMAIZ_RETICULUM=1 VOIDHAMMER_RETICULUM=1)
    set(VOIDHAMMER_HAVE_RNS ON)
  endif()
  if(NOT MSVC)
    target_compile_options(voidhammer_net PRIVATE -Wall -Wextra)
  endif()
  set(VOIDHAMMER_HAVE_NET ON)
endif()
set(VOIDHAMMER_HAVE_NET ${VOIDHAMMER_HAVE_NET} PARENT_SCOPE)
set(VOIDHAMMER_HAVE_RNS ${VOIDHAMMER_HAVE_RNS} PARENT_SCOPE)

# ── tests: the ones that lived in Void Maiz, same names ─────────────────────
if(ANDROID OR IOS)
  return()
endif()
if(DEFINED MAIZ_BUILD_TESTS AND NOT MAIZ_BUILD_TESTS)
  return()
endif()

# add_test needs testing enabled in this directory too (a parent enabling it
# later does not reach a subdirectory added earlier)
enable_testing()

add_executable(maiz_lan_smoke tests/lan_smoke.cpp)
target_link_libraries(maiz_lan_smoke PRIVATE voidhammer_reach)
add_test(NAME lan_smoke COMMAND maiz_lan_smoke)

if(VOIDHAMMER_HAVE_NET)
  # Stage C: real Cores syncing through Void Palabra over an in-memory lossy wire.
  add_executable(maiz_net_smoke tests/net_smoke.cpp)
  target_link_libraries(maiz_net_smoke PRIVATE voidhammer_net)
  target_include_directories(maiz_net_smoke PRIVATE "${VOIDMAIZ_VENDOR_DIR}")
  add_test(NAME net_smoke COMMAND maiz_net_smoke)

  # the pipes: two Cores over real TCP sockets (loopback), join / Allow / Deny
  add_executable(maiz_lanlink_smoke tests/lanlink_smoke.cpp)
  target_link_libraries(maiz_lanlink_smoke PRIVATE voidhammer_net)
  target_include_directories(maiz_lanlink_smoke PRIVATE "${VOIDMAIZ_VENDOR_DIR}")
  add_test(NAME lanlink_smoke COMMAND maiz_lanlink_smoke)

  if(VOIDHAMMER_HAVE_RNS)
    # Reticulum over a radio (the loopback stand-in for Bluetooth LE), two processes
    add_executable(maiz_radio_smoke tests/radio_smoke.cpp)
    target_link_libraries(maiz_radio_smoke PRIVATE voidhammer_net)
    if(MINGW)
      target_link_options(maiz_radio_smoke PRIVATE -static)
    endif()
    add_test(NAME radio_smoke COMMAND maiz_radio_smoke)

    # the same session over Reticulum: host and joiners are separate PROCESSES
    add_executable(maiz_rnslink_smoke tests/rnslink_smoke.cpp)
    target_link_libraries(maiz_rnslink_smoke PRIVATE voidhammer_net)
    target_include_directories(maiz_rnslink_smoke PRIVATE "${VOIDMAIZ_VENDOR_DIR}")
    if(MINGW)
      # it starts itself as a child; a PATH holding another MinGW's libstdc++
      # would break the child at load (found in Void Palabra's peer, 2026-09-23)
      target_link_options(maiz_rnslink_smoke PRIVATE -static)
    endif()
    add_test(NAME rnslink_smoke COMMAND maiz_rnslink_smoke)
    set_tests_properties(rnslink_smoke PROPERTIES TIMEOUT 180)
  endif()
endif()
