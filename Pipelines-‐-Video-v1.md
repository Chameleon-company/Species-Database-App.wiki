To achieve the bare minimum video quality and size, we will apply the following to each provided video file:
* Format: MP4
* Video Codec: H.265 (min Android 10+)
* Audio: AAC
* Resolution: 720p (max)
* Bitrate: ~800-1500Kbps

We will use the FFMPEG CLI tool to convert all existing videos and save them in the **Production_Ready_Videos** output folder.

### Download and extract ffmpeg
First, download ffmpeg from https://www.gyan.dev/ffmpeg/builds/
For windows:
Download the [ffmpeg-git-full.7z](https://www.gyan.dev/ffmpeg/builds/ffmpeg-git-full.7z)  and check the .sha256 value ( [.sha256](https://www.gyan.dev/ffmpeg/builds/ffmpeg-git-full.7z.sha256)) 
If the hash is the same continue
Extract the ZIP
Move it somewhere permanent, like C:\ffmpeg
Confirm you have the executable in the following path: C:\ffmpeg\bin\ffmpeg.exe

### Powershell script
* Save the following PowerShell script in a .ps1 file 
* Create two folders inside the working directory, and
** Use folder names **videos_samples** for the downloaded videos and **Production_Ready_Videos** for the final product.

`# Path to ffmpeg`
`$ffmpeg = "C:\ffmpeg\bin\ffmpeg.exe"`
`# Create output folder if it doesn't exist`
`New-Item -ItemType Directory -Force -Path "Production_Ready_Videos" | Out-Null`
`# Process all files in videos_samples`
`Get-ChildItem "videos_samples" -File | ForEach-Object {`
    `$inputPath = $_.FullName`
    `$outputPath = Join-Path "Production_Ready_Videos" ($_.BaseName + ".mp4")`
    `Write-Host "Processing: $inputPath"`
    `& $ffmpeg ``
        `-i $inputPath ``
        `-vf "scale=-2:720" ``
        `-c:v libx265 ``
        `-crf 28 ``
        `-preset medium ``
        `-c:a aac ``
        `-b:a 96k ``
        `-af "loudnorm" ``
        `-movflags +faststart ``
        `$outputPath`
    `Write-Host "Saved to: $outputPath"`
`}`


In my example the original videos:

From 5.85GB exported as 619MB.
#### Note: As I do not have the permission to create a folder in the shared google drive from Product Owner, I will share it from another location. 
The link is in the Assets in OneNote.