set(SUBSYS_NAME tests_visualization)
set(SUBSYS_DESC "Point cloud library visualization module unit tests")
PCL_SET_TEST_DEPENDENCIES(SUBSYS_DEPS visualization)
set(OPT_DEPS features) # module does not depend on these

PCL_SUBSYS_OPTION(build "${SUBSYS_NAME}" "${SUBSYS_DESC}" ON)
PCL_SUBSYS_DEPEND(build NAME ${SUBSYS_NAME} DEPS ${SUBSYS_DEPS} OPT_DEPS ${OPT_DEPS})

if(NOT build)
  return()
endif()

if(BUILD_features)
  # Original: requires DISPLAY on UNIX; on macOS set ENV{DISPLAY} if not present
  if(APPLE AND NOT DEFINED ENV{DISPLAY})
    set(ENV{DISPLAY} ":0")
  endif()
  PCL_ADD_TEST(a_visualization_test test_visualization
               FILES test_visualization.cpp
               LINK_WITH pcl_gtest pcl_io pcl_visualization pcl_features
               ARGUMENTS "${PCL_SOURCE_DIR}/bunny.pcd")
endif()
