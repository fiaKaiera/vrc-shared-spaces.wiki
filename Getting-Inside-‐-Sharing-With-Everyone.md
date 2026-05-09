Those who belong in the home you share should receive [a link from the host](https://github.com/fiaKaiera/vrc-shared-spaces/wiki/Getting-Inside-%E2%80%90-As-Host).

If you hold one, you can utilize this to launch VRChat directly without waiting for invites from other people.
<br>There are several ways of utilizing the link. Simply follow the instructions from the following below or through the section list beside this page.

1. [PC - As a Desktop Shortcut](#pc---as-a-desktop-shortcut)
2. [Linux / macOS](#linux--macos)
3. [Steam - Override on Enter](#steam---override-on-enter)
4. [Steam - Separated](#steam---separated)
5. [Android / iOS](#android--ios)
6. [Handheld VR](#handheld-vr-quest-pico-etc) (Quest, Pico, etc.)

> [!NOTE]
> If the link you are given starts with `vrchat://` and ends with `&attach=1`, launching this shortcut while you're already inside VRChat will show the instance details of the link inside VRChat, allowing you to re-join the instance without restarting.

> [!WARNING]
> If you enter the instance when the instance is closed, please contact the host. (the one who gave the link)

# PC - As a Desktop Shortcut
The link you are given should start with `vrchat://`.

1. Right-click on Desktop / File Explorer
2. New -> Shortcut
3. Paste the link, then "Next"
4. Name your shortcut, then "Finish"

<img width="707" height="486" alt="image" src="https://github.com/user-attachments/assets/1381a17c-26f2-446d-92bd-e1d4d4046fab" />

You can change the icon to your liking after by right-clicking on the shortcut, then "Properties" -> "Change Icon..."

By default, this will run VRChat in VR mode if possible. You can enforce Desktop mode by adding `--no-vr` after the link. Make sure there's a space in between the link and `--no-vr`.

# Linux / macOS
The link you are given should start with `vrchat://`.

> [!NOTE]
> If you're running via Linux or macOS, then experience using it is assumed. (Sorry, I'm not experienced with Linux)
> <br>If not, then running it from Steam via Proton is better.

Use `launch.exe` in VRChat's directory for running VRChat.
<br>Then paste the link given to you as a launch argument.

By default, this will run VRChat in VR mode if possible. You can enforce Desktop mode by adding `--no-vr` after the link. Make sure there's a space in between the link and `--no-vr`.

# Steam - Override on Enter
The link you are given should start with `vrchat://`.

> [!NOTE]
> This will replace the world you enter in to the set instance. Going back to your home world will still be from where you set it.
> 
> If your home world is the same as the given link, then you will be sent to your personal instance, not the instance coming from the link.

1. Right-click on VRChat -> Properties
2. Paste the link as Launch Option
3. Close the window, and you will be sent to the instance when running VRChat.
<img width="742" height="526" alt="image" src="https://github.com/user-attachments/assets/9d03c11e-16cd-4749-ade6-37ff4cf15670" />

# Steam - Separated
The link you are given should start with `vrchat://`.

If you want to enter the instance as a separate shortcut, you need to add `launch.exe` to your Steam Library.
1. Right-click on VRChat -> Manage -> Browse Local Files
2. Copy the location of the VRChat folder
3. On Steam's top bar -> Games -> "Add a Non-Steam Game to My Library" -> Browse...
4. Paste the VRChat folder location -> Open
5. Select `launch.exe` (or `launch` if file extensions are hidden)
6. Add Selected Programs
7. Right-click on "launch" in your Library -> Properties
8. Paste the link as Launch Option
<br>(alternatively if you are running multiple shortcuts, paste the link and replace whatever is there as Target instead.
9. Enable "Include in VR Library" to have the shortcut available in VR.
10. Close the window, and running the shortcut will send you to the instance upon running VRChat.

By default, this will run VRChat in VR mode if possible. You can enforce Desktop mode by adding `--no-vr` after the link or by itself in Launch Options. Make sure there's a space in between the link and `--no-vr`.

<img width="743" height="528" alt="image" src="https://github.com/user-attachments/assets/d92b32a1-c842-4f0b-9507-450804a2b07b" />

# Android / iOS
The link you are given should start with `https://`. `vrchat://` links simply do not work on Android/iOS.

There is no easy way for you to launch VRChat immediately into an instance, so you will have to do it via bookmark or through the link in an easily accessible location. (Discord channel, Telegram group, etc.)

1. Add the link as a bookmark to your preferred browser of choice
2. Open the bookmark
3. While VRChat is running in the background (not necessarily in an instance) click on "Invite Me"
4. You can then join the instance via pop-up or from inside VRChat once "Invite Me" has been pressed

You can make this easier to access by adding the link to your browser's home screen.

> [!WARNING]
> Using the browser's "Add to Home Screen" button on the invite page will not work.
> 
> The link treats the browser shortcut as a [progressive web application](https://en.wikipedia.org/wiki/Progressive_web_app), so it strips all of the extras on the given link. In short, it cuts the link down to just `vrchat.com/home`.
> 
> If you really want to have a shortcut like this from the home screen then you need to find a "Website Shortcut" app. We sadly cannot recommend any so you will have to do some research yourself.

# Handheld VR (Quest, Pico, etc.)
The link you are given should start with `https://`. `vrchat://` links simply do not work on handheld VR.

There is no quick way for you to join into a shared instance outside of VRChat, so you will have to invite yourself through the system browser. Fortunately, you can do so without closing VRChat at all.

1. Add the link as a bookmark to your preferred browser of choice
2. Open the bookmark
3. While in VRChat click on "Invite Me" on the browser
4. Accept your own invite inside of VRChat