# VerdigrisSDK - Qt-like header-only library for WObjectSystem

# Create VerdigrisSDK as an interface library
add_library(VerdigrisSDK INTERFACE)

# Include the header files
target_sources(VerdigrisSDK INTERFACE
    ${CMAKE_CURRENT_SOURCE_DIR}/src/wobjectcpp.h
    ${CMAKE_CURRENT_SOURCE_DIR}/src/wobjectdefs.h
    ${CMAKE_CURRENT_SOURCE_DIR}/src/wobjectimpl.h
)

# Add src directory to include paths
target_include_directories(VerdigrisSDK INTERFACE
    ${CMAKE_CURRENT_SOURCE_DIR}/src
)
