
option(BUILD_SHARED_LIBS "Build using shared libraries" OFF)

set(cppsample_headers
  ../include/add.hpp
  ../include/sub.hpp
)

set(cppsample_sources
  add.cpp
  sub.cpp
  ${cppsample_headers}
)

if(BUILD_SHARED_LIBS)
  add_library(cppsample SHARED ${cppsample_sources})
else()
  add_library(cppsample STATIC ${cppsample_sources})
endif()

add_library(trav::cppsample ALIAS cppsample)

target_include_directories(cppsample
  PUBLIC ${PROJECT_SOURCE_DIR}/include
  PUBLIC ${CMAKE_BINARY_DIR}/src
)

include(GenerateExportHeader)
generate_export_header(cppsample)

set_property(TARGET cppsample
  PROPERTY PUBLIC_HEADER
    ${cppsample_headers}
    ${CMAKE_CURRENT_BINARY_DIR}/cppsample_export.h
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
  PUBLIC_HEADER DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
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
