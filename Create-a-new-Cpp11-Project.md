* Create a new C++ Project
* Select MinGW GCC and Finish
* Go to `Project Properties` / `C/C++ Build` / `Settings` / `GCC C++ Compiler` / `Miscellaneous`
* Add "-std=c++11" at the end of the statement in `Other flags`
* Create a main.cpp file and add the following code:  
  
```
#include <iostream>
using namespace std;

int main()  
{  
	cout << "Hello World!" << endl;

	int array[] = { 11, 22, 33, 44, 55};
	for (auto i : array)
	{
		cout << "element: " << i << endl;
	}

	return 0;
}
```  
* Build and Run the code the expected result is:  
```
Hello World!
element: 11
element: 22
element: 33
element: 44
element: 55
```