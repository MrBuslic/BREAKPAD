project(crash_generation)
cmake_minimum_required(VERSION 2.8)

set(CMAKE_AUTOMOC ON)
enable_language(CXX)

SET(CRASH_SERVER_HEADERS client_info.h crash_generation_client.h crash_generation_server.h minidump_generator.h)
SET(CRASH_SERVER_SOURCES client_info.cc crash_generation_server.cc minidump_generator.cc)

SET(CRASH_CLIENT_HEADERS crash_generation_client.h crash_generation_server.h)
SET(CRASH_CLIENT_SOURCES crash_generation_client.cc)

add_library(crash_generation_server  ${MY_WIN_FLAG}  ${CRASH_SERVER_HEADERS} ${CRASH_SERVER_SOURCES})
add_library(crash_generation_client  ${MY_WIN_FLAG}  ${CRASH_CLIENT_HEADERS} ${CRASH_CLIENT_SOURCES})


