# Spine 4.3 for Unity Assets

This branch of the [Spine Runtimes fork](https://github.com/crafty-racoon/spine-runtimes) provides a Unity-only Git submodule. Install it at `Assets/Plugins/Spine/SDK`. Keep the project settings asset at `Assets/Plugins/Spine/Editor/SpineSettings.asset` outside the submodule. Remove the corresponding Git or registry dependencies from the Unity package manifest when adopting this distribution.

## Source and updates

The [pinned source](https://github.com/crafty-racoon/spine-runtimes/tree/169d952ef5206289d54d86fd398dad0dba20fb74) supplies these trees. The initial export retains their Git tree identities, package metadata, shader and script GUIDs, and the root license. This distribution has separate history from the upstream multi-platform development branch.

| Distribution folder | Source tree | Version |
| --- | --- | --- |
| spine-csharp | spine-csharp/src | 4.3.40 |
| spine-unity | spine-unity/Assets/Spine | 4.3.111 |
| urp-shaders | spine-unity/Modules/com.esotericsoftware.spine.urp-shaders | 4.3.25 |

When updating, compare these three trees against the previous pin and retain their metadata. Preserve the local Editor settings path and the relative shader includes across the Unity and URP trees. Validate assembly ownership, settings creation and reload, and shader import before updating consumer gitlinks. Unity supplies the Universal Render Pipeline and UGUI.

See the [Spine Runtimes license](LICENSE.md) and the license notices in the source files.
