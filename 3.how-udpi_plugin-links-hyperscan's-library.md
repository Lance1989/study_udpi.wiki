## 1 udpi_plugin depends on hyperscan
* udp_plugin depends on hyperscan 5.3.0
* udp_plugin needs to link libhs.so & libhs_runtime.so

## 2 udpi_plugin 's CMakeList.txt
* udpi_plugin uses CMake to build this udpi_plugin.so
* on top dir, there is a file named CMakeList.txt which we will talk about later
> in this CMakeList.txt, we can see how to find hyperscan's header file and lib
> we use find_path/find_library to find where it is
> we use include_directories to tell compiler where the header files are
```shell
message(STATUS "Looking for Hyperscan")
find_path(HYPERSCAN_INCLUDE_DIR NAMES hs/hs.h)
find_library(HYPERSCAN_LIB1 NAMES hs)
find_library(HYPERSCAN_LIB2 NAMES hs_runtime)
set (HYPERSCAN_LIB ${HYPERSCAN_LIB1} ${HYPERSCAN_LIB2})
if(HYPERSCAN_INCLUDE_DIR AND HYPERSCAN_LIB)
  include_directories(${HYPERSCAN_INCLUDE_DIR})
  message(STATUS "Found Hyperscan in ${HYPERSCAN_INCLUDE_DIR}")
else()
  message(WARNING "-- Hyperscan not found - dpi_plugin disabled")
endif()
```
> we can see how to link hyperscan's lib with udp_plugin
> target_link_libraries is import!
```shell
add_library(udpi_plugin SHARED
    ${UDPI_PLUGIN_FILES}
    ${UDPI_API_GENERATED_FILES}
    ${UDPI_VAPI_GENERATED_FILES})
target_link_libraries(udpi_plugin ${HYPERSCAN_LIB})

```
 