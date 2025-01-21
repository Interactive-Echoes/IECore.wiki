## Linux

FreeType is available via the apt package manager. To install it, follow these steps:

1. Install GLFW3 Using apt
     * Open your terminal and run the following command:
       ```bat
       sudo apt install libfreetype6 libfreetype6-dev
       ```
2. Verify Installation
     * Run
       ```bat
       dpkg -l | grep libfreetype
       ```

## Windows

The best way to download Freetype on Windows is to use vcpkg. Follow these steps:

1. Install Freetype Using vcpkg:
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

With brew installed run:
```bat
brew install freetype
```

Make sure the PATH is set correctly and includes the freetype binaries and header files. To verify that freetype is installed correctly and that the PATH is set properly, you can check for freetype header files and libraries with the following command:

```bat
brew info freetype
```