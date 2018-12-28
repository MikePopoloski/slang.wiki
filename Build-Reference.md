### Generate coverage reports

Code coverage is automatically computed and reported during CI builds via [codecov.io](https://codecov.io/gh/MikePopoloski/slang). We use LLVM's [source based code coverage](https://clang.llvm.org/docs/SourceBasedCodeCoverage.html) as it provides superior results to the old-style gcov tools. It can be useful to view code coverage reports locally before submitting; steps to do so are:

Generate your CMake project using clang and enable coverage via flags:
```
cmake -DCMAKE_CXX_COMPILER=clang++-7 -DCMAKE_BUILD_TYPE=Debug -DSLANG_COVERAGE=ON
```

Build the project; for example:
```
make -j 8
```

Running any of the project binaries should now generate a file called `default.profraw` in your current directory. If you're running many binaries in a row, they will all overwrite that file so you can change the name of the file they write to via the `LLVM_PROFILE_FILE` environment variable.

Use an LLVM tool to index the raw coverage data:
```
llvm-profdata-7 merge -o merged.profdata -sparse default.profraw
```

You can now use the `llvm-cov` tool to view coverage reports in your terminal. For example, to see a summary report for the entire project (note you need to tell it the binary that you ran and the path to the index coverage data):
```
llvm-cov-7 report bin/unittests -instr-profile=merged.profdata
```

Or to view full colorized line-by-line coverage:
```
llvm-cov-7 show bin/unittests -instr-profile=merged.profdata
```

If you're interested in a specific file or files you can include those in the `show` command to limit the output (instead of showing for all files in the project). Also note that the reports in CI builds (on codecov.io) might show different project coverage percentages because I've specifically excluded some files from that report (the auto generated syntax files, the test files themselves, etc).