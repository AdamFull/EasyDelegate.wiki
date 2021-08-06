
# EasyDelegate::__FDelegates



Architectural layer for creating global compile-time delegate.


`#include <EasyDelegateAnyCTImpl.hpp>`

## Public Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[__DelegateMap](Classes/struct_easy_delegate_1_1_____f_delegates_1_1_____delegate_map.md)**  |
| struct | **[__DelegateType](Classes/struct_easy_delegate_1_1_____f_delegates_1_1_____delegate_type.md)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <_Enumerator eBase,class ... Args\> <br>constexpr void | **[SubscribeTo](Classes/struct_easy_delegate_1_1_____f_delegates.md#function-subscribeto)**(Args &&... args)<br>Compile-time implementation of the global delegate subscription mechanism.  |
| template <_Enumerator eBase\> <br>constexpr void | **[UnsubscribeFrom](Classes/struct_easy_delegate_1_1_____f_delegates.md#function-unsubscribefrom)**()<br>Mechanism for unsubscribing from a global delegate.  |
| template <_Enumerator eBase\> <br>constexpr auto & | **[GetDelegate](Classes/struct_easy_delegate_1_1_____f_delegates.md#function-getdelegate)**()<br>Getting a global delegate by enumerator.  |

## Detailed Description

```cpp
template <class _Enumerator >
struct EasyDelegate::__FDelegates;
```

Architectural layer for creating global delega. 
## Public Functions Documentation

### function SubscribeTo

```cpp
template <_Enumerator eBase,
class ... Args>
inline constexpr void SubscribeTo(
    Args &&... args
)
```

Compile-time implementation of the global delegate subscription mechanism. 

**Parameters**: 

  * **args** arguments 


**Template Parameters**: 

  * **eBase** User defined enumeration key 
  * **Args** Templated std::tuple arguments 


### function UnsubscribeFrom

```cpp
template <_Enumerator eBase>
inline constexpr void UnsubscribeFrom()
```

Mechanism for unsubscribing from a global delegate. 

**Template Parameters**: 

  * **eBase** User defined enumeration key 


### function GetDelegate

```cpp
template <_Enumerator eBase>
inline constexpr auto & GetDelegate()
```

Getting a global delegate by enumerator. 

**Template Parameters**: 

  * **eBase** user defined enumeration key 


**Return**: constexpr auto& 

-------------------------------

# EasyDelegate::__FDelegates::__DelegateMap


## Detailed Description

```cpp
template <_Enumerator >
struct EasyDelegate::__FDelegates::__DelegateMap;
```

-------------------------------

# EasyDelegate::__FDelegates::__DelegateType


## Detailed Description

```cpp
template <_Enumerator >
struct EasyDelegate::__FDelegates::__DelegateType;
```
