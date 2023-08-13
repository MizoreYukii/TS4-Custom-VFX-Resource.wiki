I recommend checking out the currently available VFX in-game (EA or custom) before creating a VFX, in case it already exists. If a custom VFX exists that you would like to re-use for your project, contact the creator about a solution as base files are generally not included in the resource. After you have made your VFX and confirmed it is finished, either send the VFX to me and I will add it, or you fork the GitHub project. Please see [this](https://docs.github.com/en/get-started/quickstart/contributing-to-projects#about-forking) if you are unfamiliar with GitHub and contributing.

**Note:** When cloning to make your VFX, treat it as if you are making custom tuning. Include your creator name and give the VFX a name that fits and is unique. VFX have instances as well and its important to make them unique to avoid conflicts.

### **If you are _not_ submitting textures/meshes (please do this for almost all situations):**
1. You can either send the file to me on any platform (recommended, and you can skip the rest of the tutorial), or fork the project if you have a Git account.
2. After forking go to the "Custom" folder in the project. This is where regular VFX or altered conversions go.
3. Place _just_ the effect resource package in this folder, not the merged list or textures and/or meshes! The textures/meshes should remain inside your main mod package to avoid bloat. Your VFX package name needs to be the exact VFX name you used when cloning.
4. Send a pull request and it will be added to the Git, then eventually merged and updated on the download page for users.

### **If you _are_ submitting textures/meshes (please do this only if you know other creators will need it):**
1. You can either send the files to me on any platform (recommended, and you can skip the rest of the tutorial), or fork the project if you have a Git account.
2. After forking go to the "Custom" folder in the project. This is where regular VFX or altered conversions go.
3. Make sure your mesh packages are clean of things like strings, as they are not necessary, and it is ideal to submit only the Model and textures files and not include the Object Catalog or Object Definition, etc. If you do submit the Catalog and Definition as well, the object should be hidden from buy mode unless this is intentional or for user use.
4. Make sure your effect and textures/meshes are already packaged together in _one_ package, either manually merged or merged using S4S (_not_ with the VFX Tool), and place them in the folder. Your VFX package name needs to be the exact VFX name you used when cloning.
5. Send a pull request and it will be added to the Git, then eventually merged and updated on the download page for users.

### **NSFW VFX:** 
1. Please make sure the names are PG13 and not descriptive for what it is used for. 
1. If submitting textures/meshes (to avoid bloat, please do this only if you know other creators will need it), please make sure they and the names of objects, etc. are also PG13 and not descriptive. If the texture/mesh is obvious you will have to keep them in your mod instead, or in a widely used mod by the NSFW community with permission (like WW).