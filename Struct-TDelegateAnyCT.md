
# EasyDelegate::__DelegateAnyCT



Implementation of global compile-time delegates. Not working for now.  [More...](#detailed-description)


`#include <EasyDelegateAnyCTImpl.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <_Enumerator eType,class... Args\> <br>void | **[CreateLink](Classes/struct_easy_delegate_1_1_____delegate_any_c_t.md#function-createlink)**(Args &&... args)<br>Creates a connection with the method and the enumerator.  |
| template <_Enumerator eType\> <br>void | **[BreakLink](Classes/struct_easy_delegate_1_1_____delegate_any_c_t.md#function-breaklink)**()<br>Breaks a connection between the method and the enumerator.  |
| template <_Enumerator eType,class... Args\> <br>auto | **[Call](Classes/struct_easy_delegate_1_1_____delegate_any_c_t.md#function-call)**(Args &&... args)<br>Helps to call a delegate by its ID.  |

## Detailed Description

```cpp
template <class _Enumerator >
struct EasyDelegate::__DelegateAnyCT;
```

Implementation of global compile-time delegates. Not working for now. 

**Template Parameters**: 

  * **_Enumerator** Enumerator class 

## Public Functions Documentation

### function CreateLink

```cpp
template <_Enumerator eType,
class... Args>
static inline void CreateLink(
    Args &&... args
)
```

Creates a connection with the method and the enumerator. 

**Parameters**: 

  * **args** 


**Template Parameters**: 

  * **eType** User defined enumeration key 
  * **Args** Templated std::tuple arguments 


### function BreakLink

```cpp
template <_Enumerator eType>
static inline void BreakLink()
```

Breaks a connection between the method and the enumerator. 

**Template Parameters**: 

  * **eType** User defined enumeration key 


### function Call

```cpp
template <_Enumerator eType,
class... Args>
static inline auto Call(
    Args &&... args
)
```

Helps to call a delegate by its ID. 

**Parameters**: 

  * **args** arguments unpacked 


**Template Parameters**: 

  * **eType** User defined enumeration key 
  * **Args** Args Templated std::tuple arguments 


**Return**: auto 
