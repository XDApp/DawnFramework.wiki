# Debug Manager  
## Information  
A manager used to output debug data.   

+ Class | DDebugManager   
+ BaseClass | DawnEngineObject  

+ Header | [DDebugManager.h](../../blob/master/Source/DDebugManager.h)  
+ Source | [DDebugManager.cpp](../../blob/master/Source/DDebugManager.cpp)  

+ Access | DF->DebugManager  


## Functions
#### `void DebugPrint(std::string DebugString)`
Print Debug Data to Immediate Window (in Visual Studio) and Console
#### `void Error(DawnEngineObject* Sender, std::string Detail)`
Print Error Message to Immediate Window (in Visual Studio) and Console
#### `void Message(DawnEngineObject* Sender, std::string Detail)`
Print Simple Message to Immediate Window (in Visual Studio) and Console
#### `void ClassPrint(DawnEngineObject* Sender, std::string Detail)`
Print Message to Immediate Window (in Visual Studio) and Console.     
This function will show class name.