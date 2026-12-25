# Ghi chú thay đổi: hiệu ứng 3D và tương tác

Ngày: 2026-10-21

## Thư viện mới
- `three` và `@react-three/fiber` (v9, tương thích React 19).
- Có thử `@react-three/drei` nhưng đã gỡ: chỉ cần `Float`, tự viết lại được.
- Cả hai scene Three.js được **lazy-load** và dùng chung một chunk (khoảng 250 KB gzip), tải sau khi trang đã hiện. Bundle chính gần như không đổi.

## Các hiệu ứng đã thêm

### 1. Khối 3D ở Hero
- File: `src/components/HeroScene/HeroScene.jsx`, được gắn vào `src/components/Avatar/Avatar.jsx`.
- Gồm khối icosahedron wireframe và một vòng tròn mảnh xoay quanh avatar, cùng 4 mảnh bát diện bay lơ lửng.
- Cả cụm nghiêng theo chuột. Màu đổi theo `ThemeContext`.
- Muốn chỉnh: kích thước sửa ở các class `w-[..rem]` trong `Avatar.jsx`, độ đậm sửa `opacity` trong `HeroScene.jsx`.

### 2. Project card nghiêng 3D
- File: `src/components/ProjectCard/ProjectCard.jsx`.
- Card nghiêng theo vị trí chuột (tối đa `MAX_TILT = 8` độ), có vệt sáng chạy theo con trỏ.
- Hiệu ứng làm bằng CSS transform và set style trực tiếp, không gây re-render.

### 3. Nền bầu trời sao cho cả trang
- Thư mục: `src/components/ParticleField/`, được gắn vào `src/components/Layout/Layout.jsx`.
  - `ParticleField.jsx`: Canvas, theo dõi chuột và cuộn trang, camera parallax.
  - `Stars.jsx`: các ngôi sao, vẽ bằng shader riêng.
  - `Nebula.jsx`: các đám tinh vân.
  - `ShootingStar.jsx`: sao băng.
- **Chiều sâu:** 3000 sao (1000 trên điện thoại) trải từ gần tới xa. Đa số nhỏ và mờ, chỉ vài phần trăm là sao to, sáng, có quầng sáng và tia chữ thập.
- **Lấp lánh:** mỗi sao nhấp nháy theo tốc độ và pha riêng. Màu gồm trắng, xanh, vàng ấm và tím nhạt (tỉ lệ trong `TINT_WEIGHTS`).
- **Tinh vân:** 4 đám xanh tím mờ nằm phía sau, trôi và xoay rất chậm. Màu và vị trí chỉnh trong mảng `CLOUDS`.
- **Theo chuột:** camera dịch theo con trỏ nên sao gần di chuyển nhiều hơn sao xa. Độ dịch chỉnh bằng `PARALLAX_X` và `PARALLAX_Y`. Các sao quanh con trỏ vẫn bị hút lại (xem mục "Hạt nền bị hút về con trỏ").
- **Sao băng:** cứ khoảng 5 đến 14 giây có một vệt bay chéo qua nửa trên màn hình.
- Khi cuộn trang, bầu trời xoay rất chậm và camera tiến dần về phía trước.
- Chế độ sáng: sao màu tối, tinh vân rất nhạt, bỏ cộng sáng (additive blending).
- Bật giảm chuyển động thì nền đứng yên: không lấp lánh, không có sao băng, không parallax.

### 4. Quả cầu Skills
- File: `src/components/SkillsSphere/SkillsSphere.jsx`, được gắn vào `src/pages/Skills/Skills.jsx`.
- Không dùng Three.js: các skill là thẻ HTML được chiếu lên mặt cầu bằng toán (Fibonacci sphere), nên chữ sắc nét và nhẹ.
- Quả cầu tự xoay và chậm lại khi rê chuột vào. Kéo để xoay. Bấm vào một skill thì chuyển sang tab category của skill đó.

### 5. Nút "hút" theo chuột (magnetic)
- File: `src/components/Magnetic/Magnetic.jsx`.
- Đã áp dụng cho: `ExploreProject`, `DownLoadCV`, và các icon trong `SocialLinks`.
- Có thể chỉnh độ hút bằng prop `strength` và tầm ảnh hưởng bằng prop `radius` (tính từ mép phần tử).
- Các phần tử magnetic dùng chung một listener: mỗi lúc chỉ phần tử gần con trỏ nhất bị hút. Mép phần tử không vượt qua con trỏ và luôn chừa ít nhất `MIN_SPACE` (4px) với phần tử magnetic bên cạnh, nên hai nút View Projects và Download CV không còn bị gom lại đè lên nhau.

### 6. Scene 3D cho Experience
- File: `src/components/ExperienceScene/ExperienceScene.jsx`, được gắn vào `src/pages/Experience/Experience.jsx`.
- Mô phỏng kiến trúc hệ thống: 3 tầng UI, API, Database dạng wireframe xoay chậm, có các gói dữ liệu chạy lên xuống giữa các tầng.
- Bố cục lưới đổi từ 3 cột sang 2 cột: card kinh nghiệm bên trái, scene 3D bên phải.
- Scene chỉ chạy animation khi section đang hiện trên màn hình (dùng IntersectionObserver).
- Card kinh nghiệm có hiệu ứng nghiêng 3D và vệt sáng giống Project card. Mỗi card dùng component `TiltArticle` riêng nên nghiêng độc lập với nhau.
- Ở chế độ dark, nền của section được đổi thành trong suốt để thấy các chấm particle. Ở chế độ light, section vẫn giữ dải nền tối `bg-slate-900` vì chữ trong section là màu trắng.

