# Video Cutter for Android

Cut parts out of a video on your phone. You mark a part by its start and end time, then
remove it, or keep only it, and save the result. You can mark two, three or more parts,
even parts that share time, and cut them all in one go.

Made for screen reader users: every control is named, every change is spoken, and nothing
is done by dragging.

## What it does

- Open a video or audio file with a plain, labelled button
- Says how long the file is, and every time you mark or step
- Mark the start and the end with big buttons, the phone's volume keys (volume up marks the
  start, volume down marks the end), or by typing minutes, seconds and milliseconds
- One second and a tenth of a second steps on each end, and ten seconds back and forward
  while listening
- Play the part you are marking, to check both edges by ear
- Preview the whole result before saving: the kept stretches are played one after another,
  so it sounds the way the saved video will
- Remove the marked parts, keep only them joined, or keep each part as its own video
- Clear the marked parts and start again, or start again with a new video
- One pass, then the result is saved in Movies, in a folder called Video Cutter, with a
  spoken confirmation of what was cut, how long it is, and where it went
- A volume control on the player screen, because the volume keys mark while a video is open

Everything happens on the phone. The app has no internet permission: the video never leaves
the phone. No account, no ads, no paid services.

## How the cutting works

Media3 Transformer re-encodes the kept stretches and joins them in one pass. A cut lands on
the frame that was marked, which a plain stream copy cannot do: a copy can only start on a
key frame, which can be a second or more from the mark. The "720 pixels high" option makes
the result smaller and faster.

The time maths and the plan for a cut are in `CutterCore.java`, ported line for line from
the web page's `cutter-core.js` so that both behave the same way and say the same words.

## Building

- Android SDK 36, JDK 17, Gradle 8.14.3
- `gradle :app:assembleRelease`, then `zipalign -p 4` and `apksigner sign`
- Package `com.kirantavare.videocutter`, minSdk 24, targetSdk 36

The release APK is signed with a key kept for this app only, so it installs alongside the
other apps and can be updated in place.

## Files

- `app/src/main/java/com/kirantavare/videocutter/MainActivity.java` - the screen, the marking,
  the parts list, the volume keys, the preview and the spoken announcements
- `CutterCore.java` - the time maths, the plan, the spoken wording, the clip windows
- `Trimmer.java` - Media3 Transformer: one clipped item per kept stretch, joined in one sequence
- `Saver.java` - saves into Movies/Video Cutter through MediaStore, or the folder directly on
  Android 9 and older
- `MediaProbe.java` - the file's length and whether it has a picture and a sound

## Checks

- `CutterCore` gives the same answers as the web page's `cutter-core.js` for 310 generated
  cases (938 lines of output, including every error message and every spoken sentence)
- The clip windows handed to the cutter were checked on 598 stretches: none empty, none
  negative, joined results in order, remove results never overlapping, rounding drift under
  a thousandth of a second

## Versions

- `video-cutter-android-source.zip` - the source of v1.0
- `video-cutter-android-source-v1.1.zip` - the source of v1.1: play and pause on a marked part, a button that clears the marks for this part, and short words when marking with the volume keys
- `video-cutter-android-source-v1.2.zip` - the source of v1.2: the preview plays the finished video, with play and pause on the same button and a part before and a part after to jump to
- `video-cutter-android-source-v1.4.zip` - the source of v1.4: nothing spoken over the video
- `video-cutter-android-source-v1.6.zip` - the source of v1.6: only the play buttons stay silent, every other announcement is back, and the finished video can be shared
- `video-cutter-android-source-v1.7.zip` - the source of v1.7: the three mode choices come first, and the chosen mode is said when the app opens
- `video-cutter-android-source-v1.9.zip` - the source of v1.9: a fast cut that copies instead of re-encoding, the screen kept awake while it cuts, undo of the last action, and a name plus a chosen folder for the saved video
- `video-cutter-android-source-v2.0.zip` - the source of v2.0: the same as v1.9, with the two "How to cut" labels no longer ending in a full stop, and the speed choices disabled while a cut runs
