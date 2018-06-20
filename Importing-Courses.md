**Notes:**
- The base authoring tool and course for import framework versions must be compatible (i.e. trying to import a v3 course into an install with framework v2 will not work).
- The course source files must be in the root of the zip. A zip containing a nested folder will be rejected.
- If the imported zip contains assets that are not in one of the default folders (assets, images, video, audio) all asset folders must be entered into the Assets folders field. 
- Plugins that are already installed in the authoring tool will be ignored. They will not be upgraded.
- In order to prevent duplicates import will check if an asset already exists in the authoring tool before importing.
