cmake_minimum_required(VERSION 3.16)
project(dialogbox LANGUAGES CXX)

# Default to Release build if not specified
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Choose the type of build." FORCE)
endif()

set(CMAKE_AUTOMOC ON)
set(CMAKE_INCLUDE_CURRENT_DIR ON)

# Allow forcing a specific major version via -DQT_VERSION_MAJOR=4|5|6
if(DEFINED QT_VERSION_MAJOR)
    if(QT_VERSION_MAJOR EQUAL 4)
        find_package(Qt4 REQUIRED COMPONENTS QtCore QtGui)
    elseif(QT_VERSION_MAJOR EQUAL 5 OR QT_VERSION_MAJOR EQUAL 6)
        find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Widgets)
    else()
        message(FATAL_ERROR "Unsupported QT_VERSION_MAJOR: ${QT_VERSION_MAJOR}")
    endif()
else()
    # Auto-detect in order: Qt 6 -> Qt 5 -> Qt 4
    find_package(QT NAMES Qt6 Qt5 QUIET COMPONENTS Widgets)
    if(QT_FOUND)
        find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Widgets)
    else()
        find_package(Qt4 REQUIRED COMPONENTS QtCore QtGui)
        set(QT_VERSION_MAJOR 4)
    endif()
endif()

# Set C++ standard based on Qt version
if(QT_VERSION_MAJOR LESS 6)
    set(CMAKE_CXX_STANDARD 11)
else()
    set(CMAKE_CXX_STANDARD 17)
endif()
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Define executable and sources
add_executable(dialogbox
    src/dialogbox.h
    src/dialogbox.cc
    src/dialog_parser.cc
    src/dialog_main.cc
    src/dialog_set_options.cc
    src/dialog_slots.cc
    src/dialog_private.cc
)

# Output binary to dist/ directory (matches DESTDIR = dist)
set_target_properties(dialogbox PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/dist"
)

# Link appropriate Qt libraries
if(QT_VERSION_MAJOR EQUAL 4)
    include(${QT_USE_FILE})
    target_link_libraries(dialogbox PRIVATE ${QT_LIBRARIES})
else()
    target_link_libraries(dialogbox PRIVATE Qt${QT_VERSION_MAJOR}::Widgets)
endif()

# Install target (defaults to /usr/local/bin, overridable via -DCMAKE_INSTALL_PREFIX=/usr)
include(GNUInstallDirs)
install(TARGETS dialogbox
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)
