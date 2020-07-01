# deUnit

deUnit is a C-Framework developed for embedded devices with their requirements. But it is also possible to use this framework for host-based testing. This framework has the goal to enable dependency reduction and testing in legacy projects.

## Idea
The application under test itself is not possible to reduce the dependencies by its own. To do this it is necessary to get the help of e.g. an debugger like the “gdb”.

To reduce the dependencies this framework has a counterpart: the [gdbMann](https://github.com/intel/Dependency-Reduction-Unit-Framework/wiki/GDBManipulator).
Selftest

## Configuration
It is possible to configure deUnit. 

See [deUnit configuration](https://github.com/intel/Dependency-Reduction-Unit-Framework/wiki/eUnit_Configuration)

## Build in self test
This framework also supports a [selftest](https://github.com/intel/Dependency-Reduction-Unit-Framework/wiki/Self-Test-Mode) function. In this mode is not possible to reduce dependencies because of the missing [GDBManipulator](https://github.com/intel/Dependency-Reduction-Unit-Framework/wiki/GDBManipulator).

For more information’s see [Self_Test_Mode](https://github.com/intel/Dependency-Reduction-Unit-Framework/wiki/Self-Test-Mode)
## Callback Functions

It is possible to register [callBack Functions](https://github.com/intel/Dependency-Reduction-Unit-Framework/wiki/eUnit_CallBack-function)function that gets invoked on particular situations.

For further information’s see: [CallBack](https://github.com/intel/Dependency-Reduction-Unit-Framework/wiki/eUnit_CallBack-function) Functions