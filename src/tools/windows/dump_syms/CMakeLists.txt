project(dump_syms)
cmake_minimum_required(VERSION 2.8)

set(CMAKE_AUTOMOC ON)
enable_language(CXX)


SET(DUMP_SYMS_SOURCES dump_syms.cc)


include_directories("$ENV{VSINSTALLDIR}/DIA SDK/include")
link_directories("$ENV{VSINSTALLDIR}/DIA SDK/lib")

add_executable(dump_syms ${DUMP_SYMS_SOURCES})
target_link_libraries(dump_syms common diaguids imagehlp)


