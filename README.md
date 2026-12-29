Upload these files to your GitHub repo (public or raw-accessible):
  mlbb_mod/latest.json
  mlbb_mod/payload/v1.13-prototype/classes3.dex
  mlbb_mod/payload/v1.13-prototype/libmymod.so
  mlbb_mod/payload/v1.13-prototype/libmymod_hook.so

Then set the URL on device by writing the raw latest.json URL to:
  /data/data/com.samsung.mobile/files/mymod_update_url

Example URL:
  https://raw.githubusercontent.com/YOUR_USER/YOUR_REPO/main/mlbb_mod/latest.json

The bootstrap APK checks this manifest, downloads changed files, verifies SHA-256, stores them in app-private update dir, and loads them on next mod restart.
