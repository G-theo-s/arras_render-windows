# Copyright 2023-2024 DreamWorks Animation LLC
# SPDX-License-Identifier: Apache-2.0

# Configure sessiondef files so the library names are OS appropriate
set(COMPUTATION_PROGMCRT_LIB ${CMAKE_SHARED_LIBRARY_PREFIX}computation_progmcrt${CMAKE_SHARED_LIBRARY_SUFFIX})
configure_file(mcrt_progressive.sessiondef.in mcrt_progressive.sessiondef)

# mcrt_progressive_n is the session arras_render picks for --num-mcrt above 1: written with this OS's
# library names too
file(READ mcrt_progressive_n.sessiondef _session)
foreach(_comp computation_progmcrt_dispatch computation_progmcrt_merge computation_progmcrt)
    string(REPLACE "lib${_comp}.so" "${CMAKE_SHARED_LIBRARY_PREFIX}${_comp}${CMAKE_SHARED_LIBRARY_SUFFIX}"
           _session "${_session}")
endforeach()
file(CONFIGURE OUTPUT mcrt_progressive_n.sessiondef CONTENT "${_session}" @ONLY)
set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS mcrt_progressive_n.sessiondef)

install(DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}
        DESTINATION .
        FILES_MATCHING PATTERN "*.sessiondef"
)
