## Installing Freetype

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

## Installing Glfw

The best way to download GLFW3 on Windows is to use vcpkg. Follow these steps:

1. Install GLFW3 using vcpkg:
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