cmake_minimum_required(VERSION 2.6)

project(coalescenator)

set(BOOST_INCLUDE_DIR /path/to/boost-include-dir)  
set(BOOST_LIB_DIR /path/to/boost-lib-dir)  
set(EIGEN_INCLUDE_DIR /path/to/eigen-include-dir)  

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} --std=c++11")  
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -O3")  

include_directories(. ${BOOST_INCLUDE_DIR} ${EIGEN_INCLUDE_DIR})  
link_directories(${BOOST_LIB_DIR})  

add_executable(${PROJECT_NAME} main.cpp Sample.cpp TypeContainer.cpp Matrix3d.cpp ConditionalSamplingHMM.cpp SamplerOutput.cpp ImportanceSampler.cpp ProposalEngine.cpp LikelihoodSamples.cpp)  

target_link_libraries(${PROJECT_NAME} boost_program_options)  
