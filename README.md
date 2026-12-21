# Place a bat model in AR

Tap a detected plane to place a 3D bat model in an Android augmented reality scene.

## 3D model preview

The app opens a live AR camera view. This untextured render shows the bundled mesh used for placement. See the [AR layout](app/src/main/res/layout/activity_main.xml).

| [Bat mesh](app/sampledata/Mesh_Bat.obj) |
| :---: |
| <img src="docs/screens/model.png" width="560" alt="Bat mesh"> |

## How it works

The AR fragment reports a plane hit. The activity loads Mesh_Bat.sfb, attaches a transformable node to the anchor and assigns the model as its renderable.

**Android / Java** · [MainActivity.java](app/src/main/java/com/example/ugreality/MainActivity.java) · [Mesh_Bat.sfb](app/src/main/assets/Mesh_Bat.sfb)

## Run locally

Open the repository root in Android Studio. Install Android SDK Platform 29 for the [app module](app/build.gradle), sync with the included Gradle wrapper and run `app` on a compatible physical device running API 24 or later.

## Try it

Use an ARCore-compatible phone with camera access. Scan a well-lit textured surface, tap the detected plane and inspect placement from another angle.
