# GitHub Actions — Render Blender Andai Saja (tanpa Beta Version)

Workflow ini me-render video 3D "Andai Saja" di GitHub Actions, bukan di VM lokal. Frame dipecah ke banyak job paralel, jadi render 38 detik (~1140 frame) selesai dalam puluhan menit, bukan 3,5-4 jam, dan tidak ada restart yang membunuh render.

## Cara pakai

1. Repo ini sudah publik (menit Actions gratis tanpa batas).
2. File yang dibutuhkan di repo: `scene.blend`, `audio/narator.mp3`, dan workflow ini.
3. Buka tab Actions, pilih workflow "Render Andai Saja", klik Run workflow, isi blend_file, audio_file, total_frames (1140), chunks (10), output_name.
4. Tunggu job render selesai, lalu job compose menggabungkan frame + audio + upscale ke 720x1280.
5. Unduh hasil dari Artifacts: `video-final` berisi file MP4.
