# Installation

Here is how to get started with ME.BECS.
> **Notice:** ME.BECS requires Unity 2023.1 or later.

* Add csc.rsp file into your projects root folder (Assets), add corresponding defines:
```
-define:EXCEPTIONS_CONTEXT
-define:EXCEPTIONS_THREAD_SAFE
-define:EXCEPTIONS_COLLECTIONS
-define:EXCEPTIONS_COMMAND_BUFFER
-define:EXCEPTIONS_ENTITIES
-define:EXCEPTIONS_QUERY_BUILDER
-define:EXCEPTIONS_INTERNAL
-define:EXCEPTIONS
```
* Add required dependencies to your project:
```
"com.unity.collections": "2.1.4",
"com.unity.ui": "2.0.0",
"com.unity.jobs": "0.70.0-preview.7",
"com.unity.burst": "1.8.12",
"com.unity.mathematics": "1.2.6",
"com.unity.profiling.core": "1.0.2",
```
### Install via UPM
In unity editor use the Unity Package Manager (top menu: Window > Package Manager)
* Open the add ![image12](https://github.com/chromealex/ME.BECS/assets/79633919/3aa5c52b-362f-4970-8e10-ba1f2b7483be) menu.
* Choose Add package from git URL option.

![image4](https://github.com/chromealex/ME.BECS/assets/79633919/e4b09b1d-c606-4117-be36-e4f96ceb61ac)
* Paste git url into this line and click install.

![image11](https://github.com/chromealex/ME.BECS/assets/79633919/fbce0fdd-ed06-434f-bbdd-c130a7059307)

### Install via UPM (using manifest.json) 
Navigate to your project's manifest.json file, then add this package in dependencies block:

### Install manually (using .unitypackage) 
You can find the latest .unitypackage on the releases page, download it and then import into your project as any other .unitypackage






