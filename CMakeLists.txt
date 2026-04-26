cmake_minimum_required(VERSION 3.20)
project(${SKBUILD_PROJECT_NAME} VERSION ${SKBUILD_PROJECT_VERSION} LANGUAGES C CXX)

set(BUILD_SHARED_LIBS OFF)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED TRUE)

message(STATUS "Building ${SKBUILD_PROJECT_NAME} for ${CMAKE_SYSTEM_PROCESSOR}")

# --- Setup include folders ----------------------------------------------------

set_property(GLOBAL PROPERTY PYTHON_EXTENSIONS_SOURCE_DIR ${CMAKE_CURRENT_SOURCE_DIR}/src)
set(CYTHON_HEADERS_DIR ${CMAKE_CURRENT_LIST_DIR}/include)

# --- Add global C++ flags -----------------------------------------------------

include(CheckCXXCompilerFlag)

check_cxx_compiler_flag(-funroll-loops HAVE_UNROLL_LOOPS)
if(HAVE_UNROLL_LOOPS)
    add_compile_options(-funroll-loops)
endif()

if(WIN32)
    add_definitions(-D_WIN32)
endif()

# NO_PROFILE_PAR disables ParAlignSeqProf / ParAlignProfProf.  Those routines
# distribute a single DP kernel across n_threads ATP workers and then spin in
# busy_wait() on the main thread.  On a machine where n_threads == n_cores the
# combination of n_threads spinning ATP workers + 1 spinning main thread causes
# spin-lock starvation and can make small-dataset alignment (e.g., adeno_fiber
# with refine=ON) up to 12× slower.  The outer CProfileQueue parallelism
# (which distributes whole profile merges across worker threads) is sufficient
# and does not suffer from this oversubscription problem.
add_definitions(-DNO_PROFILE_PAR)

# --- LTO (Link-Time Optimization) ---------------------------------------------

include(CheckIPOSupported)
check_ipo_supported(RESULT _ipo_supported OUTPUT _ipo_output)
if(_ipo_supported)
    message(STATUS "LTO/IPO supported - enabling for Release builds")
    set(CMAKE_INTERPROCEDURAL_OPTIMIZATION_RELEASE TRUE)
else()
    message(STATUS "LTO/IPO not supported: ${_ipo_output}")
endif()

# --- Native architecture tuning (opt-in, not suitable for redistribution) -----

option(FAMSA_NATIVE_ARCH "Optimize for the host CPU (do not use for redistributed wheels)" OFF)
if(FAMSA_NATIVE_ARCH)
    check_cxx_compiler_flag(-march=native HAVE_MARCH_NATIVE)
    if(HAVE_MARCH_NATIVE)
        message(STATUS "FAMSA_NATIVE_ARCH: adding -march=native")
        add_compile_options(-march=native)
    endif()
endif()

# --- Add scripts for Cython ---------------------------------------------------

include("src/scripts/cmake/FindAVX1.cmake")
include("src/scripts/cmake/FindAVX2.cmake")
include("src/scripts/cmake/FindAVX512.cmake")
include("src/scripts/cmake/FindNEON.cmake")
include("src/scripts/cmake/FindPOPCNT.cmake")
include("src/scripts/cmake/FindSSE2.cmake")
include("src/scripts/cmake/FindSSE4.cmake")
include("src/scripts/cmake/CythonExtension.cmake")

# --- Compile code -------------------------------------------------------------

add_subdirectory("src")
