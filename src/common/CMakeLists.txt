project(breakpad_common_common)
cmake_minimum_required(VERSION 2.8)

set(CMAKE_AUTOMOC ON)
enable_language(CXX)

add_definitions(-DUNICODE)
add_definitions(-D_UNICODE)

include_directories("$ENV{VSINSTALLDIR}/DIA SDK/include")
link_directories("$ENV{VSINSTALLDIR}/DIA SDK/lib")

SET(COMMON_COMMON_HEADERS basictypes.h byte_cursor.h convert_UTF.h dwarf_cfi_to_module.h dwarf_cu_to_module.h language.h
	md5.h memory.h memory_range.h minidump_type_helper.h module.h scoped_ptr.h simple_string_dictionary.h
	stabs_reader.h stabs_to_module.h stdio_wrapper.h string_conversion.h symbol_data.h test_assembler.h unordered.h using_std_string.h)

SET(COMMON_COMMON_SOURCES convert_UTF.c dwarf_cfi_to_module.cc dwarf_cu_to_module.cc  dwarf_line_to_module.cc language.cc 
	md5.cc module.cc simple_string_dictionary.cc stabs_reader.cc stabs_to_module.cc string_conversion.cc
	test_assembler.cc)

add_library(common_common ${COMMON_COMMON_HEADERS} ${COMMON_COMMON_SOURCES})
