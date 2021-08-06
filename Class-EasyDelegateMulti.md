---
title: FDelegates
summary: A structure to simplify working with delegates. Allows you to link functional objects. 

---

# FDelegates



A structure to simplify working with delegates. Allows you to link functional objects. 


`#include <EasyDelegateBinding.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <EDelegateBase eBase,class ... Args\> <br>constexpr void | **[SubscribeTo](Classes/struct_f_delegates.md#function-subscribeto)**(Args &&... args)<br>Subscribe to delegate eBase with Args...  |
| template <EDelegateBase eBase\> <br>constexpr void | **[UnsubscribeFrom](Classes/struct_f_delegates.md#function-unsubscribefrom)**()<br>Unsubscribe from eBase delegate.  |
| template <EDelegateBase eBase\> <br>constexpr auto & | **[GetDelegate](Classes/struct_f_delegates.md#function-getdelegate)**()<br>Get the Delegate object.  |

## Public Functions Documentation

### function SubscribeTo

```cpp
template <EDelegateBase eBase,
class ... Args>
inline constexpr void SubscribeTo(
    Args &&... args
)
```

Subscribe to delegate eBase with Args... 

**Parameters**: 

  * **args** arguments 


**Template Parameters**: 

  * **eBase** delegate id 
  * **Args** delegate signature 


### function UnsubscribeFrom

```cpp
template <EDelegateBase eBase>
inline constexpr void UnsubscribeFrom()
```

Unsubscribe from eBase delegate. 

**Template Parameters**: 

  * **eBase** delegate id 


### function GetDelegate

```cpp
template <EDelegateBase eBase>
inline constexpr auto & GetDelegate()
```

Get the Delegate object. 

**Template Parameters**: 

  * **eBase** delegate id 


**Return**: constexpr auto& 