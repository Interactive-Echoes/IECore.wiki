<div align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://github.com/Interactive-Echoes/IECore/raw/master/Resources/IE-Brand-Kit/IE-Logo-Alt-NoBg.png">
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Interactive-Echoes/IECore/raw/master/Resources/IE-Brand-Kit/IE-Logo-NoBg.png">
  <img alt="IELogo" width="128">
  </picture>
</div>

# Welcome to the IECore Wiki!

**IECore** is a open-source library designed for Linux, Windows and macOS applications that leverages ImGui as its user interface.  
The library includes an abstracted renderer class, robust logging and assertion features, as well as useful utilities and ImGui extension logic.  
Currently, only Vulkan is implemented as a rendering backend, but support for additional backends will be added in the future.

***

## Prerequisites

### Installing Vulkan

To compile IECore, the Vulkan SDK must be installed. For Linux, Windows and macOS, visit the LunarG Vulkan SDK Getting Started website [here](https://vulkan.lunarg.com/sdk/home). Make sure to select your current operating system from the options provided on the site.

> [!NOTE] 
> You only need to install the Core Vulkan Library. No other components are required. 

Test if Vulkan is Properly Installed:
To test the installation, open PowerShell and run the following command: 
```sh
vulkaninfo
```
If this command runs successfully, then Vulkan is properly installed and you are good to go.

> [!IMPORTANT]
> After the installation is complete, ensure that the Vulkan SDK bin directory is added to the PATH system environment variable. Additionally, make sure that the VK_SDK_PATH and VULKAN_SDK environment variables are properly defined.

### Compiling glfw

The C/C++ development environments for Windows and macOS come with all necessary dependencies for compiling GLFW, but on Linux you will need a few extra packages.

#### RHEL Based (Fedora)

On Red Hat and derivatives like Fedora you will need the libXcursor-devel, libXi-devel, libXinerama-devel and libXrandr-devel packages to compile for X11. These will pull in all other dependencies.

```sh
sudo dnf install libXcursor-devel libXi-devel libXinerama-devel libXrandr-devel
```

#### Debian Based (Ubuntu)

On Debian and derivatives like Ubuntu the xorg-dev meta-package to compile for X11.

```sh
sudo apt install xorg-dev
sudo apt install libglib2.0-dev
```

***

## Getting Started

Launch your preferred terminal and navigate to a empty working directory.  
Clone IECore to the working directory. 
```sh   
git clone https://github.com/Interactive-Echoes/IECore.git
cd IECore
```
IECore uses CMake as its build system. To get started, ensure you have CMake installed and follow these steps:

1. **Make sure IECore and all of its submodules are synced:**  
    ```sh
    git submodule update --init --recursive .
    git pull --recurse
    ```

2. **Generate Build Files:**  
    ```sh
    cmake -S . -B ./build -DCMAKE_BUILD_TYPE=Release
    ```
    This command creates a `./build` directory where all the CMake-generated files will be placed.

3. **Build IECore:**  
    ```sh
    cmake --build ./build
    ```
    After building, you can find the executable and library dependencies in the `./build/bin` directory including `IECore`.

4. **Run the Example:**  
    Locate and double-click `IECoreExample` in the `./build/bin/` or `./build/bin/<config>` directory or run 
    ```sh
    ./build/bin/IECoreExample
    :: ./build/bin/Debug/IECoreExample
    :: ./build/bin/Release/IECoreExample
    ``` 
    to verify that the window and ImGui demo window are working correctly.

## Integrating IECore

To integrate the built IECore library into your application:

1. **Include IECore in Your Project:**  
    Add the IECore directory to your application's project directory or if your application is using Git simply call:
    ```sh
    git submodule add https://github.com/Interactive-Echoes/IECore.git ThirdParty/IEcore
    git submodule update --init --recursive
    ```

2. **Update `CMakeLists.txt`:**  
    In your application's `CMakeLists.txt`, include IECore by adding:
    ```cmake
    add_subdirectory(<path_to_IEcore>)
    # Example: add_subdirectory(ThirdParty/IEcore)
    target_link_libraries(<your-target> PUBLIC IECore)
    ```

    And add IECore directory to your includes
    ```cmake
    target_include_directories(<your-target> PUBLIC <path_to_IEcore>)
    ```

3. **Verify Integration:**  
    Include the `IECore.h` file in your application and verify the integration by compiling with:
    ```cpp
    #include "IECore.h"

    int main()
    {
        IEResult Result(IEResult::Type::Success, "Successfully linked IECore");
        const bool Pass = Result;

        return 0;
    };
    ```

***

## Code Example

You can find this same example file here [IECoreExample](https://github.com/Interactive-Echoes/IECore/blob/master/Examples/main.cpp)

### Simple Demo App Class
In a simple demo app class, ensure that you instantiate `IERenderer`. In this example, we use `IERenderer_Vulkan`.  
Additionally, provide a getter for easy access to the renderer instance.

Create an `OnPreFrameRender()` function that will serve as the entry point for the app's logic. Optionally, you can include an `OnPostFrameRender()` function.

**Code:**
```cpp
#include "IECore.h"

class DemoApp
{
public:
    DemoApp() : m_Renderer(std::make_unique<IERenderer_Vulkan>()) {}
    IERenderer& GetRenderer() { return *m_Renderer; }

public:
    void OnPreFrameRender()
    {
        ImGui::ShowDemoWindow();
        //...
    }

    void OnPostFrameRender()
    {
        //...
    }

private:
    std::unique_ptr<IERenderer> m_Renderer;
};
```

### Initializing and Using IECore

#### Main Function Setup
In your main function or entry point, ensure you:

1. Initialize IERenderer via `IERenderer::Initialize(std::string("DemoApp"))`.
2. Create an ImGui context.
3. Call `IERenderer::PostImGuiContextCreated()`.

Now you are ready to start your application's main loop.

#### Main Loop Breakdown:
The while loop can loop on whether the app is running using `IERenderer::IsAppRunning()`. 

Inside the while loop we must do the following:
1. Create a New Frame:
    ```cpp
    Renderer.CheckAndResizeSwapChain();
    Renderer.NewFrame();
    ImGui::NewFrame();
    ```
2. Call the Apps OnPreFrameRender:
    ```cpp
    App.OnPreFrameRender();
    ```

3. Render and Present the Frame: 
    ```cpp
    ImGui::Render();
    Renderer.RenderFrame(*ImGui::GetDrawData());
    Renderer.PresentFrame();
    ```

**Code:**
```cpp
int main()
{
    DemoApp App;

    IERenderer& Renderer = App.GetRenderer();
    if (Renderer.Initialize(std::string("DemoApp")))
    {
        if (ImGuiContext* const CreatedImGuiContext = ImGui::CreateContext())
        {
            ImGuiIO& IO = ImGui::GetIO();
            IO.ConfigFlags |= ImGuiConfigFlags_NavEnableKeyboard | ImGuiConfigFlags_IsSRGB;
            if (Renderer.PostImGuiContextCreated())
            {
                ImGui::IEStyle::StyleIE();
                IO.IniFilename = nullptr;
                IO.LogFilename = nullptr;

                IEClock::time_point StartFrameTime = IEClock::now();
                IEDurationMs CapturedDeltaTime = IEDurationMs::zero();

                while (Renderer.IsAppRunning())
                {
                    StartFrameTime = IEClock::now();

                    Renderer.CheckAndResizeSwapChain();
                    Renderer.NewFrame();
                    ImGui::NewFrame();

                    // On Pre Frame Render
                    // Pre-Frame App Code Goes Here
                    App.OnPreFrameRender();
                    Renderer.DrawTelemetry();
                    // On Pre Frame Render
                    
                    ImGui::Render();
                    Renderer.RenderFrame(*ImGui::GetDrawData());
                    Renderer.PresentFrame();

                    // On Post Frame Render
                    // Post-Frame App Code Goes Here
                    App.OnPostFrameRender();
                    // On Post Frame Render

                    CapturedDeltaTime = std::chrono::duration_cast<IEDurationMs>(IEClock::now() - StartFrameTime);
                    // Captured delta time can be used to enforce a fixed frame rate

                    if (Renderer.IsAppWindowOpen())
                    {
                        Renderer.WaitEventsTimeout(0.1f);
                    }
                    else
                    {
                        Renderer.WaitEvents();
                    }
                }
            }
        }

        Renderer.Deinitialize();
    }

    return 0;
}
```