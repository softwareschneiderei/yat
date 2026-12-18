cmake_minimum_required(VERSION 3.15)
project (yat)

set(MAJOR_VERSION "1")
set(MINOR_VERSION "21")
set(PATCH_VERSION "3")
set(PROJECT_VERSION "${MAJOR_VERSION}.${MINOR_VERSION}.${PATCH_VERSION}")
set(VERSION ${PROJECT_VERSION})
option(BUILD_SHARED_LIBS "Build using shared libraries" ON)

if (NOT UBUNTU_VERSION)
    set(UBUNTU_VERSION "unknown")
endif()

add_compile_definitions(YAT_PROJECT_NAME=${PROJECT_NAME})
add_compile_definitions(YAT_PROJECT_VERSION=${PROJECT_VERSION})

if (UNIX)
    add_compile_definitions(_FILE_OFFSET_BITS=64)
    add_compile_definitions(YAT_HAS_GNUREGEX)
endif()

if (UBUNTU_VERSION VERSION_GREATER_EQUAL 24.04)
    set(CMAKE_CXX_STANDARD 17)
else ()
    set(CMAKE_CXX_STANDARD 14)
endif ()

if (WIN32 AND BUILD_SHARED_LIBS MATCHES "ON")
    add_compile_definitions(YAT_DLL)
    add_compile_definitions(YAT_BUILD)
endif()

add_subdirectory (src)

set(prefix ${CMAKE_INSTALL_PREFIX})

if (UNIX AND EXISTS ${CMAKE_SOURCE_DIR}/yat.pc.in)
    configure_file("${CMAKE_CURRENT_SOURCE_DIR}/yat.pc.in"
    "${CMAKE_CURRENT_BINARY_DIR}/yat.pc" @ONLY IMMEDIATE)
    install(FILES ${CMAKE_CURRENT_BINARY_DIR}/yat.pc DESTINATION ${LIB_INSTALL_DIR}/pkgconfig)
endif()

set(CPACK_PACKAGE_VERSION ${PROJECT_VERSION})
set(CPACK_PACKAGE_CONTACT "Mihael Koep <mihael.koep@softwareschneiderei.de>")
set(CPACK_PACKAGE_RELEASE 2)

set(CPACK_GENERATOR DEB)
set(CPACK_DEBIAN_PACKAGE_NAME ${PROJECT_NAME})
set(CPACK_DEBIAN_FILE_NAME DEB-DEFAULT)
set(CPACK_DEBIAN_PACKAGE_RELEASE ${CPACK_PACKAGE_RELEASE}ubuntu~${UBUNTU_VERSION})

include(CPack)
