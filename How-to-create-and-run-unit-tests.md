## Introduction
The BLT submodule in this repository has a copy of Google Test that can be used to create unit tests out of regular C++ files. There can be multiple unit tests in a test file (which has a `.cpp` extension). To get started with Googletest, consult the [primer](https://google.github.io/googletest/primer.html).
## Requirements
* CMake must be configured with `ENABLE_TESTS=ON`, which is the default for this project.
* In addition to including any C++ libraries, project header libraries, and headers containing the functions that will be called by the unit tests, there must also be a line `#include <gtest/gtest.h>`
## Syntax
* Each unit test is encapsulated in a `TEST` macro, which takes two arguments: a test case name, and a test name. Ideally the test case name is what is being tested (such as a class defined by the project), while the test name is how it is being tested (such as input validation). These can be arbitrary, but each pair of arguments must be unique within the project.
* Within a test, Google Test offers several macros to test for program correctness. Macros starting with `EXPECT_` will let the test continue running upon failure, while ones starting with `ASSERT_` will terminate the program in that scenario.
* The unit test file is **not** required to have a `main` function. If it does, the Google Test environment can be set up within it `::testing::InitGoogleTest(&argc,&argv);`, and the tests defined in the file can be run by calling `RUN_ALL_TESTS();`. Google Test can run properly in an MPI configuration even if `MPI_Init/Finalize` are not explicitly called within the file, so it is still fine to omit a `main` function in this case.
## Adding Tests to the Project
* Two BLT macros per unit test file must be added to the directory's `CMakeLists.txt` file.
1. `blt_add_executable`: adds the file as a target for CMake to build. The `NAME` argument is the name of the target, the `SOURCE` argument is the name of the file, and `DEPENDS_ON` argument must include `gtest` along with any other necessary targets (`mpi`, `cuda`, library targets, etc).
2. `blt_add_test`: adds the target to the `test` target so that it will be run during an invocation of `make test`. The target name is again provided to `NAME`, while the `COMMAND` target is what would be entered if the executable was run from the command line. This would include any command line arguments or I/O files. Optional arguments `NUM_MPI_TASKS` and `NUM_OMP_THREADS` specify the node- and thread-level parallelism respectively desired when run in the appropriate configuration. If the target name matches the executable name then `NAME` and `COMMAND` are the same.
## Running Tests
* Configure command: `cmake -S <source_dir> -B <build_dir> [OPTIONS]...`
- Omitting the `-S` flag makes CMake assume the source directory is the current directory
- Options include toggling third-party libraries with `-D ENABLE_*` flags, where `*` can be `CUDA`, `HIP`, `MPI`, `HDF5`, or `OPENMP`
- To clean the build directory before reconfiguring, use the `--clean-first` flag
* Build command: `cmake --build <build_dir> [--parallel]`
- for a specific target, add `--target <target_name>` to the command
* After configuring and building, `cd` into the build directory and run `make test` to run all tests in the project with a summary of passes and failures. Tests can be run individually for detailed output on failures: executables are in the `bin` subdirectory.
* The `TEST_ARGS="..."` parameter can be appended to `make test` to alter which and how tests are performed as well as how their results are displayed. Examples are:
- `-VV`: verbose test output
- `-j`: run tests in parallel
- `-R <regex>`: only run tests with names matching regex