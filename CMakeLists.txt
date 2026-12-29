cmake_minimum_required(VERSION 3.16)

project(ThreadPool)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Threads REQUIRED)

add_executable(ThreadPool
    src/main.cpp
    src/Thread_Pool.cpp
)

target_include_directories(ThreadPool PRIVATE include)

target_link_libraries(ThreadPool PRIVATE Threads::Threads)