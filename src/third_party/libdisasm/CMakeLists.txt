project(libdisasm)
cmake_minimum_required(VERSION 2.8)

set(CMAKE_AUTOMOC ON)
enable_language(CXX)


SET(LIBDISASM_HEADERS ia32_implicit.h ia32_insn.h ia32_invariant.h
					  ia32_modrm.h ia32_opcode_tables.h ia32_operand.h
					  ia32_reg.h ia32_settings.h libdis.h qword.h
					  x86_imm.h x86_operand_list.h)
SET(LIBDISASM_SOURCES ia32_implicit.c ia32_insn.c ia32_invariant.c
					  ia32_modrm.c ia32_opcode_tables.c ia32_operand.c
					  ia32_reg.c ia32_settings.c x86_disasm.c
					  x86_format.c x86_imm.c x86_insn.c x86_misc.c x86_operand_list.c)

add_library(libdisasm  ${LIBDISASM_HEADERS} ${LIBDISASM_SOURCES})


