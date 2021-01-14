### Qt Creator: undefined reference to sqrt (pow, etc) C lang solved

Обучаюсь языку `Си` и использую `Qt Creator` установленный в `KDE Plasma`. При использовании математических функций (заголовочный файл `math.h`) от переменной с присвоенным значением при сборке в компиляторе появлялось сообщение типа `error: undefined reference to 'pow'` (вместо `pow` могли быть `sqrt` и т.д.). Если вместо переменной подставлял число, ошибка не возникала. Отвечают за появление ошибки не система сборки CMake, не утилиты (например, Ninja или Make), а содержимое файла сценария `CMakeLists.txt`. Для каждого проекта свой `CMakeLists.txt`. Чтобы устранить проблему необходимо отредактировать файл шаблона сценария `CMakeLists.txt`. Файл находится в папке `/home/<user>/Qt/Tools/QtCreator/share/qtcreator/templates/wizards/projects/plainc` . Изменил содержание `CMakeLists.txt` так. 

Было:
```C
cmake_minimum_required(VERSION 3.5)

project(%{ProjectName} LANGUAGES C)

add_executable(%{ProjectName} %{CFileName})
```
Стало:
```C
cmake_minimum_required(VERSION 3.5)

project(%{ProjectName} LANGUAGES C)

add_executable(%{ProjectName} %{CFileName})

target_link_libraries(%{ProjectName} m)
```
В моем случае имя файла .c и имя проекта совпадают!
Аналогичная проблема существует, оказывается, и в `Code::Blocks`, который мне не очень нравится. Проверил, что для языка `C++` такой проблемы в `Qt Creator` не возникает. То есть `CMakeLists.txt` для `C++` работает нормально.
После обновления `Qt Creator` файл шаблона `CMakeLists.txt` возвращается в исходное состояние. Требуется редактировать по-новой. 

I'm learning `C` and using `Qt Creator` installed in `KDE Plasma`. When using math functions (the `math.h` header file) of a variable with an assigned value during compilation, a message like `error: undefined reference to 'pow'` appeared in the compiler (instead of `pow` there could be `sqrt`, etc.). If a number was substituted for a variable, the error did not occur. It is not the `CMake` build system or utilities (for example, `Ninja` or `Make`) that are responsible for the error, but the content of the `CMakeLists.txt` script file. Each project has its own `CMakeLists.txt`. To fix the problem, need to edit the script template file `CMakeLists.txt`. File locate in `/ home / <user> / Qt / Tools / QtCreator / share / qtcreator / templates / wizards / projects / plainc` folder. Changed the content of `CMakeLists.txt` like this.

It was:
```C
cmake_minimum_required(VERSION 3.5)

project(%{ProjectName} LANGUAGES C)

add_executable(%{ProjectName} %{CFileName})
```
Became:
```C
cmake_minimum_required(VERSION 3.5)

project(%{ProjectName} LANGUAGES C)

add_executable(%{ProjectName} %{CFileName})

target_link_libraries(%{ProjectName} m)
```
In my case, the .c file name and project name are the same!
A similar problem, as it happens, exists in `Code::Blocks`, which not my preferable IDE. I checked that for the `C++` language this problem does not arise in `Qt Creator`. That is, `CMakeLists.txt` for `C++` works fine.  The template file` CMakeLists.txt` is returned to its original state after updating `Qt Creator`. It is required to edit it the same way.

