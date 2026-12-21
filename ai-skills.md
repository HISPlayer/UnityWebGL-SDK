# AI Skills

The HISPlayer Unity SDK package includes **AI skills**: files that help an AI coding assistant work with HISPlayer SDK 4.20.0 in a Unity project. The skills cover WebGL, and also the other platforms of the SDK, because the AI files are the same for all platforms.

A skill is a Markdown document with the steps for one task, the API names that the task uses, common problems and checks. The package also has reference files that the skills use.

The AI skills are **optional**. Playback, compilation and the editor tools of the SDK do not need them, and you can delete the folder.

## Where the files are

In a project that has the SDK package, the folder is usually:

```
Packages/com.hisplayer.hisplayersdk/AI/
```

| Folder | Content |
|---|---|
| `Skills/` | One folder for each task. Each folder has a `SKILL.md` file. |
| `References/` | The facts that the skills use: API names, features, project settings for each platform, what each platform supports, and problems with their fixes. Keep this folder together with `Skills/`. |

`README.md` in the same folder has the SDK version and the skills version.

## How to use the skills

Importing the SDK does not register the skills with your assistant. Use them in one of these ways:

1. **Name the file.** Ask the assistant to read the skill before it works. Use the full path from the project root:

   > Read Packages/com.hisplayer.hisplayersdk/AI/Skills/hisplayer-add-player/SKILL.md, then add a player for this URL to my scene.

2. **Register the folders.** Some assistants can find skills in their own skill folders. Follow the instructions of your assistant to add the folders in `Skills/`. Keep `References/` in the same place as `Skills/`: the skills point to it with relative paths.

3. **Give the content.** If the assistant cannot read local files, attach the `SKILL.md` file and the reference files that it names, or paste their text.

If you are not sure which skill to use, start with `hisplayer-setup`.

When you ask, say what you know: the target platform (WebGL), the Unity version and the path of the SDK package. **Do not write your license key in a prompt, and do not let the assistant write it into a file.** Type it yourself in the Inspector of the HISPlayer component. The scene then holds the key in plain text: remove it before you commit or share the project.

## Skills

| Skill | Use it to |
|---|---|
| `hisplayer-setup` | Set up a Unity project for HISPlayer SDK 4.20.0: import the SDK, apply the Player Settings and the WebGL template of the platform, and check the project. |
| `hisplayer-add-player` | Add a HISPlayer video player to a scene: a `HISPlayerManager` subclass with play, pause, seek, volume, track and event handling, the render surface and the Inspector fields. |
| `hisplayer-features` | Add or understand a feature: DRM, custom HTTP headers, local files, ABR control, captions, audio tracks, raw audio, 360° and stereoscopic video, caching, WebGL ads or WebRTC, and which platforms support it. |
| `hisplayer-xr` | Run the SDK on Android headsets and Cardboard: OpenXR (Meta Quest, PICO), Meta XR All-in-One, Google Cardboard, and the 360° and 180° samples. It is for Android only. It also says when to use the separate HISPlayer XR SDK instead. |
| `hisplayer-troubleshooting` | Find the cause of a problem: no video, license errors, black, wrong-colored or upside-down video, WebGL audio autoplay and CORS problems, and problems on the other platforms. |

## Example requests

Ask your assistant to read the relevant skill, then give it a concrete task such as:

- "Use hisplayer-setup to set up this project for WebGL, and show me the plan before you change anything."
- "Use hisplayer-add-player to add a player that plays this HLS stream, with play, pause and seek buttons."
- "Use hisplayer-features to add Widevine DRM to my player script."
- "Use hisplayer-features to limit the maximum bitrate of the video."
- "Use hisplayer-troubleshooting to find out why there is no audio in my WebGL build."

If the assistant does not find the skill by its name, give the full path, as in [How to use the skills](#how-to-use-the-skills). For troubleshooting, include the relevant Console or browser console messages (see [Obtaining Logs](/obtaining-logs.md)), and whether the problem occurs in the Unity Editor, in a build, or both. Never put your license key in a request.

## What the skills can and cannot do

- The skills are **instructions and facts**. They do not run by themselves. An assistant that can run commands and read your Unity project files can follow the steps for setup (for example Unity batch mode). An assistant that cannot run commands can explain the steps and write code, and you run the commands yourself.
- The skills tell the assistant to ask before it changes app-wide settings or downloads a file. The assistant decides whether it follows this.
- A skill that describes a feature does not enable it on an unsupported platform, device or license. Some features need the premium version of the SDK (for example Widevine L1, WebRTC, ad servers): contact HISPlayer.
- A line that starts with `[field]` in the skills is what was observed in a sample app, with the SDK version and platform. Check it again when your SDK version, platform or Unity version is different.
- The skills were not tested in a Unity project on every platform. They were written and tested with Claude Code. They are plain Markdown files, but we have not tested them with other assistants. They may be followed less well.

If a suggestion of an assistant does not agree with the SDK API or with this documentation, trust this documentation. Test in the Unity Editor and in a build.

## Versions and updates

Each `SKILL.md` has this information at its top:

| Field | Meaning |
|---|---|
| `sdk-version` | The SDK version that the skill was written for. |
| `skill-version` | The version of the skills. |
| `verified` | The date of the last check against the SDK. |

Use the skills that came with your installed SDK package. When you update the SDK ([Update the SDK](/update-the-sdk.md)), update the `AI/` folder too, and replace any copy that you made in another place.
