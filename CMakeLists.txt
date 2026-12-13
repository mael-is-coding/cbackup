cmake_minimum_required(VERSION 4.5.1)

project(CosmicSaver)

add_executable(cb)

target_sources(cb
    PRIVATE
        main.cxx
        cli_utils.cxx

    PUBLIC
        FILE_SET Headers
        TYEP HEADERS

        BASE_DIRS
            include
        FILES
            include/cli_utils.hxx    

)