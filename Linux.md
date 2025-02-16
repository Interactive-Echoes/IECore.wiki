## Installing Freetype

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

## Installing Glfw

#DEPRECATED see Compiling GLFW3

GLFW3 is available through both the apt and dnf package managers. To install it, follow these steps:

1. Install GLFW3:   
     * Using apt:
       ```bat
       sudo apt install libglfw3 libglfw3-dev
       ```
     * Using dnf:
       ```bat
       sudo dnf install glfw-devel
       ```   

2. Verify Installation:  
     * Using apt:
       ```bat
       dpkg -l | grep libglfw
       ```
     * Using dnf:
       ```bat
       dnf list --installed glfw-devel