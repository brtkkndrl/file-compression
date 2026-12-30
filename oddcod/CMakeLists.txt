cmake_minimum_required(VERSION 3.16)

project(odd_coding_lib CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)
FetchContent_Declare(
  googletest
  GIT_REPOSITORY https://github.com/google/googletest.git
  GIT_TAG        v1.17.0
)
FetchContent_MakeAvailable(googletest)

add_library(oddcod)

target_include_directories(oddcod PUBLIC include .)

target_compile_options(oddcod PRIVATE -Werror -Wall -Wextra -O2)

file(GLOB ODDCOD_SRC src/*.cpp)

target_sources(oddcod PRIVATE ${ODDCOD_SRC})

enable_testing()
add_executable(unit_tests)
target_compile_options(unit_tests PRIVATE -Werror -Wall -Wextra)
target_link_libraries(unit_tests PRIVATE oddcod GTest::gtest)
target_sources(unit_tests PRIVATE  unit_tests.cpp)
add_test(NAME unit_tests COMMAND unit_tests)

