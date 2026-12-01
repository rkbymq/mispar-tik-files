# מספר תיק | העבודה מטלגרם – final_v1

**עברית**

- אורך: 8:18
- רזולוציה: 1920x1080, ‏30fps (H.264 + AAC)
- הקובץ המקורי `final_v1.mp4` פוצל לחלקים של 95MB (`final_v1.mp4.part00`, `final_v1.mp4.part01`).

איחוד ובדיקת תקינות:

```bash
cat final_v1.mp4.part* > final_v1.mp4 && sha256sum -c SHA256SUMS
```

**English**

- Duration: 8:18
- Resolution: 1920x1080, 30fps (H.264 + AAC)
- The master file `final_v1.mp4` is split into 95MB parts (`final_v1.mp4.part00`, `final_v1.mp4.part01`).

Join and verify:

```bash
cat final_v1.mp4.part* > final_v1.mp4 && sha256sum -c SHA256SUMS
```
