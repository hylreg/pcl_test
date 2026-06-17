cmake_minimum_required(VERSION 3.10)
project(pcl_tests VERSION 1.0 LANGUAGES CXX)

# C++ standard
set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# ---------------------------------------------------------------------------
# Find PCL
# ---------------------------------------------------------------------------
find_package(PCL REQUIRED)
include_directories(${PCL_INCLUDE_DIRS})
link_directories(${PCL_LIBRARY_DIRS})
add_definitions(${PCL_DEFINITIONS})

# PCL source dir (originally points into the PCL source tree; repoint here)
set(PCL_SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}")

# ---------------------------------------------------------------------------
# Find GTest
# ---------------------------------------------------------------------------
find_package(GTest REQUIRED)
include_directories(SYSTEM ${GTEST_INCLUDE_DIRS})

# Build gtest as a static library (emulates PCL's pcl_gtest)
if(NOT TARGET GTest::GTest)
  add_library(pcl_gtest STATIC IMPORTED)
  set_target_properties(pcl_gtest PROPERTIES
    IMPORTED_LOCATION "${GTEST_LIBRARIES}"
    INTERFACE_INCLUDE_DIRECTORIES "${GTEST_INCLUDE_DIRS}")
else()
  add_library(pcl_gtest INTERFACE)
  target_link_libraries(pcl_gtest INTERFACE GTest::GTest GTest::Main)
endif()

# Include our gtest compatibility header
target_include_directories(pcl_gtest INTERFACE "${CMAKE_CURRENT_SOURCE_DIR}/include")

# ---------------------------------------------------------------------------
# PCL CMake macro compatibility layer
# ---------------------------------------------------------------------------

# PCL_SET_TEST_DEPENDENCIES - defines SUBSYS_DEPS from module name
macro(PCL_SET_TEST_DEPENDENCIES VAR NAME)
  set(${VAR} ${NAME})
endmacro()

# PCL_SUBSYS_OPTION - option to enable/disable a subsystem
macro(PCL_SUBSYS_OPTION VAR NAME DESC DEFAULT)
  option(BUILD_${NAME} ${DESC} ${DEFAULT})
  set(${VAR} BUILD_${NAME})
endmacro()

# PCL_SUBSYS_DEPEND - checks deps before building a subsystem
macro(PCL_SUBSYS_DEPEND)
  # In standalone mode, always allow building; real dep checks are in
  # find_package(PCL) above.
  set(build ON)
endmacro()

# PCL_ADD_TEST - register a test executable with CTest
macro(PCL_ADD_TEST TEST_NAME EXE_NAME)
  set(options "")
  set(oneValueArgs "")
  set(multiValueArgs FILES LINK_WITH ARGUMENTS)
  cmake_parse_arguments(PCL_ADD_TEST "${options}" "${oneValueArgs}" "${multiValueArgs}" ${ARGN})

  add_executable(${EXE_NAME} ${PCL_ADD_TEST_FILES})
  target_link_libraries(${EXE_NAME} ${PCL_ADD_TEST_LINK_WITH} ${PCL_LIBRARIES})
  target_include_directories(${EXE_NAME} PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
    ${PCL_INCLUDE_DIRS})

  add_test(NAME ${TEST_NAME} COMMAND ${EXE_NAME} ${PCL_ADD_TEST_ARGUMENTS})
  set_target_properties(${EXE_NAME} PROPERTIES FOLDER "Tests")
endmacro()

