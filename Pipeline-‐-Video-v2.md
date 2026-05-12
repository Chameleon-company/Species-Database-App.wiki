### Video Processing & Upload Pipeline

[fix_videos.py](https://github.com/user-attachments/files/26735003/fix_videos.py)

This page contains a Python script used to prepare and upload germination tutorial videos
to Supabase Storage for the Species Database App.

### fix_videos.py
Re-encodes all .mp4 files in the current folder using ffmpeg. This fixes two issues identified
during development:
• Videos compressed with MoviePy displayed a black screen in the browser due to missing
faststart metadata.
• Some original videos exceeded Supabase's 50MB file size limit.
The script resizes all videos to 480p, applies compression, and adds the -movflags faststart flag
so videos begin streaming in the browser before fully downloading. **Output files are saved to a**
**./fixed/ subfolder.**

## Requirements
: ffmpeg installed and available in PATH
winget install --id Gyan.FFmpeg

Run:
python fix_videos.py

### Workflow
1. Place original production videos in the same folder as fix_videos.py
2. Run fix_videos.py → compressed, browser-ready videos saved to ./fixed/

### Notes
• Videos are compressed to 480p which is sufficient for field use on Android devices.
• Filenames should match the species scientific name (e.g. acacia_auriculiformis.mp4) to
make it easier to match URLs to species records in the admin dashboard.
