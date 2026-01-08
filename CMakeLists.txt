cmake_minimum_required(VERSION 3.16)

project(sawRpg LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(sawRpg main.cpp)

add_subdirectory(external/tgbot-cpp)
target_link_libraries(sawRpg PRIVATE TgBot)

include(GNUInstallDirs)
install(TARGETS sawRpg
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)
