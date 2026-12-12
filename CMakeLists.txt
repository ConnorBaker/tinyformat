cmake_minimum_required(VERSION 3.14)
project(tinyformat LANGUAGES CXX)
include(GNUInstallDirs)

add_library(tinyformat INTERFACE)
target_compile_features(tinyformat INTERFACE cxx_std_11)
target_include_directories(tinyformat INTERFACE
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

# Keep the multiple-translation-unit check. Do not impose warnings-as-errors
# or a dependency on Boost on consumers of this header.
include(CTest)
if(BUILD_TESTING)
    file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/_empty.cpp" "#include \"tinyformat.h\"\n")
    add_executable(tinyformat_test tinyformat_test.cpp "${CMAKE_CURRENT_BINARY_DIR}/_empty.cpp")
    target_link_libraries(tinyformat_test PRIVATE tinyformat)
    if(MSVC)
        target_compile_options(tinyformat_test PRIVATE /W4 /WX)
    else()
        target_compile_options(tinyformat_test PRIVATE -Wall -Werror)
    endif()
    add_test(NAME tinyformat_test COMMAND tinyformat_test)
endif()

option(COMPILE_SPEED_TEST "Build the optional Boost.Format comparison" OFF)
if(COMPILE_SPEED_TEST)
    find_package(Boost REQUIRED)
    add_executable(tinyformat_speed_test tinyformat_speed_test.cpp)
    target_link_libraries(tinyformat_speed_test PRIVATE tinyformat Boost::boost)
endif()

set(tinyformat_cmake_dir "${CMAKE_INSTALL_LIBDIR}/cmake/tinyformat")
install(TARGETS tinyformat EXPORT tinyformatTargets)
install(FILES tinyformat.h DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}")
install(FILES tinyformatConfig.cmake DESTINATION "${tinyformat_cmake_dir}")
install(EXPORT tinyformatTargets FILE tinyformatTargets.cmake
        DESTINATION "${tinyformat_cmake_dir}")
