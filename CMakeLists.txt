cmake_minimum_required(VERSION 3.30)
project(mods VERSION 0.1.0 LANGUAGES C CXX)
set(CMAKE_CXX_STANDARD 26)

add_library(mods_lib)
target_sources(mods_lib
  PUBLIC
    FILE_SET all_my_modules TYPE CXX_MODULES 
    FILES
      src/dd.cppm
)

add_executable(mods main.cpp)

target_link_libraries(mods PUBLIC mods_lib)

