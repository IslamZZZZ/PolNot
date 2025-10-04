cmake_minimum_required(VERSION 3.28)
project(polnot LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(polnot_lib
    src/pn.cpp
)

target_include_directories(polnot_lib PUBLIC ${CMAKE_SOURCE_DIR}/include)

add_executable(pn_exx src/main.cpp)
target_link_libraries(pn_exx polnot_lib)