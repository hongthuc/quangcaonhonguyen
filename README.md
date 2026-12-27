<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>CÔNG TY TNHH MTV TỔNG HỢP NHO NGUYỄN | Quảng Cáo & Thi Công Bảng Hiệu Chuyên Nghiệp</title>
  <meta name="description" content="CÔNG TY TNHH MTV TỔNG HỢP NHO NGUYỄN (quangcaonhonguyen.com) - Chuyên thiết kế, thi công bảng hiệu chữ nổi Mica, Inox, Hộp đèn, LED ma trận, Neon Sign, ốp mặt dựng Alu tại 519 Trần Cao Vân, Tam Kỳ, TP Đà Nẵng. Hotline: 0937.772.200." />

  <!-- Ảnh Thumbnail & Favicon là Logo trang web khi gửi link chia sẻ (Zalo, Facebook, Messenger...) -->
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1ILUocxNgbvexqVPC8yg6gvWV0NRLH5cS=w256" />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://quangcaonhonguyen.com/" />
  <meta property="og:site_name" content="quangcaonhonguyen.com" />
  <meta property="og:title" content="CÔNG TY TNHH MTV TỔNG HỢP NHO NGUYỄN - Thi Công Bảng Hiệu Quảng Cáo" />
  <meta property="og:description" content="Thiết kế & thi công bảng hiệu chữ nổi, hộp đèn, đèn LED, mặt dựng Alu chuyên nghiệp tại Tam Kỳ - Đà Nẵng. Hotline: 0937.772.200." />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1ILUocxNgbvexqVPC8yg6gvWV0NRLH5cS=w1200" />
  <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1ILUocxNgbvexqVPC8yg6gvWV0NRLH5cS=w1200" />
  <meta property="og:image:alt" content="Logo CÔNG TY TNHH MTV TỔNG HỢP NHO NGUYỄN" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="CÔNG TY TNHH MTV TỔNG HỢP NHO NGUYỄN | quangcaonhonguyen.com" />
  <meta name="twitter:description" content="Thi công bảng hiệu quảng cáo uy tín tại 519 Trần Cao Vân, Tam Kỳ, TP Đà Nẵng. Hotline: 0937.772.200." />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1ILUocxNgbvexqVPC8yg6gvWV0NRLH5cS=w1200" />

  <!-- Google Font: Inter & Roboto (chuẩn phong cách Flatsome rõ nét tiếng Việt) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <style>
    /* ==========================================================================
       BẢNG MÀU CHỦ ĐẠO (Dễ dàng đồng bộ theo màu Logo trên Flatsome Customizer)
       ========================================================================== */
    :root {
      --brand-primary: #0b3c68;      /* Xanh navy đậm thương hiệu */
      --brand-primary-dark: #072847; /* Xanh đậm hover */
      --brand-accent: #d62828;       /* Đỏ nổi bật (giảm giá Flatsome & nhấn) */
      --brand-gold: #e59a1a;         /* Vàng ánh kim (tôn vinh chữ nổi Inox/Mica) */
      --text-main: #222222;
      --text-muted: #666666;
      --bg-light: #f7f8fa;
      --border-soft: #e6e8ec;
    }

    /* Chống tràn viền ngang và chống lệch phải tuyệt đối trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      color: var(--text-main);
      background-color: #ffffff;
      scroll-behavior: smooth;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình, căn giữa chuẩn */
    .container-98 {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }

    @media (min-width: 1024px) {
      .container-98 {
        width: 98%;
        max-width: 98%;
        padding-left: 0;
        padding-right: 0;
      }
    }

    /* ==========================================================================
       BANNER TỰ TRƯỢT CHUYÊN NGHIỆP:
       - Điện thoại: đúng tỷ lệ 300 x 250 px
       - Máy tính: đúng tỷ lệ 1920 x 1000 px
       ========================================================================== */
    .hero-slider-wrapper {
      position: relative;
      width: 100%;
      overflow: hidden;
      background: #072847;
    }

    .hero-slide-ratio {
      position: relative;
      width: 100%;
      /* Tỷ lệ điện thoại chuẩn 300 x 250 */
      aspect-ratio: 300 / 250;
    }

    @media (min-width: 768px) {
      .hero-slide-ratio {
        /* Tỷ lệ máy tính chuẩn 1920 x 1000 */
        aspect-ratio: 1920 / 1000;
      }
    }

    .hero-slides-track {
      display: flex;
      width: 100%;
      height: 100%;
      transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
    }

    .hero-slide {
      flex: 0 0 100%;
      width: 100%;
      height: 100%;
      position: relative;
      overflow: hidden;
    }

    /* ==========================================================================
       TIÊU ĐỀ MỤC CHUẨN FLATSOME (Section Title Style - UX Builder)
       ========================================================================== */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #ececec;
      margin-bottom: 16px;
      padding-bottom: 8px;
      gap: 8px;
    }

    .flatsome-section-title h2 {
      position: relative;
      font-size: 15px;
      font-weight: 700;
      text-transform: uppercase;
      color: var(--brand-primary);
      margin: 0;
      padding-bottom: 8px;
      margin-bottom: -10px;
      border-bottom: 2px solid var(--brand-primary);
      letter-spacing: 0.02em;
    }

    @media (min-width: 768px) {
      .flatsome-section-title h2 {
        font-size: 17px;
      }
    }

    /* ==========================================================================
       MENU DANH MỤC 1 HÀNG KHÔNG XUỐNG DÒNG TÊN DANH MỤC
       ========================================================================== */
    .desktop-nav-list {
      display: flex;
      align-items: center;
      justify-content: center;
      flex-wrap: wrap;
      gap: 2px;
      list-style: none;
      margin: 0;
      padding: 0;
    }

    @media (min-width: 1200px) {
      .desktop-nav-list {
        flex-wrap: nowrap;
        gap: 6px;
      }
    }

    .desktop-nav-link {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      white-space: nowrap; /* Không bao giờ bị xuống dòng tên danh mục */
      font-size: 11.5px;
      font-weight: 700;
      text-transform: uppercase;
      color: #ffffff;
      padding: 10px 10px;
      letter-spacing: 0.015em;
      transition: background-color 0.2s ease, color 0.2s ease;
    }

    @media (min-width: 1280px) {
      .desktop-nav-link {
        font-size: 12.5px;
        padding: 11px 14px;
      }
    }

    .desktop-nav-link:hover,
    .desktop-nav-link.active {
      background-color: rgba(255, 255, 255, 0.14);
      color: #ffd166;
    }

    /* Dropdown chuẩn Flatsome */
    .nav-has-dropdown {
      position: relative;
    }

    .nav-dropdown-panel {
      display: none;
      position: absolute;
      top: 100%;
      left: 0;
      background: #ffffff;
      border: 1px solid #e5e7eb;
      border-top: 3px solid var(--brand-gold);
      box-shadow: 0 14px 32px rgba(0, 0, 0, 0.14);
      z-index: 60;
      border-radius: 0 0 8px 8px;
    }

    .nav-has-dropdown:hover > .nav-dropdown-panel {
      display: block;
    }

    /* Mega Menu căn giữa màn hình để không bao giờ bị tràn phải */
    .mega-dropdown {
      left: 50%;
      transform: translateX(-36%);
      width: min(92vw, 1080px);
    }

    /* ==========================================================================
       THẺ SẢN PHẨM CHUẨN FLATSOME (Chữ nhỏ gọn, % giảm giá góc trái trên)
       ========================================================================== */
    .fs-product-card {
      background: #ffffff;
      border: 1px solid #eceef2;
      border-radius: 8px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: box-shadow 0.25s ease, transform 0.25s ease, border-color 0.25s ease;
      position: relative;
    }

    .fs-product-card:hover {
      box-shadow: 0 10px 24px rgba(11, 60, 104, 0.10);
      border-color: #d5deea;
      transform: translateY(-2px);
    }

    /* % giảm giá chuẩn Flatsome ở góc trái bên trên */
    .fs-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      background-color: var(--brand-accent);
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      min-width: 38px;
      height: 24px;
      padding: 0 7px;
      border-radius: 4px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 6px rgba(214, 40, 40, 0.35);
      line-height: 1;
    }

    /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn, không cắt thiếu chữ */
    .fs-product-title {
      font-size: 12.5px;
      line-height: 1.4;
      font-weight: 600;
      color: #1f2937;
      word-break: break-word;
      overflow-wrap: anywhere;
      margin: 0;
    }

    @media (min-width: 640px) {
      .fs-product-title {
        font-size: 13.5px;
      }
    }

    /* Thanh cuộn ẩn cho thanh danh mục trượt ngang trên mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* ==========================================================================
       HIỆU ỨNG CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE)
       ========================================================================== */
    @keyframes pulseRing {
      0% {
        transform: scale(0.95);
        box-shadow: 0 0 0 0 rgba(214, 40, 40, 0.55);
      }
      70% {
        transform: scale(1);
        box-shadow: 0 0 0 12px rgba(214, 40, 40, 0);
      }
      100% {
        transform: scale(0.95);
        box-shadow: 0 0 0 0 rgba(214, 40, 40, 0);
      }
    }

    @keyframes phoneShake {
      0%, 100% { transform: rotate(0deg); }
      15% { transform: rotate(-14deg); }
      30% { transform: rotate(14deg); }
      45% { transform: rotate(-10deg); }
      60% { transform: rotate(10deg); }
      75% { transform: rotate(0deg); }
    }

    .hotline-pulse {
      animation: pulseRing 2s infinite;
    }

    .phone-ring-icon {
      animation: phoneShake 1.8s infinite;
    }
  </style>
</head>

