project(breakpad)
cmake_minimum_required(VERSION 2.8)

set(CMAKE_AUTOMOC ON)
enable_language(CXX)

add_definitions(-DUNICODE)
add_definitions(-D_UNICODE)

include_directories(${breakpad_SOURCE_DIR})

include_directories(${breakpad_SOURCE_DIR}/../../)

add_subdirectory(client/windows)
add_subdirectory(common/windows)
add_subdirectory(processor)
add_subdirectory(third_party/libdisasm)
add_subdirectory(tools/windows/dump_syms)


add_custom_target(build_breakpad)

add_dependencies(build_breakpad common)
add_dependencies(build_breakpad crash_generation_server)
add_dependencies(build_breakpad crash_generation_client)
add_dependencies(build_breakpad exception_handler)
add_dependencies(build_breakpad crash_report_sender)

add_dependencies(build_breakpad minidump_dump)
add_dependencies(build_breakpad minidump_stackwalk)

add_dependencies(build_breakpad dump_syms)


add_dependencies(processor libdisasm)
add_dependencies(dump_syms common)