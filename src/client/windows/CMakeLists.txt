project(breakpad_client)
cmake_minimum_required(VERSION 2.8)

set(CMAKE_AUTOMOC ON)
enable_language(CXX)

add_definitions(-DUNICODE)
add_definitions(-D_UNICODE)


add_subdirectory(crash_generation)
add_subdirectory(handler)
add_subdirectory(sender)

