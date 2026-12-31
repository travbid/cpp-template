cmake_minimum_required(VERSION 4.2)

project(cppsample VERSION 1.0.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)  # Use -std=c++17 instead of -std=gnu++17
set(CMAKE_CXX_VISIBILITY_PRESET hidden)
set(CMAKE_VISIBILITY_INLINES_HIDDEN YES)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CMAKE_COLOR_DIAGNOSTICS ON)

option(USE_STATIC_MSVC_RUNTIME "Link the static MSVC runtime (/MT) instead of the dynamic runtime (/MD)" ON)
option(USE_LTO "Enable Link-Time Optimization for Release builds" ON)
option(USE_LIBC++ "Add the compilation flag -stdlib=libc++" OFF)
option(BUILD_SHARED_LIBS "Build using shared libraries" OFF)
option(BUILD_TESTS "Build the tests" ${PROJECT_IS_TOP_LEVEL})

# https://www.kitware.com/cmake-and-the-default-build-type/
# Set a default build type if none was specified
set(default_build_type "Release")
if(${PROJECT_IS_TOP_LEVEL} AND NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
  message(STATUS "Setting build type to '${default_build_type}' as none was specified.")
  set(CMAKE_BUILD_TYPE "${default_build_type}" CACHE
    STRING "Choose the type of build." FORCE)
  # Set the possible values of build type for cmake-gui
  set_property(CACHE CMAKE_BUILD_TYPE PROPERTY STRINGS
    "Debug" "Release" "MinSizeRel" "RelWithDebInfo")
endif()

if(MSVC AND USE_STATIC_MSVC_RUNTIME)
  if(BUILD_SHARED_LIBS)
    message(FATAL_ERROR "Static MSVC runtime (/MT) is unsafe with BUILD_SHARED_LIBS=ON")
  endif()
  set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
endif()

if(MSVC)
  add_compile_options(/utf-8 /W4 /WX)
  add_compile_options($<$<AND:$<COMPILE_LANGUAGE:CXX>,$<VERSION_GREATER_EQUAL:$<CXX_COMPILER_VERSION>,19.10>>:/permissive->)
else()
  add_compile_options(-Wall -Wextra -Wpedantic)
  if(USE_LIBC++)
    add_compile_options($<$<COMPILE_LANGUAGE:CXX>:-stdlib=libc++>)
    add_link_options(-stdlib=libc++)
  endif()
endif()

if(USE_LTO)
  include(CheckIPOSupported)
  check_ipo_supported(RESULT ipo_result OUTPUT ipo_output)
  if(ipo_result)
    set(CMAKE_INTERPROCEDURAL_OPTIMIZATION TRUE)
    set(CMAKE_INTERPROCEDURAL_OPTIMIZATION_DEBUG FALSE)
    message(STATUS "Link-time Optimization enabled for release builds")
  else()
    message(FATAL_ERROR "IPO is not supported: ${ipo_output}")
  endif()
else()
message(STATUS "Link-time Optimization disabled")
endif()

add_subdirectory(src)

if(BUILD_TESTS)
  enable_testing()
  find_package(GTest CONFIG REQUIRED
    NO_DEFAULT_PATH
    PATHS ${CMAKE_BINARY_DIR}
  )
  add_subdirectory(test)
endif()