### Hook `useTilt`
- File: `src/hooks/useTilt.js`. Hiệu ứng nghiêng được tách ra từ ProjectCard để dùng chung cho Project card và Experience card.

## Sửa lỗi giao diện
- **About: ảnh và chữ bị lệch.** `randomWrapper` chọn ngẫu nhiên giữa `FadeInSection` và `SlideInSection` mỗi lần tải trang. `SlideInSection` có class `h-full` nên kéo cột cao bằng cả hàng lưới, đẩy nội dung lên trên, vì vậy lỗi lúc xuất hiện lúc không. Đã sửa bằng cách bọc mỗi cột trong một thẻ `div` thường. Đồng thời bỏ `mt-12` và `lg:justify-start` của ảnh để ảnh nằm giữa cột.
- **Skills: thẻ HTML và Postman đứng yên.** Hai thẻ này (phần tử đầu và cuối) nằm đúng hai cực của quả cầu, trong khi quả cầu chỉ xoay quanh trục dọc. Đã sửa bằng cách lệch các điểm nửa bước để không điểm nào nằm đúng cực, và thêm chuyển động nghiêng chậm quanh trục ngang.

## Helper dùng chung
- `src/utils/motion.js` gồm hai hàm `prefersReducedMotion()` và `hasFinePointer()`.
- Tất cả hiệu ứng đều **tắt hoặc đứng yên** khi người dùng bật "giảm chuyển động" (reduced motion). Hiệu ứng magnetic và card nghiêng chỉ chạy với chuột, không chạy trên màn hình cảm ứng.

## Kiểm tra
- `npm run lint`: không có lỗi.
- `npm run build`: thành công.
- Đã xem trên Chrome ở chế độ dark (desktop): Hero, nền particle và quả cầu Skills hiển thị đúng, console không có lỗi.
- Chưa kiểm tra: chế độ light, điện thoại thật.

## Việc còn tồn đọng (từ lần review trước)
- Dark mode của Tailwind v4 đang chạy theo cài đặt hệ điều hành, chưa theo class `.dark`. Cần thêm `@custom-variant dark (&:where(.dark, .dark *));` vào `index.css`, đồng thời thêm nút toggle theme.
- Testimonials đang để lộ email người gửi, cần siết Firestore rules.
- Form "Send Me a Message" chưa hoạt động.

## Cập nhật: card nghiêng 3D và hạt hút theo chuột

### Component `TiltCard`
- File: `src/components/TiltCard/TiltCard.jsx`. Bọc `useTilt` kèm vệt sáng theo con trỏ, có prop `as` để đổi thẻ HTML và `maxTilt` để chỉnh độ nghiêng.
- Đã áp dụng cho: `SkillsCard`, các ô liên hệ trong `ContactMe`, và card trong `Testimonials`.

### Hạt nền bị hút về con trỏ
- File: `src/components/ParticleField/Stars.jsx`.
- Các hạt trong một vùng quanh con trỏ bị kéo về phía con trỏ và to lên, giống nút magnetic. Khi chuột rời cửa sổ, lực hút giảm dần về 0.
- Làm trong vertex shader nên không tốn CPU, và đúng cả khi cụm hạt đang xoay.
- Chỉnh lực hút bằng `PULL_STRENGTH` (0 đến 1) và bán kính bằng `PULL_RADIUS` (tỉ lệ theo chiều cao màn hình).
- Tắt trên màn hình cảm ứng và khi người dùng bật giảm chuyển động.

## Sửa lỗi: tiêu đề nhấp nháy ở mép màn hình
- File: `src/components/FadeInSection/FadeInSection.jsx` và `src/components/SlideInSection/SlideInSection.jsx`.
- Lỗi: IntersectionObserver theo dõi chính phần tử đang bị dịch chuyển. Khi phần tử nằm sát mép dưới màn hình, trạng thái ẩn dịch nó vào trong màn hình nên nó được hiện, còn trạng thái hiện trả nó về ngoài màn hình nên nó bị ẩn, lặp mãi. Tiêu đề "About Me" bị nhấp nháy liên tục khi đang ở Home.
- Cách sửa: observer theo dõi một thẻ bọc ngoài đứng yên, hiệu ứng dịch chuyển chỉ áp lên thẻ bên trong.

## Sửa lỗi: popup Add Testimonial bị chìm và không có overlay
- File: `src/components/ModelTestimonial/ModelTestimonial.jsx`.
- Lỗi: popup dùng `fixed inset-0` nhưng nằm trong `SlideInSection`, mà thẻ này có `transform`. Phần tử có transform trở thành khung chứa cho con `fixed`, nên overlay chỉ phủ trong ô Testimonials và bị phần Contact Me phía sau đè lên. Overlay cũ `bg-gray-600/10` cũng gần như trong suốt.
- Cách sửa: render popup vào `document.body` bằng `createPortal`, overlay đổi thành `bg-black/60` và đặt `z-[100]` để nằm trên cả header. Khi popup mở thì khóa cuộn trang, bấm Escape để đóng.
