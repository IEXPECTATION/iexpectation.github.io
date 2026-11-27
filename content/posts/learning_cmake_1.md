+++
date = '2026-11-25T11:44:12+08:00'
title = 'CMake学习笔记1'
+++

## 使用CMake的测试功能

CMake中专门用于测试的命令名为*CTest*, *CTest*是一个测试启动程序，它根据测试项的返回值汇总测试结果。

在执行测试前，需要启动测试。在CMakeList.txt中添加`enable_testing()`，然后使用`add_test()`来添加一个新的测试项。

`add_test()`的语法与`add_custom_command()`类似：

```
add_test(
  NAME MyAppWithTestFlag
  COMMAND MyApp --test
)
```

## CMake的DSL

### 使用变量

CMake中使用`set`设置变量，示例如下：

```
set(var "World!")
message("Hello ${var}")
```

运行它，结果如下：

```
$ cmake -P CMakeLists.txt
Hello World!
```

`cmake -P`在CMake中代表脚本模式，脚本模式表示CMakeLists.txt没有`project`命令。CMake不会构建任何东西，仅执行CMake解析器。

因为CMakeLang中只有字符串，所以这些字符串代表真值：`"True", "On", "Yes"和任何不为0且仅含有数字的字符串`，这些字符串代表假植：`"False" "Off", "No", "0", "Ignore", "NotFound"和空值`。

CMake更推荐使用这两组字符串作为布尔值：`"True"/"False"`、`"On"/"Off"`

## 函数、宏和列表

以下为函数和宏的示例：

```
macro(MyMacro MacroArgument)
  message("${MacroArgument}\n\t\tFrom Macro")
endmacro()

function(MyFunc FuncArgument)
  MyMacro("${FuncArgument}\n\tFrom Function")
endfunction()

MyFunc("From TopLevel")
```

以下为执行结果：

```
$ cmake -P CMakeLists.txt
From TopLevel
      From Function
              From Macro
```

在CMake中宏和函数很类似，宏和函数的区别在于它们的副作用。在宏中，副作用会直接传递给调用者。而在函数中，副作用仅发生在函数内部。

列表追加语法：

```
macro(MacroAppend ListVar Value)
  set(${ListVar} "${${ListVar}};${Value}")
endmacro()
```

## 条件和循环

### IF语句示例

```
if(True)
  message("Constant Value: True")
else()
  message("Constant Value: False")
endif()

if(ConditionalValue)
  message("Undefined Variable: True")
else()
  message("Undefined Variable: False")
endif()

set(ConditionalValue True)

if(ConditionalValue)
  message("Defined Variable: True")
else()
  message("Defined Variable: False")
endif()
```

### Foreach语句示例

```
function(FilterFoo OutVar)

  foreach(item IN LISTS ARGN)
    if(item MATCHES Foo)
      list(APPEND ${OutVar} ${item})
    endif()
  endforeach()

  set(${OutVar} ${${OutVar}} PARENT_SCOPE)
endfunction()
```

## include语句

include语句可以立刻包含指定的文件，例如：

```
include(Exercise1.cmake)
include(Exercise2.cmake)
```

以上实例将包含`Exercise1.cmake`和`Exercise2.cmake`两个个文件。