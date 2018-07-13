## What is Follow? 
<u></u>
```
- The Follow application notifies alarm and way to destination altogether 
  when user make an event based on providing schedule and calendar

- Follow는 시간표와 달력을 기반으로 제공하여 사용자가 일정을 추가하면, 
  일정을 수행하는데 늦지 않게 도착할 수 있도록 알람과 함께 경로를 제공해주는 어플리케이션이다.
```
<br></br>

## Which functions does Follow have? 
<u></u>
1. Schedule.
- It is possible to set regulary schedule with start time and departure and destination and so on.
2. Calendar.
- It is possible to make an event with basic info.
3. Alarm.
- It is possible to set an alarm manually.
- If user set some schedule or make some events, the alarm will be set automatically. 
4. Searching the route.
- If user set some schedule or make some events, searching the way from departure to destination will be worked automatically. 
<br>And then, user can check the result how to get destination.
<br></br>
<br></br>

## How was the Follow developed?
- Basically schedule and calendar and alarm was developed based on open sources.
- For implementing map and searching the way, Google Map API, Google places API and Odysay API were used.
- All data of schedule and events are stored in SQL database which is provided in Android Studio itself.
- The key function of Follow is searching the way is worked automatically.<br> For this, it is implemented by thread in background.
<u></u>
<br></br>
<br></br>
<br></br>
<br></br>
### Overloading vs Overriding. 
<u></u>
1. Overloading.
- Reconstruct method which has same name with different return type or different number of parameter. 
<br>(동일한 이름의 함수를 재정의 한다. return type, parameter 개수 등으로 method를 구분짓는다.)
- Overloading exists in only object oriented language because compiler finds the method with name and parameter or type. <br>Otherwise, compiler of C language finds the method with only method's name.
<br>(객체 지향 언어에서는 method를 name과 parameter 등 부가 정보와 함께 search 하는 반면, C언어에서는 method name으로만 method를 search하기 때문에 overloading의 개념이 존재하지 않는다.)
```
int addition(int a, int b){
   return a+b;
}
@Overloading
int addition(int a, int b, int c){
   return a+b+c;
}
```
<br></br>
2. Overriding.
- Reconstruct method differently which has implemented in parent's class or child's class.
<br>(상속의 관계에서 동일한 이름의 method를 각각 다른 기능을 수행하도록 재정의 한다.) 
- Overriding should have same name with return type and number of parameter.
<br>(Overriding 할 경우, method의 이름과 type, parameter의 개수는 동일해야 한다.)
- In overriding, child's method should have broad access range.
<br>(Overriding 할 경우, child class의 method는 parent class의 method 보다 접근 제한자의 범위가 같거나 더 넓어야 한다.)</br>
```
void Parent :: Introduce(){
   cout<<"It's parent class"<<endl;
}
@Overriding
void Child :: Introduce(){
   cout<<"It's chidl class"<<endl;
}
```

<br></br>
<br></br>
<br></br>
### C++ notions
<u></u>
1. namespace
- namespace is able to set specific name's space for distinguishing functions have same names.
<br>(동일한 이름의 method를 구분하기 위해 name의 공간을 만들고 관리해주어, methods를 구별 가능하도록 하였다.)
- C Language
```
#include <iostream>

void function(void)
{
   std::cout<<"A의 method"<<std::endl;
}

void function(void)
{
   std::cout<<"B의 method"<<std::endl;
}

int main(void)
{
   function();
}
```

- C++ Language
```
#include <iostream>

namespace A
{
   void function(void)
   {
      std::cout<<"A의 method"<<std::endl;
   }
}

namespace B
{
   void function(void)
   {
      std::cout<<"B의 method"<<std::endl;
   }
}

int main(void)
{
   A::function();
}
```
- The notion of namespace is that it names specific space
- Normally we use "std::cin"" is also kind of namespace. 
<br>(std라는 이름공간 안에 존재하는 cin을 참조하겠다는 의미로 사용되는 것.)</br>
- ```::val``` can access gloabal variable.
<br>(```::```을 사용함으로써, C++ 에서는 전역변수를 call 한다는 의미를 가진다.)</br>
<br></br><br></br><br></br>
2. using
- using defines namespace and makes utility of namespace higher.
<br>(using은 이름공간에서 선언된 공간을 using 한다는 의미로, namespace 내부의 것을 이용할 때, 매번 namespace:: 로 참조해야 했던 문제점을 해결시켜준다.)</br> 
```
#include <iostream>

namespace A
{
   void function(void)
   {
      std::cout<<"A의 method"<<std::endl;
   }
}
using namespace A;
int main(void)
{
   function();
}
```
- With ```using namespace std;```, It is possible to use just ```cout<<"Hello world""<<endl```  
