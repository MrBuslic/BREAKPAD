project(dump_syms)
cmake_minimum_required(VERSION 2.8)

set(CMAKE_AUTOMOC ON)
enable_language(CXX)


SET(DUMP_SYMS_SOURCES dump_syms.cc)


add_executable(dump_syms ${DUMP_SYMS_SOURCES})
target_link_libraries(dump_syms dwarf common_common common)


