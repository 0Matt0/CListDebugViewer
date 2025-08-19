cmake_minimum_required(VERSION 3.25)

project(CListDebugViewer C)

add_executable(CListDebugViewer.exe)

target_sources(CListDebugViewer.exe PUBLIC sources/main.c)
