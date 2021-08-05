---
title: EasyDelegate
summary: Implementation of a simple delegate based on the std::function functionality from 
the c++standard library. Allows you to implement a functional object of a class 
method or a static function for further invocation. 
. 

---

# EasyDelegate



Implementation of a simple delegate based on the std::function functionality from 

the c++standard library. Allows you to implement a functional object of a class 

method or a static function for further invocation. 

.  [More...](#detailed-description)


`#include <EasyDelegateImpl.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <class ... Args\> <br>void | **[attach](Classes/class_easy_delegate.md#function-attach)**(Args &&... args)<br>The method is intended for binding a static function to a delegate. A reference to the required function is passed as arguments.  |
| template <class Class ,class ReturnType ,class ... Args\> <br>void | **[attach](Classes/class_easy_delegate.md#function-attach)**(Class * c, ReturnType(Class::*)(Args...) m) |
| void | **[detach](Classes/class_easy_delegate.md#function-detach)**()<br>Detaching function delegate.  |
| template <class ... Args\> <br>auto | **[operator()](Classes/class_easy_delegate.md#function-operator())**(Args &&... args) |
| | **[operator bool](Classes/class_easy_delegate.md#function-operator-bool)**() |

## Detailed Description

```cpp
template <class _Signature >
class EasyDelegate;
```

Implementation of a simple delegate based on the std::function functionality from 

the c++standard library. Allows you to implement a functional object of a class 

method or a static function for further invocation. 

. 

**Template Parameters**: 

  * **_Signature** signature of the delegate function 

## Public Functions Documentation

### function attach

```cpp
template <class ... Args>
inline void attach(
    Args &&... args
)
```

The method is intended for binding a static function to a delegate. A reference to the required function is passed as arguments. 

**Parameters**: 

  * **args** static function reference... 


**Return**: void 

### function attach

```cpp
template <class Class ,
class ReturnType ,
class ... Args>
inline void attach(
    Class * c,
    ReturnType(Class::*)(Args...) m
)
```


**Parameters**: 

  * **c** 
  * **m** 


**Return**: template <class Class, class ReturnType, class ...Args> 

### function detach

```cpp
inline void detach()
```

Detaching function delegate. 

### function operator()

```cpp
template <class ... Args>
inline auto operator()(
    Args &&... args
)
```


### function operator bool

```cpp
inline operator bool()
```