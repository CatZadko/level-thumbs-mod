cmake_minimum_required(VERSION 3.21)
project(LevelThumbnails VERSION 2.6.1 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_VISIBILITY_PRESET hidden)

if(NOT WIN32 OR NOT CMAKE_SIZEOF_VOID_P EQUAL 8)
    message(FATAL_ERROR "Select a 64-bit Windows toolchain for the GD 2.2091 port.")
endif()

if(NOT DEFINED ENV{GEODE_SDK})
    message(FATAL_ERROR "Set GEODE_SDK to the directory containing Geode SDK v6.2.0.")
endif()

file(GLOB_RECURSE SOURCES CONFIGURE_DEPENDS src/*.cpp)
add_library(${PROJECT_NAME} SHARED ${SOURCES})
add_subdirectory("$ENV{GEODE_SDK}" "${CMAKE_CURRENT_BINARY_DIR}/geode")

# Give the Windows linker separate sections for unused GD bindings.
if(CMAKE_CXX_COMPILER_ID STREQUAL "Clang" AND CMAKE_CXX_COMPILER_FRONTEND_VARIANT STREQUAL "GNU")
    target_compile_options(GeodeBindings PRIVATE -ffunction-sections -fdata-sections)
endif()

file(READ "${CMAKE_CURRENT_SOURCE_DIR}/mod.json" MOD_JSON_CONTENTS)
string(JSON MOD_VERSION GET "${MOD_JSON_CONTENTS}" version)
target_compile_definitions(${PROJECT_NAME} PRIVATE MOD_VERSION="${MOD_VERSION}")

# Argon 2 and ImagePlus export their own Windows import libraries.
setup_geode_mod(${PROJECT_NAME})
