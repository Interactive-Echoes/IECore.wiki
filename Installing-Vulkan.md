# Installing Vulkan

## Windows

To install the Vulkan SDK on Windows, follow these steps:

1. Download the Vulkan SDK Installer:  
    * Obtain the Vulkan SDK installer from LunarG. You can find the download link here.

2. Run the Installer:  
    * After downloading the SDK, run the installer.
    > [!NOTE] 
    > You only need to install the Core Vulkan Library. No other components are required.  

    > [!IMPORTANT]
    > After the installation is complete, ensure that the Vulkan SDK bin directory is added to the PATH system environment variable. Additionally, make sure that the VK_SDK_PATH and VULKAN_SDK environment variables are properly defined.

3. Test if Vulkan is Properly Installed:
    * To test the installation, open PowerShell and run the following command:
        ```bat
        vulkaninfo
        ```
    * If this command runs successfully, then Vulkan is properly installed and you are good to go.

## macOS