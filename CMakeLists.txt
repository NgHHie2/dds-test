
cmake_minimum_required(VERSION 3.20)

project("generated_code")

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_EXTENSIONS OFF)

# Find requirements
find_package(fastcdr REQUIRED)
find_package(fastdds 3 REQUIRED)


message(STATUS "Configuring Messenger...")
add_library(Messenger_lib MessengerTypeObjectSupport.cxx MessengerPubSubTypes.cxx)
target_link_libraries(Messenger_lib fastcdr fastdds)

add_executable(Messenger MessengerApplication.cxx MessengerPublisherApp.cxx MessengerSubscriberApp.cxx Messengermain.cxx)
target_link_libraries(Messenger fastcdr fastdds
        Messenger_lib 
        )



