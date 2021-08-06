# EasyDelegate::__DelegateMulti



Implementation of the ability to store multiple delegates with the same signature inside a single structure with a user-friendly interface.  

`#include <EasyDelegateMultiImpl.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <_Enumerator eEnum,class _LabbdaFunction \> <br>void | **[attach](Classes/class_easy_delegate_1_1_____delegate_multi.md#function-attach)**(_LabbdaFunction && lfunc)<br>Attaches the passed method to the User defined enumeration key.  |
| template <_Enumerator eEnum,class ... Args\> <br>void | **[attach](Classes/class_easy_delegate_1_1_____delegate_multi.md#function-attach)**(Args &&... args)<br>Attaches the passed method to the User defined enumeration key.  |
| template <_Enumerator eEnum\> <br>void | **[detach](Classes/class_easy_delegate_1_1_____delegate_multi.md#function-detach)**()<br>Detaching delegate from included std::map container.  |
| template <_Enumerator eEnum,class ... Args\> <br>void | **[execute](Classes/class_easy_delegate_1_1_____delegate_multi.md#function-execute)**(Args &&... args)<br>Executes the delegate for the specified enumerator.  |
| template <class ... Args\> <br>void | **[execute](Classes/class_easy_delegate_1_1_____delegate_multi.md#function-execute)**(Args &&... args)<br>Executes all the delegates that were attached to the object.  |
| template <_Enumerator eEnum,class ... Args\> <br>auto | **[eval](Classes/class_easy_delegate_1_1_____delegate_multi.md#function-eval)**(Args &&... args)<br>Evaluates the delegate on the specified enumerator and returns the value.  |
| template <class ... Args\> <br>auto | **[eval](Classes/class_easy_delegate_1_1_____delegate_multi.md#function-eval)**(Args &&... args)<br>Executes all the delegates attached to the object and returns the std::map object containing the calculation results. You can also refer to the result by the numerator.  |
| template <_Enumerator eEnum,class ... Args\> <br>auto | **[operator()](Classes/class_easy_delegate_1_1_____delegate_multi.md#function-operator())**(Args &&... args)<br>Illegal in any c++ standart.  |

## Detailed Description

```cpp
template <class _Enumerator ,
class _Signature ,
class _Comp >
class EasyDelegate::__DelegateMulti;
```

Implementation of the ability to store multiple delegates with the same signature inside a single structure with a user-friendly interface. 

**Template Parameters**: 

  * **_Enumerator** The enumerator class used for binding to a functional object 
  * **_Signature** Signature of the function accepted by the delegate 
  * **_Comp** Comparator for the enumerator 

## Public Functions Documentation

### function attach

```cpp
template <_Enumerator eEnum,
class _LabbdaFunction >
inline void attach(
    _LabbdaFunction && lfunc
)
```

Attaches the passed method to the User defined enumeration key. 

**Parameters**: 

  * **lfunc** 


**Template Parameters**: 

  * **eEnum** User defined enumeration key 
  * **LabbdaFunction** Lambda object 


### function attach

```cpp
template <_Enumerator eEnum,
class ... Args>
inline void attach(
    Args &&... args
)
```

Attaches the passed method to the User defined enumeration key. 

**Parameters**: 

  * **args** Delegate arguments 


**Template Parameters**: 

  * **eEnum** User defined enumeration key 
  * **Args** Templated std::tuple arguments 


### function detach

```cpp
template <_Enumerator eEnum>
inline void detach()
```

Detaching delegate from included std::map container. 

**Template Parameters**: 

  * **eEnum** User defined enumeration key 


### function execute

```cpp
template <_Enumerator eEnum,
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


### function execute

```cpp
template <class ... Args>
inline void execute(
    Args &&... args
)
```

Executes all the delegates that were attached to the object. 

**Parameters**: 

  * **args** Delegate arguments 


**Template Parameters**: 

  * **Args** Templated std::tuple arguments 


### function eval

```cpp
template <_Enumerator eEnum,
class ... Args>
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


**Return**: SignatureDesc<_Signature>::return_type auto [eval(Args&&... args)](Classes/class_easy_delegate_1_1_____delegate_multi.md#function-eval)

### function eval

```cpp
template <class ... Args>
inline auto eval(
    Args &&... args
)
```

Executes all the delegates attached to the object and returns the std::map object containing the calculation results. You can also refer to the result by the numerator. 

**Parameters**: 

  * **args** Delegate arguments 


**Template Parameters**: 

  * **Args** Templated std::tuple arguments 


**Return**: std::map<_Enumerator, return_type> 

### function operator()

```cpp
template <_Enumerator eEnum,
class ... Args>
inline auto operator()(
    Args &&... args
)
```

Illegal in any c++ standart. 

**Parameters**: 

  * **args** 


**Template Parameters**: 

  * **eEnum** 
  * **Args** 


**Return**: SignatureDesc<_Signature>::return_type 



# Example




```cpp

#include "EasyDelegate.hpp"

using namespace EasyDelegate;

enum class EEnumerator
 {
     EFirst,
     ESecond,
     EThird,
     EFourth
 };

 void foo(int x, int y)
 {
     std::cout << x-y << std::endl;
 }

 void boo(int x, int y)
 {
     std::cout << x+y << std::endl;
 }

 int ifoo(int x, int y)
 {
     return x-y;
 }

 int iboo(int x, int y)
 {
     return x+y;
 }

 class Foo
 {
 public:
     void foo(int x, int y)
     {
         std::cout << "Class foo: " << x/y << std::endl;
     }

     int boo(int x, int y)
     {
         return x * (x % y)*(x - y);
     }
 };

 int main()
 {
     Foo cfoo;

     TDelegateMulti<EEnumerator, void(int, int)> MultDelegate;
     MultDelegate.attach<EEnumerator::EFirst>(&foo);
     MultDelegate.attach<EEnumerator::ESecond>(&boo);
     MultDelegate.attach<EEnumerator::EThird>(&cfoo, &Foo::foo);

     MultDelegate.execute(5, 6);

     TDelegateMulti<EEnumerator, int(int, int)> MultDelegateE;
     MultDelegateE.attach<EEnumerator::EFirst>(&ifoo);
     MultDelegateE.attach<EEnumerator::ESecond>(&iboo);
     MultDelegateE.attach<EEnumerator::EThird>([&](int x, int y)
     {
         return x*x - cfoo.boo(x*y, x%y) + y*y;
     });
     MultDelegateE.attach<EEnumerator::EFourth>(&cfoo, &Foo::boo);

     auto results = MultDelegateE.eval(5, 9);
     for(auto& [_key, _value] : results)
     {
         std::cout << _value << std::endl;
     }

     return 0;
 }
```



```cpp
```

_Filename: _multi_delegate.cpp

