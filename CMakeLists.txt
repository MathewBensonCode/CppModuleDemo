cmake_minimum_required(VERSION 3.15 FATAL_ERROR)

set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_EXTENSIONS OFF)

project(CppAfricaModules CXX)

add_executable(Hello_World_Headers)
target_sources(
    Hello_World_Headers 
  PRIVATE 
    header_main.cpp 
    hello_implementation.cpp
    world_implementation.cpp
)

#target_include_directories(Hello_World_Headers PRIVATE .)
