set(CMAKE_FOLDER "tests")

add_executable(
  porting-tests
  porting-tests.cpp
)

target_link_libraries(
  porting-tests
  module
  GTest::gtest_main
)

gtest_discover_tests(porting-tests)

add_executable(
  gamespyutils_tests
  gamespyutils_tests.cpp
  ../gamespyutils.cpp
)
target_link_libraries(
  gamespyutils_tests
  GTest::gtest_main
)
gtest_discover_tests(gamespyutils_tests)

add_executable(
  LocDB_tests
  LocDB_tests.cpp
  ../LocDB.cpp
  ../MessageBank.cpp
)

target_link_libraries(
  LocDB_tests
  GTest::gtest_main
  cfile
  logger
  misc
)

gtest_discover_tests(LocDB_tests
  WORKING_DIRECTORY ${PROJECT_SOURCE_DIR}/Descent3/tests
)

add_executable(
  bot_quickorder_tests
  bot_quickorder_tests.cpp
  ../bot_quickorder_menu.cpp
)
target_link_libraries(
  bot_quickorder_tests
  GTest::gtest_main
)
gtest_discover_tests(bot_quickorder_tests)

add_executable(
  bot_chat_tests
  bot_chat_tests.cpp
  ../bot_chat_parse.cpp
  ../bot_formation_table.cpp
  ../bot_quickorder_menu.cpp
)
target_link_libraries(
  bot_chat_tests
  GTest::gtest_main
)
gtest_discover_tests(bot_chat_tests)

# The isolated navigation harness compiles production functions with synthetic geometry stubs.
if(UNIX AND NOT CMAKE_CROSSCOMPILING)
  find_package(Python3 COMPONENTS Interpreter QUIET)
  if(Python3_Interpreter_FOUND)
    add_test(NAME D3.BotSkelChain
      COMMAND ${CMAKE_COMMAND} -E env "CXX=${CMAKE_CXX_COMPILER}"
        ${Python3_EXECUTABLE} -B ${PROJECT_SOURCE_DIR}/tools/test_bot_skel_chain.py)
    add_test(NAME D3.BotLogAnalysis
      COMMAND ${Python3_EXECUTABLE} -B ${PROJECT_SOURCE_DIR}/tools/test_analyze_bot_log.py)
  endif()
endif()
