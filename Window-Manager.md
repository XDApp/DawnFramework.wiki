# Window Manager  
## Information  
A manager used to manage windows.   

+ Class | DWindowManager  
+ BaseClass | DawnEngineObject  

+ Header | DWindowManager.h  
+ Source | DWindowManager.cpp  

+ Access | DF->WindowManager  


## Functions
#### `DWindow* NewWindow(int Width, int Height, std::string Title)`       
Create a new window.
#### `void MakeCurrent(DWindow* Window)`    
Make this window the current render window.
#### `bool HasWindowAvailable()`    
If all the windows are destroyed, this returns false.
#### `void DestroyWindow(DWindow* Window)`    
Immediately destroy window.    
We strongly recommend CloseWindow instead of this.
#### `void CloseWindow(DWindow* Window)`    
After update all the windows, close this window.