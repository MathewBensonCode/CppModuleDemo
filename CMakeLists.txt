cmake_minimum_required(VERSION 4.0 FATAL_ERROR)

set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_CXX_STANDARD 23)

set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD
    # This specific value changes as experimental support evolves. See
    # `Help/dev/experimental.rst` in the CMake source corresponding to
    # your CMake build for the exact value to use.
    "d0edc3af-4c50-42ea-a356-e2862fe7a444")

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

