project(sender)
cmake_minimum_required(VERSION 2.8)

set(CMAKE_AUTOMOC ON)
enable_language(CXX)

SET(SENDER_SOURCES google_crash_report_sender.cc)

add_library(crash_report_sender  ${SENDER_SOURCES})


