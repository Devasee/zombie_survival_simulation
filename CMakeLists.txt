cmake_minimum_required(VERSION 3.20)

project(ZombieSurvivalSimulation)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Tell CMake where SFML is installed
set(SFML_DIR "D:/projects/libraries/SFML-2.6.2/lib/cmake/SFML")

#I need the SFML 2.6  and the modules -> graphics, window, system
find_package(SFML 2.6 REQUIRED COMPONENTS graphics window system)

add_executable(ZombieSurvivalSimulation
    src/main.cpp
)

target_include_directories(ZombieSurvivalSimulation
    PRIVATE
    include
)

target_link_libraries(ZombieSurvivalSimulation
    PRIVATE
    sfml-graphics
    sfml-window
    sfml-system
)

# Automatically copy SFML DLLs after building (Debug)
add_custom_command(TARGET ZombieSurvivalSimulation POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
        "D:/projects/libraries/SFML-2.6.2/bin/sfml-graphics-d-2.dll"
        "D:/projects/libraries/SFML-2.6.2/bin/sfml-window-d-2.dll"
        "D:/projects/libraries/SFML-2.6.2/bin/sfml-system-d-2.dll"
        $<TARGET_FILE_DIR:ZombieSurvivalSimulation>
)