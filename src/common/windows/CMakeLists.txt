project(breakpad_common)
cmake_minimum_required(VERSION 2.8)

set(CMAKE_AUTOMOC ON)
enable_language(CXX)

add_definitions(-DUNICODE)
add_definitions(-D_UNICODE)

macro(check_env varname)
	if (NOT DEFINED ENV{${varname}})
		message(FATAL_ERROR "Environment variable '${varname}' is not set")
	else()
		message("Found ${varname}")
	endif()
endmacro()

check_env(VSINSTALLDIR)

include_directories("$ENV{VSINSTALLDIR}/DIA SDK/include")
link_directories("$ENV{VSINSTALLDIR}/DIA SDK/lib")

SET(COMMON_SOURCES guid_string.cc http_upload.cc string_utils.cc dia_util.cc
				   omap.cc pdb_source_line_writer.cc)

SET(COMMON_HEADERS guid_string.h http_upload.h string_utils-inl.h dia_util.h
				   omap.h omap_internal.h pdb_source_line_writer.h)

add_library(common ${COMMON_HEADERS} ${COMMON_SOURCES})
