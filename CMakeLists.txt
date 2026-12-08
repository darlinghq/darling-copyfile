project(copyfile)

cmake_minimum_required(VERSION 3.13)

set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -fblocks")
set(CMAKE_SHARED_LINKER_FLAGS "${CMAKE_SHARED_LINKER_FLAGS} -nostdlib")

include_directories(${CMAKE_CURRENT_SOURCE_DIR})

add_definitions(-DHAVE_STDINT_H=1 -DPRIVATE=1)

# Hide warnings
add_definitions(
	-w
	-nostdinc
)

set(copyfile_sources
	copyfile.c
	xattr_flags.c
)

set(DYLIB_INSTALL_NAME "/usr/lib/system/libcopyfile.dylib")
add_darling_library(system_copyfile SHARED ${copyfile_sources})
set_target_properties(system_copyfile PROPERTIES OUTPUT_NAME "copyfile")
target_link_libraries(system_copyfile PRIVATE system_kernel system_c system_asl system_blocks system_info system_dyld system_malloc xpc system_quarantine libdispatch_shared compiler_rt)
make_fat(system_copyfile)

install(TARGETS system_copyfile DESTINATION libexec/darling/usr/lib/system)

# The ppc slice (opt-in, see cmake/darling_ppc.cmake): libcopyfile is part of libSystem on Mac OS X 10.5
if (DARLING_PPC)
	darling_ppc_library(system_copyfile
		SOURCES copyfile.c xattr_flags.c
		DEFINITIONS -DHAVE_STDINT_H=1 -DPRIVATE=1
		INCLUDE_DIRECTORIES ${CMAKE_CURRENT_SOURCE_DIR}
		OUTPUT_NAME libcopyfile.dylib
		INSTALL_NAME /usr/lib/system/libcopyfile.dylib
		ALLOW_UNDEFINED)
	darling_ppc_merge(system_copyfile system_copyfile)
endif ()

add_darling_executable(copyfile_unpack_test
	copyfile_unpack_test.c
)
target_link_libraries(copyfile_unpack_test
	system_copyfile
)

enable_testing()
add_test(NAME copyfile_unpack_test COMMAND darling shell /Volumes/SystemRoot$<TARGET_FILE:copyfile_unpack_test>)
