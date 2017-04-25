Welcome to the _Falling Up_ Wiki!

_Falling Up_ is built in the [Unreal Engine](https://www.unrealengine.com/what-is-unreal-engine-4). Development requires version 4.14.3 or above, which can be downloaded [here](https://www.unrealengine.com/download).

To get started, clone this repository and launch the project via the ```FallingUpVR.uproject``` file. If using version control, using [GitHub Desktop](https://desktop.github.com) is highly recommended.

The ```Master``` branch is where all platform-independent changes should take place. There is a branch for each of the currently shipping platforms (```Android```, ```WindowsMac```, ```OculusRift```). These branches should be routinely kept up to date with the master branch -- the only changes to these branches should be those that are platform specific. For example, the controls between the Android and OculusRift versions are different; these configuration changes should be reflected in each non-master branch.