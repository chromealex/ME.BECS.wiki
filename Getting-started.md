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
* Install via UPM

In unity editor use the Unity Package Manager (top menu: Window > Package Manager)

Open the add ![image12](https://github.com/chromealex/ME.BECS/assets/79633919/3aa5c52b-362f-4970-8e10-ba1f2b7483be) menu.

Choose Add package from git URL option.

<img width="223" alt="image2" src="https://github.com/chromealex/ME.BECS/assets/79633919/a15bd198-52ca-4c2d-aef2-8d82c330623b">

Paste git url into this line and click install.

![image11](https://github.com/chromealex/ME.BECS/assets/79633919/fbce0fdd-ed06-434f-bbdd-c130a7059307)

* Manual installation (using .unitypackage)

You can find the latest .unitypackage on the releases page, download it and then import into your project as any other .unitypackage

* Allow unsafe code in your project. 
 
Navigate to Edit > ProjectSettings > Player > OtherSettings (DropDown), and under “Additional Compiler Arguments section tick “Allow ‘unsafe’ code”.

<img width="276" alt="image8" src="https://github.com/chromealex/ME.BECS/assets/79633919/6e5f7591-63f1-4aeb-b6c4-3f487b03ab1f">

* Create your project

Right click in your project tab Create > ME.BECS > Create Project 

<img width="666" alt="image2" src="https://github.com/chromealex/ME.BECS/assets/79633919/a8df561b-72e4-4007-8b6a-f4ea9481fa8a">

Enter the name of your project folder (ProjectName). This automatically generates the projects folder and all the necessary files, also - (ProjectName)Initializer prefab will appear on your scene.

<img width="282" alt="image11" src="https://github.com/chromealex/ME.BECS/assets/79633919/373f0f79-a137-4084-b388-9cfd91878a0e">
<img width="269" alt="image6" src="https://github.com/chromealex/ME.BECS/assets/79633919/598fe4d1-88cf-45a6-9f59-bc679d05ea80">
<br />
<img width="575" alt="image2" src="https://github.com/chromealex/ME.BECS/assets/79633919/704cc776-27df-464d-b52f-32434e99966d">

* Create your HelloWorldSystem

> **Notice:** All aspects, components, systems and other elements have to be created inside the (ProjectName) folder!

```
using ME.BECS;
using UnityEngine;

namespace HelloWorldProject.System
{
    public unsafe struct HelloWorldSystem : IAwake
    {
        public void OnAwake(ref SystemContext context)
        {
            Debug.Log($"Hello world! {context.world.Name}");
        }
    }
}
```
* In your project folder find (ProjectName)-FeatureGraph file, double click it

<img width="940" alt="image9" src="https://github.com/chromealex/ME.BECS/assets/79633919/a17df50a-d258-49b6-aa45-bce157d4aa77">

* Right click on empty space inside graph window and choose : “Create system”

<img width="323" alt="image3" src="https://github.com/chromealex/ME.BECS/assets/79633919/38075459-20aa-4793-8901-3920d349ae45">

* Choose HelloWorldSystem in graph node dropdown:

<img width="332" alt="image2" src="https://github.com/chromealex/ME.BECS/assets/79633919/69e4b49d-bf17-425c-998b-73ec219410f8">

* Connect Start and Exit nodes with HelloWorldSystem Node:

<img width="848" alt="image6" src="https://github.com/chromealex/ME.BECS/assets/79633919/32e71598-abee-4cc9-a5e7-958918593a1b">

* Click Save Graph and Compile Graph buttons, click play mode.


