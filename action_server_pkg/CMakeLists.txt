cmake_minimum_required(VERSION 2.8.3)
project(action_server_pkg)

find_package(catkin REQUIRED COMPONENTS
  actionlib
  actionlib_msgs
  roscpp
)

## Generate actions in the 'action' folder
 add_action_files(
   FILES
   CustomActionMsg.action
#   Action2.action
 )

 generate_messages(
   DEPENDENCIES
   actionlib_msgs
 )

catkin_package(
  CATKIN_DEPENDS actionlib actionlib_msgs roscpp
)

###########
## Build ##
###########


add_executable(fibonacci src/fibonacci_action_server.cpp)
add_dependencies(fibonacci ${fibonacci_EXPORTED_TARGETS} ${catkin_EXPORTED_TARGETS})
target_link_libraries(fibonacci
${catkin_LIBRARIES}
)

add_executable(move_drone_square src/move_drone_square.cpp)
add_dependencies(move_drone_square ${move_drone_square_EXPORTED_TARGETS} ${catkin_EXPORTED_TARGETS})
target_link_libraries(move_drone_square
${catkin_LIBRARIES}
)

add_executable(action_custom_msg src/action_custom_msg.cpp)
add_dependencies(action_custom_msg ${action_custom_msg_EXPORTED_TARGETS} ${catkin_EXPORTED_TARGETS})
target_link_libraries(action_custom_msg
${catkin_LIBRARIES}
)

add_dependencies(action_custom_msg action_server_pkg_generate_messages_cpp)

include_directories(
  ${catkin_INCLUDE_DIRS}
)

