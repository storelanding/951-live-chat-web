# Live Chat AI

Website giới thiệu ứng dụng Android Live Chat AI. Các trang HTML, CSS và ảnh được phục vụ trực tiếp từ gốc repo.

## Triển khai

- **Vercel**. Import repo, chọn Framework Preset **Other**, để trống Build Command và đặt Output Directory là `.`. Site dự kiến ở `https://liveassistance-ai.vercel.app`.
- **Cloudflare Pages**. Mở Workers & Pages → Create → Pages → Connect to Git. Chọn Framework preset **None**, để trống Build Command và đặt Build output directory là thư mục gốc repo.

Nếu đổi tên miền, cập nhật `site.json`, URL tuyệt đối trong `index.html`, `robots.txt` và `sitemap.xml`.

## Google Play

- Privacy Policy URL là `https://liveassistance-ai.vercel.app/policies.html`.
- Data deletion URL là `https://liveassistance-ai.vercel.app/policies.html#delete-data`.
- Phục vụ `https://liveassistance-ai.vercel.app/app-ads.txt` ở gốc tên miền trùng với website nhà phát triển khai báo trên Google Play.

Xem `site.json` để đối chiếu metadata, tính năng và nguồn các ảnh mockup.
