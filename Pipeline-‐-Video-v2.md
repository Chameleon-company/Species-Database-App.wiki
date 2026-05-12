### Video Processing & Upload Pipeline

[fix_videos.py](https://github.com/user-attachments/files/26735003/fix_videos.py)
[uploadvideos.py](https://github.com/user-attachments/files/27620491/uploadvideos.py)


This page contains **two** Python scripts used to prepare and upload germination tutorial videos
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

### uploadvideos.py
Uploads all .mp4 files from the **./fixed/** folder to the Supabase Storage media bucket. It first
deletes any existing files with the same name in the bucket to ensure a clean upload, then uploads each video and
prints the public URL. **All URLs are saved to urls.txt at the end.**
These URLs are then manually registered in the media table via the admin dashboard, linking
each video to its corresponding species record.

## Requirements:
pip install supabase

Run:
python uploadvideos.py

### Workflow
1. Place original production videos in the same folder as fix_videos.py
2. Run fix_videos.py → compressed, browser-ready videos saved to ./fixed/
3. Run uploadvideos.py → videos uploaded to Supabase, URLs saved to urls.txt
4. Open admin dashboard → Media page
5. For each species, paste the corresponding URL from urls.txt into the media table

### Notes
• Videos are compressed to 480p which is sufficient for field use on Android devices.
• Filenames should match the species scientific name (e.g. acacia_auriculiformis.mp4) to
make it easier to match URLs to species records in the admin dashboard.
• Deleting a media entry in the admin dashboard removes the metadata record only — the
actual file in Supabase Storage is not deleted.
• The Supabase service role key in uploadvideos.py should be rotated if the scripts are
shared publicly or committed to a repository.