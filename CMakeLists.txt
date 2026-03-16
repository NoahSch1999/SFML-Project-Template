cmake_minimum_required (VERSION 3.20)

project (SFMLProject VERSION 1.0)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED True)

include(FetchContent)

# SFML
FetchContent_Declare(
  sfml
  GIT_REPOSITORY https://github.com/SFML/SFML.git
  GIT_SHALLOW ON
  GIT_TAG 3.0.2
  EXCLUDE_FROM_ALL
  SYSTEM
)
FetchContent_MakeAvailable(sfml)
#

add_executable(SFMLProject
	"main.cpp"
)

target_link_libraries(SFMLProject 
    sfml-window
    sfml-main
    sfml-graphics
)

