## Linux

1. Install GLFW3 Using apt
     * Open your terminal and run the following command:
       ```bat
       sudo apt install libglfw3 libglfw3-dev
       ```
2. Verify Installation
     * Run
       ```bat
       dpkg -l | grep libglfw
       ```

## Windows

The best way to download GLFW3 on Windows is to use vcpkg. Follow these steps:

1. Install GLFW3 Using vcpkg:
    * Open PowerShell and run the following command: 
        ```bat
        vcpkg install glfw3
        ```

2. Verify Environment Variable:
    * Ensure that VCPKG_ROOT is properly defined in the system environment variable. You can check this by running the following command in PowerShell: 
        ```bat
        $env:VCPKG_ROOT
        ```

Once installed, CMake will be able to locate the required variables from vcpkg.

> [!IMPORTANT]
> Make sure VCPKG_ROOT is defined correctly. If the above command returns a valid path, the environment variable is set properly.

## macOS

The best way to download GLFW3 on macOS is to use the homebrew package manager.

> [!NOTE]
> To install homebrew open a terminal and run: 
> ```
> /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
> ```

With brew installed run:
```bat
brew install glfw
```

Make sure the PATH is set correctly and includes the GLFW binaries and header files. To verify that GLFW3 is installed correctly and that the PATH is set properly, you can check for GLFW3 header files and libraries with the following command:

```bat
brew info glfw
```