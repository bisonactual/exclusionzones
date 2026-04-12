add_library(exclusion_zones INTERFACE)
target_sources(exclusion_zones INTERFACE ${CMAKE_CURRENT_LIST_DIR}/exclusion_zones.c)
target_include_directories(exclusion_zones INTERFACE ${CMAKE_CURRENT_LIST_DIR})
