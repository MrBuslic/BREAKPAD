project(exception_handler)
cmake_minimum_required(VERSION 2.8)

set(CMAKE_AUTOMOC ON)
enable_language(CXX)


SET(EXCEPTION_HANDLER_HEADERS exception_handler.h)
SET(EXCEPTION_HANDLER_SOURCES exception_handler.cc)

add_library(exception_handler  ${EXCEPTION_HANDLER_HEADERS} ${EXCEPTION_HANDLER_SOURCES})


