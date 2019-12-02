#### Run command `gdrive.bash --help` to show all options
```
thanh4@ubuntu1804:~$ gdrive.bash --help
gdrive.bash - Simple upload to Google Drive use curl

Usage: gdrive.bash [options] [command] [file ID]

Options:
  --about      show Google account informations
  --upload     upload to Google Drive
  --list       list directory and file
    all        list all directory and file
    dir        list directory only
    file       list file only
  --mkdir      create directory on Google Drive
  --delete     delete file or directory on Google Drive
  --info       show info of file
    name       show name only
    mimeType   show mimeType only
  --download   download file. Not download directory
  --help       show this help message and exit
```
---
| Command | <code>gdrive.bash --about</code> |
|---------|---|
| Purpose | show Google account informations |
| Result  | Email + Total + Used + Free  |
| Example | <code>gdrive.bash --about</code><br><code>Email: backupxxxxxx@gmail.com</code><br><code>Total: 15.00 GB</code><br><code>Used : 7.05 KB</code><br><code>Free : 15.00 GB</code> |

| Command | <code>gdrive.bash --upload [file or dir] [fileID]</code> |
|---------|---|
| Purpose | Upload file or directory to Google Drive<br>If you want to upload to specific folder in Google Drive, add fileID of this folder at last. |
| Result  | Show upload processing |
| Example | Upload to root directory:<br><code>gdrive.bash --upload bin</code><br><code>Creating directory bin...</code><br><code>Uploading file butgg.bash...</code><br><code>Uploading file cron_backup.bash...</code><br><code>Uploading file gdrive.bash...</code><br><br>Upload to directory with specific file ID:<br><code>gdrive.bash --upload butgg.bash 1ZhNqnaXBzjfmdFn0ps1r7S4pGCiNyMhg</code><br><code>Uploading file Uploading file...</code> |

| Command | <code>gdrive.bash --list [command] [file ID]</code> |
|---------|---|
| Command | <code>all</code> list all directory and file<br><code>dir</code> list directory only<br><code>file</code> list file only|
| Purpose | List directory and file |
| Result OK | Show list file (and/or) directory |
| Result Fail | Show "Can not find file ID"  |
| Example | <code>gdrive.bash --list all root</code><br><code>1ZhNqnaXBzjfmdFn0ps1r7S4pGCiNyMhg bin</code><br><code>1Rp0P9DNtx-mcJNLIUPp-7j4pwX3LKaOX .profile</code><br><code>1nkocDkP5m90VgV-GqZHFexaL3tCLsgYn butgg.log</code><br><code>1WaJR_5sT9GmE6lPm9IM-VX09J8UmmGGb 29_11_2019</code><br><br> <code>gdrive.bash --list file 1ZhNqnaXBzjfmdFn0ps1r7S4pGCiNyMhg</code><br><code>1rJTjylcfEBuuDvEqHt9glNbiOIpOwlnL gdrive.bash</code><br><code>1-0lwBfk8_iARImZdyUuua_ZpsUCqaBJu cron_backup.bash</code><br><code>1gmcXAlBZhrg6YoEh8Rj9rOgdY_4lbjeL butgg.bash</code><br><br><code>gdrive.bash --list all 1111</code><br><code>Can not find file ID</code> |

| Command | <code>gdrive.bash --mkdir [dir name] [file ID]</code> |
|---------|---|
| Purpose | Create directory on Google Drive<br>If you want to create directory to specific folder in Google Drive, add fileID of this folder at last. |
| Result  | file ID of new directory  |
| Result Fail | Show "Can not find file ID"  |
| Example | <code>gdrive.bash --mkdir butgg</code><br><code>1XLWvin8C5lL0HVJNHbSvdkJBQhHTLYI0</code><br><br><code>gdrive.bash --mkdir butgg 1XLWvin8C5lL0HVJNHbSvdkJBQhHTLYI0</code><br><code>1nsRiGRo8XiKO9J7QWZ-wZq0450oqWFmq</code><br><br><code>gdrive.bash --mkdir butgg 1111</code><br><code>Can not find file ID</code> |

| Command | <code>gdrive.bash --delete [file ID]</code> |
|---------|---|
| Purpose | Delete file or directory on Google Drive |
| Result OK | Show "Deleted file ID [file ID]"  |
| Result Fail | Show "Can not find file ID"  |
| Example | <code>gdrive.bash --delete 1XLWvin8C5lL0HVJNHbSvdkJBQhHTLYI0</code><br><code>Deleted file ID 1XLWvin8C5lL0HVJNHbSvdkJBQhHTLYI0</code><br><br><code>gdrive.bash --delete 1111</code><br><code>Can not find file ID</code> |

| Command | <code>gdrive.bash --info [command] [file ID]</code> |
|---------|---|
| Command | <code>name</code> show name only<br><code>mimeType</code> show mimeType only<br><code>trashed</code> show file or directory in trash or not |
| Purpose | Show info of file or directory |
| Result OK | Show name or mimeType or (false or true)  |
| Result Fail | Show "Can not find file ID"  |
| Example | <code>gdrive.bash --info name 1WaJR_5sT9GmE6lPm9IM-VX09J8UmmGGb</code><br><code>29_11_2019</code><br><br><code>gdrive.bash --info mimeType 1111</code><br><code>Can not find file ID</code><br><br><code>gdrive.bash --info trashed 1PytnPTSxnxWRJ5P_93SkQGYvQTi4tiHk</code><br><code>false</code> |

| Command | <code>gdrive.bash --download [file ID]</code> |
|---------|---|
| Purpose | Download file. Not download directory |
| Result OK | Show "Downloading file [file ID]"  |
| Result Fail | Show "Do not support download directory"  |
| Example | <code>gdrive.bash --download 1Rp0P9DNtx-mcJNLIUPp-7j4pwX3LKaOX</code><br><code>Downloading file 1Rp0P9DNtx-mcJNLIUPp-7j4pwX3LKaOX...</code><br><br><code>gdrive.bash --download 1WaJR_5sT9GmE6lPm9IM-VX09J8UmmGGb</code><br><code>Do not support download directory</code> |