project(minidump_stackwalk)
cmake_minimum_required(VERSION 2.8)

set(CMAKE_AUTOMOC ON)
enable_language(CXX)


SET(PROCESSOR_HEADERS address_map-inl.h address_map.h basic_code_module.h basic_code_modules.h
					  basic_source_line_resolver_types.h cfi_frame_info-inl.h cfi_frame_info.h
					  contained_range_map-inl.h contained_range_map.h disassembler_x86.h
					  exploitability_linux.h exploitability_win.h fast_source_line_resolver_types.h
					  linked_ptr.h logging.h map_serializers-inl.h map_serializers.h module_comparer.h
					  module_factory.h module_serializer.h pathname_stripper.h postfix_evaluator-inl.h
					  postfix_evaluator.h range_map-inl.h range_map.h simple_serializer-inl.h simple_serializer.h
					  simple_symbol_supplier.h source_line_resolver_base_types.h stackwalk_common.h
					  stackwalker_address_list.h stackwalker_amd64.h stackwalker_arm.h stackwalker_arm64.h
					  stackwalker_mips.h stackwalker_ppc.h stackwalker_ppc64.h stackwalker_sparc.h
					  stackwalker_x86.h static_address_map-inl.h static_address_map.h static_contained_range_map-inl.h
					  static_contained_range_map.h static_map-inl.h static_map.h static_map_iterator-inl.h
					  static_map_iterator.h static_range_map-inl.h static_range_map.h symbolic_constants_win.h
					  synth_minidump.h tokenize.h windows_frame_info.h)
SET(PROCESSOR_SOURCES basic_code_modules.cc basic_source_line_resolver.cc call_stack.cc cfi_frame_info.cc
					  disassembler_x86.cc dump_context.cc dump_object.cc exploitability.cc exploitability_linux.cc
					  exploitability_win.cc fast_source_line_resolver.cc logging.cc microdump_processor.cc minidump.cc
					  minidump_processor.cc module_comparer.cc module_serializer.cc pathname_stripper.cc proc_maps_linux.cc
					  process_state.cc simple_symbol_supplier.cc source_line_resolver_base.cc stack_frame_cpu.cc
					  stack_frame_symbolizer.cc stackwalk_common.cc stackwalker.cc stackwalker_address_list.cc stackwalker_amd64.cc
					  stackwalker_arm.cc stackwalker_arm64.cc stackwalker_mips.cc stackwalker_ppc.cc stackwalker_ppc64.cc
					  stackwalker_selftest.cc stackwalker_sparc.cc stackwalker_x86.cc symbolic_constants_win.cc synth_minidump.cc tokenize.cc)

add_library(processor  ${PROCESSOR_HEADERS} ${PROCESSOR_SOURCES})

SET(STACKWALK_SOURCES minidump_stackwalk.cc)

add_executable(minidump_stackwalk ${STACKWALK_SOURCES})
target_link_libraries(minidump_stackwalk processor libdisasm)

SET(DUMP_SOURCES minidump_dump.cc)

add_executable(minidump_dump ${DUMP_SOURCES})
target_link_libraries(minidump_dump processor libdisasm)

add_dependencies(minidump_stackwalk processor)
add_dependencies(minidump_dump processor)