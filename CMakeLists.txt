cmake_minimum_required(VERSION 3.16)
project(person_follower_msgs)

find_package(catkin REQUIRED COMPONENTS
    message_generation
    std_msgs
    geometry_msgs
)

add_message_files(
    FILES
        Keypoint.msg
        Pose.msg
        PoseArray.msg
)

generate_messages(
    DEPENDENCIES
        std_msgs
        geometry_msgs
)

catkin_package(
    CATKIN_DEPENDS
        message_runtime
        std_msgs
        geometry_msgs
)