# PCL_ADD_COMPILETIME_AND_RUNTIME_TEST - dual compile/runtime test
macro(PCL_ADD_COMPILETIME_AND_RUNTIME_TEST TEST_NAME EXE_NAME)
  set(options "")
  set(oneValueArgs "")
  set(multiValueArgs FILES LINK_WITH)
  cmake_parse_arguments(_PCL "${options}" "${oneValueArgs}" "${multiValueArgs}" ${ARGN})

  # Runtime variant
  add_executable(${EXE_NAME} ${_PCL_FILES})
  target_link_libraries(${EXE_NAME} ${_PCL_LINK_WITH} ${PCL_LIBRARIES})
  target_include_directories(${EXE_NAME} PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
    ${PCL_INCLUDE_DIRS})
  target_compile_definitions(${EXE_NAME} PRIVATE PCL_RUN_TESTS_AT_COMPILE_TIME=false)
  add_test(NAME ${TEST_NAME} COMMAND ${EXE_NAME})
  set_target_properties(${EXE_NAME} PROPERTIES FOLDER "Tests")

  # Compile-time variant
  add_executable(${EXE_NAME}_compile ${_PCL_FILES})
  target_link_libraries(${EXE_NAME}_compile ${_PCL_LINK_WITH} ${PCL_LIBRARIES})
  target_include_directories(${EXE_NAME}_compile PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
    ${PCL_INCLUDE_DIRS})
  target_compile_definitions(${EXE_NAME}_compile PRIVATE PCL_RUN_TESTS_AT_COMPILE_TIME=true)
  add_test(NAME ${TEST_NAME}_compile COMMAND ${EXE_NAME}_compile)
  set_target_properties(${EXE_NAME}_compile PROPERTIES FOLDER "Tests")
endmacro()

# ---------------------------------------------------------------------------
# Project include
# ---------------------------------------------------------------------------
include_directories("${CMAKE_CURRENT_SOURCE_DIR}/include")

# ---------------------------------------------------------------------------
# Options
# ---------------------------------------------------------------------------
option(PCL_DISABLE_VISUALIZATION_TESTS "Disable visualization tests" OFF)
option(PCL_DISABLE_GPU_TESTS "Disable GPU tests" ON)

# ---------------------------------------------------------------------------
# Module build flags (emulate PCL's BUILD_<module> variables)
# ---------------------------------------------------------------------------
set(BUILD_io ON)
set(BUILD_features ON)
set(BUILD_filters ON)
set(BUILD_keypoints ON)
set(BUILD_sample_consensus ON)

# ---------------------------------------------------------------------------
# CTest setup
# ---------------------------------------------------------------------------
enable_testing()

set(PCL_CTEST_ARGUMENTS "")

if(MSVC)
  set(PCL_CTEST_ARGUMENTS ${PCL_CTEST_ARGUMENTS} -C $<$<CONFIG:Debug>:Debug>$<$<CONFIG:Release>:Release>)
endif()

set(EXCLUDE_TESTS "")

if(PCL_DISABLE_VISUALIZATION_TESTS)
  list(APPEND EXCLUDE_TESTS visualization)
endif()

if(PCL_DISABLE_GPU_TESTS)
  list(APPEND EXCLUDE_TESTS gpu)
endif()

if(EXCLUDE_TESTS)
  message(STATUS "Tests excluded: ${EXCLUDE_TESTS}")
  string(REPLACE ";" "|" EXCLUDE_TESTS_REGEX "${EXCLUDE_TESTS}")
  set(PCL_CTEST_ARGUMENTS ${PCL_CTEST_ARGUMENTS} -E "(${EXCLUDE_TESTS_REGEX})")
endif()

add_custom_target(tests "${CMAKE_CTEST_COMMAND}" ${PCL_CTEST_ARGUMENTS} -V -T Test VERBATIM USES_TERMINAL)
set_target_properties(tests PROPERTIES FOLDER "Tests")

# ---------------------------------------------------------------------------
# Test subdirectories
# ---------------------------------------------------------------------------
add_subdirectory(2d)
add_subdirectory(common)
add_subdirectory(features)
add_subdirectory(filters)
add_subdirectory(geometry)

if(NOT PCL_DISABLE_GPU_TESTS)
  add_subdirectory(gpu)
endif()

add_subdirectory(io)
add_subdirectory(kdtree)
add_subdirectory(keypoints)
add_subdirectory(ml)
add_subdirectory(people)
add_subdirectory(octree)
add_subdirectory(outofcore)
add_subdirectory(recognition)
add_subdirectory(registration)
add_subdirectory(search)
add_subdirectory(surface)
add_subdirectory(segmentation)
add_subdirectory(sample_consensus)

if(NOT PCL_DISABLE_VISUALIZATION_TESTS)
  add_subdirectory(visualization)
endif()
