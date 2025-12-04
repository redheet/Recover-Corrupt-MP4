# Recover Corrupt MP4

## Windows PC

### Download

1. https://www.videohelp.com/software/recover-mp4-to-h264
2. https://github.com/btbn/ffmpeg-builds/releases - choose latest version for win

- extract the file e.g recover-mp4-to-h264
- same extract e.g ffmpeg-master-latest-win64-gpl-shared

- open file and go to ffmpeg-master-latest-win64-gpl-shared\ffmpeg-master-latest-win64-gpl-shared\bin
- move bin file to recover-mp4-to-h264
- also copy and paste your video to that folder

- for video must have good video before corrupt
- rename the file e.g good.mp4 and bad.mp4
- open file exploler again, in the top beside search for file type cmd and enter it will open your cmd

#### type this

```bash
recover_mp4.exe good.mp4 --analyze
```

- wait until done

```bash
ffmpeg.exe -r 30.000 -i result.h264 -i result.aac -bsf:a aac_adtstoasc -c:v copy -c:a copy result.mp4
```

```bash
recover_mp4.exe bad.mp4 result.h264 result.aac --ext
```

- if still have issue you can tell me on (https://github.com/redheet/Recover-Corrupt-MP4/issues)

## 📬 Contact

Made with ❤️ by [@redheet](https://github.com/redheet)

---
