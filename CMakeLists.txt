cmake_minimum_required(VERSION 3.28 FATAL_ERROR)

set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_CXX_STANDARD 20)

project(CppAfricaModules CXX)

add_executable(Hello_World)
target_sources(Hello_World PUBLIC FILE_SET example TYPE CXX_MODULES 
    FILES 
    M_module.cpp
    interface_part_module.cpp
    impl_part_module.cpp

    PRIVATE
    impl_module.cpp
    main.cpp
)

