project(breakpad_dwarf)
cmake_minimum_required(VERSION 2.8)

set(CMAKE_AUTOMOC ON)
enable_language(CXX)

add_definitions(-DUNICODE)
add_definitions(-D_UNICODE)

SET(DWARF_HEADERS bytereader.h bytereader-inl.h cfi_assembler.h dwarf2diehandler.h dwarf2enums.h dwarf2reader.h dwarf2reader_test_common.h elf_reader.h
	functioninfo.h line_state_machine.h types.h)

SET(DWARF_SOURCES bytereader.cc cfi_assembler.cc dwarf2diehandler.cc dwarf2reader.cc elf_reader.cc functioninfo.cc)

add_library(dwarf ${DWARF_HEADERS} ${DWARF_SOURCES})
