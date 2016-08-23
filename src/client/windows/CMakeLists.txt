project(breakpad_client)
cmake_minimum_required(VERSION 2.8)

set(CMAKE_AUTOMOC ON)
enable_language(CXX)

add_definitions(-DUNICODE)
add_definitions(-D_UNICODE)

include_directories(${breakpad_client_SOURCE_DIR}/../../)

add_subdirectory(crash_generation)
add_subdirectory(handler)
add_subdirectory(sender)



SET(COMMON_SOURCES ../../common/windows/guid_string.cc  ../../common/windows/guid_string.h ../../common/windows/http_upload.cc
	        ../../common/windows/http_upload.h ../../common/windows/string_utils.cc  )

add_library(common  ${COMMON_SOURCES})


add_custom_target(build_breakpad)

add_dependencies(build_breakpad common)
add_dependencies(build_breakpad crash_generation_server)
add_dependencies(build_breakpad crash_generation_client)
add_dependencies(build_breakpad exception_handler)
add_dependencies(build_breakpad crash_report_sender)


