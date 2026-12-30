# سلّم المليون / Million Ladder
1. Unzip. On github.com create a repository and upload the contents of the folder, including `.github` (GitHub Desktop or `git push` keeps hidden folders).
2. Open the **Actions** tab; the "APK" workflow runs on each push.
3. Open the finished run and download **MillionLadder-apk** under Artifacts, then unzip it.
4. Copy `app-debug.apk` to the phone, open it and allow installing from that source.

Local build: open the folder in Android Studio. Questions: `app/src/main/assets/questions.txt` (`level|category|Arabic~correct~3 wrong~English~correct~3 wrong`).
The debug signing key changes between CI runs: uninstall the old version before installing a new one (this clears statistics).
