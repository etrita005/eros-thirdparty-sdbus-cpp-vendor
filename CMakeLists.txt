cmake_minimum_required(VERSION 3.16)
project(sdbus-cpp-vendor VERSION 1.5.0)

include(ExternalProject)

ExternalProject_Add(sdbus-cpp
    GIT_REPOSITORY https://gitee.com/posstar/sdbus-cpp.git
    GIT_TAG v1.5.0
    CMAKE_ARGS
        -DCMAKE_TOOLCHAIN_FILE=${CMAKE_TOOLCHAIN_FILE}
        -DCMAKE_BUILD_TYPE=${CMAKE_BUILD_TYPE}
        -DBUILD_SHARED_LIBS=ON
    INSTALL_COMMAND ""
)
