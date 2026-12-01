# מספר תיק | העבודה מטלגרם – final_v1_hq (מאסטר ליוטיוב)

**עברית**

- אורך: 8:18
- רזולוציה: 1920x1080, ‏30fps
- קידוד: H.264 CRF 12 + AAC 320k
- גודל הקובץ המקורי `final_v1_hq.mp4`: ‏327,912,907 בתים
- הקובץ פוצל ל-4 חלקים של 95MB (`final_v1_hq.mp4.part00` … `final_v1_hq.mp4.part03`).

איחוד ובדיקת תקינות:

```bash
cat final_v1_hq.mp4.part* > final_v1_hq.mp4 && sha256sum -c SHA256SUMS
```

**English**

- Duration: 8:18
- Resolution: 1920x1080, 30fps
- Encoding: H.264 CRF 12 + AAC 320k
- Size of the original `final_v1_hq.mp4`: 327,912,907 bytes
- The master file is split into 4 parts of 95MB (`final_v1_hq.mp4.part00` … `final_v1_hq.mp4.part03`).

Join and verify:

```bash
cat final_v1_hq.mp4.part* > final_v1_hq.mp4 && sha256sum -c SHA256SUMS
```
