# EasyDelegate::__DelegateAny


`#include <EasyDelegateAnyImpl.hpp>`

## Public Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[__DelegateType](Classes/struct_easy_delegate_1_1_____delegate_any_1_1_____delegate_type.md)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <_Enumerator eEnum,class _LabbdaFunction \> <br>void | **[attach](Classes/struct_easy_delegate_1_1_____delegate_any.md#function-attach)**(_LabbdaFunction && lfunc)<br>Attaches the passed method to the user defined enumeration key.  |
| template <_Enumerator eEnum,class ... Args\> <br>constexpr void | **[attach](Classes/struct_easy_delegate_1_1_____delegate_any.md#function-attach)**(Args &&... args)<br>Attaches the passed method to the user defined enumeration key.  |
| template <_Enumerator eEnum\> <br>constexpr void | **[detach](Classes/struct_easy_delegate_1_1_____delegate_any.md#function-detach)**()<br>Detaching delegate.  |
| template <_Enumerator eEnum\> <br>auto | **[_GetDelegateF](Classes/struct_easy_delegate_1_1_____delegate_any.md#function-_getdelegatef)**()<br>Commits a cast from std::any to the required delegate and returns a reference to it.  |
| template <class _CastType ,class _T \> <br>bool | **[GetDelegate](Classes/struct_easy_delegate_1_1_____delegate_any.md#function-getdelegate)**(const _Enumerator & eEnum, _T * out)<br>Tries to cast std::any to the required delegate.  |

## Detailed Description

```cpp
template <class _Enumerator ,
class _Signature ,
class _Comp >
struct EasyDelegate::__DelegateAny;
```


**Template Parameters**: 

  * **_Enumerator** 
  * **_Signature** 

## Public Functions Documentation

### function attach

```cpp
template <_Enumerator eEnum,
class _LabbdaFunction >
inline void attach(
    _LabbdaFunction && lfunc
)
```

Attaches the passed method to the user defined enumeration key. 

**Parameters**: 

  * **lfunc** Universal ling to LambdaFunction signature 


**Template Parameters**: 

  * **eEnum** User defined enumeration key 
  * **LabbdaFunction** Lambda function signature 


### function attach

```cpp
template <_Enumerator eEnum,
class ... Args>
inline constexpr void attach(
    Args &&... args
)
```

Attaches the passed method to the user defined enumeration key. 

**Parameters**: 

  * **args** 


**Template Parameters**: 

  * **eEnum** User defined enumeration key 
  * **Args** 


### function detach

```cpp
template <_Enumerator eEnum>
inline constexpr void detach()
```

Detaching delegate. 

**Template Parameters**: 

  * **eEnum** User defined enumeration key 


### function _GetDelegateF

```cpp
template <_Enumerator eEnum>
inline auto _GetDelegateF()
```

Commits a cast from std::any to the required delegate and returns a reference to it. 

**Template Parameters**: 

  * **eEnum** User defined enumeration key 


**Return**: DelegateType<eEnum>::Type 

### function GetDelegate

```cpp
template <class _CastType ,
class _T >
inline bool GetDelegate(
    const _Enumerator & eEnum,
    _T * out
)
```

Tries to cast std::any to the required delegate. 

**Parameters**: 

  * **eEnum** 
  * **out** 


**Template Parameters**: 

  * **CastType** Type to be reduced to 
  * **T** Output object type 

------------------------------------------------

# EasyDelegate::__DelegateAny::__DelegateType

## Detailed Description

```cpp
template <_Enumerator >
struct EasyDelegate::__DelegateAny::__DelegateType;
```

-------------------------------------------------

# Example





```cpp

#include "EasyDelegate.hpp"

using namespace EasyDelegate;

enum class EEnumerator
{
    EIntDelegate,
    EBoolDelegate
};

DeclareDelegateFuncRuntime(EEnumerator, EEnumerator::EIntDelegate, int(int, int, bool))
DeclareDelegateFuncRuntime(EEnumerator, EEnumerator::EBoolDelegate, bool(bool, bool))

int foo(int x, int y, bool ts)
{
    return ts ? x : y;
}

class Foo
{
public:
    bool foo(bool ts, bool fs)
    {
        return ts && fs;
    }
};

int main()
{
    TDelegateAny<EEnumerator> _delegates;                                          //Linker structure

    _delegates.CreateLink<EEnumerator::EIntDelegate>(&foo);              //Creating link to structure
    auto iresult = _delegates.Call<EEnumerator::EIntDelegate>(50, -50, false);       //Calling function
    _delegates.BreakLink<EEnumerator::EIntDelegate>();

    Foo boo;
    _delegates.CreateLink<EEnumerator::EBoolDelegate>(&boo, &Foo::foo);        //Same with classes
    auto bresult = _delegates.Call<EEnumerator::EBoolDelegate>(true, true);
    _delegates.BreakLink<EEnumerator::EBoolDelegate>();

    _delegates.CreateLink<EEnumerator::EBoolDelegate>([&](bool b, bool n)
    {
        return boo.foo(b, n) || b;
    });

    auto lresult = _delegates.Call<EEnumerator::EBoolDelegate>(true, false);
    _delegates.BreakLink<EEnumerator::EBoolDelegate>();

    std::cout << lresult << std::endl;

    return 0;
}
```
