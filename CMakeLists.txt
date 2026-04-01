cmake_minimum_required(VERSION 3.20)

# When included via add_subdirectory(), this project() call is subordinate
# to the parent. When built standalone, it acts as the top-level project.
project(UnitTest C)

# ---------------------------------------------------------------------------
# UnitTest interface library (header-only)
# ---------------------------------------------------------------------------
add_library(unittest INTERFACE)

target_include_directories(unittest INTERFACE
    ${CMAKE_CURRENT_SOURCE_DIR}/framework
)

# ---------------------------------------------------------------------------
# unittest_add_tests() — reusable test auto-discovery function
# ---------------------------------------------------------------------------
# Discovers app source files and matches them to test_*.c files, creating
# one executable per source/test pair. This is the same pattern used by
# TP-GSE, extracted for reuse.
#
# Usage in a project's test/CMakeLists.txt:
#
#   include(${UNITTEST_PATH}/cmake/UnitTestDiscovery.cmake)  # if not via add_subdirectory
#   unittest_add_tests(
#       APP_SOURCE_DIR  "${CMAKE_CURRENT_SOURCE_DIR}/../app/source"
#       TEST_SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/source"
#       IGNORE_FILES    "Main.c" "hal/Fail.c"
#       EXTRA_SOURCES_route "route/RouteMap.c"
#       MODULE_FILTER   "${MODULE_FILTER}"
#   )
#
# See cmake/UnitTestDiscovery.cmake for the full implementation.
