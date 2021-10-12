* **t_piIntro_camera**
* **tls_Camera.mlx**

PBRT renders scenes onto the film through a camera. There are four different types of cameras implemented in ISET3d.

* perspective (also called 'pinhole' in the documentation)
* omni - Elaboration of realistic that permits us to model certain aspherics and to place microlenses on the sensor surface
* realistic - Basic camera model from PBRT
* realisticEye (special case for the sceneEye class in ISETBio; models the human eye)

Normally for ISETCam/ISET3d we use either a pinhole camera or the omni camera.  The pinhole is useful for rendering ISETCam scene data, and the omni camera is useful for simulating a variety of different lenses.  Many lenses parameter files are stored in ISET3d/data/lens, and the analysis of lenses is managed through the ISETLens repository.

To add a camera with a specific lens to the rendering recipe, we first create a camera piCameraCreate(), then specify its parameters, and finally add it to the recipe.  These actions are illustrated in the scripts.

[Camera position and motion](Camera-position)
