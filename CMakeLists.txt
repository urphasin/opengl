cmake_minimum_required(VERSION 3.10)
project(OpenGLApp C)

set(CMAKE_C_STANDARD 11)

# Include directories
include_directories(include)
include_directories(/opt/homebrew/include)

# Link directories
link_directories(/opt/homebrew/lib)

# Create executable
add_executable(app main.c glad.c)

# macOS frameworks + glfw
target_link_libraries(app
    glfw
    "-framework OpenGL"
    "-framework Cocoa"
    "-framework IOKit"
    "-framework CoreVideo"
)