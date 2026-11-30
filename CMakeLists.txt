cmake_minimum_required(VERSION 3.20)
project(MegaMan3Recomp C CXX)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)
set(NESRECOMP_GAME_VERSION "0.2.0" CACHE STRING "Game release version")

set(NESRECOMP_ROOT "${CMAKE_CURRENT_SOURCE_DIR}/nesrecomp" CACHE PATH "NESRecomp engine checkout")

# nesrecomp/ and recomp-ui/ are git submodules (see .gitmodules); the pinned
# commit is the gitlink recorded in this repo. After cloning run setup.sh/.bat
# (git submodule update --init) to fetch them at the recorded commits.

# The cycle backend generates its C into the build directory at configure
# time. The legacy backend built from committed generated C, which is no
# longer kept in this repository.
set(NESRECOMP_BACKEND "cycle" CACHE STRING "CPU backend: cycle")
set_property(CACHE NESRECOMP_BACKEND PROPERTY STRINGS cycle)
if(NESRECOMP_BACKEND STREQUAL "cycle")
    set(NESRECOMP_ROM "" CACHE FILEPATH "ROM image to recompile (not distributed)")
    set(NESRECOMP_CYCLE_SEEDS "${CMAKE_CURRENT_SOURCE_DIR}/cyc_seeds.txt" CACHE FILEPATH "Cycle coverage seeds")
    set(NESRECOMP_HOST_COMPILER "" CACHE FILEPATH "Optional prebuilt host NESRecomp compiler")
    if(NOT EXISTS "${NESRECOMP_ROM}")
        message(FATAL_ERROR "Set NESRECOMP_ROM to the original ROM image for this title")
    endif()
    find_package(Python3 3.11 REQUIRED COMPONENTS Interpreter)
    set(_proto_assets "${CMAKE_CURRENT_SOURCE_DIR}/mods/preloaded/packages/mega-man-3-usa.character.protoman/1.0.0/assets")
    file(READ "${_proto_assets}/protoman.png" MM3_PROTO_PNG_BYTES HEX)
    string(REGEX REPLACE "([0-9a-f][0-9a-f])" "0x\\1,\n" MM3_PROTO_PNG_BYTES "${MM3_PROTO_PNG_BYTES}")
    file(READ "${_proto_assets}/jump-open.png" MM3_PROTO_JUMP_PNG_BYTES HEX)
    string(REGEX REPLACE "([0-9a-f][0-9a-f])" "0x\\1,\n" MM3_PROTO_JUMP_PNG_BYTES "${MM3_PROTO_JUMP_PNG_BYTES}")
    configure_file(mm3_proto_sheet.h.in "${CMAKE_CURRENT_BINARY_DIR}/mm3_proto_sheet.h" @ONLY)
    set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS
        "${_proto_assets}/protoman.png" "${_proto_assets}/jump-open.png")
    execute_process(COMMAND "${Python3_EXECUTABLE}" "${NESRECOMP_ROOT}/tools/verify_usa_rom.py"
        --rom "${NESRECOMP_ROM}" --crc 603AAA57 --mapper 4 --title "Mega Man III"
        RESULT_VARIABLE _usa_rom_result)
    if(NOT _usa_rom_result EQUAL 0)
        message(FATAL_ERROR "The North American ROM profile is required for this build")
    endif()
    set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS
        "${NESRECOMP_ROOT}/tools/verify_usa_rom.py" "${NESRECOMP_ROM}")
    include("${NESRECOMP_ROOT}/runner/cyc/project.cmake")
    nesrecomp_add_cycle_game(MegaMan3Recomp
        ROM "${NESRECOMP_ROM}"
        GAME_CONFIG "${CMAKE_CURRENT_SOURCE_DIR}/game.toml"
        RECOMPILER "${NESRECOMP_HOST_COMPILER}"
        SEED_FILE "${NESRECOMP_CYCLE_SEEDS}"
        GAME_ID "mega-man-3-usa"
        PLAYERS 2
        MODS
        HOST_EXTRAS "${CMAKE_CURRENT_SOURCE_DIR}/cycle_extras.c" "${CMAKE_CURRENT_SOURCE_DIR}/mm3_widescreen.c"
            "${CMAKE_CURRENT_SOURCE_DIR}/mm3_mods.c" "${CMAKE_CURRENT_SOURCE_DIR}/mm3_proto.c"
            "${CMAKE_CURRENT_SOURCE_DIR}/mm3_charge.c" "${CMAKE_CURRENT_SOURCE_DIR}/mm3_coop.c"
            "${CMAKE_CURRENT_SOURCE_DIR}/mm3_coop_menu.c" "${CMAKE_CURRENT_SOURCE_DIR}/mm3_world.c"
            "${CMAKE_CURRENT_SOURCE_DIR}/mm3_net.c"
            "${NESRECOMP_ROOT}/runner/cyc/cyc_protoman_atlas.c"
            "${NESRECOMP_ROOT}/runner/cyc/cyc_mm4_charge_data.c"
            "${NESRECOMP_ROOT}/runner/cyc/cyc_mm4_donor.c"
            "${NESRECOMP_ROOT}/runner/cyc/cyc_mm4_audio.c"
        BOXART "${CMAKE_CURRENT_SOURCE_DIR}/boxart.tga")
    target_include_directories(MegaMan3Recomp PRIVATE "${CMAKE_CURRENT_BINARY_DIR}" "${NESRECOMP_ROOT}/runner/src")
    option(MM3_ENABLE_NETPLAY "Build shared rollback netplay and lobby" ON)
    option(MM3_NETPLAY_QUALIFIED "Enable the qualified MM3 simulation profile" ON)
    if(MM3_ENABLE_NETPLAY OR NESRECOMP_ENABLE_NET)
        nesrecomp_enable_recomp_net(MegaMan3Recomp)
        if(MM3_NETPLAY_QUALIFIED)
            target_compile_definitions(MegaMan3Recomp PRIVATE MM3_NETPLAY_QUALIFIED=1)
        endif()
    endif()
    add_custom_command(TARGET MegaMan3Recomp POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_directory
            "${CMAKE_CURRENT_SOURCE_DIR}/mods/preloaded" "$<TARGET_FILE_DIR:MegaMan3Recomp>/mods")
else()
    message(FATAL_ERROR "NESRECOMP_BACKEND must be cycle; the legacy backend was removed with its committed generated code")
endif()
