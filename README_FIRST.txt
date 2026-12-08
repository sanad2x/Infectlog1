INFECTLOG — GitHub Actions Windows Installer Builder

This package is prepared to build a real Windows installer named:
output/INFECTLOG_Setup.exe

No BAT file is required for you to build it locally.

HOW TO USE
1. On GitHub, create a new repository named INFECTLOG (Public or Private).
2. Download and extract this ZIP.
3. Upload the CONTENTS of the extracted folder to the root of your GitHub repo.
   Make sure the .github folder is included. If hidden folders are not visible,
   enable showing hidden files in your file manager.
4. Commit the files to the main branch.
5. Open the repository's Actions tab.
6. Select "Build INFECTLOG Windows Installer".
7. Wait for the workflow to finish successfully.
8. Open the completed workflow run and download the artifact named
   "INFECTLOG-Windows-Setup". It contains INFECTLOG_Setup.exe.

The GitHub-hosted Windows runner builds the EXE with PyInstaller and packages
it in a normal Windows installer using Inno Setup.

IMPORTANT
- This package does not itself contain the finished EXE/Setup; GitHub Actions
  must run on its Windows build machine first.
- GitHub account/repository access is not connected to this chat, so I cannot
  upload or trigger the workflow inside your account directly.
- The app currently reads Microsoft Defender detection records only.
- It is a read-only reporting prototype, not a replacement for antivirus.
- Detection timestamps are those exposed by Defender and are not guaranteed
  to be exact infection/removal timestamps.