<body class="bg-white text-slate-800">

  <!-- ========================================================================
       HEADER FLATSOME 2 HÀNG (Không có nút Gọi ngay, không thanh UX Builder)
       - Hàng 1: Logo thu gọn + Thanh tìm kiếm + Giỏ hàng
       - Hàng 2: Danh mục trang web viết liền 1 hàng gọn đẹp
       ======================================================================== -->
  <header class="sticky top-0 z-50 bg-white shadow-sm w-full">

    <!-- HÀNG TRÊN: LOGO + TÌM KIẾM + GIỎ HÀNG -->
    <div class="border-b border-slate-100 bg-white">
      <div class="container-98 py-2.5 flex items-center justify-between gap-2 sm:gap-4">

        <!-- Nút mở menu trên điện thoại -->
        <button id="openMobileMenuBtn" type="button" aria-label="Mở danh mục"
          class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-[#0b3c68] hover:bg-slate-50 shrink-0">
          <i class="fa-solid fa-bars text-lg"></i>
        </button>

        <!-- Logo thu gọn sắc nét -->
        <a href="#trang-chu" onclick="resetCategoryFilter()" class="flex items-center gap-2.5 shrink-0 min-w-0">
          <img
            src="https://lh3.googleusercontent.com/d/1ILUocxNgbvexqVPC8yg6gvWV0NRLH5cS=w400"
            data-drive-id="1ILUocxNgbvexqVPC8yg6gvWV0NRLH5cS"
            onerror="handleImgError(this, 'NHO NGUYỄN')"
            alt="Logo CÔNG TY TNHH MTV TỔNG HỢP NHO NGUYỄN"
            class="h-9 sm:h-11 w-auto max-w-[135px] sm:max-w-[165px] object-contain rounded"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-[12px] md:text-[13px] font-extrabold text-[#0b3c68] tracking-tight uppercase whitespace-nowrap">
              QUẢNG CÁO NHO NGUYỄN
            </span>
            <span class="text-[10.5px] font-medium text-slate-500 whitespace-nowrap">
              quangcaonhonguyen.com
            </span>
          </div>
        </a>

        <!-- Thanh tìm kiếm ở giữa (Desktop & Tablet) -->
        <div class="hidden md:flex flex-1 max-w-xl mx-2">
          <form id="desktopSearchForm" class="relative w-full flex items-center">
            <input
              id="desktopSearchInput"
              type="text"
              placeholder="Tìm bảng hiệu chữ nổi, hộp đèn, LED ma trận, Alu..."
              class="w-full h-10 pl-4 pr-11 text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-[#0b3c68] focus:bg-white transition"
            />
            <button type="submit" aria-label="Tìm kiếm"
              class="absolute right-1 w-8 h-8 rounded-full bg-[#0b3c68] hover:bg-[#072847] text-white flex items-center justify-center transition">
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </form>
        </div>

        <!-- Khu vực bên phải: Nút tìm kiếm (Mobile) + Giỏ hàng -->
        <div class="flex items-center gap-2 shrink-0">
          <!-- Nút bật ô tìm kiếm nhanh trên Mobile -->
          <button id="toggleMobileSearchBtn" type="button" aria-label="Tìm kiếm sản phẩm"
            class="md:hidden flex items-center justify-center w-10 h-10 rounded-full bg-slate-100 text-[#0b3c68] hover:bg-slate-200 transition">
            <i class="fa-solid fa-magnifying-glass text-sm"></i>
          </button>

          <!-- Nút Giỏ hàng chuẩn Flatsome -->
          <button id="openCartBtn" type="button" aria-label="Mở giỏ hàng"
            class="flex items-center gap-2 h-10 px-3 sm:px-4 rounded-full bg-[#0b3c68] hover:bg-[#072847] text-white transition shadow-sm">
            <div class="relative flex items-center">
              <i class="fa-solid fa-cart-shopping text-sm"></i>
              <span id="cartCountBadge"
                class="absolute -top-2.5 -right-2.5 min-w-[18px] h-[18px] px-1 rounded-full bg-[#d62828] text-white text-[10px] font-bold flex items-center justify-center">
                0
              </span>
            </div>
            <span class="hidden sm:inline text-xs font-semibold whitespace-nowrap">Giỏ hàng</span>
          </button>
        </div>
      </div>

      <!-- Ô tìm kiếm xổ xuống trên điện thoại -->
      <div id="mobileSearchBox" class="hidden md:hidden border-t border-slate-100 px-3 py-2 bg-slate-50">
        <form id="mobileSearchForm" class="relative flex items-center">
          <input
            id="mobileSearchInput"
            type="text"
            placeholder="Nhập tên bảng hiệu cần tìm..."
            class="w-full h-9 pl-3.5 pr-10 text-xs bg-white border border-slate-300 rounded-full focus:outline-none focus:border-[#0b3c68]"
          />
          <button type="submit" aria-label="Tìm"
            class="absolute right-1 w-7 h-7 rounded-full bg-[#0b3c68] text-white flex items-center justify-center">
            <i class="fa-solid fa-magnifying-glass text-[11px]"></i>
          </button>
        </form>
      </div>
    </div>

    <!-- HÀNG DƯỚI: DANH MỤC TRANG WEB TRÊN MÁY TÍNH (Viết liền 1 hàng, không xuống dòng tên danh mục) -->
    <nav class="hidden lg:block bg-[#0b3c68] w-full" aria-label="Danh mục chính">
      <div class="container-98">
        <ul class="desktop-nav-list">
          <li>
            <a href="#trang-chu" onclick="resetCategoryFilter()" class="desktop-nav-link active">TRANG CHỦ</a>
          </li>
          <li>
            <a href="#gioi-thieu" class="desktop-nav-link">GIỚI THIỆU</a>
          </li>

          <!-- Dropdown DỊCH VỤ / LOẠI BẢNG HIỆU (5 nhóm chi tiết chuẩn UX Builder) -->
          <li class="nav-has-dropdown">
            <a href="#dich-vu" onclick="resetCategoryFilter()" class="desktop-nav-link">
              DỊCH VỤ / LOẠI BẢNG HIỆU
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown-panel mega-dropdown p-5">
              <div class="grid grid-cols-5 gap-4 text-left">
                <!-- Cột 1 -->
                <div>
                  <a href="#nhom-chu-noi" onclick="filterByGroup('chu-noi')" class="block text-[12px] font-bold text-[#0b3c68] uppercase border-b border-slate-200 pb-1.5 mb-2 hover:text-[#d62828]">
                    Bảng hiệu chữ nổi
                  </a>
                  <ul class="space-y-1.5 text-[12px] text-slate-600">
                    <li><a href="#nhom-chu-noi" onclick="filterByGroup('chu-noi')" class="hover:text-[#0b3c68] block">Chữ nổi Mica (có đèn / không đèn)</a></li>
                    <li><a href="#nhom-chu-noi" onclick="filterByGroup('chu-noi')" class="hover:text-[#0b3c68] block">Chữ nổi Inox (vàng gương, trắng xước, đồng...)</a></li>
                    <li><a href="#nhom-chu-noi" onclick="filterByGroup('chu-noi')" class="hover:text-[#0b3c68] block">Chữ nổi Tôn sơn tĩnh điện</a></li>
                    <li><a href="#nhom-chu-noi" onclick="filterByGroup('chu-noi')" class="hover:text-[#0b3c68] block">Chữ nổi Alu</a></li>
                  </ul>
                </div>

                <!-- Cột 2 -->
                <div>
                  <a href="#nhom-hop-den" onclick="filterByGroup('hop-den')" class="block text-[12px] font-bold text-[#0b3c68] uppercase border-b border-slate-200 pb-1.5 mb-2 hover:text-[#d62828]">
                    Bảng hiệu hộp đèn
                  </a>
                  <ul class="space-y-1.5 text-[12px] text-slate-600">
                    <li><a href="#nhom-hop-den" onclick="filterByGroup('hop-den')" class="hover:text-[#0b3c68] block">Hộp đèn bạt Hiflex / bạt 3M</a></li>
                    <li><a href="#nhom-hop-den" onclick="filterByGroup('hop-den')" class="hover:text-[#0b3c68] block">Hộp đèn Mica hút nổi (tròn, vuông, elip)</a></li>
                    <li><a href="#nhom-hop-den" onclick="filterByGroup('hop-den')" class="hover:text-[#0b3c68] block">Hộp đèn siêu mỏng (tranh điện)</a></li>
                    <li><a href="#nhom-hop-den" onclick="filterByGroup('hop-den')" class="hover:text-[#0b3c68] block">Hộp đèn LED vẫy</a></li>
                  </ul>
                </div>

                <!-- Cột 3 -->
                <div>
                  <a href="#nhom-led" onclick="filterByGroup('led-dien-tu')" class="block text-[12px] font-bold text-[#0b3c68] uppercase border-b border-slate-200 pb-1.5 mb-2 hover:text-[#d62828]">
                    Đèn LED &amp; Điện tử
                  </a>
                  <ul class="space-y-1.5 text-[12px] text-slate-600">
                    <li><a href="#nhom-led" onclick="filterByGroup('led-dien-tu')" class="hover:text-[#0b3c68] block">Bảng hiệu LED ma trận (chạy chữ)</a></li>
                    <li><a href="#nhom-led" onclick="filterByGroup('led-dien-tu')" class="hover:text-[#0b3c68] block">Đèn LED Neon Sign (uốn chữ nghệ thuật)</a></li>
                    <li><a href="#nhom-led" onclick="filterByGroup('led-dien-tu')" class="hover:text-[#0b3c68] block">Màn hình LED quảng cáo</a></li>
                  </ul>
                </div>

                <!-- Cột 4 -->
                <div>
                  <a href="#nhom-mat-dung" onclick="filterByGroup('mat-dung')" class="block text-[12px] font-bold text-[#0b3c68] uppercase border-b border-slate-200 pb-1.5 mb-2 hover:text-[#d62828]">
                    Mặt dựng &amp; Nội ngoại thất
                  </a>
                  <ul class="space-y-1.5 text-[12px] text-slate-600">
                    <li><a href="#nhom-mat-dung" onclick="filterByGroup('mat-dung')" class="hover:text-[#0b3c68] block">Ốp mặt dựng Alu (Aluminium)</a></li>
                    <li><a href="#nhom-mat-dung" onclick="filterByGroup('mat-dung')" class="hover:text-[#0b3c68] block">Vách ngăn CNC / Cắt khắc Laser</a></li>
                    <li><a href="#nhom-mat-dung" onclick="filterByGroup('mat-dung')" class="hover:text-[#0b3c68] block">Tranh dán tường, decal kính văn phòng</a></li>
                  </ul>
                </div>

                <!-- Cột 5 -->
                <div>
                  <a href="#nhom-nganh-nghe" onclick="filterByGroup('nganh-nghe')" class="block text-[12px] font-bold text-[#0b3c68] uppercase border-b border-slate-200 pb-1.5 mb-2 hover:text-[#d62828]">
                    Dịch vụ theo ngành nghề
                  </a>
                  <ul class="space-y-1.5 text-[12px] text-slate-600">
                    <li><a href="#nhom-nganh-nghe" onclick="filterByGroup('nganh-nghe')" class="hover:text-[#0b3c68] block">Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                    <li><a href="#nhom-nganh-nghe" onclick="filterByGroup('nganh-nghe')" class="hover:text-[#0b3c68] block">Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a></li>
                    <li><a href="#nhom-nganh-nghe" onclick="filterByGroup('nganh-nghe')" class="hover:text-[#0b3c68] block">Bảng hiệu Shop thời trang / Showroom</a></li>
                    <li><a href="#nhom-nganh-nghe" onclick="filterByGroup('nganh-nghe')" class="hover:text-[#0b3c68] block">Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a></li>
                  </ul>
                </div>
              </div>
            </div>
          </li>

          <!-- Dropdown DỰ ÁN ĐÃ LÀM -->
          <li class="nav-has-dropdown">
            <a href="#du-an" class="desktop-nav-link">
              DỰ ÁN ĐÃ LÀM
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown-panel w-64 py-2">
              <a href="#du-an" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-slate-50 hover:text-[#0b3c68]">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
              <a href="#du-an" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-slate-50 hover:text-[#0b3c68]">Hộp đèn / LED vẫy</a>
              <a href="#du-an" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-slate-50 hover:text-[#0b3c68]">Backdrop lễ tân / Văn phòng</a>
              <a href="#du-an" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-slate-50 hover:text-[#0b3c68]">Chữ nổi nghệ thuật / Neon Sign</a>
            </div>
          </li>

          <li><a href="#bang-gia" class="desktop-nav-link">BẢNG GIÁ</a></li>
          <li><a href="#tin-tuc" class="desktop-nav-link">TIN TỨC</a></li>
          <li><a href="#lien-he" class="desktop-nav-link">LIÊN HỆ</a></li>
        </ul>
      </div>
    </nav>

    <!-- THANH DANH MỤC NHANH TRÊN ĐIỆN THOẠI (Trượt ngang 1 hàng nhỏ gọn, đẹp mắt) -->
    <div class="lg:hidden bg-[#0b3c68] text-white w-full overflow-x-auto no-scrollbar">
      <div class="flex items-center px-2 py-1.5 gap-1.5 w-max">
        <a href="#trang-chu" onclick="resetCategoryFilter()" class="text-[11px] font-semibold uppercase whitespace-nowrap px-2.5 py-1 rounded bg-white/15">Trang chủ</a>
        <a href="#gioi-thieu" class="text-[11px] font-semibold uppercase whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/15">Giới thiệu</a>
        <a href="#dich-vu" onclick="resetCategoryFilter()" class="text-[11px] font-semibold uppercase whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/15">Dịch vụ / Bảng hiệu</a>
        <a href="#du-an" class="text-[11px] font-semibold uppercase whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/15">Dự án đã làm</a>
        <a href="#bang-gia" class="text-[11px] font-semibold uppercase whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/15">Bảng giá</a>
        <a href="#tin-tuc" class="text-[11px] font-semibold uppercase whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/15">Tin tức</a>
        <a href="#lien-he" class="text-[11px] font-semibold uppercase whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/15">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ========================================================================
       MENU TRƯỢT MOBILE (OFF-CANVAS DRAWER) - HIỂN THỊ ĐẦY ĐỦ DANH MỤC CON
       ======================================================================== -->
  <div id="mobileDrawerBackdrop" class="fixed inset-0 bg-black/50 z-[70] hidden"></div>
  <aside id="mobileDrawer" class="fixed top-0 left-0 h-full w-[84%] max-w-[320px] bg-white z-[80] shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 bg-[#0b3c68] text-white">
      <span class="text-xs font-bold uppercase tracking-wide">Danh mục Nho Nguyễn</span>
      <button id="closeMobileMenuBtn" type="button" aria-label="Đóng menu" class="w-8 h-8 flex items-center justify-center rounded-full bg-white/15 hover:bg-white/25">
        <i class="fa-solid fa-xmark text-sm"></i>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto divide-y divide-slate-100 text-[13px]">
      <a href="#trang-chu" onclick="closeMobileMenu(); resetCategoryFilter();" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">TRANG CHỦ</a>
      <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">GIỚI THIỆU</a>

      <!-- Accordion Dịch vụ / Loại bảng hiệu -->
      <div>
        <button type="button" onclick="toggleMobileAccordion('mobSubDichVu', this)"
          class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
          <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-500 transition-transform"></i>
        </button>
        <div id="mobSubDichVu" class="hidden bg-slate-50 px-4 py-2 space-y-2.5 text-[12px]">
          <div>
            <a href="#nhom-chu-noi" onclick="closeMobileMenu(); filterByGroup('chu-noi');" class="font-bold text-[#0b3c68] block mb-1">1. Bảng hiệu chữ nổi</a>
            <div class="pl-3 space-y-1 text-slate-600">
              <a href="#nhom-chu-noi" onclick="closeMobileMenu(); filterByGroup('chu-noi');" class="block">• Chữ nổi Mica (có đèn / không đèn)</a>
              <a href="#nhom-chu-noi" onclick="closeMobileMenu(); filterByGroup('chu-noi');" class="block">• Chữ nổi Inox (vàng gương, trắng xước, đồng...)</a>
              <a href="#nhom-chu-noi" onclick="closeMobileMenu(); filterByGroup('chu-noi');" class="block">• Chữ nổi Tôn sơn tĩnh điện</a>
              <a href="#nhom-chu-noi" onclick="closeMobileMenu(); filterByGroup('chu-noi');" class="block">• Chữ nổi Alu</a>
            </div>
          </div>
          <div>
            <a href="#nhom-hop-den" onclick="closeMobileMenu(); filterByGroup('hop-den');" class="font-bold text-[#0b3c68] block mb-1">2. Bảng hiệu hộp đèn</a>
            <div class="pl-3 space-y-1 text-slate-600">
              <a href="#nhom-hop-den" onclick="closeMobileMenu(); filterByGroup('hop-den');" class="block">• Hộp đèn bạt Hiflex / bạt 3M</a>
              <a href="#nhom-hop-den" onclick="closeMobileMenu(); filterByGroup('hop-den');" class="block">• Hộp đèn Mica hút nổi (tròn, vuông, elip)</a>
              <a href="#nhom-hop-den" onclick="closeMobileMenu(); filterByGroup('hop-den');" class="block">• Hộp đèn siêu mỏng (tranh điện)</a>
              <a href="#nhom-hop-den" onclick="closeMobileMenu(); filterByGroup('hop-den');" class="block">• Hộp đèn LED vẫy</a>
            </div>
          </div>
          <div>
            <a href="#nhom-led" onclick="closeMobileMenu(); filterByGroup('led-dien-tu');" class="font-bold text-[#0b3c68] block mb-1">3. Bảng hiệu đèn LED &amp; Điện tử</a>
            <div class="pl-3 space-y-1 text-slate-600">
              <a href="#nhom-led" onclick="closeMobileMenu(); filterByGroup('led-dien-tu');" class="block">• Bảng hiệu LED ma trận (chạy chữ)</a>
              <a href="#nhom-led" onclick="closeMobileMenu(); filterByGroup('led-dien-tu');" class="block">• Đèn LED Neon Sign (uốn chữ nghệ thuật)</a>
              <a href="#nhom-led" onclick="closeMobileMenu(); filterByGroup('led-dien-tu');" class="block">• Màn hình LED quảng cáo</a>
            </div>
          </div>
          <div>
            <a href="#nhom-mat-dung" onclick="closeMobileMenu(); filterByGroup('mat-dung');" class="font-bold text-[#0b3c68] block mb-1">4. Mặt dựng &amp; Trang trí nội ngoại thất</a>
            <div class="pl-3 space-y-1 text-slate-600">
              <a href="#nhom-mat-dung" onclick="closeMobileMenu(); filterByGroup('mat-dung');" class="block">• Ốp mặt dựng Alu (Aluminium)</a>
              <a href="#nhom-mat-dung" onclick="closeMobileMenu(); filterByGroup('mat-dung');" class="block">• Vách ngăn CNC / Cắt khắc Laser</a>
              <a href="#nhom-mat-dung" onclick="closeMobileMenu(); filterByGroup('mat-dung');" class="block">• Tranh dán tường, decal kính văn phòng</a>
            </div>
          </div>
          <div>
            <a href="#nhom-nganh-nghe" onclick="closeMobileMenu(); filterByGroup('nganh-nghe');" class="font-bold text-[#0b3c68] block mb-1">5. Dịch vụ theo ngành nghề</a>
            <div class="pl-3 space-y-1 text-slate-600">
              <a href="#nhom-nganh-nghe" onclick="closeMobileMenu(); filterByGroup('nganh-nghe');" class="block">• Bảng hiệu Spa / Thẩm mỹ viện</a>
              <a href="#nhom-nganh-nghe" onclick="closeMobileMenu(); filterByGroup('nganh-nghe');" class="block">• Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a>
              <a href="#nhom-nganh-nghe" onclick="closeMobileMenu(); filterByGroup('nganh-nghe');" class="block">• Bảng hiệu Shop thời trang / Showroom</a>
              <a href="#nhom-nganh-nghe" onclick="closeMobileMenu(); filterByGroup('nganh-nghe');" class="block">• Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a>
            </div>
          </div>
        </div>
      </div>

      <!-- Accordion Dự án đã làm -->
      <div>
        <button type="button" onclick="toggleMobileAccordion('mobSubDuAn', this)"
          class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
          <span>DỰ ÁN ĐÃ LÀM</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-500 transition-transform"></i>
        </button>
        <div id="mobSubDuAn" class="hidden bg-slate-50 px-4 py-2 space-y-1.5 text-[12px] text-slate-600">
          <a href="#du-an" onclick="closeMobileMenu()" class="block">• Bảng hiệu mặt tiền / Mặt dựng Alu</a>
          <a href="#du-an" onclick="closeMobileMenu()" class="block">• Hộp đèn / LED vẫy</a>
          <a href="#du-an" onclick="closeMobileMenu()" class="block">• Backdrop lễ tân / Văn phòng</a>
          <a href="#du-an" onclick="closeMobileMenu()" class="block">• Chữ nổi nghệ thuật / Neon Sign</a>
        </div>
      </div>

      <a href="#bang-gia" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">BẢNG GIÁ</a>
      <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">TIN TỨC</a>
      <a href="#lien-he" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">LIÊN HỆ</a>
    </div>

    <div class="p-4 border-t border-slate-200 bg-slate-50 text-[11.5px] text-slate-600 space-y-1">
      <p class="font-bold text-[#0b3c68]">CÔNG TY TNHH MTV TỔNG HỢP NHO NGUYỄN</p>
      <p><i class="fa-solid fa-phone text-[#d62828] mr-1.5"></i>0937.772.200</p>
      <p><i class="fa-solid fa-location-dot text-[#0b3c68] mr-1.5"></i>519 Trần Cao Vân, Xuân Đông, P. Tam Kỳ, TP Đà Nẵng</p>
    </div>
  </aside>

  <!-- ========================================================================
       NỘI DUNG CHÍNH WEBSITE (Rộng 98% màn hình máy tính, căn giữa)
       ======================================================================== -->
  <main id="trang-chu" class="w-full">

    <!-- ======================================================================
         1. 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY)
         - Desktop: 1920 x 1000 px (aspect-ratio 1920/1000)
         - Mobile:  300 x 250 px (aspect-ratio 300/250)
         - Chữ nổi bật, cách xa viền banner, hình ảnh & chữ nằm trọn bên trong
         ====================================================================== -->
    <section class="container-98 pt-2 sm:pt-3 pb-4">
      <div id="heroSlider" class="hero-slider-wrapper rounded-xl shadow-md">
        <div class="hero-slide-ratio">
          <div id="heroSlidesTrack" class="hero-slides-track">

            <!-- BANNER 1: Thiết kế & Thi công Bảng hiệu Chữ nổi - Mặt dựng Alu -->
            <div class="hero-slide bg-gradient-to-br from-[#072847] via-[#0b3c68] to-[#12548c]">
              <!-- Ảnh nền thực tế làm mờ nhẹ bên phải -->
              <img
                src="https://lh3.googleusercontent.com/d/1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut=w1600"
                data-drive-id="1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut"
                onerror="handleImgError(this, 'NHO NGUYỄN')"
                alt="Thi công bảng hiệu chữ nổi chuyên nghiệp Nho Nguyễn"
                class="absolute inset-0 w-full h-full object-cover opacity-25"
              />
              <div class="absolute inset-0 bg-gradient-to-r from-[#072847]/95 via-[#0b3c68]/85 to-[#072847]/70"></div>

              <!-- Vùng an toàn cách xa 4 viền banner (Safe Zone Padding) -->
              <div class="relative z-10 w-full h-full flex items-center justify-between px-7 py-6 sm:px-12 sm:py-10 md:px-16 md:py-12 lg:px-24 lg:py-16 xl:px-32 gap-4 md:gap-10">
                <!-- Nội dung chữ nổi bật nằm hoàn toàn bên trong banner -->
                <div class="flex-1 min-w-0 max-w-2xl text-white space-y-2 sm:space-y-3 md:space-y-5">
                  <p class="text-[10px] sm:text-xs md:text-sm lg:text-base font-bold uppercase tracking-widest text-[#ffd166]">
                    CÔNG TY TNHH MTV TỔNG HỢP NHO NGUYỄN
                  </p>
                  <h1 class="text-[17px] leading-snug sm:text-2xl md:text-4xl lg:text-5xl xl:text-6xl font-extrabold tracking-tight text-white drop-shadow">
                    THIẾT KẾ &amp; THI CÔNG <span class="text-[#ffd166]">BẢNG HIỆU QUẢNG CÁO</span> TRỌN GÓI
                  </h1>
                  <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-slate-100 leading-relaxed max-w-xl">
                    Chuyên chữ nổi Mica – Inox 304 – Mặt dựng Alu – Hộp đèn hút nổi sắc nét, bền đẹp tại Tam Kỳ &amp; Đà Nẵng.
                  </p>
                  <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                    <a href="#bao-gia-form"
                      class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-[#e59a1a] hover:bg-[#cf860e] text-[#072847] text-[11px] sm:text-sm md:text-base font-extrabold shadow-lg transition">
                      <span>Nhận Báo Giá Ngay</span>
                      <i class="fa-solid fa-arrow-right text-[10px] sm:text-xs"></i>
                    </a>
                    <a href="#dich-vu"
                      class="inline-flex items-center px-3 py-2 sm:px-5 sm:py-3 rounded-lg border border-white/60 hover:bg-white/15 text-white text-[11px] sm:text-sm md:text-base font-semibold transition">
                      Xem Mẫu Bảng Hiệu
                    </a>
                  </div>
                </div>

                <!-- Khung ảnh sản phẩm thực tế lồng gọn trong banner trên máy tính -->
                <div class="hidden md:flex flex-col items-end justify-center w-[38%] max-w-[520px] shrink-0">
                  <div class="w-full aspect-[4/3] rounded-2xl overflow-hidden border-4 border-white/25 shadow-2xl bg-[#072847]">
                    <img
                      src="https://lh3.googleusercontent.com/d/1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy=w1000"
                      data-drive-id="1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy"
                      onerror="handleImgError(this, 'Chữ nổi Inox')"
                      alt="Chữ nổi inox vàng đồng 304 Nho Nguyễn"
                      class="w-full h-full object-cover"
                    />
                  </div>
                </div>
              </div>
            </div>

            <!-- BANNER 2: Hộp đèn LED - Màn hình LED - Neon Sign & Ốp Alu -->
            <div class="hero-slide bg-gradient-to-br from-[#1b1f3b] via-[#0b3c68] to-[#8a1c1c]">
              <img
                src="https://lh3.googleusercontent.com/d/1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z=w1600"
                data-drive-id="1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z"
                onerror="handleImgError(this, 'LED NEON SIGN')"
                alt="Thi công đèn LED Neon Sign và Màn hình LED quảng cáo"
                class="absolute inset-0 w-full h-full object-cover opacity-25"
              />
              <div class="absolute inset-0 bg-gradient-to-r from-[#091e36]/95 via-[#0b3c68]/85 to-[#6b1414]/75"></div>

              <!-- Vùng an toàn cách xa 4 viền banner (Safe Zone Padding) -->
              <div class="relative z-10 w-full h-full flex items-center justify-between px-7 py-6 sm:px-12 sm:py-10 md:px-16 md:py-12 lg:px-24 lg:py-16 xl:px-32 gap-4 md:gap-10">
                <div class="flex-1 min-w-0 max-w-2xl text-white space-y-2 sm:space-y-3 md:space-y-5">
                  <p class="text-[10px] sm:text-xs md:text-sm lg:text-base font-bold uppercase tracking-widest text-[#ffd166]">
                    QUANGCAONHONGUYEN.COM • HOTLINE 0937.772.200
                  </p>
                  <h2 class="text-[17px] leading-snug sm:text-2xl md:text-4xl lg:text-5xl xl:text-6xl font-extrabold tracking-tight text-white drop-shadow">
                    ĐÈN LED MA TRẬN, <span class="text-[#ffd166]">NEON SIGN &amp; HỘP ĐÈN</span> NỔI BẬT ĐÊM NGÀY
                  </h2>
                  <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-slate-100 leading-relaxed max-w-xl">
                    Khảo sát tận nơi – Thiết kế phối cảnh rõ nét – Bảo hành dài hạn cho Spa, Quán Cafe, Shop &amp; Công ty.
                  </p>
                  <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                    <a href="#du-an"
                      class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-[#d62828] hover:bg-[#b51d1d] text-white text-[11px] sm:text-sm md:text-base font-extrabold shadow-lg transition">
                      <span>Xem Dự Án Thực Tế</span>
                      <i class="fa-solid fa-arrow-right text-[10px] sm:text-xs"></i>
                    </a>
                    <a href="#bang-gia"
                      class="inline-flex items-center px-3 py-2 sm:px-5 sm:py-3 rounded-lg border border-white/60 hover:bg-white/15 text-white text-[11px] sm:text-sm md:text-base font-semibold transition">
                      Xem Bảng Giá
                    </a>
                  </div>
                </div>

                <!-- Khung ảnh thực tế lồng gọn trong banner trên máy tính -->
                <div class="hidden md:flex flex-col items-end justify-center w-[38%] max-w-[520px] shrink-0">
                  <div class="w-full aspect-[4/3] rounded-2xl overflow-hidden border-4 border-white/25 shadow-2xl bg-[#091e36]">
                    <img
                      src="https://lh3.googleusercontent.com/d/1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN=w1000"
                      data-drive-id="1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN"
                      onerror="handleImgError(this, 'Thi công Alu')"
                      alt="Thi công mặt dựng Alu và bảng hiệu LED Nho Nguyễn"
                      class="w-full h-full object-cover"
                    />
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>

        <!-- Nút chuyển trái / phải gọn gàng -->
        <button id="prevSlideBtn" type="button" aria-label="Banner trước"
          class="hidden sm:flex absolute left-3 top-1/2 -translate-y-1/2 z-20 w-9 h-9 md:w-11 md:h-11 rounded-full bg-black/35 hover:bg-black/60 text-white items-center justify-center transition">
          <i class="fa-solid fa-chevron-left text-sm"></i>
        </button>
        <button id="nextSlideBtn" type="button" aria-label="Banner tiếp theo"
          class="hidden sm:flex absolute right-3 top-1/2 -translate-y-1/2 z-20 w-9 h-9 md:w-11 md:h-11 rounded-full bg-black/35 hover:bg-black/60 text-white items-center justify-center transition">
          <i class="fa-solid fa-chevron-right text-sm"></i>
        </button>

        <!-- Dấu chấm chỉ báo slide -->
        <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" onclick="goToSlide(0)" aria-label="Slide 1"
            class="hero-dot w-6 h-2 rounded-full bg-[#ffd166] transition-all"></button>
          <button type="button" onclick="goToSlide(1)" aria-label="Slide 2"
            class="hero-dot w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all"></button>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         2. GIỚI THIỆU NGẮN GỌN VỀ CÔNG TY (Dễ dựng bằng UX Builder Row 2 cột)
         ====================================================================== -->
    <section id="gioi-thieu" class="container-98 py-5 sm:py-7">
      <div class="bg-[#f7f8fa] border border-slate-200 rounded-xl p-4 sm:p-6 md:p-8 grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
        <div class="lg:col-span-8 space-y-3">
          <div class="flatsome-section-title mb-2">
            <h2>GIỚI THIỆU CÔNG TY TNHH MTV TỔNG HỢP NHO NGUYỄN</h2>
          </div>
          <p class="text-[13.5px] sm:text-sm text-slate-700 leading-relaxed">
            <strong>CÔNG TY TNHH MTV TỔNG HỢP NHO NGUYỄN</strong> (<em>quangcaonhonguyen.com</em>) là đơn vị chuyên tư vấn, thiết kế và thi công trọn gói các hạng mục bảng hiệu quảng cáo, ốp mặt dựng Alu, chữ nổi Mica – Inox – Tôn, hộp đèn hút nổi, đèn LED ma trận, Neon Sign nghệ thuật và trang trí nội ngoại thất tại <strong>Tam Kỳ – TP Đà Nẵng</strong> cùng các khu vực lân cận.
          </p>
          <p class="text-[13.5px] sm:text-sm text-slate-700 leading-relaxed">
            Với xưởng gia công trực tiếp, máy cắt CNC – Laser hiện đại và đội ngũ thợ lành nghề, Nho Nguyễn cam kết sản phẩm sắc nét đến từng chi tiết, tiến độ nhanh chóng, giá thành cạnh tranh và chế độ bảo hành tận tâm.
          </p>
        </div>
        <div class="lg:col-span-4 grid grid-cols-2 gap-3 text-center">
          <div class="bg-white border border-slate-200 rounded-lg p-3.5">
            <p class="text-xl sm:text-2xl font-extrabold text-[#0b3c68]">100%</p>
            <p class="text-[11.5px] text-slate-600 mt-1">Gia công trực tiếp tại xưởng</p>
          </div>
          <div class="bg-white border border-slate-200 rounded-lg p-3.5">
            <p class="text-xl sm:text-2xl font-extrabold text-[#d62828]">24/7</p>
            <p class="text-[11.5px] text-slate-600 mt-1">Tư vấn &amp; khảo sát nhanh</p>
          </div>
          <div class="bg-white border border-slate-200 rounded-lg p-3.5">
            <p class="text-xl sm:text-2xl font-extrabold text-[#0b3c68]">12–24T</p>
            <p class="text-[11.5px] text-slate-600 mt-1">Bảo hành kỹ thuật dài hạn</p>
          </div>
          <div class="bg-white border border-slate-200 rounded-lg p-3.5">
            <p class="text-xl sm:text-2xl font-extrabold text-[#e59a1a]">500+</p>
            <p class="text-[11.5px] text-slate-600 mt-1">Công trình đã bàn giao</p>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         3. DỊCH VỤ / LOẠI BẢNG HIỆU (CHUẨN FLATSOME - 2 CỘT TRÊN MOBILE)
         - Thanh lọc danh mục nhỏ gọn
         - Hiển thị theo từng nhóm danh mục rõ ràng để dễ thiết kế lại UX Builder
         ====================================================================== -->
    <section id="dich-vu" class="container-98 py-4 sm:py-6">

      <!-- Thanh lọc nhanh danh mục nhỏ gọn -->
      <div class="flex flex-wrap items-center justify-between gap-3 mb-5 bg-[#f7f8fa] border border-slate-200 rounded-xl p-3">
        <div class="flex items-center gap-2 overflow-x-auto no-scrollbar w-full lg:w-auto pb-0.5 lg:pb-0">
          <button type="button" onclick="filterByGroup('all')" data-filter="all"
            class="filter-tab-btn text-[11.5px] sm:text-xs font-semibold px-3 py-1.5 rounded-lg whitespace-nowrap bg-[#0b3c68] text-white transition">
            Tất cả dịch vụ (18)
          </button>
          <button type="button" onclick="filterByGroup('chu-noi')" data-filter="chu-noi"
            class="filter-tab-btn text-[11.5px] sm:text-xs font-semibold px-3 py-1.5 rounded-lg whitespace-nowrap bg-white text-slate-700 border border-slate-200 hover:border-[#0b3c68] transition">
            Bảng hiệu chữ nổi
          </button>
          <button type="button" onclick="filterByGroup('hop-den')" data-filter="hop-den"
            class="filter-tab-btn text-[11.5px] sm:text-xs font-semibold px-3 py-1.5 rounded-lg whitespace-nowrap bg-white text-slate-700 border border-slate-200 hover:border-[#0b3c68] transition">
            Bảng hiệu hộp đèn
          </button>
          <button type="button" onclick="filterByGroup('led-dien-tu')" data-filter="led-dien-tu"
            class="filter-tab-btn text-[11.5px] sm:text-xs font-semibold px-3 py-1.5 rounded-lg whitespace-nowrap bg-white text-slate-700 border border-slate-200 hover:border-[#0b3c68] transition">
            Đèn LED &amp; Điện tử
          </button>
          <button type="button" onclick="filterByGroup('mat-dung')" data-filter="mat-dung"
            class="filter-tab-btn text-[11.5px] sm:text-xs font-semibold px-3 py-1.5 rounded-lg whitespace-nowrap bg-white text-slate-700 border border-slate-200 hover:border-[#0b3c68] transition">
            Mặt dựng &amp; Nội ngoại thất
          </button>
          <button type="button" onclick="filterByGroup('nganh-nghe')" data-filter="nganh-nghe"
            class="filter-tab-btn text-[11.5px] sm:text-xs font-semibold px-3 py-1.5 rounded-lg whitespace-nowrap bg-white text-slate-700 border border-slate-200 hover:border-[#0b3c68] transition">
            Theo ngành nghề
          </button>
        </div>
        <div id="searchStatusBar" class="hidden text-xs text-slate-600 flex items-center gap-2">
          <span id="searchStatusText"></span>
          <button type="button" onclick="clearSearch()" class="text-[#d62828] font-semibold underline">Xóa lọc</button>
        </div>
      </div>

      <!-- Khu vực render các nhóm sản phẩm Flatsome -->
      <div id="productSectionsContainer" class="space-y-8 sm:space-y-10"></div>

      <!-- Thông báo khi không tìm thấy sản phẩm -->
      <div id="emptySearchState" class="hidden text-center py-12 bg-slate-50 rounded-xl border border-slate-200">
        <i class="fa-solid fa-magnifying-glass text-3xl text-slate-400 mb-3"></i>
        <p class="text-sm font-semibold text-slate-700">Không tìm thấy sản phẩm phù hợp với từ khóa của bạn.</p>
        <button type="button" onclick="clearSearch()" class="mt-3 px-4 py-2 rounded-lg bg-[#0b3c68] text-white text-xs font-semibold">
          Xem tất cả sản phẩm
        </button>
      </div>
    </section>

    <!-- ======================================================================
         4. DỰ ÁN ĐÃ LÀM (4 Công trình thực tế - 2 cột Mobile, 4 cột Desktop)
         ====================================================================== -->
    <section id="du-an" class="container-98 py-6 sm:py-8">
      <div class="flatsome-section-title">
        <h2>DỰ ÁN ĐÃ LÀM</h2>
        <a href="#bao-gia-form" class="text-[11.5px] sm:text-xs font-semibold text-[#0b3c68] hover:text-[#d62828] whitespace-nowrap">
          Đặt thi công <i class="fa-solid fa-angle-right ml-0.5"></i>
        </a>
      </div>

      <div id="projectsGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
        <!-- Dữ liệu dự án được render bằng JS đồng bộ -->
      </div>
    </section>

    <!-- ======================================================================
         5. BẢNG GIÁ THAM KHẢO THI CÔNG BẢNG HIỆU
         ====================================================================== -->
    <section id="bang-gia" class="container-98 py-6 sm:py-8">
      <div class="flatsome-section-title">
        <h2>BẢNG GIÁ THI CÔNG THAM KHẢO</h2>
        <a href="#bao-gia-form" class="text-[11.5px] sm:text-xs font-semibold text-[#0b3c68] hover:text-[#d62828] whitespace-nowrap">
          Nhận báo giá chi tiết <i class="fa-solid fa-angle-right ml-0.5"></i>
        </a>
      </div>

      <div class="overflow-x-auto bg-white border border-slate-200 rounded-xl shadow-sm">
        <table class="w-full text-left border-collapse min-w-[600px]">
          <thead>
            <tr class="bg-[#0b3c68] text-white text-xs sm:text-[13px]">
              <th class="py-3 px-4 font-semibold">Hạng mục thi công</th>
              <th class="py-3 px-4 font-semibold">Quy cách / Vật liệu chuẩn</th>
              <th class="py-3 px-4 font-semibold text-right">Đơn giá tham khảo</th>
              <th class="py-3 px-4 font-semibold text-center">Bảo hành</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-200 text-xs sm:text-[13px] text-slate-700">
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-4 font-semibold text-[#0b3c68]">Bảng hiệu chữ nổi Mica viền Inox</td>
              <td class="py-3 px-4">Mica Đài Loan 2–3mm, hông Inox vàng gương, đèn LED Hàn Quốc</td>
              <td class="py-3 px-4 text-right font-bold text-[#d62828]">1.450.000đ – 2.200.000đ / m²</td>
              <td class="py-3 px-4 text-center">24 tháng</td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-4 font-semibold text-[#0b3c68]">Chữ nổi Inox 304 (Vàng gương / Xước)</td>
              <td class="py-3 px-4">Inox 304 chống gỉ dày 0.8–1mm, cắt Laser Fiber, uốn chân nổi</td>
              <td class="py-3 px-4 text-right font-bold text-[#d62828]">2.800.000đ – 3.900.000đ / m²</td>
              <td class="py-3 px-4 text-center">24 tháng</td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-4 font-semibold text-[#0b3c68]">Ốp mặt dựng Alu (Aluminium)</td>
              <td class="py-3 px-4">Khung sắt hộp mạ kẽm, tấm Alu Alcorest / Triều Chen ngoài trời</td>
              <td class="py-3 px-4 text-right font-bold text-[#d62828]">580.000đ – 850.000đ / m²</td>
              <td class="py-3 px-4 text-center">24 tháng</td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-4 font-semibold text-[#0b3c68]">Hộp đèn Hiflex / Hộp đèn Mica hút nổi</td>
              <td class="py-3 px-4">Khung sắt / viền nhôm định hình, in UV hoặc bạt 3M xuyên sáng</td>
              <td class="py-3 px-4 text-right font-bold text-[#d62828]">650.000đ – 1.350.000đ / cái</td>
              <td class="py-3 px-4 text-center">12 tháng</td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-4 font-semibold text-[#0b3c68]">Biển LED ma trận / Đèn LED Neon Sign</td>
              <td class="py-3 px-4">Module P10/P5 ngoài trời hoặc dây LED Silicon uốn theo yêu cầu</td>
              <td class="py-3 px-4 text-right font-bold text-[#d62828]">1.200.000đ – 6.500.000đ / m²</td>
              <td class="py-3 px-4 text-center">12 tháng</td>
            </tr>
          </tbody>
        </table>
      </div>
      <p class="text-[11.5px] text-slate-500 mt-2 italic">
        * Lưu ý: Đơn giá thực tế phụ thuộc vào kích thước, độ cao lắp đặt và quy cách vật liệu. Liên hệ <strong>0937.772.200</strong> để được khảo sát &amp; báo giá chính xác nhất.
      </p>
    </section>

    <!-- ======================================================================
         6. DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ (Chuẩn Flatsome Blog Grid)
         ====================================================================== -->
    <section id="tin-tuc" class="container-98 py-6 sm:py-8">
      <div class="flatsome-section-title">
        <h2>TIN TỨC &amp; KINH NGHIỆM LÀM BẢNG HIỆU</h2>
        <span class="text-[11.5px] text-slate-500 hidden sm:inline">Cập nhật kiến thức quảng cáo mới nhất</span>
      </div>

      <div id="articlesGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <!-- Bài viết được render từ dữ liệu bên dưới -->
      </div>
    </section>

    <!-- ======================================================================
         7. FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ
         ====================================================================== -->
    <section id="bao-gia-form" class="container-98 py-6 sm:py-8">
      <div class="bg-gradient-to-br from-[#0b3c68] to-[#072847] rounded-2xl p-5 sm:p-8 text-white shadow-lg">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-5 space-y-3">
            <p class="text-xs font-bold uppercase tracking-widest text-[#ffd166]">TƯ VẤN MIỄN PHÍ 100%</p>
            <h2 class="text-xl sm:text-2xl font-extrabold leading-snug">
              GỬI YÊU CẦU &amp; NHẬN BÁO GIÁ NHANH TRONG 15 PHÚT
            </h2>
            <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">
              Để lại thông tin loại bảng hiệu và kích thước dự kiến, đội ngũ kỹ thuật của <strong>CÔNG TY TNHH MTV TỔNG HỢP NHO NGUYỄN</strong> sẽ liên hệ tư vấn vật liệu tối ưu và gửi báo giá chi tiết.
            </p>
            <div class="pt-2 space-y-2 text-xs sm:text-sm text-slate-100">
              <p><i class="fa-solid fa-phone-volume text-[#ffd166] mr-2"></i>Hotline / Zalo: <strong>0937.772.200</strong></p>
              <p><i class="fa-solid fa-globe text-[#ffd166] mr-2"></i>Website: <strong>quangcaonhonguyen.com</strong></p>
              <p><i class="fa-solid fa-location-dot text-[#ffd166] mr-2"></i>519 Trần Cao Vân, Khối phố Xuân Đông, Phường Tam Kỳ, TP Đà Nẵng</p>
            </div>
          </div>

          <div class="lg:col-span-7 bg-white text-slate-800 rounded-xl p-4 sm:p-6 shadow-md">
            <form id="quoteForm" class="space-y-3.5">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                  <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                    class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b3c68]" />
                </div>
                <div>
                  <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                  <input id="qPhone" type="tel" required placeholder="VD: 0937.772.200"
                    class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b3c68]" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1">Loại bảng hiệu quan tâm</label>
                  <select id="qService"
                    class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-[#0b3c68]">
                    <option value="Bảng hiệu chữ nổi (Mica / Inox / Tôn / Alu)">Bảng hiệu chữ nổi (Mica / Inox / Tôn / Alu)</option>
                    <option value="Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)</option>
                    <option value="Bảng hiệu đèn LED & Điện tử (LED ma trận / Neon Sign / Màn hình LED)">Bảng hiệu đèn LED &amp; Điện tử</option>
                    <option value="Mặt dựng Alu & Trang trí nội ngoại thất (CNC / Tranh 3D)">Mặt dựng Alu &amp; Trang trí nội ngoại thất</option>
                    <option value="Bảng hiệu theo ngành nghề (Spa / Cafe / Shop / Công ty)">Bảng hiệu theo ngành nghề (Spa / Cafe / Shop / Công ty)</option>
                  </select>
                </div>
                <div>
                  <label for="qSize" class="block text-xs font-semibold text-slate-700 mb-1">Kích thước dự kiến (nếu có)</label>
                  <input id="qSize" type="text" placeholder="VD: Ngang 4m x Cao 1.2m"
                    class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b3c68]" />
                </div>
              </div>

              <div>
                <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Nội dung yêu cầu chi tiết</label>
                <textarea id="qNote" rows="3" placeholder="Mô tả địa điểm lắp đặt, màu sắc mong muốn hoặc tiến độ cần hoàn thành..."
                  class="w-full p-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b3c68]"></textarea>
              </div>

              <button type="submit"
                class="w-full sm:w-auto px-6 py-2.5 rounded-lg bg-[#d62828] hover:bg-[#b51d1d] text-white text-sm font-bold shadow transition">
                <i class="fa-solid fa-paper-plane mr-1.5"></i>GỬI YÊU CẦU BÁO GIÁ
              </button>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         8. BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK NGAY TRÊN TRANG CHỦ
         ====================================================================== -->
    <section id="lien-he" class="container-98 py-6 sm:py-8">
      <div class="flatsome-section-title">
        <h2>BẢN ĐỒ ĐƯỜNG ĐI &amp; FANPAGE CHÍNH THỨC</h2>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
        <!-- Cột Trái: Google Map trực quan ra ngoài trang chủ -->
        <div class="lg:col-span-7 bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm flex flex-col">
          <div class="px-4 py-3 bg-[#f7f8fa] border-b border-slate-200 flex flex-wrap items-center justify-between gap-2">
            <div class="text-xs sm:text-sm font-bold text-[#0b3c68]">
              <i class="fa-solid fa-map-location-dot text-[#d62828] mr-1.5"></i>
              519 Trần Cao Vân, Khối phố Xuân Đông, Phường Tam Kỳ, TP Đà Nẵng
            </div>
            <a href="https://www.google.com/maps/search/?api=1&query=519+Tr%E1%BA%A7n+Cao+V%C3%A2n,+Tam+K%E1%BB%B3,+Qu%E1%BA%A3ng+Nam"
              target="_blank" rel="noopener noreferrer"
              class="text-[11.5px] font-semibold text-[#0b3c68] hover:text-[#d62828] underline whitespace-nowrap">
              Mở Google Maps <i class="fa-solid fa-arrow-up-right-from-square ml-0.5 text-[10px]"></i>
            </a>
          </div>
          <div class="w-full h-[300px] sm:h-[340px] flex-1 bg-slate-100">
            <iframe
              title="Bản đồ CÔNG TY TNHH MTV TỔNG HỢP NHO NGUYỄN - 519 Trần Cao Vân, Tam Kỳ"
              src="https://maps.google.com/maps?q=519%20Tr%E1%BA%A7n%20Cao%20V%C3%A2n,%20Tam%20K%E1%BB%B3&t=&z=16&ie=UTF8&iwloc=&output=embed"
              class="w-full h-full border-0"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade">
            </iframe>
          </div>
        </div>

        <!-- Cột Phải: Fanpage Facebook hiển thị đẹp ngoài trang chủ -->
        <div class="lg:col-span-5 bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm flex flex-col">
          <div class="px-4 py-3 bg-[#f7f8fa] border-b border-slate-200 flex items-center justify-between">
            <span class="text-xs sm:text-sm font-bold text-[#1877f2]">
              <i class="fa-brands fa-facebook mr-1.5"></i>FANPAGE QUẢNG CÁO NHO NGUYỄN
            </span>
            <span class="text-[11px] text-slate-500">Facebook Official</span>
          </div>

          <!-- Khung giao diện Fanpage Facebook chuẩn đẹp & tương thích mọi trình duyệt -->
          <div class="p-4 flex-1 flex flex-col justify-between gap-4">
            <div class="relative rounded-lg overflow-hidden border border-slate-200">
              <!-- Ảnh bìa Fanpage -->
              <div class="h-32 sm:h-36 w-full relative bg-[#0b3c68]">
                <img
                  src="https://lh3.googleusercontent.com/d/1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc=w900"
                  data-drive-id="1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc"
                  onerror="handleImgError(this, 'FANPAGE NHO NGUYỄN')"
                  alt="Ảnh bìa Fanpage Quảng Cáo Nho Nguyễn"
                  class="w-full h-full object-cover opacity-85"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/25 to-transparent"></div>
                <div class="absolute bottom-2.5 left-3 right-3 flex items-center gap-3">
                  <div class="w-12 h-12 rounded-lg bg-white p-1 shadow shrink-0 flex items-center justify-center">
                    <img
                      src="https://lh3.googleusercontent.com/d/1ILUocxNgbvexqVPC8yg6gvWV0NRLH5cS=w256"
                      data-drive-id="1ILUocxNgbvexqVPC8yg6gvWV0NRLH5cS"
                      onerror="handleImgError(this, 'NN')"
                      alt="Avatar Fanpage Nho Nguyễn"
                      class="w-full h-full object-contain"
                    />
                  </div>
                  <div class="min-w-0 text-white">
                    <h3 class="text-sm font-bold truncate">Quảng Cáo Nho Nguyễn - Tam Kỳ</h3>
                    <p class="text-[11px] text-slate-200 truncate">CÔNG TY TNHH MTV TỔNG HỢP NHO NGUYỄN</p>
                  </div>
                </div>
              </div>

              <!-- Thanh tương tác Fanpage -->
              <div class="p-3 bg-slate-50 flex flex-wrap items-center justify-between gap-2 border-t border-slate-200">
                <div class="text-[11.5px] text-slate-600">
                  <i class="fa-solid fa-thumbs-up text-[#1877f2] mr-1"></i>
                  Theo dõi để xem mẫu bảng hiệu mới mỗi ngày
                </div>
                <div class="flex items-center gap-2">
                  <a href="https://www.facebook.com/search/top?q=quangcaonhonguyen" target="_blank" rel="noopener noreferrer"
                    class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-md bg-[#1877f2] hover:bg-[#145dbf] text-white text-xs font-semibold transition">
                    <i class="fa-brands fa-facebook-f"></i> Thích Trang
                  </a>
                  <a href="https://zalo.me/0937772200" target="_blank" rel="noopener noreferrer"
                    class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-md bg-white border border-slate-300 hover:bg-slate-100 text-slate-700 text-xs font-semibold transition">
                    <i class="fa-regular fa-comment-dots"></i> Nhắn tin
                  </a>
                </div>
              </div>
            </div>

            <!-- Bài đăng mới nhất trên Fanpage -->
            <div class="bg-[#f7f8fa] border border-slate-200 rounded-lg p-3 space-y-2">
              <div class="flex items-center justify-between text-[11px] text-slate-500">
                <span class="font-semibold text-[#0b3c68]">Hoạt động thi công mới nhất</span>
                <span>0937.772.200</span>
              </div>
              <p class="text-xs text-slate-700 leading-relaxed">
                Hoàn thiện bàn giao loạt công trình mặt dựng Alu, chữ nổi Mica viền Inox vàng gương &amp; hộp đèn LED vẫy tại Tam Kỳ – Đà Nẵng. Quý khách cần tư vấn thiết kế bảng hiệu đẹp, giá xưởng vui lòng nhắn tin trực tiếp!
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ========================================================================
       FOOTER CHUẨN FLATSOME ĐƠN GIẢN, SẠCH ĐẸP
       ======================================================================== -->
  <footer class="bg-[#072847] text-slate-200 mt-6 w-full">
    <div class="container-98 py-9 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-7 text-xs sm:text-[13px]">
      <!-- Cột 1: Thông tin công ty -->
      <div class="space-y-3">
        <div class="inline-flex items-center gap-2.5 bg-white px-3 py-2 rounded-lg">
          <img
            src="https://lh3.googleusercontent.com/d/1ILUocxNgbvexqVPC8yg6gvWV0NRLH5cS=w300"
            data-drive-id="1ILUocxNgbvexqVPC8yg6gvWV0NRLH5cS"
            onerror="handleImgError(this, 'NHO NGUYỄN')"
            alt="Logo Nho Nguyễn"
            class="h-8 w-auto object-contain"
          />
        </div>
        <h3 class="text-sm font-bold text-white uppercase">CÔNG TY TNHH MTV TỔNG HỢP NHO NGUYỄN</h3>
        <ul class="space-y-1.5 text-slate-300">
          <li><i class="fa-solid fa-building text-[#ffd166] mr-2"></i>MST: 4001272645</li>
          <li><i class="fa-solid fa-location-dot text-[#ffd166] mr-2"></i>519 Trần Cao Vân, Khối phố Xuân Đông, Phường Tam Kỳ, TP Đà Nẵng</li>
          <li><i class="fa-solid fa-phone text-[#ffd166] mr-2"></i>Hotline / Zalo: <a href="tel:0937772200" class="text-white font-semibold hover:underline">0937.772.200</a></li>
          <li><i class="fa-solid fa-globe text-[#ffd166] mr-2"></i>Website: <a href="https://quangcaonhonguyen.com" class="text-white hover:underline">quangcaonhonguyen.com</a></li>
        </ul>
      </div>

      <!-- Cột 2: Dịch vụ bảng hiệu -->
      <div>
        <h4 class="text-sm font-bold text-white uppercase border-b border-white/15 pb-2 mb-3">DỊCH VỤ BẢNG HIỆU</h4>
        <ul class="space-y-2 text-slate-300">
          <li><a href="#nhom-chu-noi" onclick="filterByGroup('chu-noi')" class="hover:text-[#ffd166]">Bảng hiệu chữ nổi Mica – Inox – Alu</a></li>
          <li><a href="#nhom-hop-den" onclick="filterByGroup('hop-den')" class="hover:text-[#ffd166]">Hộp đèn Hiflex – Hút nổi – Siêu mỏng</a></li>
          <li><a href="#nhom-led" onclick="filterByGroup('led-dien-tu')" class="hover:text-[#ffd166]">Bảng LED ma trận – Đèn Neon Sign</a></li>
          <li><a href="#nhom-mat-dung" onclick="filterByGroup('mat-dung')" class="hover:text-[#ffd166]">Ốp mặt dựng Alu – Vách ngăn CNC</a></li>
          <li><a href="#nhom-nganh-nghe" onclick="filterByGroup('nganh-nghe')" class="hover:text-[#ffd166]">Bảng hiệu Spa – Cafe – Shop – Công ty</a></li>
        </ul>
      </div>

      <!-- Cột 3: Liên kết nhanh -->
      <div>
        <h4 class="text-sm font-bold text-white uppercase border-b border-white/15 pb-2 mb-3">DANH MỤC TRANG WEB</h4>
        <ul class="space-y-2 text-slate-300">
          <li><a href="#trang-chu" onclick="resetCategoryFilter()" class="hover:text-[#ffd166]">Trang chủ</a></li>
          <li><a href="#gioi-thieu" class="hover:text-[#ffd166]">Giới thiệu công ty</a></li>
          <li><a href="#du-an" class="hover:text-[#ffd166]">Dự án đã làm</a></li>
          <li><a href="#bang-gia" class="hover:text-[#ffd166]">Bảng giá tham khảo</a></li>
          <li><a href="#tin-tuc" class="hover:text-[#ffd166]">Tin tức &amp; Bài viết</a></li>
          <li><a href="#bao-gia-form" class="hover:text-[#ffd166]">Yêu cầu báo giá</a></li>
        </ul>
      </div>

      <!-- Cột 4: Giờ làm việc & Hỗ trợ -->
      <div>
        <h4 class="text-sm font-bold text-white uppercase border-b border-white/15 pb-2 mb-3">HỖ TRỢ KHÁCH HÀNG</h4>
        <div class="space-y-2 text-slate-300">
          <p><i class="fa-regular fa-clock text-[#ffd166] mr-2"></i>Thứ 2 – Thứ 7: 07:30 – 17:30</p>
          <p><i class="fa-solid fa-headset text-[#ffd166] mr-2"></i>Tư vấn Zalo &amp; Hotline: 24/7</p>
          <p class="pt-1 text-slate-400">Hỗ trợ khảo sát mặt bằng, lên thiết kế mẫu miễn phí và thi công trọn gói nhanh gọn.</p>
        </div>
      </div>
    </div>

    <div class="bg-[#051d34] border-t border-white/10 py-3.5 text-center text-[11.5px] text-slate-400 px-3">
      © 2026 <strong>CÔNG TY TNHH MTV TỔNG HỢP NHO NGUYỄN</strong> – Website: <strong>quangcaonhonguyen.com</strong>. All rights reserved.
    </div>
  </footer>

  <!-- ========================================================================
       BỘ NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
       (Tương thích hoàn hảo trên cả máy tính và điện thoại, không tràn viền)
       ======================================================================== -->
  <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-40 flex flex-col items-end gap-2.5">
    <!-- Nút Zalo nổi bật -->
    <a href="https://zalo.me/0937772200" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo 0937.772.200"
      class="group flex items-center gap-2 bg-[#0068ff] hover:bg-[#0055d4] text-white rounded-full shadow-lg p-1.5 sm:pr-4 transition-all">
      <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-white text-[#0068ff] font-extrabold text-[11px] flex items-center justify-center shrink-0">
        Zalo
      </span>
      <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Chat Zalo</span>
    </a>

    <!-- Nút Facebook nổi bật -->
    <a href="https://www.facebook.com/search/top?q=quangcaonhonguyen" target="_blank" rel="noopener noreferrer" aria-label="Fanpage Facebook"
      class="group flex items-center gap-2 bg-[#1877f2] hover:bg-[#125ec4] text-white rounded-full shadow-lg p-1.5 sm:pr-4 transition-all">
      <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-white text-[#1877f2] flex items-center justify-center shrink-0">
        <i class="fa-brands fa-facebook-f text-base"></i>
      </span>
      <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Facebook</span>
    </a>

    <!-- Nút Hotline nổi bật -->
    <a href="tel:0937772200" aria-label="Gọi Hotline 0937.772.200"
      class="hotline-pulse group flex items-center gap-2 bg-[#d62828] hover:bg-[#b51d1d] text-white rounded-full shadow-xl p-1.5 sm:pr-4 transition-all">
      <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-white text-[#d62828] flex items-center justify-center shrink-0">
        <i class="fa-solid fa-phone-volume text-base phone-ring-icon"></i>
      </span>
      <span class="hidden sm:inline text-xs font-extrabold whitespace-nowrap">0937.772.200</span>
    </a>
  </div>

  <!-- ========================================================================
       NGĂN KÉO GIỎ HÀNG (FLATSOME CART DRAWER)
       ======================================================================== -->
  <div id="cartBackdrop" class="fixed inset-0 bg-black/50 z-[85] hidden"></div>
  <aside id="cartDrawer" class="fixed top-0 right-0 h-full w-[90%] max-w-[380px] bg-white z-[90] shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between px-4 py-3.5 border-b border-slate-200 bg-[#0b3c68] text-white">
      <h3 class="text-sm font-bold uppercase"><i class="fa-solid fa-cart-shopping mr-2"></i>Giỏ hàng dự toán</h3>
      <button id="closeCartBtn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full bg-white/15 hover:bg-white/25 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-sm font-bold">
        <span class="text-slate-700">Tạm tính:</span>
        <span id="cartTotalAmount" class="text-[#d62828] text-base">0₫</span>
      </div>
      <button type="button" onclick="checkoutFromCart()"
        class="w-full py-2.5 rounded-lg bg-[#d62828] hover:bg-[#b51d1d] text-white text-xs sm:text-sm font-bold uppercase transition">
        Gửi đơn yêu cầu báo giá
      </button>
    </div>
  </aside>

  <!-- ========================================================================
       MODAL XEM CHI TIẾT SẢN PHẨM / DỰ ÁN / BÀI VIẾT
       ======================================================================== -->
  <div id="detailModal" class="fixed inset-0 bg-black/60 z-[95] hidden items-center justify-center p-3 sm:p-5">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button type="button" onclick="closeDetailModal()" aria-label="Đóng"
        class="sticky top-3 float-right mr-3 mt-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="detailModalContent" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- HỘP THÔNG BÁO (TOAST MESSAGE - Không sử dụng alert()) -->
  <div id="toastBox" class="fixed top-20 right-3 sm:right-5 z-[100] hidden max-w-xs bg-[#0b3c68] text-white text-xs sm:text-sm font-medium px-4 py-3 rounded-xl shadow-xl border-l-4 border-[#ffd166]"></div>

  <!-- ========================================================================
       JAVASCRIPT: DỮ LIỆU SẢN PHẨM THỰC TẾ, SLIDER 3 GIÂY, GIỎ HÀNG & TÌM KIẾM
       ======================================================================== -->
  <script>
    // Hàm chuyển Google Drive ID sang link ảnh trực tiếp tốc độ cao
    function getDriveImgUrl(id, size = 800) {
      return `https://lh3.googleusercontent.com/d/${id}=w${size}`;
    }

    // Fallback dự phòng tự động nếu link chính bị chậm/chặn
    function handleImgError(imgEl, fallbackText) {
      const driveId = imgEl.getAttribute('data-drive-id');
      const triedFallback = imgEl.getAttribute('data-tried-fallback');
      if (driveId && !triedFallback) {
        imgEl.setAttribute('data-tried-fallback', '1');
        imgEl.src = `https://drive.google.com/thumbnail?id=${driveId}&sz=w800`;
      } else {
        imgEl.onerror = null;
        const label = encodeURIComponent(fallbackText || 'Quảng Cáo Nho Nguyễn');
        imgEl.src = `https://placehold.co/600x600/0b3c68/ffffff?text=${label}`;
      }
    }

    // Định dạng tiền tệ Việt Nam chuẩn Flatsome
    function formatVND(amount) {
      return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
    }

    // =========================================================================
    // DỮ LIỆU 5 NHÓM DỊCH VỤ / LOẠI BẢNG HIỆU (18 SẢN PHẨM ĐÚNG ẢNH & TÊN)
    // =========================================================================
    const serviceGroups = [
      {
        id: 'chu-noi',
        anchor: 'nhom-chu-noi',
        title: 'BẢNG HIỆU CHỮ NỔI',
        items: [
          {
            id: 'sp-1',
            subCategory: 'Chữ nổi Mica (có đèn / không đèn)',
            name: 'Chữ nổi mica vàng, viền inox vàng gương',
            driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
            oldPrice: 2200000,
            salePrice: 1850000,
            discount: 16,
            unit: '/m²',
            desc: 'Gia công mặt Mica Đài Loan màu vàng xuyên sáng sắc nét, uốn hông Inox 304 vàng gương sang trọng, tích hợp LED hắt sáng mặt bền bỉ ngoài trời.'
          },
          {
            id: 'sp-2',
            subCategory: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
            name: 'Chữ nổi inox vàng đồng 304',
            driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
            oldPrice: 3600000,
            salePrice: 2950000,
            discount: 18,
            unit: '/m²',
            desc: 'Chất liệu Inox 304 vàng đồng cao cấp chống ăn mòn tuyệt đối, cắt Laser Fiber chuẩn xác, tạo vẻ đẹp đẳng cấp cho mặt tiền công ty, showroom và khách sạn.'
          },
          {
            id: 'sp-3',
            subCategory: 'Chữ nổi Tôn sơn tĩnh điện',
            name: 'Chữ Tôn Sơn Tĩnh Điện',
            driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
            oldPrice: 1900000,
            salePrice: 1580000,
            discount: 17,
            unit: '/m²',
            desc: 'Chữ nổi tôn mạ kẽm dày dặn, sơn tĩnh điện chuẩn màu thương hiệu chịu nắng mưa cực tốt, chuyên dụng cho bộ chữ cỡ lớn đặt trên nóc tòa nhà và nhà xưởng.'
          },
          {
            id: 'sp-4',
            subCategory: 'Chữ nổi Alu',
            name: 'Chữ nổi Alu',
            driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
            oldPrice: 1450000,
            salePrice: 1190000,
            discount: 18,
            unit: '/m²',
            desc: 'Chữ nổi cắt CNC từ tấm hợp kim nhôm Aluminium nhẹ, độ bền cao, không cong vênh, giá thành tối ưu phù hợp mọi mô hình cửa hàng và doanh nghiệp.'
          }
        ]
      },
      {
        id: 'hop-den',
        anchor: 'nhom-hop-den',
        title: 'BẢNG HIỆU HỘP ĐÈN',
        items: [
          {
            id: 'sp-5',
            subCategory: 'Hộp đèn bạt Hiflex / bạt 3M',
            name: 'Hộp đèn in bạt Hiflex',
            driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
            oldPrice: 850000,
            salePrice: 690000,
            discount: 19,
            unit: '/m²',
            desc: 'Khung sắt hộp mạ kẽm chắc chắn, in bạt Hiflex xuyên sáng / bạt 3M sắc nét, hệ thống đèn LED chiếu sáng đều giúp bảng hiệu nổi bật rõ ràng vào ban đêm.'
          },
          {
            id: 'sp-6',
            subCategory: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
            name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
            driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
            oldPrice: 1150000,
            salePrice: 920000,
            discount: 20,
            unit: '/cái',
            desc: 'Hộp đèn mica hút nổi 2 mặt kích thước 40cm x 60cm, khung nhôm định hình sơn tĩnh điện cao cấp, in UV trực tiếp siêu bền màu, dễ lắp đặt treo tường.'
          },
          {
            id: 'sp-7',
            subCategory: 'Hộp đèn siêu mỏng (tranh điện)',
            name: 'Hộp đèn siêu mỏng',
            driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
            oldPrice: 1650000,
            salePrice: 1350000,
            discount: 18,
            unit: '/cái',
            desc: 'Tranh điện siêu mỏng độ dày chỉ 1.5–2.5cm, tấm dẫn sáng công nghệ mới cho ánh sáng mịn đều, thay thế hình ảnh blacklist film nhanh chóng cho quán ăn, spa, showroom.'
          },
          {
            id: 'sp-8',
            subCategory: 'Hộp đèn LED vẫy',
            name: 'Hộp Đèn LED Vẫy',
            driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
            oldPrice: 1500000,
            salePrice: 1200000,
            discount: 20,
            unit: '/cái',
            desc: 'Bảng LED vẫy 2 mặt nhấp nháy thu hút ánh nhìn người đi đường từ khoảng cách xa, tiết kiệm điện năng, thiết kế nhỏ gọn chống nước chuẩn ngoài trời.'
          }
        ]
      },
      {
        id: 'led-dien-tu',
        anchor: 'nhom-led',
        title: 'BẢNG HIỆU ĐÈN LED & ĐIỆN TỬ',
        items: [
          {
            id: 'sp-9',
            subCategory: 'Bảng hiệu LED ma trận (chạy chữ)',
            name: 'Biển LED ma trận',
            driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
            oldPrice: 6800000,
            salePrice: 5600000,
            discount: 18,
            unit: '/m²',
            desc: 'Biển LED ma trận P10/P5 hiển thị nội dung chạy chữ linh hoạt, dễ dàng thay đổi chương trình khuyến mãi qua điện thoại Wifi, độ sáng cực cao ngoài trời.'
          },
          {
            id: 'sp-10',
            subCategory: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
            name: 'Thi công đèn Neon Sign LED',
            driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
            oldPrice: 1800000,
            salePrice: 1450000,
            discount: 19,
            unit: '/bộ',
            desc: 'Uốn chữ và biểu tượng nghệ thuật bằng dây LED Neon Silicon thế hệ mới trên nền Mica trong suốt, ánh sáng rực rỡ, an toàn nguồn 12V cho quán cafe, bar, studio.'
          },
          {
            id: 'sp-11',
            subCategory: 'Màn hình LED quảng cáo',
            name: 'Màn hình LED quảng cáo',
            driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
            oldPrice: 14500000,
            salePrice: 12500000,
            discount: 14,
            unit: '/m²',
            desc: 'Thi công lắp đặt màn hình LED trong nhà và ngoài trời độ phân giải cao, trình chiếu video quảng cáo sống động, đồng bộ âm thanh hình ảnh chuyên nghiệp.'
          }
        ]
      },
      {
        id: 'mat-dung',
        anchor: 'nhom-mat-dung',
        title: 'MẶT DỰNG & TRANG TRÍ NỘI NGOẠI THẤT',
        items: [
          {
            id: 'sp-12',
            subCategory: 'Ốp mặt dựng Alu (Aluminium)',
            name: 'Thi công tấm ALu',
            driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
            oldPrice: 780000,
            salePrice: 650000,
            discount: 17,
            unit: '/m²',
            desc: 'Ốp mặt dựng Alu Alcorest / Triều Chen phay rãnh gấp mép sắc sảo, hệ khung sắt hộp mạ kẽm chắc chắn giúp kiến tạo diện mạo mặt tiền hiện đại, bền đẹp.'
          },
          {
            id: 'sp-13',
            subCategory: 'Vách ngăn CNC / Cắt khắc Laser',
            name: 'Vách ngăn CNC',
            driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
            oldPrice: 1350000,
            salePrice: 1120000,
            discount: 17,
            unit: '/m²',
            desc: 'Gia công cắt hoa văn vách ngăn CNC trên gỗ MDF, tấm PVC Foam, Alu sắc nét tinh tế, ứng dụng trang trí phòng khách, spa, nhà hàng và văn phòng.'
          },
          {
            id: 'sp-14',
            subCategory: 'Tranh dán tường, decal kính văn phòng',
            name: 'Tranh Dán Tường 3D',
            driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
            oldPrice: 450000,
            salePrice: 360000,
            discount: 20,
            unit: '/m²',
            desc: 'In UV tranh dán tường 3D sắc nét trên vải lụa cao cấp kết hợp thi công decal kính mờ cắt logo văn phòng, mang lại không gian sinh động và chuyên nghiệp.'
          }
        ]
      },
      {
        id: 'nganh-nghe',
        anchor: 'nhom-nganh-nghe',
        title: 'DỊCH VỤ THEO NGÀNH NGHỀ',
        items: [
          {
            id: 'sp-15',
            subCategory: 'Bảng hiệu Spa / Thẩm mỹ viện',
            name: 'Bảng Quảng Cáo Spa',
            driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
            oldPrice: 9500000,
            salePrice: 7900000,
            discount: 17,
            unit: '/gói',
            desc: 'Thiết kế & thi công trọn gói bảng hiệu Spa, Thẩm mỹ viện theo phong cách sang trọng, tinh tế với nền Alu/lam sóng kết hợp chữ nổi Inox vàng gương hắt sáng chân.'
          },
          {
            id: 'sp-16',
            subCategory: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
            name: 'Bảng hiệu Quán Cafe',
            driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
            oldPrice: 7200000,
            salePrice: 5950000,
            discount: 17,
            unit: '/gói',
            desc: 'Thi công bảng hiệu Quán Cafe, Trà sữa, Nhà hàng ấn tượng kết hợp chữ nổi đèn LED, hộp đèn hút nổi và đèn Neon Sign tạo điểm nhấn check-in thu hút khách.'
          },
          {
            id: 'sp-17',
            subCategory: 'Bảng hiệu Shop thời trang / Showroom',
            name: 'Bảng hiệu Shop thời trang',
            driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
            oldPrice: 8200000,
            salePrice: 6800000,
            discount: 17,
            unit: '/gói',
            desc: 'Thiết kế bảng hiệu Shop thời trang, Showroom hiện đại, làm nổi bật phong cách thương hiệu với ánh sáng LED nổi bật cả ban ngày lẫn buổi tối.'
          },
          {
            id: 'sp-18',
            subCategory: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
            name: 'Bảng hiệu Công ty',
            driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
            oldPrice: 6500000,
            salePrice: 5400000,
            discount: 17,
            unit: '/gói',
            desc: 'Thi công bảng hiệu Công ty, Văn phòng, Nhà xưởng đạt chuẩn thẩm mỹ và độ bền cao: bảng tên Inox ăn mòn, backdrop quầy lễ tân và mặt dựng nhận diện.'
          }
        ]
      }
    ];

    // =========================================================================
    // DỮ LIỆU 4 DỰ ÁN ĐÃ LÀM (ĐÚNG ẢNH & TÊN BẠN CUNG CẤP)
    // =========================================================================
    const projectsData = [
      {
        id: 'da-1',
        category: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
        name: 'Quán sữa chua cô Tây',
        driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
        desc: 'Thi công trọn gói bảng hiệu mặt tiền, ốp mặt dựng Alu kết hợp chữ nổi đèn LED sáng đẹp, màu sắc trẻ trung thu hút khách hàng cho Quán sữa chua cô Tây.'
      },
      {
        id: 'da-2',
        category: 'Hộp đèn / LED vẫy',
        name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
        driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
        desc: 'Hạng mục thi công hộp đèn mặt tiền và bảng LED vẫy chuẩn bộ nhận diện thương hiệu cho Văn phòng bảo hiểm nhân thọ Hàn Quốc, ánh sáng đồng đều, chuẩn kỹ thuật.'
      },
      {
        id: 'da-3',
        category: 'Backdrop lễ tân / Văn phòng',
        name: 'Backdrop Quầy Lễ Tân',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        desc: 'Thiết kế và lắp đặt vách Backdrop Quầy Lễ Tân sang trọng kết hợp logo chữ nổi Mica/Inox hắt sáng chân tinh tế, nâng tầm hình ảnh chuyên nghiệp ngay tại sảnh đón tiếp.'
      },
      {
        id: 'da-4',
        category: 'Chữ nổi nghệ thuật / Neon Sign',
        name: 'Chữ nổi nghệ thuật',
        driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
        desc: 'Gia công bộ chữ nổi nghệ thuật kết hợp hiệu ứng ánh sáng LED và Neon Sign hiện đại, đường nét uốn mềm mại chuẩn xác theo bản vẽ thiết kế.'
      }
    ];

    // =========================================================================
    // DỮ LIỆU CÁC BÀI VIẾT TRANG CHỦ
    // =========================================================================
    const articlesData = [
      {
        id: 'bv-1',
        date: '20/12/2026',
        category: 'Tư vấn bảng hiệu',
        title: 'Kinh nghiệm chọn bảng hiệu chữ nổi Mica viền Inox bền đẹp theo thời gian',
        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
        excerpt: 'So sánh độ bền giữa Mica Đài Loan, Inox 304 và cách chọn đèn LED chống nước giúp bảng hiệu sáng đẹp nhiều năm.',
        content: 'Bảng hiệu chữ nổi Mica viền Inox vàng gương là lựa chọn hàng đầu cho các cửa hàng, spa và doanh nghiệp nhờ sự kết hợp hoàn hảo giữa độ bóng sang trọng của Inox 304 và khả năng xuyên sáng rực rỡ của Mica Đài Loan. Khi thi công tại khu vực miền Trung có khí hậu nắng gió như Tam Kỳ – Đà Nẵng, bạn nên chọn Inox 304 thay vì Inox 201 để tránh ố gỉ, đồng thời sử dụng nguồn chống nước và LED module chính hãng.'
      },
      {
        id: 'bv-2',
        date: '14/12/2026',
        category: 'Báo giá & Vật liệu',
        title: 'Thi công ốp mặt dựng Alu tại Tam Kỳ – Đà Nẵng cần lưu ý những gì?',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        excerpt: 'Tìm hiểu độ dày tấm Alu ngoài trời, kết cấu khung sắt mạ kẽm và quy trình gấp mép chống thấm nước chuẩn kỹ thuật.',
        content: 'Để mặt dựng Alu phẳng đẹp và không bị bong tróc sau mùa mưa bão, hệ khung xương sắt hộp mạ kẽm cần được hàn chắc chắn, khoảng cách đan khung hợp lý và sử dụng tấm Alu ngoài trời (PVDF) độ dày nhôm từ 0.21mm trở lên. CÔNG TY TNHH MTV TỔNG HỢP NHO NGUYỄN luôn khảo sát kỹ hiện trạng mặt bằng và bơm keo silicone chuyên dụng chuẩn kỹ thuật.'
      },
      {
        id: 'bv-3',
        date: '08/12/2026',
        category: 'Xu hướng quảng cáo',
        title: 'Vì sao quán Cafe & Spa ưa chuộng hộp đèn hút nổi kết hợp LED Neon Sign?',
        driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
        excerpt: 'Bí quyết tăng lượng khách vãng lai buổi tối nhờ sự kết hợp giữa hộp đèn mica hút nổi 2 mặt và đèn Neon Sign trang trí.',
        content: 'Hộp đèn Mica hút nổi gắn vuông góc với mặt tiền giúp người đi đường dễ dàng nhận diện thương hiệu từ cả hai hướng di chuyển. Kết hợp thêm một bộ đèn LED Neon Sign uốn chữ nghệ thuật bên trong không gian quán sẽ tạo góc check-in ấn tượng, giúp khách hàng chủ động chia sẻ hình ảnh quán lên mạng xã hội.'
      },
      {
        id: 'bv-4',
        date: '02/12/2026',
        category: 'Dự án & Thiết kế',
        title: 'Quy trình thiết kế & lắp đặt bảng hiệu trọn gói tại Quảng Cáo Nho Nguyễn',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        excerpt: 'Từ bước tiếp nhận yêu cầu, đo đạc thực tế, dựng phối cảnh cho đến gia công CNC và bảo hành tận tâm 12–24 tháng.',
        content: 'Tại quangcaonhonguyen.com, mọi công trình đều tuân theo 5 bước minh bạch: (1) Tư vấn & khảo sát đo đạc tận nơi; (2) Thiết kế bản vẽ phối cảnh và báo giá rõ ràng từng vật liệu; (3) Gia công chữ nổi, khung bảng trực tiếp tại xưởng; (4) Lắp đặt an toàn, sạch sẽ đúng tiến độ; (5) Nghiệm thu và kích hoạt chế độ bảo hành dài hạn.'
      }
    ];

    // Trạng thái bộ lọc & giỏ hàng
    let currentGroupFilter = 'all';
    let currentSearchQuery = '';
    let cart = [];

    // =========================================================================
    // RENDER SẢN PHẨM CHUẨN FLATSOME (2 CỘT TRÊN MOBILE, KHÔNG TRÀN CHỮ)
    // =========================================================================
    function renderProductSections() {
      const container = document.getElementById('productSectionsContainer');
      const emptyBox = document.getElementById('emptySearchState');
      const searchStatusBar = document.getElementById('searchStatusBar');
      const searchStatusText = document.getElementById('searchStatusText');

      const query = currentSearchQuery.trim().toLowerCase();
      let html = '';
      let totalMatched = 0;

      serviceGroups.forEach(group => {
        if (currentGroupFilter !== 'all' && group.id !== currentGroupFilter) return;

        const matchedItems = group.items.filter(item => {
          if (!query) return true;
          return (
            item.name.toLowerCase().includes(query) ||
            item.subCategory.toLowerCase().includes(query) ||
            group.title.toLowerCase().includes(query)
          );
        });

        if (matchedItems.length === 0) return;
        totalMatched += matchedItems.length;

        const cardsHtml = matchedItems.map(item => `
          <article class="fs-product-card group">
            <!-- % Giảm giá chuẩn Flatsome góc trái bên trên -->
            <span class="fs-sale-badge">-${item.discount}%</span>

            <!-- Khung ảnh 1:1 sắc nét -->
            <div onclick="openProductModal('${item.id}')" class="relative aspect-square w-full overflow-hidden bg-slate-100 cursor-pointer">
              <img
                src="${getDriveImgUrl(item.driveId, 700)}"
                data-drive-id="${item.driveId}"
                onerror="handleImgError(this, '${item.name.replace(/'/g, '')}')"
                alt="${item.name}"
                loading="lazy"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
              />
            </div>

            <!-- Thông tin sản phẩm chữ nhỏ chuẩn Flatsome -->
            <div class="p-2.5 sm:p-3.5 flex flex-col flex-1 justify-between gap-2">
              <div class="space-y-1">
                <p class="text-[10px] sm:text-[10.5px] text-slate-400 uppercase tracking-wide leading-tight break-words">
                  ${item.subCategory}
                </p>
                <h3 onclick="openProductModal('${item.id}')" class="fs-product-title hover:text-[#0b3c68] cursor-pointer">
                  ${item.name}
                </h3>
              </div>

              <div class="pt-1 space-y-2">
                <!-- Giá gốc gạch ngang & giá giảm chuẩn Flatsome -->
                <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                  <span class="text-[11px] sm:text-xs text-slate-400 line-through font-normal">
                    ${formatVND(item.oldPrice)}
                  </span>
                  <span class="text-[13px] sm:text-[14.5px] font-bold text-[#d62828]">
                    ${formatVND(item.salePrice)}<span class="text-[10.5px] font-medium text-slate-500">${item.unit}</span>
                  </span>
                </div>

                <!-- Nút thêm vào giỏ hàng -->
                <button type="button" onclick="addToCart('${item.id}')"
                  class="w-full py-1.5 sm:py-2 px-2 rounded-md border border-[#0b3c68] text-[#0b3c68] hover:bg-[#0b3c68] hover:text-white text-[11px] sm:text-xs font-semibold transition flex items-center justify-center gap-1.5">
                  <i class="fa-solid fa-cart-plus text-[11px]"></i>
                  <span>Thêm vào giỏ</span>
                </button>
              </div>
            </div>
          </article>
        `).join('');

        html += `
          <div id="${group.anchor}" class="scroll-mt-32">
            <div class="flatsome-section-title">
              <h2>${group.title}</h2>
              <span class="text-[11px] sm:text-xs text-slate-500 whitespace-nowrap">${matchedItems.length} mẫu</span>
            </div>
            <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
              ${cardsHtml}
            </div>
          </div>
        `;
      });

      container.innerHTML = html;

      if (totalMatched === 0) {
        emptyBox.classList.remove('hidden');
      } else {
        emptyBox.classList.add('hidden');
      }

      if (query) {
        searchStatusBar.classList.remove('hidden');
        searchStatusText.textContent = `Tìm thấy ${totalMatched} sản phẩm cho "${currentSearchQuery}"`;
      } else {
        searchStatusBar.classList.add('hidden');
      }
    }

    // =========================================================================
    // RENDER DỰ ÁN ĐÃ LÀM
    // =========================================================================
    function renderProjects() {
      const grid = document.getElementById('projectsGrid');
      grid.innerHTML = projectsData.map(proj => `
        <article onclick="openProjectModal('${proj.id}')"
          class="bg-white border border-slate-200 rounded-lg overflow-hidden shadow-sm hover:shadow-md transition cursor-pointer group flex flex-col">
          <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
            <img
              src="${getDriveImgUrl(proj.driveId, 750)}"
              data-drive-id="${proj.driveId}"
              onerror="handleImgError(this, '${proj.name.replace(/'/g, '')}')"
              alt="${proj.name}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-2.5 sm:p-3.5 space-y-1 flex-1 flex flex-col justify-between">
            <div>
              <p class="text-[10px] sm:text-[11px] font-semibold text-[#0b3c68] uppercase tracking-wide break-words">
                ${proj.category}
              </p>
              <h3 class="fs-product-title mt-1 group-hover:text-[#d62828] transition">
                ${proj.name}
              </h3>
            </div>
            <span class="inline-flex items-center text-[11px] font-semibold text-slate-500 pt-1">
              Xem công trình <i class="fa-solid fa-arrow-right ml-1 text-[9px]"></i>
            </span>
          </div>
        </article>
      `).join('');
    }

    // =========================================================================
    // RENDER BÀI VIẾT TRANG CHỦ
    // =========================================================================
    function renderArticles() {
      const grid = document.getElementById('articlesGrid');
      grid.innerHTML = articlesData.map(post => `
        <article onclick="openArticleModal('${post.id}')"
          class="bg-white border border-slate-200 rounded-lg overflow-hidden hover:shadow-md transition cursor-pointer group flex flex-col">
          <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
            <img
              src="${getDriveImgUrl(post.driveId, 700)}"
              data-drive-id="${post.driveId}"
              onerror="handleImgError(this, 'Tin tức Nho Nguyễn')"
              alt="${post.title}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-3.5 flex-1 flex flex-col justify-between space-y-2">
            <div class="space-y-1.5">
              <div class="flex items-center justify-between text-[11px] text-slate-400">
                <span class="font-semibold text-[#0b3c68]">${post.category}</span>
                <span>${post.date}</span>
              </div>
              <h3 class="text-[13.5px] font-bold text-slate-800 leading-snug group-hover:text-[#0b3c68] transition">
                ${post.title}
              </h3>
              <p class="text-xs text-slate-600 leading-relaxed">
                ${post.excerpt}
              </p>
            </div>
            <span class="text-xs font-semibold text-[#d62828] inline-flex items-center">
              Đọc tiếp <i class="fa-solid fa-angle-right ml-1"></i>
            </span>
          </div>
        </article>
      `).join('');
    }

    // =========================================================================
    // BỘ LỌC DANH MỤC & TÌM KIẾM
    // =========================================================================
    function filterByGroup(groupId) {
      currentGroupFilter = groupId;
      document.querySelectorAll('.filter-tab-btn').forEach(btn => {
        if (btn.getAttribute('data-filter') === groupId) {
          btn.classList.remove('bg-white', 'text-slate-700', 'border', 'border-slate-200');
          btn.classList.add('bg-[#0b3c68]', 'text-white');
        } else {
          btn.classList.remove('bg-[#0b3c68]', 'text-white');
          btn.classList.add('bg-white', 'text-slate-700', 'border', 'border-slate-200');
        }
      });
      renderProductSections();
    }

    function resetCategoryFilter() {
      currentSearchQuery = '';
      document.getElementById('desktopSearchInput').value = '';
      document.getElementById('mobileSearchInput').value = '';
      filterByGroup('all');
    }

    function clearSearch() {
      currentSearchQuery = '';
      document.getElementById('desktopSearchInput').value = '';
      document.getElementById('mobileSearchInput').value = '';
      filterByGroup('all');
    }

    function runSearch(keyword) {
      currentSearchQuery = keyword;
      currentGroupFilter = 'all';
      filterByGroup('all');
      const el = document.getElementById('dich-vu');
      if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    document.getElementById('desktopSearchForm').addEventListener('submit', e => {
      e.preventDefault();
      runSearch(document.getElementById('desktopSearchInput').value);
    });

    document.getElementById('mobileSearchForm').addEventListener('submit', e => {
      e.preventDefault();
      runSearch(document.getElementById('mobileSearchInput').value);
      document.getElementById('mobileSearchBox').classList.add('hidden');
    });

    document.getElementById('toggleMobileSearchBtn').addEventListener('click', () => {
      const box = document.getElementById('mobileSearchBox');
      box.classList.toggle('hidden');
      if (!box.classList.contains('hidden')) {
        document.getElementById('mobileSearchInput').focus();
      }
    });

    // =========================================================================
    // BANNER TỰ TRƯỢT 3 GIÂY + HỖ TRỢ VUỐT CẢM ỨNG (SWIPE)
    // =========================================================================
    let currentSlide = 0;
    const totalSlides = 2;
    let sliderTimer = null;

    function updateSliderUI() {
      const track = document.getElementById('heroSlidesTrack');
      track.style.transform = `translateX(-${currentSlide * 100}%)`;
      document.querySelectorAll('.hero-dot').forEach((dot, idx) => {
        if (idx === currentSlide) {
          dot.classList.remove('w-2.5', 'bg-white/60');
          dot.classList.add('w-6', 'bg-[#ffd166]');
        } else {
          dot.classList.remove('w-6', 'bg-[#ffd166]');
          dot.classList.add('w-2.5', 'bg-white/60');
        }
      });
    }

    function goToSlide(index) {
      currentSlide = (index + totalSlides) % totalSlides;
      updateSliderUI();
      restartSliderAuto();
    }

    function restartSliderAuto() {
      if (sliderTimer) clearInterval(sliderTimer);
      sliderTimer = setInterval(() => {
        currentSlide = (currentSlide + 1) % totalSlides;
        updateSliderUI();
      }, 3000); // Tự trượt đúng 3 giây
    }

    document.getElementById('prevSlideBtn').addEventListener('click', () => goToSlide(currentSlide - 1));
    document.getElementById('nextSlideBtn').addEventListener('click', () => goToSlide(currentSlide + 1));

    // Vuốt cảm ứng trên điện thoại
    let touchStartX = 0;
    const heroSliderEl = document.getElementById('heroSlider');
    heroSliderEl.addEventListener('touchstart', e => {
      touchStartX = e.changedTouches[0].screenX;
    }, { passive: true });
    heroSliderEl.addEventListener('touchend', e => {
      const diff = e.changedTouches[0].screenX - touchStartX;
      if (Math.abs(diff) > 40) {
        goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
      }
    }, { passive: true });

    // =========================================================================
    // MENU MOBILE DRAWER & ACCORDION
    // =========================================================================
    const mobileDrawer = document.getElementById('mobileDrawer');
    const mobileDrawerBackdrop = document.getElementById('mobileDrawerBackdrop');

    function openMobileMenu() {
      mobileDrawerBackdrop.classList.remove('hidden');
      mobileDrawer.classList.remove('-translate-x-full');
    }

    function closeMobileMenu() {
      mobileDrawerBackdrop.classList.add('hidden');
      mobileDrawer.classList.add('-translate-x-full');
    }

    document.getElementById('openMobileMenuBtn').addEventListener('click', openMobileMenu);
    document.getElementById('closeMobileMenuBtn').addEventListener('click', closeMobileMenu);
    mobileDrawerBackdrop.addEventListener('click', closeMobileMenu);

    function toggleMobileAccordion(id, btn) {
      const panel = document.getElementById(id);
      const icon = btn.querySelector('i');
      panel.classList.toggle('hidden');
      icon.classList.toggle('rotate-180');
    }

    // =========================================================================
    // GIỎ HÀNG (THÊM / XÓA / TĂNG GIẢM SỐ LƯỢNG)
    // =========================================================================
    function findProductById(id) {
      for (const group of serviceGroups) {
        const found = group.items.find(item => item.id === id);
        if (found) return found;
      }
      return null;
    }

    function addToCart(productId) {
      const product = findProductById(productId);
      if (!product) return;

      const existing = cart.find(c => c.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...product, qty: 1 });
      }
      renderCart();
      showToast(`Đã thêm "${product.name}" vào giỏ hàng`);
    }

    function changeCartQty(productId, delta) {
      const item = cart.find(c => c.id === productId);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cart = cart.filter(c => c.id !== productId);
      }
      renderCart();
    }

    function renderCart() {
      const listEl = document.getElementById('cartItemsList');
      const countEl = document.getElementById('cartCountBadge');
      const totalEl = document.getElementById('cartTotalAmount');

      const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
      const totalMoney = cart.reduce((sum, i) => sum + i.salePrice * i.qty, 0);

      countEl.textContent = totalQty;
      totalEl.textContent = formatVND(totalMoney);

      if (cart.length === 0) {
        listEl.innerHTML = `
          <div class="text-center py-12 text-slate-400">
            <i class="fa-solid fa-basket-shopping text-4xl mb-3 opacity-60"></i>
            <p class="text-xs sm:text-sm text-slate-500">Giỏ hàng dự toán đang trống.</p>
          </div>
        `;
        return;
      }

      listEl.innerHTML = cart.map(item => `
        <div class="flex gap-3 p-2.5 border border-slate-200 rounded-lg bg-white">
          <img src="${getDriveImgUrl(item.driveId, 200)}" data-drive-id="${item.driveId}"
            onerror="handleImgError(this, 'SP')" alt="${item.name}"
            class="w-16 h-16 rounded object-cover shrink-0 bg-slate-100" />
          <div class="flex-1 min-w-0">
            <p class="text-xs font-semibold text-slate-800 leading-snug break-words">${item.name}</p>
            <p class="text-xs font-bold text-[#d62828] mt-1">${formatVND(item.salePrice)} <span class="text-[10px] text-slate-400">${item.unit}</span></p>
            <div class="flex items-center gap-2 mt-1.5">
              <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
              <span class="text-xs font-semibold w-5 text-center">${item.qty}</span>
              <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    const cartDrawer = document.getElementById('cartDrawer');
    const cartBackdrop = document.getElementById('cartBackdrop');

    function openCart() {
      cartBackdrop.classList.remove('hidden');
      cartDrawer.classList.remove('translate-x-full');
    }

    function closeCart() {
      cartBackdrop.classList.add('hidden');
      cartDrawer.classList.add('translate-x-full');
    }

    document.getElementById('openCartBtn').addEventListener('click', openCart);
    document.getElementById('closeCartBtn').addEventListener('click', closeCart);
    cartBackdrop.addEventListener('click', closeCart);

    function checkoutFromCart() {
      if (cart.length === 0) {
        showToast('Vui lòng chọn ít nhất 1 sản phẩm trước khi gửi yêu cầu.');
        return;
      }
      const summary = cart.map(i => `${i.name} (SL: ${i.qty})`).join(', ');
      document.getElementById('qNote').value = `Yêu cầu báo giá các sản phẩm đã chọn: ${summary}`;
      closeCart();
      document.getElementById('bao-gia-form').scrollIntoView({ behavior: 'smooth' });
      showToast('Đã điền danh sách sản phẩm vào form báo giá!');
    }

    // =========================================================================
    // MODAL XEM CHI TIẾT SẢN PHẨM / DỰ ÁN / BÀI VIẾT
    // =========================================================================
    function openDetailModal(html) {
      const modal = document.getElementById('detailModal');
      document.getElementById('detailModalContent').innerHTML = html;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detailModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    document.getElementById('detailModal').addEventListener('click', e => {
      if (e.target.id === 'detailModal') closeDetailModal();
    });

    function openProductModal(productId) {
      const item = findProductById(productId);
      if (!item) return;
      openDetailModal(`
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
          <div class="relative rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
            <span class="fs-sale-badge">-${item.discount}%</span>
            <img src="${getDriveImgUrl(item.driveId, 900)}" data-drive-id="${item.driveId}"
              onerror="handleImgError(this, '${item.name.replace(/'/g, '')}')" alt="${item.name}"
              class="w-full aspect-square object-cover" />
          </div>
          <div class="space-y-3">
            <p class="text-[11px] font-semibold text-[#0b3c68] uppercase">${item.subCategory}</p>
            <h3 class="text-lg font-bold text-slate-900 leading-snug">${item.name}</h3>
            <div class="flex items-baseline gap-2">
              <span class="text-sm text-slate-400 line-through">${formatVND(item.oldPrice)}</span>
              <span class="text-xl font-extrabold text-[#d62828]">${formatVND(item.salePrice)} <span class="text-xs text-slate-500 font-medium">${item.unit}</span></span>
            </div>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${item.desc}</p>
            <div class="bg-slate-50 border border-slate-200 rounded-lg p-3 text-xs text-slate-700 space-y-1">
              <p><i class="fa-solid fa-check text-[#0b3c68] mr-1.5"></i>Khảo sát &amp; tư vấn mẫu tận nơi</p>
              <p><i class="fa-solid fa-check text-[#0b3c68] mr-1.5"></i>Gia công trực tiếp tại xưởng Nho Nguyễn</p>
              <p><i class="fa-solid fa-check text-[#0b3c68] mr-1.5"></i>Hotline/Zalo hỗ trợ: <strong>0937.772.200</strong></p>
            </div>
            <div class="flex flex-wrap gap-2 pt-1">
              <button type="button" onclick="addToCart('${item.id}'); closeDetailModal();"
                class="flex-1 py-2.5 px-4 rounded-lg bg-[#0b3c68] hover:bg-[#072847] text-white text-xs font-bold transition">
                <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ
              </button>
              <a href="https://zalo.me/0937772200" target="_blank" rel="noopener noreferrer"
                class="flex-1 py-2.5 px-4 rounded-lg bg-[#0068ff] hover:bg-[#0055d4] text-white text-xs font-bold text-center transition">
                Tư vấn Zalo
              </a>
            </div>
          </div>
        </div>
      `);
    }

    function openProjectModal(projectId) {
      const proj = projectsData.find(p => p.id === projectId);
      if (!proj) return;
      openDetailModal(`
        <div class="space-y-4">
          <div class="rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
            <img src="${getDriveImgUrl(proj.driveId, 1000)}" data-drive-id="${proj.driveId}"
              onerror="handleImgError(this, '${proj.name.replace(/'/g, '')}')" alt="${proj.name}"
              class="w-full max-h-[420px] object-cover" />
          </div>
          <div class="space-y-2">
            <p class="text-xs font-bold uppercase text-[#0b3c68]">${proj.category}</p>
            <h3 class="text-lg sm:text-xl font-extrabold text-slate-900">${proj.name}</h3>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${proj.desc}</p>
          </div>
          <div class="pt-2 flex flex-wrap gap-2">
            <a href="#bao-gia-form" onclick="closeDetailModal()"
              class="px-5 py-2.5 rounded-lg bg-[#d62828] hover:bg-[#b51d1d] text-white text-xs font-bold">
              Làm mẫu tương tự
            </a>
            <a href="tel:0937772200"
              class="px-5 py-2.5 rounded-lg bg-[#0b3c68] hover:bg-[#072847] text-white text-xs font-bold">
              Gọi 0937.772.200
            </a>
          </div>
        </div>
      `);
    }

    function openArticleModal(articleId) {
      const post = articlesData.find(a => a.id === articleId);
      if (!post) return;
      openDetailModal(`
        <div class="space-y-4">
          <div class="text-xs text-slate-500 flex items-center gap-3">
            <span class="font-bold text-[#0b3c68]">${post.category}</span>
            <span>•</span>
            <span>${post.date}</span>
          </div>
          <h3 class="text-lg sm:text-xl font-extrabold text-slate-900 leading-snug">${post.title}</h3>
          <img src="${getDriveImgUrl(post.driveId, 900)}" data-drive-id="${post.driveId}"
            onerror="handleImgError(this, 'Bài viết Nho Nguyễn')" alt="${post.title}"
            class="w-full max-h-[340px] object-cover rounded-xl border border-slate-200" />
          <p class="text-sm text-slate-700 leading-relaxed">${post.content}</p>
          <div class="p-3.5 rounded-lg bg-slate-50 border border-slate-200 text-xs text-slate-600">
            Liên hệ <strong>CÔNG TY TNHH MTV TỔNG HỢP NHO NGUYỄN</strong> – 519 Trần Cao Vân, P. Tam Kỳ, TP Đà Nẵng – Hotline/Zalo: <strong>0937.772.200</strong> để được tư vấn miễn phí.
          </div>
        </div>
      `);
    }

    // =========================================================================
    // XỬ LÝ FORM YÊU CẦU & BÁO GIÁ (Không dùng alert)
    // =========================================================================
    document.getElementById('quoteForm').addEventListener('submit', function(e) {
      e.preventDefault();
      const name = document.getElementById('qName').value.trim();
      const phone = document.getElementById('qPhone').value.trim();
      if (!name || !phone) {
        showToast('Vui lòng nhập đầy đủ Họ tên và Số điện thoại.');
        return;
      }
      showToast(`Cảm ơn ${name}! Nho Nguyễn đã nhận yêu cầu và sẽ gọi lại số ${phone} sớm nhất.`);
      this.reset();
    });

    // Hiển thị thông báo mượt mà góc phải trên
    let toastTimer = null;
    function showToast(message) {
      const box = document.getElementById('toastBox');
      box.textContent = message;
      box.classList.remove('hidden');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 3600);
    }

    // =========================================================================
    // KHỞI TẠO WEBSITE
    // =========================================================================
    window.addEventListener('DOMContentLoaded', () => {
      renderProductSections();
      renderProjects();
      renderArticles();
      renderCart();
      updateSliderUI();
      restartSliderAuto();
    });
  </script>
</body>
</html>
