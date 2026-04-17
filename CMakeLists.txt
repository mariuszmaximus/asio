cmake_minimum_required(VERSION 3.10.0)
project(us_conn VERSION 0.1.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(asio INTERFACE)
add_library(asio::asio ALIAS asio)

target_include_directories(
	asio 
		INTERFACE
			${CMAKE_CURRENT_SOURCE_DIR}/include
)
	
target_compile_features(
	asio 
		INTERFACE 
			cxx_std_17
)

if(WIN32)
	target_link_libraries(asio INTERFACE
		ws2_32
		mswsock
	)

	# Windows 10
	target_compile_definitions(asio INTERFACE
		_WIN32_WINNT=0x0A00
		WINVER=0x0A00
	)

endif()

if(ANDROID)
	target_link_libraries(asio INTERFACE log)
endif()
