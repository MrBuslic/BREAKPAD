project(breakpad_common)
cmake_minimum_required(VERSION 2.8)

set(CMAKE_AUTOMOC ON)
enable_language(CXX)

add_definitions(-DUNICODE)
add_definitions(-D_UNICODE)

include_directories("$ENV{VSINSTALLDIR}/DIA SDK/include")
link_directories("$ENV{VSINSTALLDIR}/DIA SDK/lib")

SET(COMMON_HEADERS crc32.h dump_symbols.h eintr_wrapper.h elf_core_dump.h elf_gnu_compat.h elf_symbols_to_module.h
	elfutils.h elfutils-inl.h file_id.h google_crashdump_uploader.h guid_creator.h http_upload.h ignore_ret.h 
	libcurl_wrapper.h linux_libc_support.h memory_mapped_file.h safe_readlink.h symbol_upload.h synth_elf.h)

SET(COMMON_SOURCES crc32.cc dump_symbols.cc elf_core_dump.cc elf_symbols_to_module.cc elfutils.cc file_id.cc
	google_crashdump_uploader.cc guid_creator.cc http_upload.cc libcurl_wrapper.cc linux_libc_support.cc
	memory_mapped_file.cc safe_readlink.cc symbol_upload.cc synth_elf.cc)

add_library(common ${COMMON_HEADERS} ${COMMON_SOURCES})

target_link_libraries(common common_common dwarf)