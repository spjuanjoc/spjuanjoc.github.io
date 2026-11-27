---
title           : "CMake warnings"
date            : 2024-01-29
last_modified_at: 2024-04-29

categories:
  - Principiante
tags:
  - C++23
  - Hola mundo
  - printf
  - fmt
  - std::print
  - iostream

excerpt: "Así como sucede con la mayoría de funcionalidades en C++ hay diversas 
          formas de escribir mensajes en el _stdout_. A partir del estándar 
          C++23 se puede encontrar la funcionalidad `std::print`,
          la cual viene de la ya conocida biblioteca `{fmt}`, y de las ya 
          integradas funcionalidades de formato `std::format`."

header:
  og_image      : /assets/images/unsplash-robert-tjalondo-polaroid.jpg
  teaser        : /assets/images/unsplash-robert-tjalondo-polaroid.jpg
  overlay_image : /assets/images/unsplash-robert-tjalondo-polaroid.jpg
  overlay_filter: 0.25
  caption       : "Imagen por: [**Robert Tjalondo**](https://unsplash.com/@tjalondo?utm_source=unsplash) 
                  en [**Unsplash**](https://unsplash.com/?utm_source=unsplash)"

---


system includes

```c++
#pragma GCC system_header

```

```cmake
target_include_directories(${PROJECT_NAME}
  SYSTEM PRIVATE
    ${Boost_INCLUDE_DIRS}
    ${fmt_INCLUDE_DIRS}
  PUBLIC
    include
)

```

## Fuentes

- First
- Second 

---

[^1]: First
[^2]: Second 
