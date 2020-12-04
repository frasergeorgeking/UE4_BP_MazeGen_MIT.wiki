This section will highlight all necessary prerequisites, as well as cover the setup process for the repository and project.

## Table of Contents
- [Table of Contents](#table-of-contents)
- [Prerequisites](#prerequisites)
- [Project Setup](#project-setup)
- [Editor Utility Widget Setup](#editor-utility-widget-setup)
  - [Editor Utility Widget Layout Examples](#editor-utility-widget-layout-examples)

## Prerequisites
* [Unreal Engine 4.25.x](https://www.unrealengine.com/en-US/)
* [Visual Studio 2017 v15.6 or Higher (VS 2019 v16.5 Recommended)](https://visualstudio.microsoft.com/vs/community/) / [Xcode 11.1](https://apps.apple.com/gb/app/xcode/id497799835)
  * Required for first-time module build - for more details see release notes [here](https://docs.unrealengine.com/en-US/Support/Builds/ReleaseNotes/4_25/index.html) or Unreal Engine VS docs [here](https://docs.unrealengine.com/en-US/Programming/Development/VisualStudioSetup/index.html).

## Project Setup
Clone the repository via `git clone https://github.com/frasergeorgeking/UE4_BP_MazeGen_MIT` or by downloading a [release](https://github.com/frasergeorgeking/UE4_BP_MazeGen_MIT/releases).

[[images/getting-started/uproject.png]]

Launch the `.uproject` file from the root of the repo directory, upon which you will be prompted to re-build the source module of the project. Select 'Yes' and wait for the build process to complete. If you encounter any issues during the re-build process, please ensure your Visual Studio installation has been configured for the ['Game development with C++'](https://docs.microsoft.com/en-us/visualstudio/install/modify-visual-studio?view=vs-2019) workload.

[[images/getting-started/rebuild_prompt.png]]

[[images/getting-started/starting_build.png]]

Upon successful re-build, the Unreal Editor will start to load and the default `DemoScene` level will open. This is the default level for the project and contains a `BP_MazeController` object with pre-configured parameters ready for maze generation.

[[images/getting-started/default_scene.png]]

## Editor Utility Widget Setup
If you intend to use the maze generator in the Unreal Editor (as opposed to only generating mazes at runtime), you may also wish to run the custom Editor Utility Widget. The Editor Utility Widget exposes the events and parameters of the generator to a given user in an accessible manner. The widget can be run by navigating to the `Content/Blueprints/UtilityWidgets` folder, right-clicking the `UWBP_MazeController` class and selecting 'Run Editor Utility Widget'.

[[images/getting-started/bpuw_content_browser.png]]

[[images/getting-started/bpuw_run.png]]

As this is the first time the Editor Utility Widget has been run, it will render the widget in a new window in the middle of the screen. As with any other Unreal Engine windows, the widget can be re-sized, moved to another display or docked amongst other pre-existing windows. Please find some example configurations below.

### Editor Utility Widget Layout Examples

[[images/getting-started/bpuw_layout_01.png]]

[[images/getting-started/bpuw_layout_02.png]]

[[images/getting-started/bpuw_layout_03.png]]

You can further maximise vertical screen space by hiding the tabs of widgets that are infrequently moved.

[[images/getting-started/hide_tab.png]]

Once you have configured a layout that you are happy with, you have the further option of saving or exporting the layout for later re-application.

[[images/getting-started/save_layout.png]]