SW uses configuration files to describe build process (Build).

Build contains several solutions (Solution).
Each Solution is responsible for exactly one configuration. For example, x86+dll+Release or arm64+static+Debug (plus sign is used only for this document).

SW uses multipass approach if it needs to build more than one solution.
(Unlike CMake that is telled which options go to what configuration during single pass.)

It is possible to use different frontends to describe build.
Main frontend is called `sw` as well as the program and uses C++ code directly.
Current secondary frontend is `cppan` YAML frontend used in first version of the program.

## Frontends

### sw

_HINT:_ run `sw create project` to force sw to create first config and generate an IDE project for you.

To start your first build configuration, create a file called `sw.cpp`.

```
// this is our 'main' build function signature
// function accepts current Solution
void build(Solution &s)
{
    // add non copyable target to Solution of type Executable with name 'mytarget'
    auto &t = s.addTarget<Executable>("mytarget");
    t += "src/main.cpp"; // add our first source file
}
```

SW uses the latest current standard available - C++17.

### cppan
