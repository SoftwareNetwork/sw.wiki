It is possible to use SW as package manager for your favourite build system.

Here you can find list of completed integrations with examples.

# CMake

Steps:
1. Download SW, unpack and add to PATH.
1. Run `sw setup` to perform initial integration into system.
1. Add necessary parts to your CMakeLists.txt (see below).

First, make sure CMake is able to found SW package: ```find_package(SW REQUIRED)```

Then add necessary dependencies (packages) with `sw_add_package()`. You can omit version. In this case the latest will be used.

Next step is to execute SW to prepare imported targets script with `sw_execute()`.

```
find_package(SW REQUIRED)
sw_add_package(
    org.sw.demo.sqlite3
    org.sw.demo.glennrp.png
)
sw_execute()
```

Last thing is to add dependency to your package:

```
add_executable(mytarget ${MY_SOURCES})
target_link_libraries(mytarget 
    org.sw.demo.glennrp.png
)
```

Full example.
https://github.com/SoftwareNetwork/sw/blob/master/test/integrations/CMakeLists.txt#L10

# Waf

https://github.com/SoftwareNetwork/sw/blob/master/test/integrations/wscript#L4


