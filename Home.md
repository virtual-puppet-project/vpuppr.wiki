# openseeface-gd

## Setting up a `.glb` file for face tracking
Unlike `.vrm` files, `.glb` does not provide any specification for humanoid features. Thus, you must import your `.glb` file into Godot and add a custom script to handle facial tracking.

1. Download Godot 3.4. Earlier version of Godot will not be able to run the project.
2. Create a new scene with your model. (control + shift + a) and then select your `.glb` file.
3. Add a new script to the root node. This script must inherit from `BasicModel`.
4. In the `_ready()` function, add this line `has_custom_update = true`.
5. Add a new function with the signature `func custom_update(data: OpenSeeGD.OpenSeeData, interpolation_data: InterpolationData) -> void:` . This function will override the built-in `custom_update(...)` function.
6. Fill out logic that needs to be updated every 1/60th of a second. The built-in [VRMModel.gd](https://github.com/you-win/openseeface-gd/blob/master/entities/vrm/VRMModel.gd) script has an example of how the eyes and mouth are manipulated using the [tracking-data](https://github.com/you-win/openseeface-gd/blob/master/utils/OpenSeeGD.gd#L20).
7. Re-export the project using a template from my Godot [fork](https://github.com/you-win/godot/releases). These custom templates are needed because Godot does not allow for runtime `.glb` loading by default.
8. Run the exported program and load in your new `.tscn` file.

If there are any questions about this process, please ask in the [Discord!](https://discord.gg/6mcdWWBkrr)
