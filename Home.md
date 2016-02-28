# Overview
Welcome to the VS-MinGW wiki!  This page provides a high-level overview of the project, which is a platform toolset for Visual Studio which integrates the Clang and GCC toolchains through the MinGW environment. The goal of the library is to bring the support of a wider range of C++ 11 and 14 features which have not yet been implemented in MSVC to Visual Studio development.

## Instructions
### Installation
Visual Studio does not perform builds itself, but rather delegates the process to MS-Build. It is MS-Build which is customized by this platform toolset. To install the toolsets for MinGW and TDM-MinGW, first locate your MS-Build folder, typically this is 'C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0', then navigate into the 'Platforms' sub-folder of the sub-folder for your compiler version. For Visual Studio 2015 this is 'v140' and for Visual Studio 2013 this is 'v120'.
* Full path (2015): C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V140\Platforms
* Full path (2013): C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Platforms

To install the toolsets, simply copy over the whole 'MinGW' and/or 'TDM-MinGW' folders from this repository into the platform folders shown above.
### Configuration
Once installed, navigate to 'Configuration Manager' inside Visual Studio and add the relevant platform toolset (click the 'Platform' drop-down for the desired project and click '<New>...'). This will add the platform toolset(s) to a particular project, allowing you to customize its settings in the ordinary project property pages. Navigate to those pages, select the new platform from the drop-down, open the 'VC++ Directories' page and fill in the correct folders in the 'MinGW Installation' and 'LLVM Installation' fields.