cmake_minimum_required(VERSION 3.15)
project(test_octomap LANGUAGES CXX)

find_package(octomap CONFIG REQUIRED)

add_executable(test_octomap test.cpp)
target_link_libraries(test_octomap PRIVATE octomap::octomap)

enable_testing()
add_test(NAME test_octomap COMMAND test_octomap)

# conda-forge/octomap-feedstock#27: deleting the last node must free the root
add_executable(test_delete_root delete_root.cpp)
target_link_libraries(test_delete_root PRIVATE octomap::octomap)
add_test(NAME test_delete_root COMMAND test_delete_root)

# The OctoMap 1.x CMake interface that consumers such as fcl, coal and dartsim
# still use (0003-keep-the-1x-cmake-interface.patch)
find_package(octomap 1.8.0 CONFIG REQUIRED)
if(NOT TARGET octomap OR NOT OCTOMAP_INCLUDE_DIRS)
  message(FATAL_ERROR "the OctoMap 1.x CMake interface is missing")
endif()
add_executable(test_1x_interface test.cpp)
target_link_libraries(test_1x_interface PRIVATE octomap)
add_test(NAME test_1x_interface COMMAND test_1x_interface)
