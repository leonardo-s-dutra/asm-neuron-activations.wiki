ASM Activations Lib has a dedicated folder for performing tests to the library's modules that can be found at `src/tests` directory. The tests are made to be used by writing a predetermined value to a register and inspecting the another register for the result.

Since ASM Activations Lib tests are not implemented with support for terminal interaction (e.g printing to the console and getting values from keyboard), it is necessary to execute them using GDB and inspect the appropriate registers manually.

In order to build a test, it is necessary to use the `make` command with a "TARGET" parameter set as the module to be built.

To execute the test, go to the `out/` directory and run GDB with the output file as a parameter, e.g `gdb test-relu`