# Git & Unity
Git is a [free and open source](https://git-scm.com/about/free-and-open-source) distributed version control system designed to handle everything from small to very large projects with speed and efficiency.

Unity is a Real-Time Development Platform for creating and growing real-time 3D, 2D and XR games, apps, and experiences for entertainment, film, automotive, architecture, and more.

Both Git and Unity are widely respected tools, but the first was designed around computer engineers and the second around creative developers.

This guide aims to provide handles on using Git with Unity. It provides simplified workflows for creatives and general knowledge.

# Downloads
In order to use Git with Unity efficiently you will need the following applications. 

| Application | Importance | Installation Notes |
| --- | --- | --- |
| [Unity Version x.x.x](https://unity.com/releases/editor/archive) | required |
| [Git](https://git-scm.com/) | required | leave all settings default |
| [Git LFS](https://git-lfs.com/) | required | leave all settings default |
| [Fork](https://git-fork.com/) | recommended |
| [Plastic SCM](https://www.plasticscm.com/download) | recommended* | required for Scene merging using Fork |

Fork is a fast and friendly git client targeted at git experts and novices alike. I highly recommend it and tutorials in this guide use Fork for convenience.

# FAQ
> I use a different version control system, do I still need to install Git?

A lot of Unity coders are opting to distribute their code in [packages](https://docs.unity3d.com/Manual/PackagesList.html) via git these days. If a Unity project makes use of such packages, you will need to have Git (and Git LFS) installed.