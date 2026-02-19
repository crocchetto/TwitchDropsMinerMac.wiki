This is a guide explaining how to install Git on your machine. This process is quite complicated, as you'll be presented with many options to choose from. Some of them are crucial in terms of how you want to utilize Git, others are simply personal-preference or experimental things. This guide shows a classic command line installation, but also highlights options that I personally recommend for general development using Git. When noted though, you're free to select other options as well. Just keep in mind some of them may alter your development process later on, so it's best to know what each option *really* does before selecting it. If you're unsure, just stick to the ones shown here.

Also, a caution note - the Git installer constantly evolves and later editions may include options that are not shown here. You'll have to use your best judgement to deal with those. Usually, just leaving everything as-is works okay.

You can obtain a Git installer here: https://git-scm.com/downloads

It's recommended to launch the installer with Administrator rights, and then perform an all-users installation into the Program Files folder. If you're unable to obtain administrator rights, you may get away with installing Git into a folder in a local profile folder - however, I've never done so, and don't really know how it can differ (or if it's even possible). The rest of this guide assumes you're performing an all-users installation.

![Screen1](https://user-images.githubusercontent.com/4180725/201186639-77519d24-0f6b-496a-b3ed-03b223ebb912.png)

On the first screen, you'll be presented with the license - just click Next.

![Screen2](https://user-images.githubusercontent.com/4180725/201187130-00004d3a-1764-4b0e-a28c-e7de5cfcc4f5.png)

Second screen will prompt you for an installation path. The default one presented is just fine.

![Screen3](https://user-images.githubusercontent.com/4180725/201187634-4f6d4968-8e63-4d86-bfb2-fe37a36ce2a1.png)

Next screen. Here, it's recommended to uncheck the "Windows Explorer integration" option, to avoid cluttering your right-click folder menu. I've literally never had a need to use those, but if you feel like you'd like to for some reason, you can leave those checked. Same goes for a desktop icon, never needed it, you may like it. Checking "Check daily for Git for Windows updates" will allow your Git installation to occasionally prompt you for an update installation confirmation shortly after booting up your PC - this happens only once every few weeks though. If you'd prefer not to receive those, you can leave the option unchecked. Any other option not mentioned here should be set as shown on the picture. Any leftover options not shown on the picture are usually new or experimental ones, and it's recommended not to change their status - regardless if they start checked or unchecked, leave them be like they are.

![Screen4](https://user-images.githubusercontent.com/4180725/201189160-52097243-4dc5-44dd-8bb6-d1699405b3f3.png)

Next screen. Simple - if you, for whatever reason, want to be able to search for and run git from the start menu, you can leave everything as-is. If you're unsure though, I recommend checking the "Don't create a Start Menu folder" option to avoid unnecessary system clutter.

![Screen5](https://user-images.githubusercontent.com/4180725/201189845-46fc195c-239a-4eb6-b1b8-fa03ac633410.png)

Next screen. This one is one of those personal choice ones. Depending on which text editors you have installed on your system, you may see several different options. Some of them should include: Sublime, Atom, Vim, Nano, Wordpad, VSCodium, Notepad, Notepad++ or Visual Studio Code.
My personal choice is Visual Studio Code, but Notepad++ is also popular. If you don't have access to either of these nor the other ones listed, selecting Notepad should work as a last resort option. Pick one you know how to work with, and it should do.

![Screen6](https://user-images.githubusercontent.com/4180725/201190631-73620981-9bd6-4f00-9a6c-7d5b1d2af0a5.png)

Another personal choice one. Either of the options is fine, you can stick with the usual "master" branch naming, or choose the recently-suggested "main" naming. If unsure, leave as the picture shows.

![Screen7](https://user-images.githubusercontent.com/4180725/201191079-187009bd-c72e-40c5-995c-42753e6c6f65.png)

This one is important. The usual case for Git usage is being able to access it from the command line, hence why you should stick with the 2nd option here. All of the steps of this guide assume this kind of installation. Only use the other options if you have a need for them and you know what you're doing.

![Screen8](https://user-images.githubusercontent.com/4180725/201191684-245dc5a3-ac98-45c1-8178-2d6d6cabe06d.png)

If you have an external OpenSSH installation, you can use the 3rd option to specify it and avoid having a duplicated install of it. Otherwise, just stick with the 1st option.

![Screen9](https://user-images.githubusercontent.com/4180725/201191940-bf7cc1eb-673d-44d7-8ec9-aac0a164caa3.png)

Never really had any experience with this one. Unless you're sure of a reason to go with the 2nd one, 1st one works perfectly fine here.

![Screen10](https://user-images.githubusercontent.com/4180725/201192186-47e67ad1-71a0-48cb-ab41-4633efb68ba0.png)

This is a half personal-preference, half a mandatory thing. The 1st option should be you go-to here, as that's what everyone else expects you to choose. If you know what you're doing, feel free to select a different setting - otherwise, stick to the 1st one please.

![Screen11](https://user-images.githubusercontent.com/4180725/201192591-04ffab6b-d09a-443e-879e-77a3c2a674a2.png)

Purely personal-preference thing. Never really had to use Git Bash, so it doesn't affected me. I prefer simple `cmd` over installing additional things, hence why I went with the 2nd option. Go with either, stick with 2nd like me if you're unsure.

![Screen12](https://user-images.githubusercontent.com/4180725/201192928-0c2303fe-4b5e-42e3-985f-d06e79d139ad.png)

Another personal-preference thing. The 3rd option can be used for people who like to be extremely careful and safe, however it requires extra steps to get where the 1st and 2nd option will normally take you on their own. The default 1st fast-forward or merge is perfectly fine. If you're one of those people who prefer clean commit history and no merge commits, 2nd option is just as good. I'm still split between using either first or the second, but ultimately ended up using the first one for now. Pick either, stick with the 1st if unsure.

![Screen13](https://user-images.githubusercontent.com/4180725/201193775-ffad3b5c-c6c1-41c4-be6c-2520e471c37d.png)

Recommended to keep this one enabled, for easy Github integration and management of whatever projects you might be interfacing with later on.

![Screen14](https://user-images.githubusercontent.com/4180725/201194020-7916ddd3-9449-4a21-87c6-b67e5ddfd9e8.png)

Always left those at default as the picture shows. Performance boost sounds good, and never had to use symbolic links on a serious scale. 'nuf said.

![Screen15](https://user-images.githubusercontent.com/4180725/201194469-540c1c05-4faf-44b0-9f0f-6549bac1d1f7.png)

The file system watcher offers a performance boost, hence why I checked it. You can do it too, but don't have to, these features are experimental after all. Do what you want here.

![Screen16](https://user-images.githubusercontent.com/4180725/201194690-d7d6bde3-7497-4323-b2f8-55894bef2b02.png)

That's it! 15 screens full of options later, Git is finally installing! You made it, Congratulations! Seriously though, this is probably the most option-rich installer for a small application I've ever seen, and if you did everything correctly, you should have a working `git` available from the console anywhere you go from now on. Assuming your PATH variable is updated first, of course - for that, see below.

![Screen17](https://user-images.githubusercontent.com/4180725/201195200-d29f7ab0-8e93-41c0-85eb-51642e680ddb.png)

Uncheck both and click on "Finish" to finish the installation =)

## Final note

As the installer alters the PATH variable, an `explorer.exe` process restart is required for these changes to take an effect. You can do so from the Task Manager if you know how, but otherwise, a simple computer reboot/restart works just fine for this purpose. Make sure you don't want to install any other software that'd alter the PATH variable (such as [Python](https://github.com/crocchetto/TwitchDropsMinerMac/wiki/Python-Installation)) beforehand, to avoid having to repeat this procedure.