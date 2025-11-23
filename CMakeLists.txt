cmake_minimum_required(VERSION 3.10)

project(KURSACH)

find_package(open62541 CONFIG REQUIRED)

add_executable(Kursovaya server.cpp)

target_link_libraries(Kursovaya PRIVATE open62541::open62541)