# Initialize

How to initialize Dawn Framework

**Please follow these steps:**

    1. Create Engine Object    
    2. Initialize Engine Object (GLFW)    
    3. Create Window Object    
    4. Make Window Current Context    
    5. Initialize GLEW    
    6. Show Window    
    7. Loop    

### Code: main.cpp    

    int main()    
    {    
	    DApp::Engine = new DEngine(); //Step 1    
	    DApp::Engine->Initialize();   //Step 2    
	    DWindow *Window = DApp::Engine->WindowManager->NewWindow(800, 600, "Dawn Framework Sample Window"); //Step 3    
	    DApp::Engine->WindowManager->MakeCurrent(Window); //Step 4    
	    DApp::Engine->InitializeContext();                //Step 5    
	    Window->Initialize();                             //Step 6    
	    Window->Show();                                   //  |
	    DApp::Engine->Loop();                             //Step 7    
	    return 0;    
    }
