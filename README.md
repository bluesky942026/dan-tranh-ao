# Đàn Tranh Ảo — Prototype V1

Đàn tranh 16 dây ngũ cung chơi bằng hand-tracking trước webcam.
Chạy hoàn toàn trong trình duyệt, không backend, hình ảnh camera không gửi đi đâu.

## Chạy thử

Camera chỉ hoạt động qua `https://` hoặc `localhost` (mở file `file://` sẽ bị chặn camera,
nhưng vẫn chơi được bằng chuột).

```bash
cd dan-tranh-ao
python3 -m http.server 8000
# mở http://localhost:8000 bằng Chrome hoặc Edge
```

## Cách chơi

- **Gảy:** quét ngón cái / trỏ / giữa cắt qua dây. Quét nhanh = tiếng to và đanh.
  Lướt qua nhiều dây = kỹ thuật á (glissando).
- **Nhấn / vuốt:** tay còn lại chụm ngón cái–trỏ, nâng lên / hạ xuống để uốn cao độ.
- **Rung:** giữ chụm ngón hơn 0,35 giây.
- Không có camera: giữ chuột kéo qua dây, hoặc bấm "Nghe thử một đoạn".
- Nút **Ghi hình** xuất video WebM kèm tiếng để đăng Reels/TikTok/Shorts.

## Công nghệ

- MediaPipe HandLandmarker (`@mediapipe/tasks-vision` 0.10.14, CDN) — 21 điểm khớp/tay,
  2 tay, GPU delegate với fallback CPU.
- One Euro Filter + dự đoán vị trí đầu ngón tay 1 frame để bù độ trễ tracking.
- Nhận diện gảy theo đoạn thẳng đầu ngón tay cắt qua dây; vận tốc vuông góc → lực gảy;
  cooldown chống kêu đúp.
- Tiếng dây: Extended Karplus-Strong (blend factor theo tần số để dây cao không tắt quá nhanh)
  + transient móng gảy + cộng hưởng hộp đàn bằng convolver IR tự sinh.
- Preset tông Rê / Đô / Mi / La ngũ cung, chỉnh độ nhạy gảy và độ vang hộp đàn.

## Giới hạn đã biết của V1

- Hai tay chồng lên nhau lâu sẽ mất tracking; ánh sáng yếu làm tăng gảy giả.
- Tiếng là tổng hợp vật lý, chưa phải sample đàn tranh thật.
- Chưa có chế độ dạy học (nốt rơi), đệm hợp âm, hay song tấu.
