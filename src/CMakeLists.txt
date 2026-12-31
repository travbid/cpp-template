
set(cppsample_sources
  add.cpp
  sub.cpp
)

if(BUILD_SHARED_LIBS)
  add_library(cppsample SHARED ${cppsample_sources})
else()
  add_library(cppsample STATIC ${cppsample_sources})
endif()

add_library(trav::cppsample ALIAS cppsample)

include(GenerateExportHeader)
generate_export_header(cppsample
  EXPORT_FILE_NAME "${CMAKE_CURRENT_BINARY_DIR}/include/cppsample_export.h"
)

target_sources(cppsample
  PUBLIC
    FILE_SET HEADERS
      BASE_DIRS
        "${PROJECT_SOURCE_DIR}/include"
        "${CMAKE_CURRENT_BINARY_DIR}/include"
      FILES
        "${PROJECT_SOURCE_DIR}/include/add.hpp"
        "${PROJECT_SOURCE_DIR}/include/sub.hpp"
        "${CMAKE_CURRENT_BINARY_DIR}/include/cppsample_export.h"
)

set_target_properties(
  cppsample PROPERTIES
  SOVERSION ${PROJECT_VERSION_MAJOR}
  VERSION   ${PROJECT_VERSION}
)

# https://www.youtube.com/watch?v=m0DwB4OvDXk
include(GNUInstallDirs)
install(TARGETS cppsample
  RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    COMPONENT cppsample_Runtime
  LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    COMPONENT cppsample_Runtime
    NAMELINK_COMPONENT cppsample_Development
  ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    COMPONENT cppsample_Development
  FILE_SET HEADERS DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
    COMPONENT cppsample_Development
)

add_executable(main main.cpp)
target_link_libraries(main PRIVATE cppsample)

if(APPLE)
  set_target_properties(main PROPERTIES INSTALL_RPATH "@loader_path/../${CMAKE_INSTALL_LIBDIR}")
elseif(UNIX)
  set_target_properties(main PROPERTIES INSTALL_RPATH "$ORIGIN/../${CMAKE_INSTALL_LIBDIR}")
endif()

install(TARGETS main
  RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    COMPONENT main
)
