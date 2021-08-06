
# EasyDelegate::__DelegateAnyCT



Implementation of global compile-time delegates. Not working for now.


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

--------------------------------------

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


