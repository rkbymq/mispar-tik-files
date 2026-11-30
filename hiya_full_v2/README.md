# hiya_full_v2.mp4 — Eran Hiya documentary (full quality, unmodified)
The file is stored as raw byte chunks (GitHub's 100 MB file limit). No re-encoding.
Rebuild and verify:
    cd hiya_full_v2
    cat part_* > hiya_full_v2.mp4
    sha256sum -c SHA256SUMS
    stat -c %s hiya_full_v2.mp4   # must equal SIZE_BYTES
