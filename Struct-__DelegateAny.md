# EasyDelegate::__DelegateAny



A container for creating delegates at the program execution stage. Allows you to add delegates with any signature, and make their further call. At the moment, it cannot be used together with TDelegateAnyCT and vice versa.  [More...](#detailed-description)


`#include <EasyDelegateAnyImpl.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <_Enumerator eBase\> <br>void | **[attach](Classes/struct_easy_delegate_1_1_____delegate_any.md#function-attach)**([__Delegate](Classes/class_easy_delegate_1_1_____delegate.md)< typename [__DelegateTypeStore](Classes/struct_easy_delegate_1_1_____delegate_type_store.md)< [TakeStoreKey](Namespaces/namespace_easy_delegate.md#function-takestorekey)< _Enumerator, eBase >()>::signature > && _delegate)<br>Attaching existing delegate if signature is same.  |
| template <_Enumerator eBase,class _LabbdaFunction \> <br>void | **[attach](Classes/struct_easy_delegate_1_1_____delegate_any.md#function-attach)**(_LabbdaFunction && lfunc)<br>Attaches the passed method to the user defined enumeration key.  |
| template <_Enumerator eBase,class ... Args\> <br>void | **[attach](Classes/struct_easy_delegate_1_1_____delegate_any.md#function-attach)**(Args &&... args)<br>Attaches the passed method to the user defined enumeration key.  |
| template <_Enumerator eBase\> <br>void | **[detach](Classes/struct_easy_delegate_1_1_____delegate_any.md#function-detach)**()<br>Detaching delegate.  |
| template <_Enumerator eBase,class ... Args\> <br>void | **[execute](Classes/struct_easy_delegate_1_1_____delegate_any.md#function-execute)**(Args &&... args)<br>Executes the delegate for the specified enumerator.  |
| template <_Enumerator eBase,class... Args\> <br>auto | **[eval](Classes/struct_easy_delegate_1_1_____delegate_any.md#function-eval)**(Args &&... args)<br>Evaluates the delegate on the specified enumerator and returns the value.  |

## Detailed Description

```cpp
template <class _Enumerator ,
class _Comp >
struct EasyDelegate::__DelegateAny;
```

A container for creating delegates at the program execution stage. Allows you to add delegates with any signature, and make their further call. At the moment, it cannot be used together with TDelegateAnyCT and vice versa. 

**Template Parameters**: 

  * **_Enumerator** 
  * **_Signature** 

## Public Functions Documentation

### function attach

```cpp
template <_Enumerator eBase>
inline void attach(
    __Delegate< typename __DelegateTypeStore< TakeStoreKey< _Enumerator, eBase >()>::signature > && _delegate
)
```

Attaching existing delegate if signature is same. 

**Parameters**: 

  * **_delegate** existing delegate as r-value 


**Template Parameters**: 

  * **eBase** User defined enumeration key 


### function attach

```cpp
template <_Enumerator eBase,
class _LabbdaFunction >
inline void attach(
    _LabbdaFunction && lfunc
)
```

Attaches the passed method to the user defined enumeration key. 

**Parameters**: 

  * **lfunc** Universal ling to LambdaFunction signature 


**Template Parameters**: 

  * **eBase** User defined enumeration key 
  * **LabbdaFunction** Lambda function signature 


### function attach

```cpp
template <_Enumerator eBase,
class ... Args>
inline void attach(
    Args &&... args
)
```

Attaches the passed method to the user defined enumeration key. 

**Parameters**: 

  * **args** 


**Template Parameters**: 

  * **eBase** User defined enumeration key 
  * **Args** 


### function detach

```cpp
template <_Enumerator eBase>
inline void detach()
```

Detaching delegate. 

**Template Parameters**: 

  * **eBase** User defined enumeration key 


### function execute

```cpp
template <_Enumerator eBase,
class ... Args>
inline void execute(
    Args &&... args
)
```

Executes the delegate for the specified enumerator. 

**Parameters**: 

  * **args** Delegate arguments 


**Template Parameters**: 

  * **eEnum** User defined enumeration key 
  * **Args** Templated std::tuple arguments 


### function eval

```cpp
template <_Enumerator eBase,
class... Args>
inline auto eval(
    Args &&... args
)
```

Evaluates the delegate on the specified enumerator and returns the value. 

**Parameters**: 

  * **args** Delegate arguments 


**Template Parameters**: 

  * **eEnum** User defined enumeration key 
  * **Args** Templated std::tuple arguments 


**Return**: SignatureDesc<_Signature>::return_type auto [eval(Args&&... args)](Classes/struct_easy_delegate_1_1_____delegate_any.md#function-eval)

-------------------------------


# AnyExample





```cpp
#include <iostream>
#include "EasyDelegate.hpp"

using namespace EasyDelegate;

//    An important note. You cannot use TDelegateAny and TDelegateAnyCT at the 
//    same time due to some technical problems. The same is the case with the 
//    enumerator. When the problem is resolved, this will be indicated in the update.

// If you want use multiple enums, start new enum with higher index
enum class EEnumerator
{
    EIntDelegate,
    EBoolDelegate,
    EAnother
};

//This declarations should be in cpp file
DeclareDelegateFuncRuntime(EEnumerator, EEnumerator::EIntDelegate, int(int, int, bool))
DeclareDelegateFuncRuntime(EEnumerator, EEnumerator::EBoolDelegate, bool(bool, bool))
DeclareDelegateFuncRuntime(EEnumerator, EEnumerator::EAnother, void(int, int))

int foo(int x, int y, bool ts)
{
    return ts ? x : y;
}

void boob(int x, int y)
{
    std::cout << x + y << std::endl;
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
    //Declare any delegate object
    TDelegateAny<EEnumerator> _delegates;
    //Attach to static function 
    _delegates.attach<EEnumerator::EIntDelegate>(&foo);
    //Call function
    auto iresult = _delegates.eval<EEnumerator::EIntDelegate>(50, -50, false);

    //Now with class object (also you can use 'this', if your delegate inside a class)
    Foo boo;
    //Attach class method to delegate container
    _delegates.attach<EEnumerator::EBoolDelegate>(&boo, &Foo::foo); //Same with classes
    auto bresult = _delegates.eval<EEnumerator::EBoolDelegate>(true, true);
    _delegates.detach<EEnumerator::EBoolDelegate>();

    //Attaching existing delegate
    TDelegate<void(int, int)> AnotherDelegate;
    AnotherDelegate.attach(&boob);

    _delegates.attach<EEnumerator::EAnother>(std::move(AnotherDelegate));

    _delegates.execute<EEnumerator::EAnother>(1, 2);
    _delegates.execute<EEnumerator::EAnother>(2, 1);

    //And lambda functions
    _delegates.attach<EEnumerator::EBoolDelegate>([&](bool b, bool n)
    { 
        return boo.foo(b, n) || b;
    });

    auto lresult = _delegates.eval<EEnumerator::EBoolDelegate>(true, false);
    _delegates.detach<EEnumerator::EBoolDelegate>();

    std::cout << lresult << std::endl;

    return 0;
}
```
