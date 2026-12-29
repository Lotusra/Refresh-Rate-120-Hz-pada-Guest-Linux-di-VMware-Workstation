# Refresh Rate 120 Hz pada Guest Linux di VMware Workstation

Catatan percobaan: menaikkan refresh rate VM Parrot OS dari batas bawaan 60 Hz ke 120 Hz.

**Status: berhasil** (29 Desember 2026). Display Configuration di guest menunjukkan **120.04 Hz** dan tampilan terasa lebih mulus.

## Lingkungan yang diuji

| Komponen | Keterangan |
|---|---|
| Laptop | ASUS ROG (Intel UHD CometLake-H + NVIDIA RTX 2070 Mobile) |
| Host OS | Fedora Linux |
| Hypervisor | VMware Workstation (hardware compatibility 25H2) |
| Guest OS | Parrot Security 7.5 amd64 (KDE Plasma) |
| RAM / CPU VM | 8 GB / 4 core |
| Disk VM | 80 GB |
| Display VM | 1 monitor, 1920x1080, Accelerate 3D graphics aktif |

## Langkah

1. Ambil snapshot VM: **VM > Snapshot > Take Snapshot**.
2. Di dalam guest, buka konfigurasi GRUB:

   ```bash
   sudo vim /etc/default/grub
   ```

3. Tambahkan parameter `video=` pada baris berikut:

   ```bash
   GRUB_CMDLINE_LINUX_DEFAULT='quiet splash video=Virtual-1:1920x1080@120'
   ```

4. Simpan, lalu terapkan:

   ```bash
   sudo update-grub
   sudo reboot
   ```

5. Cek di **System Settings > Display & Monitor > Refresh rate**.

`Virtual-1` adalah nama output display virtual, seperti yang tampil di halaman Display Configuration.

## Rollback

Jika layar hitam setelah reboot:

1. Munculkan menu GRUB (tekan `Esc` atau tahan `Shift` saat boot).
2. Tekan `e`, hapus bagian `video=...`, lalu boot dengan `Ctrl+X`.
3. Hapus juga parameter itu dari `/etc/default/grub`, lalu jalankan `sudo update-grub`.

Alternatifnya, kembali ke snapshot.

## Masalah saat instalasi: black screen

Layar hitam setelah memilih **Try / Install** teratasi setelah dua perubahan sekaligus:

- **Accelerate 3D graphics** dimatikan selama instalasi (diaktifkan lagi sesudahnya).
- Processor dinaikkan dari 1 ke 4 core.

Karena diubah bersamaan, belum diketahui mana yang menjadi penyebab.

## Batasan

- Baru diuji pada satu mesin dengan satu guest OS.
- Ini cara tidak resmi, hasil di versi atau distro lain bisa berbeda.
- Guest Windows **belum diuji**. Cara ini memakai parameter kernel Linux, jadi tidak berlaku di Windows.
- Angka 120 Hz adalah yang dilaporkan guest. Frame rate yang benar-benar terlihat juga bergantung pada layar dan compositor host.
