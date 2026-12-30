cmake_minimum_required(VERSION 3.21)
project("hzlt!Eutaxia" LANGUAGES C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_compile_options(
    -Wall -Wextra -Wpedantic -Wconversion -Wsign-conversion -Wshadow
    -Wstrict-prototypes -Wmissing-prototypes -Wformat=2 -Wundef -Wvla
    -Wdouble-promotion -Wcast-qual -Wwrite-strings -Wswitch-enum
    -Wcast-align -Wpointer-arith -Wimplicit-fallthrough
)

option(ENABLE_SANITIZERS "Enable AddressSanitizer and UndefinedBehaviorSanitizer" OFF)
if(ENABLE_SANITIZERS)
    add_compile_options(-fsanitize=address,undefined -fno-omit-frame-pointer)
    add_link_options(-fsanitize=address,undefined)
endif()

include_directories(include)
file(GLOB sources CONFIGURE_DEPENDS src/*.c)
set(entry "${CMAKE_CURRENT_SOURCE_DIR}/src/main.c")
list(REMOVE_ITEM sources "${entry}")
if(sources)
    add_library(eutaxia_core OBJECT ${sources})
    link_libraries(eutaxia_core)
endif()

if(EXISTS "${entry}")
    add_executable(eutaxia "${entry}")
endif()

include(CTest)
if(BUILD_TESTING)
    file(GLOB tests CONFIGURE_DEPENDS tests/*.c)
    foreach(source IN LISTS tests)
        get_filename_component(name "${source}" NAME_WLE)
        add_executable(test_${name} "${source}")
        add_test(NAME ${name} COMMAND test_${name})
    endforeach()
endif()
