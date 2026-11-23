# Forma for Windows

Forma is a voxel editor for Windows x64. Paint on a 256 × 256 × 256 grid, draw shapes, extrude faces, and organize a model into layers. The editor opens with *Northern Lighthouse*, a five-layer scene you can edit immediately. Choose **File → New** to start with an empty scene.

![Forma on Windows showing Northern Lighthouse, with editing tools on the left and the layer inspector on the right](docs/forma-windows.png)

## Build in Visual Studio 2026

Install **Visual Studio 2026** with the **Desktop development with C++** workload, the **MSVC v145** x64 tools, and **Windows SDK 10.0.26100.0**. Forma uses `/std:c++latest`, C++/WinRT, WinUI 3, and Direct3D 11. The Windows App SDK dependencies are pinned in `packages.config`.

1. Open [Forma.sln](Forma.sln) in Visual Studio 2026.
2. In Solution Explorer, right-click the solution and choose **Restore NuGet Packages**. The first restore requires access to NuGet.org.
3. To debug the editor, select **Debug | x64** and press **F5**. For an optimized build, select **Release | x64** and press **Ctrl+Shift+B**.

The executable is in `bin\x64\Debug` or `bin\x64\Release`. To run Forma outside Visual Studio, keep `Forma.exe` together with the libraries and resources in its output directory.

## Build and test from PowerShell

Run this command from the repository root.

```powershell
.\build.ps1 -Test
```

The script restores dependencies, builds the Release x64 solution, copies the runtime libraries, and starts the editor's self-test. The test opens a WinUI window and checks Direct3D rendering, VXL and VOX round trips, editing operations, and export. It writes its report and test files to `obj\checks`. To build the editor without running the test, use `.\build.ps1`.

## Controls

| Action | Keyboard or mouse |
| --- | --- |
| Add, paint, erase, sample a color, select | V, B, E, I, S |
| Draw a line, rectangle, or box | L, R, O |
| Extrude or flood fill | X, K |
| Orbit or pan | Right-drag to orbit, Shift-drag to pan |
| Zoom or fit the scene | Scroll to zoom, F to fit |
| Change brush size | [ and ] |
| Toggle a horizontal slice and adjust its height | Y to toggle, comma to lower, period to raise |
| Copy, cut, or paste a selection | Ctrl+C, Ctrl+X, Ctrl+V |
| Confirm or cancel placement | Enter or click to place, Esc to cancel |
| Undo or redo | Ctrl+Z, Ctrl+Y |
| Open, save, or save as | Ctrl+O, Ctrl+S, Ctrl+Shift+S |

## File formats and examples

- **VXL** stores an editable project, including its layers, palette, and active layer. Open [Keeper's Cottage](Media/Keepers-Cottage.vxl) and set the horizontal slice to Y = 4 to see inside.
- **VOX** exchanges models with MagicaVoxel. Forma reads versions 150 and 200 and writes version 150. Try opening [Desert Bloom](Media/Desert-Bloom.vox) with **File → Open**.
- **PNG** captures the current camera view, including the active slice. **OBJ + MTL** exports visible layers as a mesh with materials. Both export options are in the **File** menu.

Forma's source code is available under the [MIT License](LICENSE).
