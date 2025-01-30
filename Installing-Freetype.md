## Linux

FreeType is available via both apt and dnf package managers. To install it, follow these steps:

1. Install GLFW3:   
     * Using apt:
       ```bat
       sudo apt install libfreetype6 libfreetype6-dev
       ```
     * Using dnf:
       ```bat
       sudo dnf install freetype freetype-devel
       ```   

2. Verify Installation:  
     * Using apt:
       ```bat
       dpkg -l | grep libfreetype
       ```
     * Using dnf:
       ```bat
       dnf list --installed freetype-devel
       ```

## Windows

The best way to download Freetype on Windows is to use vcpkg. Follow these steps:

1. Install Freetype using vcpkg:
    * Open PowerShell and run the following command: 
        ```bat
        vcpkg install freetype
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

The best way to download Freetype on macOS is to use the homebrew package manager.

> [!NOTE]
> To install homebrew open a terminal and run: 
> ```
> /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
> ```

1. Install Freetype using homebrew:
     * Open your terminal and run the following command:
       ```bat
       brew install freetype
       ```

2. Verify Installation:
     * Run:
       ```bat
       brew info freetype
       ```

> [!IMPORTANT]
> Make sure the PATH environment variable is set correctly and includes the GLFW binaries and header files.