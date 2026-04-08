cmake_minimum_required(VERSION 3.10)
project(EarthMoon)

set(CMAKE_CXX_STANDARD 17)

find_package(glfw3 CONFIG REQUIRED)
find_package(glad CONFIG REQUIRED)
find_package(glm CONFIG REQUIRED)
find_package(OpenGL REQUIRED)

add_executable(EarthMoon main.cpp)

target_link_libraries(EarthMoon PRIVATE glfw glad::glad glm::glm OpenGL::GL)