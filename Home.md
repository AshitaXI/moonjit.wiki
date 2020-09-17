# Building MoonJIT For Ashita

Building MoonJIT for Ashita consists of a few basic steps and requirements. Below you can find a short tutorial to help get you up and running quickly.

_**Please Note:** If you are an addon developer, or building an addon library, you should **NOT** be self-building our Lua library. You should use the library included in the Ashita SDK! This ensures your linking matches ours and does not cause any runtime errors/issues. Users should only be building this library manually if they plan to submit custom changes, additional libraries to be included in our `luaex` repo, or similar._

### Prerequisites

  * Microsoft Visual Studio 2019 16.7 or newer.
  * Optional: Git (To clone repos.)

## Preparations

To begin, you will need to clone two repositories. In this tutorial, I will be using my current personal paths as examples. (You should adjust accordingly, being mindful that the paths need to be consistent if moved.)

1. Create a new folder to hold the dependencies we will be using for Ashita. For me, I have this located in:
`Z:\Github\AshitaXI\`

2. Clone the following two repositories into this new folder:
   * https://github.com/AshitaXI/moonjit.git - This repository.
   * https://github.com/AshitaXI/luaex.git - The extensions added to Lua that Ashita makes use of. (Required.)

## Building

To build, we need to use the Visual Studio command-line tools. 

1. Launch a new instance of `x86 Native Tools Command Prompt for VS 2019` from your Start Menu (as admin if needed). 
2. Navigate to the folder we created earlier. For me, those commands would be:
    * `Z:`
    * `cd Z:\Github\AshitaXI\`
3. Navigate to the moonjit folder, once there we need to make a few folders to prepare the build environment.
    * `cd moonjit`
    * `cd src`
    * `mkdir build\debug\`
    * `mkdir build\release\`

Now we should have everything ready to build. We can build for both debug and release modes via the following two commands. (Ashita uses MoonJIT as a static library to reduce DLL clutter. Thus, we use the `static` argument.)

  * To build debug: `msvcbuild_ashita.bat debug static`
  * To build release: `msvcbuild_ashita.bat static`

At this point, the build should succeed, and we will now have the following libraries available:
  * Debug: `Z:\Github\AshitaXI\moonjit\src\build\debug\lua51.lib`
  * Release: `Z:\Github\AshitaXI\moonjit\src\build\release\lua51.lib`
