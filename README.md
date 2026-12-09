<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>CÔNG TY TNHH TM&DV ECB CAR - Sửa Chữa & Bảo Dưỡng Ô Tô Chuyên Nghiệp Đà Nẵng | ecbcar.com</title>
    <meta name="description" content="CÔNG TY TNHH TM&DV ECB CAR - Trung tâm bảo dưỡng định kỳ, sửa chữa động cơ hộp số, gầm lái phanh, điện lạnh ô tô và cứu hộ 24/7 tại Khu đô thị FPT, Ngũ Hành Sơn, Đà Nẵng. Hotline: 0935.006.748.">
    <meta name="keywords" content="ECB CAR, ecbcar.com, gara ô tô Đà Nẵng, bảo dưỡng ô tô FPT Đà Nẵng, sửa chữa ô tô Ngũ Hành Sơn, cứu hộ ô tô 24/7 Đà Nẵng">

    <!-- Ảnh thumbnail là ảnh logo trang web khi gửi link chia sẻ (Open Graph & Twitter Card) -->
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="CÔNG TY TNHH TM&DV ECB CAR">
    <meta property="og:title" content="CÔNG TY TNHH TM&DV ECB CAR - Gara Sửa Chữa & Bảo Dưỡng Ô Tô Đà Nẵng">
    <meta property="og:description" content="Lô B2A1.08 khu đô thị FPT, Phường Ngũ Hành Sơn, TP Đà Nẵng. Bảo dưỡng định kỳ, Động cơ - Hộp số, Gầm - Lái - Phanh, Điện - Điện lạnh & Cứu hộ 24/7. Hotline: 0935.006.748.">
    <meta property="og:url" content="https://ecbcar.com">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1NwA8mnkpj00LBgA8aWpHx_glZZwST5zY=w1000">
    <meta property="og:image:width" content="1000">
    <meta property="og:image:height" content="1000">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="CÔNG TY TNHH TM&DV ECB CAR - ecbcar.com">
    <meta name="twitter:description" content="Dịch vụ sửa chữa, bảo dưỡng và cứu hộ ô tô 24/7 chuyên nghiệp tại Đà Nẵng.">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1NwA8mnkpj00LBgA8aWpHx_glZZwST5zY=w1000">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1NwA8mnkpj00LBgA8aWpHx_glZZwST5zY=w256">

    <!-- Font Inter & Tailwind CSS -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Cấu hình bảng màu chuẩn theo tông logo & phong cách Flatsome -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            navy: '#0B1F3A',
                            dark: '#071529',
                            blue: '#163B6D',
                            red: '#C81E24',
                            redHover: '#A3161B',
                            light: '#F4F6F9',
                            border: '#E2E8F0'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Chống tràn viền ngang và lệch trang trên mọi thiết bị */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', sans-serif;
            scroll-behavior: smooth;
            background-color: #FFFFFF;
            color: #1E293B;
        }

        /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình */
        .ecb-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 12px;
            padding-right: 12px;
        }
        @media (min-width: 1024px) {
            .ecb-container {
                width: 98%;
                max-width: 98%;
                padding-left: 16px;
                padding-right: 16px;
            }
        }

        /* Kích thước 2 banner tự trượt: 300x250 trên điện thoại, 1920x1000 trên máy tính */
        .ecb-banner-frame {
            position: relative;
            width: 100%;
            aspect-ratio: 300 / 250;
            overflow: hidden;
            background-color: #0B1F3A;
        }
        @media (min-width: 768px) {
            .ecb-banner-frame {
                aspect-ratio: 1920 / 1000;
            }
        }

        .ecb-slide {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.65s ease-in-out, visibility 0.65s ease-in-out;
        }
        .ecb-slide.active {
            opacity: 1;
            visibility: visible;
            z-index: 2;
        }

        /* Tiêu đề mục kiểu Flatsome UX Builder */
        .ux-section-title {
            position: relative;
            display: inline-block;
            padding-bottom: 10px;
        }
        .ux-section-title::after {
            content: "";
            position: absolute;
            left: 50%;
            transform: translateX(-50%);
            bottom: 0;
            width: 56px;
            height: 3px;
            background-color: #C81E24;
            border-radius: 999px;
        }
        .ux-section-title-left::after {
            left: 0;
            transform: none;
        }

        /* Menu dropdown Flatsome trên máy tính */
        .nav-dropdown-parent:hover .nav-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }
        .nav-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
        }

        /* Hiệu ứng nhịp tim nhẹ cho nút hotline nổi */
        @keyframes ecbPulse {
            0% { box-shadow: 0 0 0 0 rgba(200, 30, 36, 0.55); }
            70% { box-shadow: 0 0 0 12px rgba(200, 30, 36, 0); }
            100% { box-shadow: 0 0 0 0 rgba(200, 30, 36, 0); }
        }
        .pulse-hotline {
            animation: ecbPulse 2s infinite;
        }

        /* Thanh trượt logo tự động mượt mà */
        .logo-slider-viewport {
            overflow: hidden;
            width: 100%;
        }
        .logo-slider-track {
            display: flex;
            transition: transform 0.6s cubic-bezier(0.25, 0.8, 0.25, 1);
            will-change: transform;
        }
    </style>
</head>
<body class="bg-white text-slate-800 antialiased">

    <!-- ========================================================= -->
    <!-- HEADER (FLATSOME STYLE: HÀNG TRÊN LOGO + TÌM KIẾM, KHÔNG NÚT GỌI NGAY) -->
    <!-- ========================================================= -->
    <header id="top-header" class="sticky top-0 z-40 w-full bg-white border-b border-slate-200 shadow-sm">
        <!-- Hàng trên: Logo nhỏ gọn + Thanh tìm kiếm -->
        <div class="ecb-container py-2 sm:py-2.5">
            <div class="flex items-center justify-between gap-2 sm:gap-4">
                <!-- Nút mở menu trên điện thoại -->
                <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục" class="lg:hidden inline-flex items-center justify-center p-2 rounded-lg text-brand-navy hover:bg-slate-100 focus:outline-none shrink-0">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
                    </svg>
                </button>

                <!-- Logo gọn nhỏ + Tên công ty -->
                <a href="#trang-chu" class="flex items-center gap-2 sm:gap-2.5 shrink-0 min-w-0">
                    <img
                        src="https://lh3.googleusercontent.com/d/1NwA8mnkpj00LBgA8aWpHx_glZZwST5zY=w400"
                        data-gdrive-id="1NwA8mnkpj00LBgA8aWpHx_glZZwST5zY"
                        alt="Logo CÔNG TY TNHH TM&DV ECB CAR"
                        class="h-9 sm:h-11 w-auto max-w-[110px] sm:max-w-[140px] object-contain rounded-md bg-white p-0.5"
                        onerror="handleDriveImgError(this, 'ECB CAR')"
                    >
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-sm md:text-base font-extrabold text-brand-navy tracking-tight whitespace-nowrap">ECB CAR</span>
                        <span class="text-[11px] font-medium text-slate-500 whitespace-nowrap">CÔNG TY TNHH TM&amp;DV ECB CAR</span>
                    </div>
                </a>

                <!-- Ô tìm kiếm ở hàng trên -->
                <div class="relative flex-1 max-w-md ml-auto">
                    <form id="siteSearchForm" class="flex items-center w-full bg-slate-100 border border-slate-200 rounded-full overflow-hidden focus-within:border-brand-navy focus-within:bg-white transition-colors">
                        <input
                            id="siteSearchInput"
                            type="text"
                            placeholder="Tìm dịch vụ, bảo dưỡng, cứu hộ..."
                            autocomplete="off"
                            class="w-full bg-transparent px-3 sm:px-4 py-1.5 sm:py-2 text-xs sm:text-sm text-slate-800 placeholder-slate-400 focus:outline-none"
                        >
                        <button type="submit" aria-label="Tìm kiếm" class="px-3 sm:px-4 py-1.5 sm:py-2 bg-brand-navy hover:bg-brand-red text-white transition-colors shrink-0 flex items-center justify-center">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z"/>
                            </svg>
                        </button>
                    </form>
                    <!-- Kết quả tìm kiếm nhanh -->
                    <div id="searchResultsDropdown" class="hidden absolute right-0 left-0 top-full mt-1.5 bg-white border border-slate-200 rounded-xl shadow-xl z-50 max-h-72 overflow-y-auto"></div>
                </div>
            </div>
        </div>

        <!-- Hàng danh mục trên máy tính: viết liền trên 1 hàng, chữ nhỏ gọn, không xuống dòng -->
        <nav class="hidden lg:block w-full bg-brand-navy text-white border-t border-brand-blue/40">
            <div class="ecb-container">
                <ul class="flex items-center justify-center flex-nowrap gap-1 xl:gap-2 py-0">
                    <li class="shrink-0">
                        <a href="#trang-chu" class="block px-3.5 xl:px-5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-red transition-colors">
                            Trang chủ
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#gioi-thieu" class="block px-3.5 xl:px-5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-red transition-colors">
                            Giới thiệu
                        </a>
                    </li>
                    <li class="relative nav-dropdown-parent shrink-0">
                        <a href="#dich-vu-sua-chua" class="flex items-center gap-1 px-3.5 xl:px-5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-red transition-colors">
                            <span>Dịch vụ sửa chữa</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                            </svg>
                        </a>
                        <!-- Menu xổ xuống 5 danh mục con -->
                        <ul class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white text-slate-800 rounded-b-xl shadow-xl border border-slate-200 py-1.5 z-50">
                            <li>
                                <a href="#dv-bao-duong" class="block px-4 py-2.5 text-xs font-semibold hover:bg-brand-light hover:text-brand-red border-b border-slate-100 transition-colors">
                                    Bảo dưỡng định kỳ
                                </a>
                            </li>
                            <li>
                                <a href="#dv-dong-co" class="block px-4 py-2.5 text-xs font-semibold hover:bg-brand-light hover:text-brand-red border-b border-slate-100 transition-colors">
                                    Sửa chữa Động cơ – Hộp số
                                </a>
                            </li>
                            <li>
                                <a href="#dv-gam-lai-phanh" class="block px-4 py-2.5 text-xs font-semibold hover:bg-brand-light hover:text-brand-red border-b border-slate-100 transition-colors">
                                    Sửa chữa Hệ thống Gầm – Lái – Phanh
                                </a>
                            </li>
                            <li>
                                <a href="#dv-dien-lanh" class="block px-4 py-2.5 text-xs font-semibold hover:bg-brand-light hover:text-brand-red border-b border-slate-100 transition-colors">
                                    Điện – Điện lạnh ô tô
                                </a>
                            </li>
                            <li>
                                <a href="#dv-cuu-ho" class="block px-4 py-2.5 text-xs font-semibold hover:bg-brand-light hover:text-brand-red transition-colors">
                                    Cứu hộ ô tô 24/7
                                </a>
                            </li>
                        </ul>
                    </li>
                    <li class="shrink-0">
                        <a href="#bang-gia" class="block px-3.5 xl:px-5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-red transition-colors">
                            Bảng giá
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#tin-tuc" class="block px-3.5 xl:px-5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-red transition-colors">
                            Tin tức
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#lien-he" class="block px-3.5 xl:px-5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-red transition-colors">
                            Liên hệ
                        </a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục nhanh gọn trên điện thoại (hiển thị đẹp, không tràn viền) -->
        <nav class="lg:hidden w-full bg-brand-navy text-white border-t border-brand-blue/30">
            <div class="grid grid-cols-6 text-center">
                <a href="#trang-chu" class="py-2 px-0.5 text-[10px] font-semibold leading-tight hover:bg-brand-red transition-colors">Trang chủ</a>
                <a href="#gioi-thieu" class="py-2 px-0.5 text-[10px] font-semibold leading-tight hover:bg-brand-red transition-colors">Giới thiệu</a>
                <a href="#dich-vu-sua-chua" class="py-2 px-0.5 text-[10px] font-semibold leading-tight hover:bg-brand-red transition-colors">Dịch vụ</a>
                <a href="#bang-gia" class="py-2 px-0.5 text-[10px] font-semibold leading-tight hover:bg-brand-red transition-colors">Bảng giá</a>
                <a href="#tin-tuc" class="py-2 px-0.5 text-[10px] font-semibold leading-tight hover:bg-brand-red transition-colors">Tin tức</a>
                <a href="#lien-he" class="py-2 px-0.5 text-[10px] font-semibold leading-tight hover:bg-brand-red transition-colors">Liên hệ</a>
            </div>
        </nav>
    </header>

    <!-- ========================================================= -->
    <!-- DRAWER MENU CHO ĐIỆN THOẠI (FLATSOME OFF-CANVAS)          -->
    <!-- ========================================================= -->
    <div id="mobileDrawerOverlay" class="fixed inset-0 bg-slate-900/60 z-50 hidden transition-opacity"></div>
    <aside id="mobileDrawer" class="fixed top-0 left-0 bottom-0 w-72 max-w-[85vw] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 bg-brand-navy text-white">
            <div class="flex items-center gap-2">
                <img
                    src="https://lh3.googleusercontent.com/d/1NwA8mnkpj00LBgA8aWpHx_glZZwST5zY=w256"
                    data-gdrive-id="1NwA8mnkpj00LBgA8aWpHx_glZZwST5zY"
                    alt="Logo ECB CAR"
                    class="h-8 w-auto bg-white rounded p-0.5 object-contain"
                    onerror="handleDriveImgError(this, 'ECB')"
                >
                <span class="text-sm font-bold tracking-wide">ECB CAR</span>
            </div>
            <button id="closeDrawerBtn" type="button" aria-label="Đóng menu" class="p-1.5 rounded-lg hover:bg-white/10">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto py-2">
            <a href="#trang-chu" class="mobile-nav-link block px-5 py-3 text-sm font-semibold text-slate-800 border-b border-slate-100 hover:bg-slate-50 hover:text-brand-red">Trang chủ</a>
            <a href="#gioi-thieu" class="mobile-nav-link block px-5 py-3 text-sm font-semibold text-slate-800 border-b border-slate-100 hover:bg-slate-50 hover:text-brand-red">Giới thiệu</a>

            <!-- Nhóm Dịch vụ sửa chữa có mở rộng -->
            <div class="border-b border-slate-100">
                <button id="mobileSubToggle" type="button" class="w-full flex items-center justify-between px-5 py-3 text-sm font-semibold text-slate-800 hover:bg-slate-50 hover:text-brand-red">
                    <span>Dịch vụ sửa chữa</span>
                    <svg id="mobileSubIcon" class="w-4 h-4 transition-transform" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                    </svg>
                </button>
                <div id="mobileSubList" class="bg-slate-50 px-5 pb-2 space-y-1">
                    <a href="#dv-bao-duong" class="mobile-nav-link block py-2 text-xs font-medium text-slate-700 hover:text-brand-red">• Bảo dưỡng định kỳ</a>
                    <a href="#dv-dong-co" class="mobile-nav-link block py-2 text-xs font-medium text-slate-700 hover:text-brand-red">• Sửa chữa Động cơ – Hộp số</a>
                    <a href="#dv-gam-lai-phanh" class="mobile-nav-link block py-2 text-xs font-medium text-slate-700 hover:text-brand-red">• Sửa chữa Hệ thống Gầm – Lái – Phanh</a>
                    <a href="#dv-dien-lanh" class="mobile-nav-link block py-2 text-xs font-medium text-slate-700 hover:text-brand-red">• Điện – Điện lạnh ô tô</a>
                    <a href="#dv-cuu-ho" class="mobile-nav-link block py-2 text-xs font-medium text-slate-700 hover:text-brand-red">• Cứu hộ ô tô 24/7</a>
                </div>
            </div>

            <a href="#bang-gia" class="mobile-nav-link block px-5 py-3 text-sm font-semibold text-slate-800 border-b border-slate-100 hover:bg-slate-50 hover:text-brand-red">Bảng giá</a>
            <a href="#tin-tuc" class="mobile-nav-link block px-5 py-3 text-sm font-semibold text-slate-800 border-b border-slate-100 hover:bg-slate-50 hover:text-brand-red">Tin tức</a>
            <a href="#lien-he" class="mobile-nav-link block px-5 py-3 text-sm font-semibold text-slate-800 border-b border-slate-100 hover:bg-slate-50 hover:text-brand-red">Liên hệ</a>
        </div>
        <div class="p-4 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 space-y-1.5">
            <p class="font-bold text-brand-navy">CÔNG TY TNHH TM&amp;DV ECB CAR</p>
            <p>Lô B2A1.08 KĐT FPT, Ngũ Hành Sơn, Đà Nẵng</p>
            <p>Website: <span class="font-semibold text-brand-navy">ecbcar.com</span></p>
            <p>Hotline: <a href="tel:0935006748" class="font-bold text-brand-red">0935.006.748</a></p>
        </div>
    </aside>

    <!-- ========================================================= -->
    <!-- MAIN CONTENT                                              -->
    <!-- ========================================================= -->
    <main id="trang-chu" class="w-full">

        <!-- ===================================================== -->
        <!-- SECTION 1: 2 ẢNH BANNER TỰ TRƯỢT (PC 1920x1000 | MB 300x250) -->
        <!-- Chữ nằm gọn bên trong, cách xa viền banner, không thiếu chữ -->
        <!-- ===================================================== -->
        <section class="w-full bg-slate-100 py-2 sm:py-3">
            <div class="ecb-container">
                <div id="heroBannerSlider" class="ecb-banner-frame rounded-xl shadow-md">
                    <!-- BANNER 1 -->
                    <div class="ecb-slide active" data-slide="0">
                        <img
                            src="https://lh3.googleusercontent.com/d/1jExzF72wBtUtRnMLuPbChR_xIO2amiqy=w1920"
                            data-gdrive-id="1jExzF72wBtUtRnMLuPbChR_xIO2amiqy"
                            alt="Gara sửa chữa ô tô ECB CAR Đà Nẵng"
                            class="w-full h-full object-cover object-center"
                            onerror="handleDriveImgError(this, 'ECB CAR GARA')"
                        >
                        <!-- Lớp phủ tăng độ tương phản để chữ luôn sắc nét -->
                        <div class="absolute inset-0 bg-gradient-to-r from-[#071529]/90 via-[#0B1F3A]/75 to-[#0B1F3A]/45"></div>
                        <!-- Vùng nội dung an toàn cách xa 4 viền ảnh banner -->
                        <div class="absolute inset-0 flex items-center">
                            <div class="w-full px-7 py-6 sm:px-14 sm:py-10 md:px-20 md:py-14 lg:px-28">
                                <div class="max-w-[92%] sm:max-w-xl md:max-w-2xl space-y-2 sm:space-y-4">
                                    <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-slate-200">
                                        CÔNG TY TNHH TM&amp;DV ECB CAR • ĐÀ NẴNG
                                    </p>
                                    <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug sm:leading-tight">
                                        BẢO DƯỠNG &amp; SỬA CHỮA Ô TÔ CHUẨN KỸ THUẬT
                                    </h1>
                                    <p class="text-[11px] sm:text-sm md:text-base text-slate-200 leading-relaxed max-w-xl">
                                        Động cơ – Hộp số, Gầm – Lái – Phanh, Điện – Điện lạnh chuyên sâu tại KĐT FPT Ngũ Hành Sơn.
                                    </p>
                                    <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                        <a href="#form-bao-gia" class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg bg-brand-red hover:bg-brand-redHover text-white text-[11px] sm:text-sm font-bold shadow transition-colors">
                                            Đặt lịch bảo dưỡng
                                        </a>
                                        <a href="#dich-vu-sua-chua" class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/50 text-white text-[11px] sm:text-sm font-semibold backdrop-blur-sm transition-colors">
                                            Xem dịch vụ
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- BANNER 2 -->
                    <div class="ecb-slide" data-slide="1">
                        <img
                            src="https://lh3.googleusercontent.com/d/1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu=w1920"
                            data-gdrive-id="1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu"
                            alt="Cứu hộ ô tô 24/7 và chẩn đoán chuyên sâu ECB CAR"
                            class="w-full h-full object-cover object-center"
                            onerror="handleDriveImgError(this, 'ECB CAR CUU HO 24/7')"
                        >
                        <div class="absolute inset-0 bg-gradient-to-r from-[#071529]/90 via-[#0B1F3A]/75 to-[#0B1F3A]/45"></div>
                        <div class="absolute inset-0 flex items-center">
                            <div class="w-full px-7 py-6 sm:px-14 sm:py-10 md:px-20 md:py-14 lg:px-28">
                                <div class="max-w-[92%] sm:max-w-xl md:max-w-2xl space-y-2 sm:space-y-4">
                                    <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-slate-200">
                                        HỖ TRỢ KHẨN CẤP 24/7 • HOTLINE 0935.006.748
                                    </p>
                                    <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug sm:leading-tight">
                                        CỨU HỘ Ô TÔ 24/7 &amp; CHẨN ĐOÁN LỖI CHUYÊN HÃNG
                                    </h2>
                                    <p class="text-[11px] sm:text-sm md:text-base text-slate-200 leading-relaxed max-w-xl">
                                        Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố nhanh chóng, minh bạch báo giá trước khi làm.
                                    </p>
                                    <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                        <a href="#form-bao-gia" class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg bg-brand-red hover:bg-brand-redHover text-white text-[11px] sm:text-sm font-bold shadow transition-colors">
                                            Yêu cầu báo giá
                                        </a>
                                        <a href="#bang-gia" class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/50 text-white text-[11px] sm:text-sm font-semibold backdrop-blur-sm transition-colors">
                                            Xem bảng giá
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Nút chuyển slide trái/phải gọn gàng -->
                    <button id="bannerPrev" type="button" aria-label="Banner trước" class="hidden sm:flex absolute left-3 md:left-4 top-1/2 -translate-y-1/2 z-10 w-9 h-9 md:w-11 md:h-11 rounded-full bg-black/35 hover:bg-brand-red text-white items-center justify-center transition-colors">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/>
                        </svg>
                    </button>
                    <button id="bannerNext" type="button" aria-label="Banner tiếp theo" class="hidden sm:flex absolute right-3 md:right-4 top-1/2 -translate-y-1/2 z-10 w-9 h-9 md:w-11 md:h-11 rounded-full bg-black/35 hover:bg-brand-red text-white items-center justify-center transition-colors">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/>
                        </svg>
                    </button>

                    <!-- Chấm chỉ báo 2 banner -->
                    <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-10 flex items-center gap-2">
                        <button type="button" data-dot="0" aria-label="Banner 1" class="banner-dot w-6 h-2 rounded-full bg-brand-red transition-all"></button>
                        <button type="button" data-dot="1" aria-label="Banner 2" class="banner-dot w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================== -->
        <!-- SECTION 2: THANH LOGO & HÃNG XE TỰ TRƯỢT MỖI 3 GIÂY    -->
        <!-- ===================================================== -->
        <section class="w-full bg-white border-b border-slate-200 py-4">
            <div class="ecb-container">
                <div class="flex flex-col sm:flex-row sm:items-center gap-3">
                    <div class="shrink-0 text-center sm:text-left">
                        <p class="text-xs font-bold uppercase tracking-wider text-brand-navy">Chuyên sửa chữa các dòng xe</p>
                    </div>
                    <div class="logo-slider-viewport flex-1">
                        <div id="logoAutoTrack" class="logo-slider-track">
                            <!-- Các item thương hiệu & logo ECB CAR tự trượt 3 giây -->
                            <div class="logo-slide-item shrink-0 w-1/3 sm:w-1/4 lg:w-1/6 px-2">
                                <div class="h-12 rounded-lg border border-slate-200 bg-slate-50 flex items-center justify-center px-2">
                                    <img src="https://lh3.googleusercontent.com/d/1NwA8mnkpj00LBgA8aWpHx_glZZwST5zY=w256" data-gdrive-id="1NwA8mnkpj00LBgA8aWpHx_glZZwST5zY" alt="ECB CAR" class="h-8 w-auto object-contain" onerror="handleDriveImgError(this, 'ECB CAR')">
                                </div>
                            </div>
                            <div class="logo-slide-item shrink-0 w-1/3 sm:w-1/4 lg:w-1/6 px-2">
                                <div class="h-12 rounded-lg border border-slate-200 bg-slate-50 flex items-center justify-center px-2 text-xs sm:text-sm font-extrabold tracking-widest text-brand-navy">TOYOTA</div>
                            </div>
                            <div class="logo-slide-item shrink-0 w-1/3 sm:w-1/4 lg:w-1/6 px-2">
                                <div class="h-12 rounded-lg border border-slate-200 bg-slate-50 flex items-center justify-center px-2 text-xs sm:text-sm font-extrabold tracking-widest text-brand-navy">HYUNDAI</div>
                            </div>
                            <div class="logo-slide-item shrink-0 w-1/3 sm:w-1/4 lg:w-1/6 px-2">
                                <div class="h-12 rounded-lg border border-slate-200 bg-slate-50 flex items-center justify-center px-2 text-xs sm:text-sm font-extrabold tracking-widest text-brand-navy">MAZDA</div>
                            </div>
                            <div class="logo-slide-item shrink-0 w-1/3 sm:w-1/4 lg:w-1/6 px-2">
                                <div class="h-12 rounded-lg border border-slate-200 bg-slate-50 flex items-center justify-center px-2 text-xs sm:text-sm font-extrabold tracking-widest text-brand-navy">FORD</div>
                            </div>
                            <div class="logo-slide-item shrink-0 w-1/3 sm:w-1/4 lg:w-1/6 px-2">
                                <div class="h-12 rounded-lg border border-slate-200 bg-slate-50 flex items-center justify-center px-2 text-xs sm:text-sm font-extrabold tracking-widest text-brand-navy">HONDA</div>
                            </div>
                            <div class="logo-slide-item shrink-0 w-1/3 sm:w-1/4 lg:w-1/6 px-2">
                                <div class="h-12 rounded-lg border border-slate-200 bg-slate-50 flex items-center justify-center px-2 text-xs sm:text-sm font-extrabold tracking-widest text-brand-navy">KIA</div>
                            </div>
                            <div class="logo-slide-item shrink-0 w-1/3 sm:w-1/4 lg:w-1/6 px-2">
                                <div class="h-12 rounded-lg border border-slate-200 bg-slate-50 flex items-center justify-center px-2 text-xs sm:text-sm font-extrabold tracking-widest text-brand-navy">MERCEDES</div>
                            </div>
                            <div class="logo-slide-item shrink-0 w-1/3 sm:w-1/4 lg:w-1/6 px-2">
                                <div class="h-12 rounded-lg border border-slate-200 bg-slate-50 flex items-center justify-center px-2 text-xs sm:text-sm font-extrabold tracking-widest text-brand-navy">VINFAST</div>
                            </div>
                            <div class="logo-slide-item shrink-0 w-1/3 sm:w-1/4 lg:w-1/6 px-2">
                                <div class="h-12 rounded-lg border border-slate-200 bg-slate-50 flex items-center justify-center px-2 text-xs sm:text-sm font-extrabold tracking-widest text-brand-navy">MITSUBISHI</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================== -->
        <!-- SECTION 3: 4 GIÁ TRỊ CAM KẾT (PHONG CÁCH OTOBAOKHOA)  -->
        <!-- ===================================================== -->
        <section class="w-full bg-brand-light py-6 sm:py-8 border-b border-slate-200">
            <div class="ecb-container">
                <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
                    <div class="bg-white rounded-xl p-3.5 sm:p-5 border border-slate-200 flex items-start gap-3">
                        <div class="w-10 h-10 rounded-lg bg-brand-navy text-white flex items-center justify-center shrink-0">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/>
                            </svg>
                        </div>
                        <div class="min-w-0">
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Cứu hộ 24/7</h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5 leading-snug">Có mặt kịp thời tại Đà Nẵng khi xe gặp sự cố.</p>
                        </div>
                    </div>
                    <div class="bg-white rounded-xl p-3.5 sm:p-5 border border-slate-200 flex items-start gap-3">
                        <div class="w-10 h-10 rounded-lg bg-brand-red text-white flex items-center justify-center shrink-0">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>
                            </svg>
                        </div>
                        <div class="min-w-0">
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Phụ tùng chính hãng</h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5 leading-snug">Nguồn gốc rõ ràng, bảo hành minh bạch sau sửa chữa.</p>
                        </div>
                    </div>
                    <div class="bg-white rounded-xl p-3.5 sm:p-5 border border-slate-200 flex items-start gap-3">
                        <div class="w-10 h-10 rounded-lg bg-brand-navy text-white flex items-center justify-center shrink-0">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/>
                                <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
                            </svg>
                        </div>
                        <div class="min-w-0">
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Kỹ thuật viên lành nghề</h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5 leading-snug">Chẩn đoán đúng bệnh bằng máy đọc lỗi chuyên dụng.</p>
                        </div>
                    </div>
                    <div class="bg-white rounded-xl p-3.5 sm:p-5 border border-slate-200 flex items-start gap-3">
                        <div class="w-10 h-10 rounded-lg bg-brand-red text-white flex items-center justify-center shrink-0">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M9 14l6-6m-5.5.5h.01m4.99 5h.01M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16l3.5-2 3.5 2 3.5-2 3.5 2z"/>
                            </svg>
                        </div>
                        <div class="min-w-0">
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Báo giá minh bạch</h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5 leading-snug">Báo giá chi tiết từng hạng mục trước khi tiến hành.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================== -->
        <!-- SECTION 4: DỊCH VỤ SỬA CHỮA (5 DANH MỤC CHÍNH)         -->
        <!-- Chia 2 cột trên điện thoại, 5 cột gọn đẹp trên PC      -->
        <!-- Không dùng nhãn dán, tên sản phẩm hiển thị đủ chữ      -->
        <!-- ===================================================== -->
        <section id="dich-vu-sua-chua" class="w-full py-10 sm:py-14 bg-white">
            <div class="ecb-container">
                <div class="text-center mb-7 sm:mb-10">
                    <h2 class="ux-section-title text-lg sm:text-2xl md:text-3xl font-extrabold text-brand-navy uppercase">
                        Dịch vụ sửa chữa ô tô
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mt-3 max-w-2xl mx-auto">
                        Giải pháp bảo dưỡng, sửa chữa kỹ thuật toàn diện và cứu hộ 24/7 tại Gara ECB CAR Đà Nẵng.
                    </p>
                </div>

                <!-- Lưới dịch vụ: 2 cột trên điện thoại, 3 cột tablet, 5 cột máy tính -->
                <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-3 sm:gap-5">
                    <!-- Dịch vụ 1: Bảo dưỡng định kỳ -->
                    <article id="dv-bao-duong" class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-brand-navy/40 transition-all flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1a3CRD0OD18IqYnifu1aszKoBytwDypd0=w800"
                                data-gdrive-id="1a3CRD0OD18IqYnifu1aszKoBytwDypd0"
                                alt="Bảo dưỡng định kỳ ô tô tại ECB CAR"
                                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                                onerror="handleDriveImgError(this, 'Bao duong dinh ky')"
                            >
                        </div>
                        <div class="p-3 sm:p-4 flex flex-col flex-1">
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy leading-snug break-words group-hover:text-brand-red transition-colors">
                                Bảo dưỡng định kỳ
                            </h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 leading-relaxed flex-1">
                                Thay nhớt, lọc nhớt, lọc gió, bảo dưỡng theo cấp (5.000km, 10.000km, 40.000km...).
                            </p>
                            <button type="button" onclick="openServiceDetail('bao-duong')" class="mt-3 w-full py-2 px-2 rounded-lg bg-brand-light hover:bg-brand-navy text-brand-navy hover:text-white text-[11px] sm:text-xs font-semibold transition-colors">
                                Xem chi tiết
                            </button>
                        </div>
                    </article>

                    <!-- Dịch vụ 2: Sửa chữa Động cơ – Hộp số -->
                    <article id="dv-dong-co" class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-brand-navy/40 transition-all flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX=w800"
                                data-gdrive-id="1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX"
                                alt="Sửa chữa Động cơ – Hộp số tại ECB CAR"
                                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                                onerror="handleDriveImgError(this, 'Dong co Hop so')"
                            >
                        </div>
                        <div class="p-3 sm:p-4 flex flex-col flex-1">
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy leading-snug break-words group-hover:text-brand-red transition-colors">
                                Sửa chữa Động cơ – Hộp số
                            </h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 leading-relaxed flex-1">
                                Đại tu máy, sửa chữa hộp số tự động/số sàn, xử lý chảy nhớt, máy yếu, hao xăng.
                            </p>
                            <button type="button" onclick="openServiceDetail('dong-co')" class="mt-3 w-full py-2 px-2 rounded-lg bg-brand-light hover:bg-brand-navy text-brand-navy hover:text-white text-[11px] sm:text-xs font-semibold transition-colors">
                                Xem chi tiết
                            </button>
                        </div>
                    </article>

                    <!-- Dịch vụ 3: Sửa chữa Hệ thống Gầm – Lái – Phanh -->
                    <article id="dv-gam-lai-phanh" class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-brand-navy/40 transition-all flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0=w800"
                                data-gdrive-id="1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0"
                                alt="Sửa chữa Hệ thống Gầm – Lái – Phanh tại ECB CAR"
                                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                                onerror="handleDriveImgError(this, 'Gam Lai Phanh')"
                            >
                        </div>
                        <div class="p-3 sm:p-4 flex flex-col flex-1">
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy leading-snug break-words group-hover:text-brand-red transition-colors">
                                Sửa chữa Hệ thống Gầm – Lái – Phanh
                            </h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 leading-relaxed flex-1">
                                Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng hệ thống phanh (thắng), thay rô-tuyn.
                            </p>
                            <button type="button" onclick="openServiceDetail('gam-lai-phanh')" class="mt-3 w-full py-2 px-2 rounded-lg bg-brand-light hover:bg-brand-navy text-brand-navy hover:text-white text-[11px] sm:text-xs font-semibold transition-colors">
                                Xem chi tiết
                            </button>
                        </div>
                    </article>

                    <!-- Dịch vụ 4: Điện – Điện lạnh ô tô -->
                    <article id="dv-dien-lanh" class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-brand-navy/40 transition-all flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ=w800"
                                data-gdrive-id="1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ"
                                alt="Điện – Điện lạnh ô tô tại ECB CAR"
                                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                                onerror="handleDriveImgError(this, 'Dien - Dien lanh')"
                            >
                        </div>
                        <div class="p-3 sm:p-4 flex flex-col flex-1">
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy leading-snug break-words group-hover:text-brand-red transition-colors">
                                Điện – Điện lạnh ô tô
                            </h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 leading-relaxed flex-1">
                                Sửa điều hòa (bơm gas, vệ sinh dàn lạnh), chẩn đoán bằng máy đọc lỗi chuyên dụng, sửa khởi động/máy phát.
                            </p>
                            <button type="button" onclick="openServiceDetail('dien-lanh')" class="mt-3 w-full py-2 px-2 rounded-lg bg-brand-light hover:bg-brand-navy text-brand-navy hover:text-white text-[11px] sm:text-xs font-semibold transition-colors">
                                Xem chi tiết
                            </button>
                        </div>
                    </article>

                    <!-- Dịch vụ 5: Cứu hộ ô tô 24/7 -->
                    <article id="dv-cuu-ho" class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-brand-navy/40 transition-all flex flex-col col-span-2 md:col-span-1">
                        <div class="aspect-[16/9] md:aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514=w800"
                                data-gdrive-id="1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514"
                                alt="Cứu hộ ô tô 24/7 tại ECB CAR Đà Nẵng"
                                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                                onerror="handleDriveImgError(this, 'Cuu ho 24/7')"
                            >
                        </div>
                        <div class="p-3 sm:p-4 flex flex-col flex-1">
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy leading-snug break-words group-hover:text-brand-red transition-colors">
                                Cứu hộ ô tô 24/7
                            </h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 leading-relaxed flex-1">
                                Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố nhanh chóng tại Đà Nẵng.
                            </p>
                            <button type="button" onclick="openServiceDetail('cuu-ho')" class="mt-3 w-full py-2 px-2 rounded-lg bg-brand-light hover:bg-brand-navy text-brand-navy hover:text-white text-[11px] sm:text-xs font-semibold transition-colors">
                                Xem chi tiết
                            </button>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- ===================================================== -->
        <!-- SECTION 5: HẠNG MỤC & GÓI DỊCH VỤ TIÊU BIỂU           -->
        <!-- Sản phẩm chia 2 cột trên điện thoại, 4 cột trên PC    -->
        <!-- Tên sản phẩm đầy đủ, không cắt chữ, không tràn viền   -->
        <!-- ===================================================== -->
        <section id="goi-san-pham" class="w-full py-10 sm:py-14 bg-brand-light border-y border-slate-200">
            <div class="ecb-container">
                <div class="text-center mb-7 sm:mb-10">
                    <h2 class="ux-section-title text-lg sm:text-2xl md:text-3xl font-extrabold text-brand-navy uppercase">
                        Gói bảo dưỡng &amp; hạng mục tiêu biểu
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mt-3 max-w-2xl mx-auto">
                        Đầy đủ các hạng mục bảo dưỡng theo cấp và sửa chữa chuyên sâu theo quy trình chuẩn xưởng ECB CAR.
                    </p>
                </div>

                <!-- 2 cột trên mobile, 4 cột trên desktop -->
                <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5">
                    <!-- Hạng mục 1 -->
                    <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-shadow flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img src="https://lh3.googleusercontent.com/d/1a3CRD0OD18IqYnifu1aszKoBytwDypd0=w700" data-gdrive-id="1a3CRD0OD18IqYnifu1aszKoBytwDypd0" alt="Bảo dưỡng cấp nhỏ 5.000km" class="w-full h-full object-cover" onerror="handleDriveImgError(this, 'Bao duong 5.000km')">
                        </div>
                        <div class="p-3 sm:p-4 flex flex-col flex-1">
                            <p class="text-[10px] sm:text-[11px] font-semibold text-slate-500 uppercase">Bảo dưỡng định kỳ</p>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy mt-1 leading-snug break-words">
                                Gói bảo dưỡng cấp nhỏ 5.000km (Thay nhớt, kiểm tra tổng quát)
                            </h3>
                            <p class="text-xs sm:text-sm font-extrabold text-brand-red mt-2">Từ 550.000đ</p>
                            <button type="button" onclick="selectQuoteService('Bảo dưỡng định kỳ - Gói 5.000km')" class="mt-auto pt-2.5 w-full">
                                <span class="block w-full py-2 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-[11px] sm:text-xs font-semibold text-center transition-colors">Nhận báo giá</span>
                            </button>
                        </div>
                    </div>

                    <!-- Hạng mục 2 -->
                    <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-shadow flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img src="https://lh3.googleusercontent.com/d/19FKSSFk_7mhto7FhTzZSajWCLP2X7oby=w700" data-gdrive-id="19FKSSFk_7mhto7FhTzZSajWCLP2X7oby" alt="Bảo dưỡng cấp trung 10.000km - 40.000km" class="w-full h-full object-cover" onerror="handleDriveImgError(this, 'Bao duong 40.000km')">
                        </div>
                        <div class="p-3 sm:p-4 flex flex-col flex-1">
                            <p class="text-[10px] sm:text-[11px] font-semibold text-slate-500 uppercase">Bảo dưỡng định kỳ</p>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy mt-1 leading-snug break-words">
                                Gói bảo dưỡng cấp 10.000km – 40.000km (Nhớt, lọc nhớt, lọc gió)
                            </h3>
                            <p class="text-xs sm:text-sm font-extrabold text-brand-red mt-2">Từ 1.250.000đ</p>
                            <button type="button" onclick="selectQuoteService('Bảo dưỡng định kỳ - Gói 10.000km - 40.000km')" class="mt-auto pt-2.5 w-full">
                                <span class="block w-full py-2 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-[11px] sm:text-xs font-semibold text-center transition-colors">Nhận báo giá</span>
                            </button>
                        </div>
                    </div>

                    <!-- Hạng mục 3 -->
                    <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-shadow flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img src="https://lh3.googleusercontent.com/d/1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX=w700" data-gdrive-id="1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX" alt="Đại tu động cơ & xử lý chảy nhớt" class="w-full h-full object-cover" onerror="handleDriveImgError(this, 'Dai tu dong co')">
                        </div>
                        <div class="p-3 sm:p-4 flex flex-col flex-1">
                            <p class="text-[10px] sm:text-[11px] font-semibold text-slate-500 uppercase">Động cơ – Hộp số</p>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy mt-1 leading-snug break-words">
                                Đại tu động cơ, xử lý chảy nhớt, máy yếu, hao xăng
                            </h3>
                            <p class="text-xs sm:text-sm font-extrabold text-brand-red mt-2">Kiểm tra &amp; báo giá</p>
                            <button type="button" onclick="selectQuoteService('Sửa chữa Động cơ – Hộp số')" class="mt-auto pt-2.5 w-full">
                                <span class="block w-full py-2 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-[11px] sm:text-xs font-semibold text-center transition-colors">Nhận báo giá</span>
                            </button>
                        </div>
                    </div>

                    <!-- Hạng mục 4 -->
                    <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-shadow flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img src="https://lh3.googleusercontent.com/d/1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB=w700" data-gdrive-id="1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB" alt="Sửa chữa hộp số tự động và số sàn" class="w-full h-full object-cover" onerror="handleDriveImgError(this, 'Sua chua hop so')">
                        </div>
                        <div class="p-3 sm:p-4 flex flex-col flex-1">
                            <p class="text-[10px] sm:text-[11px] font-semibold text-slate-500 uppercase">Động cơ – Hộp số</p>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy mt-1 leading-snug break-words">
                                Sửa chữa hộp số tự động, số sàn &amp; thay dầu hộp số tuần hoàn
                            </h3>
                            <p class="text-xs sm:text-sm font-extrabold text-brand-red mt-2">Kiểm tra &amp; báo giá</p>
                            <button type="button" onclick="selectQuoteService('Sửa chữa hộp số tự động / số sàn')" class="mt-auto pt-2.5 w-full">
                                <span class="block w-full py-2 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-[11px] sm:text-xs font-semibold text-center transition-colors">Nhận báo giá</span>
                            </button>
                        </div>
                    </div>

                    <!-- Hạng mục 5 -->
                    <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-shadow flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img src="https://lh3.googleusercontent.com/d/1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0=w700" data-gdrive-id="1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0" alt="Cân chỉnh thước lái & thay rô-tuyn" class="w-full h-full object-cover" onerror="handleDriveImgError(this, 'Can chinh thuoc lai')">
                        </div>
                        <div class="p-3 sm:p-4 flex flex-col flex-1">
                            <p class="text-[10px] sm:text-[11px] font-semibold text-slate-500 uppercase">Gầm – Lái – Phanh</p>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy mt-1 leading-snug break-words">
                                Cân chỉnh thước lái, thay phuộc giảm xóc &amp; rô-tuyn gầm
                            </h3>
                            <p class="text-xs sm:text-sm font-extrabold text-brand-red mt-2">Từ 450.000đ</p>
                            <button type="button" onclick="selectQuoteService('Sửa chữa Hệ thống Gầm – Lái – Phanh')" class="mt-auto pt-2.5 w-full">
                                <span class="block w-full py-2 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-[11px] sm:text-xs font-semibold text-center transition-colors">Nhận báo giá</span>
                            </button>
                        </div>
                    </div>

                    <!-- Hạng mục 6 -->
                    <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-shadow flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img src="https://lh3.googleusercontent.com/d/1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r=w700" data-gdrive-id="1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r" alt="Bảo dưỡng hệ thống phanh thắng ô tô" class="w-full h-full object-cover" onerror="handleDriveImgError(this, 'Bao duong phanh')">
                        </div>
                        <div class="p-3 sm:p-4 flex flex-col flex-1">
                            <p class="text-[10px] sm:text-[11px] font-semibold text-slate-500 uppercase">Gầm – Lái – Phanh</p>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy mt-1 leading-snug break-words">
                                Bảo dưỡng hệ thống phanh (thắng), láng đĩa &amp; thay má phanh
                            </h3>
                            <p class="text-xs sm:text-sm font-extrabold text-brand-red mt-2">Từ 350.000đ</p>
                            <button type="button" onclick="selectQuoteService('Bảo dưỡng hệ thống phanh (thắng)')" class="mt-auto pt-2.5 w-full">
                                <span class="block w-full py-2 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-[11px] sm:text-xs font-semibold text-center transition-colors">Nhận báo giá</span>
                            </button>
                        </div>
                    </div>

                    <!-- Hạng mục 7 -->
                    <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-shadow flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img src="https://lh3.googleusercontent.com/d/1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ=w700" data-gdrive-id="1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ" alt="Bơm gas vệ sinh dàn lạnh và đọc lỗi ECU" class="w-full h-full object-cover" onerror="handleDriveImgError(this, 'Dien lanh ECU')">
                        </div>
                        <div class="p-3 sm:p-4 flex flex-col flex-1">
                            <p class="text-[10px] sm:text-[11px] font-semibold text-slate-500 uppercase">Điện – Điện lạnh</p>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy mt-1 leading-snug break-words">
                                Vệ sinh dàn lạnh, bơm gas điều hòa &amp; chẩn đoán lỗi ECU
                            </h3>
                            <p class="text-xs sm:text-sm font-extrabold text-brand-red mt-2">Từ 400.000đ</p>
                            <button type="button" onclick="selectQuoteService('Điện – Điện lạnh ô tô')" class="mt-auto pt-2.5 w-full">
                                <span class="block w-full py-2 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-[11px] sm:text-xs font-semibold text-center transition-colors">Nhận báo giá</span>
                            </button>
                        </div>
                    </div>

                    <!-- Hạng mục 8 -->
                    <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-shadow flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img src="https://lh3.googleusercontent.com/d/1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514=w700" data-gdrive-id="1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514" alt="Cứu hộ kích bình thay lốp kéo xe 24/7" class="w-full h-full object-cover" onerror="handleDriveImgError(this, 'Cuu ho 24/7')">
                        </div>
                        <div class="p-3 sm:p-4 flex flex-col flex-1">
                            <p class="text-[10px] sm:text-[11px] font-semibold text-slate-500 uppercase">Cứu hộ 24/7</p>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy mt-1 leading-snug break-words">
                                Cứu hộ kích bình ắc quy, thay lốp dự phòng &amp; cẩu kéo xe 24/7
                            </h3>
                            <p class="text-xs sm:text-sm font-extrabold text-brand-red mt-2">Hỗ trợ 24/7</p>
                            <button type="button" onclick="selectQuoteService('Cứu hộ ô tô 24/7')" class="mt-auto pt-2.5 w-full">
                                <span class="block w-full py-2 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-[11px] sm:text-xs font-semibold text-center transition-colors">Gọi cứu hộ / Báo giá</span>
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================== -->
        <!-- SECTION 6: GIỚI THIỆU CÔNG TY TNHH TM&DV ECB CAR      -->
        <!-- ===================================================== -->
        <section id="gioi-thieu" class="w-full py-10 sm:py-14 bg-white">
            <div class="ecb-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-center">
                    <!-- Cột ảnh xưởng thực tế -->
                    <div class="lg:col-span-6">
                        <div class="rounded-2xl overflow-hidden border border-slate-200 shadow-md bg-slate-100 aspect-[16/10]">
                            <img
                                src="https://lh3.googleusercontent.com/d/1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY=w1200"
                                data-gdrive-id="1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY"
                                alt="Xưởng dịch vụ CÔNG TY TNHH TM&DV ECB CAR tại Khu đô thị FPT Đà Nẵng"
                                class="w-full h-full object-cover"
                                onerror="handleDriveImgError(this, 'Xuong ECB CAR Da Nang')"
                            >
                        </div>
                    </div>

                    <!-- Cột nội dung giới thiệu -->
                    <div class="lg:col-span-6 space-y-4">
                        <div>
                            <p class="text-xs font-bold uppercase tracking-widest text-brand-red">Về chúng tôi</p>
                            <h2 class="ux-section-title ux-section-title-left text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy uppercase mt-1">
                                CÔNG TY TNHH TM&amp;DV ECB CAR
                            </h2>
                        </div>
                        <p class="text-sm text-slate-600 leading-relaxed">
                            Tọa lạc tại <strong>Lô B2A1.08 khu đô thị FPT, Phường Ngũ Hành Sơn, TP Đà Nẵng</strong>, <strong>ECB CAR</strong> là trung tâm bảo dưỡng, sửa chữa kỹ thuật và cứu hộ ô tô chuyên nghiệp dành cho khách hàng tại Đà Nẵng và khu vực lân cận.
                        </p>
                        <p class="text-sm text-slate-600 leading-relaxed">
                            Xưởng được đầu tư hệ thống cầu nâng hiện đại, máy đọc lỗi chẩn đoán điện tử chuyên sâu cùng đội ngũ kỹ thuật viên giàu kinh nghiệm. Chúng tôi cam kết quy trình tiếp nhận rõ ràng, báo giá công khai trước khi thực hiện và sử dụng phụ tùng, dầu nhớt đạt tiêu chuẩn chất lượng cao.
                        </p>

                        <div class="grid grid-cols-2 gap-3 pt-1">
                            <div class="p-3.5 rounded-xl bg-brand-light border border-slate-200">
                                <p class="text-lg sm:text-xl font-extrabold text-brand-navy">100%</p>
                                <p class="text-xs text-slate-600">Phụ tùng &amp; dầu nhớt chính hãng</p>
                            </div>
                            <div class="p-3.5 rounded-xl bg-brand-light border border-slate-200">
                                <p class="text-lg sm:text-xl font-extrabold text-brand-red">24/7</p>
                                <p class="text-xs text-slate-600">Hỗ trợ cứu hộ lưu động khẩn cấp</p>
                            </div>
                        </div>

                        <div class="pt-2 flex flex-wrap gap-3">
                            <a href="#form-bao-gia" class="inline-flex items-center justify-center px-5 py-2.5 rounded-lg bg-brand-red hover:bg-brand-redHover text-white text-xs sm:text-sm font-bold transition-colors">
                                Đặt lịch kiểm tra xe
                            </a>
                            <a href="#hinh-anh-gara" class="inline-flex items-center justify-center px-5 py-2.5 rounded-lg bg-brand-navy hover:bg-brand-blue text-white text-xs sm:text-sm font-semibold transition-colors">
                                Xem hình ảnh gara
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================== -->
        <!-- SECTION 7: BẢNG GIÁ DỊCH VỤ THAM KHẢO                 -->
        <!-- ===================================================== -->
        <section id="bang-gia" class="w-full py-10 sm:py-14 bg-brand-light border-y border-slate-200">
            <div class="ecb-container">
                <div class="text-center mb-7 sm:mb-10">
                    <h2 class="ux-section-title text-lg sm:text-2xl md:text-3xl font-extrabold text-brand-navy uppercase">
                        Bảng giá dịch vụ tham khảo
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mt-3 max-w-2xl mx-auto">
                        Giá thực tế phụ thuộc vào từng dòng xe (4 chỗ, 7 chỗ, bán tải, xe châu Âu) và loại vật tư khách hàng lựa chọn. ECB CAR luôn báo giá chi tiết trước khi thực hiện.
                    </p>
                </div>

                <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse">
                            <thead>
                                <tr class="bg-brand-navy text-white text-xs sm:text-sm">
                                    <th class="py-3.5 px-4 font-bold">Nhóm dịch vụ</th>
                                    <th class="py-3.5 px-4 font-bold">Hạng mục thực hiện tiêu biểu</th>
                                    <th class="py-3.5 px-4 font-bold whitespace-nowrap">Mức giá tham khảo</th>
                                    <th class="py-3.5 px-4 font-bold text-center whitespace-nowrap">Đăng ký</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-slate-200 text-xs sm:text-sm text-slate-700">
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Bảo dưỡng cấp 5.000km</td>
                                    <td class="py-3.5 px-4">Thay nhớt động cơ, kiểm tra lọc gió, nước làm mát, áp suất lốp, 19 hạng mục an toàn.</td>
                                    <td class="py-3.5 px-4 font-bold text-brand-red whitespace-nowrap">550.000đ – 1.200.000đ</td>
                                    <td class="py-3.5 px-4 text-center">
                                        <button type="button" onclick="selectQuoteService('Bảo dưỡng cấp 5.000km')" class="px-3 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold whitespace-nowrap transition-colors">Đặt lịch</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Bảo dưỡng 10.000 – 40.000km</td>
                                    <td class="py-3.5 px-4">Thay nhớt, lọc nhớt, lọc gió động cơ &amp; điều hòa, vệ sinh phanh, kiểm tra bugi, dầu phanh, dây curoa.</td>
                                    <td class="py-3.5 px-4 font-bold text-brand-red whitespace-nowrap">1.250.000đ – 3.800.000đ</td>
                                    <td class="py-3.5 px-4 text-center">
                                        <button type="button" onclick="selectQuoteService('Bảo dưỡng 10.000km - 40.000km')" class="px-3 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold whitespace-nowrap transition-colors">Đặt lịch</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Động cơ – Hộp số</td>
                                    <td class="py-3.5 px-4">Kiểm tra, xử lý rò rỉ nhớt, máy yếu hao xăng, sửa hộp số tự động/số sàn, đại tu động cơ.</td>
                                    <td class="py-3.5 px-4 font-bold text-brand-red whitespace-nowrap">Báo giá sau kiểm tra</td>
                                    <td class="py-3.5 px-4 text-center">
                                        <button type="button" onclick="selectQuoteService('Sửa chữa Động cơ – Hộp số')" class="px-3 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold whitespace-nowrap transition-colors">Đặt lịch</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Gầm – Lái – Phanh</td>
                                    <td class="py-3.5 px-4">Cân chỉnh thước lái, bảo dưỡng 4 bánh phanh, thay phuộc giảm xóc, cao su càng A, rô-tuyn.</td>
                                    <td class="py-3.5 px-4 font-bold text-brand-red whitespace-nowrap">Từ 350.000đ</td>
                                    <td class="py-3.5 px-4 text-center">
                                        <button type="button" onclick="selectQuoteService('Sửa chữa Hệ thống Gầm – Lái – Phanh')" class="px-3 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold whitespace-nowrap transition-colors">Đặt lịch</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Điện – Điện lạnh ô tô</td>
                                    <td class="py-3.5 px-4">Đọc &amp; xóa lỗi ECU chuyên dụng, vệ sinh dàn lạnh, bơm gas điều hòa, sửa máy đề &amp; máy phát.</td>
                                    <td class="py-3.5 px-4 font-bold text-brand-red whitespace-nowrap">Từ 300.000đ</td>
                                    <td class="py-3.5 px-4 text-center">
                                        <button type="button" onclick="selectQuoteService('Điện – Điện lạnh ô tô')" class="px-3 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold whitespace-nowrap transition-colors">Đặt lịch</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Cứu hộ ô tô 24/7</td>
                                    <td class="py-3.5 px-4">Kích bình ắc quy lưu động, thay lốp dự phòng, cẩu kéo xe về xưởng ECB CAR 24/7.</td>
                                    <td class="py-3.5 px-4 font-bold text-brand-red whitespace-nowrap">Từ 250.000đ / chuyến</td>
                                    <td class="py-3.5 px-4 text-center">
                                        <button type="button" onclick="selectQuoteService('Cứu hộ ô tô 24/7')" class="px-3 py-1.5 rounded-lg bg-brand-red hover:bg-brand-redHover text-white text-xs font-semibold whitespace-nowrap transition-colors">Cần cứu hộ</button>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================== -->
        <!-- SECTION 8: HÌNH ẢNH THỰC TẾ TẠI GARA (9 ẢNH THỰC TẾ)   -->
        <!-- ===================================================== -->
        <section id="hinh-anh-gara" class="w-full py-10 sm:py-14 bg-white">
            <div class="ecb-container">
                <div class="text-center mb-7 sm:mb-10">
                    <h2 class="ux-section-title text-lg sm:text-2xl md:text-3xl font-extrabold text-brand-navy uppercase">
                        Hình ảnh thực tế tại Gara ECB CAR
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mt-3 max-w-2xl mx-auto">
                        Không gian xưởng dịch vụ, khu vực cầu nâng sửa chữa và hoạt động bảo dưỡng thực tế tại Lô B2A1.08 KĐT FPT Đà Nẵng.
                    </p>
                </div>

                <!-- 2 cột mobile, 3 cột tablet/PC (đủ 9 ảnh thực tế) -->
                <div class="grid grid-cols-2 md:grid-cols-3 gap-2.5 sm:gap-4" id="garageGallery">
                    <button type="button" onclick="openLightbox('1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', 'Không gian xưởng dịch vụ ECB CAR')" class="group relative aspect-[4/3] rounded-xl overflow-hidden border border-slate-200 bg-slate-100 focus:outline-none">
                        <img src="https://lh3.googleusercontent.com/d/1jExzF72wBtUtRnMLuPbChR_xIO2amiqy=w800" data-gdrive-id="1jExzF72wBtUtRnMLuPbChR_xIO2amiqy" alt="Ảnh thực tế tại gara ECB CAR 1" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" onerror="handleDriveImgError(this, 'Gara ECB 1')">
                    </button>
                    <button type="button" onclick="openLightbox('1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', 'Khu vực bảo dưỡng và kiểm tra xe tại ECB CAR')" class="group relative aspect-[4/3] rounded-xl overflow-hidden border border-slate-200 bg-slate-100 focus:outline-none">
                        <img src="https://lh3.googleusercontent.com/d/1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu=w800" data-gdrive-id="1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu" alt="Ảnh thực tế tại gara ECB CAR 2" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" onerror="handleDriveImgError(this, 'Gara ECB 2')">
                    </button>
                    <button type="button" onclick="openLightbox('19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', 'Quy trình bảo dưỡng định kỳ chuyên nghiệp')" class="group relative aspect-[4/3] rounded-xl overflow-hidden border border-slate-200 bg-slate-100 focus:outline-none">
                        <img src="https://lh3.googleusercontent.com/d/19FKSSFk_7mhto7FhTzZSajWCLP2X7oby=w800" data-gdrive-id="19FKSSFk_7mhto7FhTzZSajWCLP2X7oby" alt="Ảnh thực tế tại gara ECB CAR 3" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" onerror="handleDriveImgError(this, 'Gara ECB 3')">
                    </button>
                    <button type="button" onclick="openLightbox('1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', 'Kỹ thuật viên kiểm tra động cơ – hộp số')" class="group relative aspect-[4/3] rounded-xl overflow-hidden border border-slate-200 bg-slate-100 focus:outline-none">
                        <img src="https://lh3.googleusercontent.com/d/1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB=w800" data-gdrive-id="1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB" alt="Ảnh thực tế tại gara ECB CAR 4" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" onerror="handleDriveImgError(this, 'Gara ECB 4')">
                    </button>
                    <button type="button" onclick="openLightbox('1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', 'Kiểm tra hệ thống gầm, lái và phanh an toàn')" class="group relative aspect-[4/3] rounded-xl overflow-hidden border border-slate-200 bg-slate-100 focus:outline-none">
                        <img src="https://lh3.googleusercontent.com/d/1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r=w800" data-gdrive-id="1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r" alt="Ảnh thực tế tại gara ECB CAR 5" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" onerror="handleDriveImgError(this, 'Gara ECB 5')">
                    </button>
                    <button type="button" onclick="openLightbox('1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', 'Hệ thống cầu nâng và trang thiết bị hiện đại')" class="group relative aspect-[4/3] rounded-xl overflow-hidden border border-slate-200 bg-slate-100 focus:outline-none">
                        <img src="https://lh3.googleusercontent.com/d/1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY=w800" data-gdrive-id="1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY" alt="Ảnh thực tế tại gara ECB CAR 6" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" onerror="handleDriveImgError(this, 'Gara ECB 6')">
                    </button>
                    <button type="button" onclick="openLightbox('1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', 'Tiếp nhận và chăm sóc xe khách hàng tại FPT Đà Nẵng')" class="group relative aspect-[4/3] rounded-xl overflow-hidden border border-slate-200 bg-slate-100 focus:outline-none">
                        <img src="https://lh3.googleusercontent.com/d/1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr=w800" data-gdrive-id="1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr" alt="Ảnh thực tế tại gara ECB CAR 7" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" onerror="handleDriveImgError(this, 'Gara ECB 7')">
                    </button>
                    <button type="button" onclick="openLightbox('1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', 'Sửa chữa điện – điện lạnh ô tô chuyên sâu')" class="group relative aspect-[4/3] rounded-xl overflow-hidden border border-slate-200 bg-slate-100 focus:outline-none">
                        <img src="https://lh3.googleusercontent.com/d/1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN=w800" data-gdrive-id="1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN" alt="Ảnh thực tế tại gara ECB CAR 8" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" onerror="handleDriveImgError(this, 'Gara ECB 8')">
                    </button>
                    <button type="button" onclick="openLightbox('1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', 'Hoàn thiện kiểm tra kỹ thuật trước khi bàn giao xe')" class="group relative aspect-[4/3] rounded-xl overflow-hidden border border-slate-200 bg-slate-100 focus:outline-none col-span-2 md:col-span-1">
                        <img src="https://lh3.googleusercontent.com/d/1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z=w800" data-gdrive-id="1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z" alt="Ảnh thực tế tại gara ECB CAR 9" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" onerror="handleDriveImgError(this, 'Gara ECB 9')">
                    </button>
                </div>
            </div>
        </section>

        <!-- ===================================================== -->
        <!-- SECTION 9: DANH MỤC CÁC BÀI VIẾT & TIN TỨC TRANG CHỦ   -->
        <!-- ===================================================== -->
        <section id="tin-tuc" class="w-full py-10 sm:py-14 bg-brand-light border-y border-slate-200">
            <div class="ecb-container">
                <div class="text-center mb-6 sm:mb-8">
                    <h2 class="ux-section-title text-lg sm:text-2xl md:text-3xl font-extrabold text-brand-navy uppercase">
                        Tin tức &amp; Cẩm nang chăm sóc xe
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mt-3 max-w-2xl mx-auto">
                        Chia sẻ kiến thức bảo dưỡng định kỳ, nhận biết sớm hư hỏng và kinh nghiệm sử dụng ô tô bền bỉ, tiết kiệm.
                    </p>
                </div>

                <!-- Danh mục bài viết trang chủ (bộ lọc gọn gàng) -->
                <div class="flex flex-wrap items-center justify-center gap-2 mb-7">
                    <button type="button" data-news-cat="all" class="news-cat-btn px-3.5 py-1.5 rounded-full text-xs font-semibold bg-brand-navy text-white transition-colors">
                        Tất cả bài viết
                    </button>
                    <button type="button" data-news-cat="bao-duong" class="news-cat-btn px-3.5 py-1.5 rounded-full text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-navy transition-colors">
                        Bảo dưỡng định kỳ
                    </button>
                    <button type="button" data-news-cat="ky-thuat" class="news-cat-btn px-3.5 py-1.5 rounded-full text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-navy transition-colors">
                        Kỹ thuật máy – gầm
                    </button>
                    <button type="button" data-news-cat="dien-lanh" class="news-cat-btn px-3.5 py-1.5 rounded-full text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-navy transition-colors">
                        Điện – Điều hòa ô tô
                    </button>
                </div>

                <!-- Danh sách 3 bài viết với 3 ảnh tin tức thực tế -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-4 sm:gap-6" id="newsGrid">
                    <!-- Bài viết 1 -->
                    <article data-category="bao-duong" class="news-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-shadow flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1=w800"
                                data-gdrive-id="1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1"
                                alt="Lịch bảo dưỡng ô tô theo các mốc 5.000km, 10.000km và 40.000km"
                                class="w-full h-full object-cover"
                                onerror="handleDriveImgError(this, 'Tin tuc 1')"
                            >
                        </div>
                        <div class="p-4 sm:p-5 flex flex-col flex-1">
                            <p class="text-[11px] font-semibold text-brand-red">Bảo dưỡng định kỳ • ECB CAR</p>
                            <h3 class="text-sm sm:text-base font-bold text-brand-navy mt-1.5 leading-snug">
                                Lịch bảo dưỡng ô tô chuẩn theo từng mốc 5.000km, 10.000km và 40.000km
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed flex-1">
                                Tuân thủ đúng lịch thay nhớt, lọc nhớt, lọc gió và kiểm tra gầm phanh giúp động cơ vận hành êm ái, tiết kiệm nhiên liệu và kéo dài tuổi thọ xe.
                            </p>
                            <button type="button" onclick="openArticleModal(0)" class="mt-4 inline-flex items-center gap-1.5 text-xs sm:text-sm font-bold text-brand-navy hover:text-brand-red transition-colors">
                                <span>Đọc bài viết</span>
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
                            </button>
                        </div>
                    </article>

                    <!-- Bài viết 2 -->
                    <article data-category="ky-thuat" class="news-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-shadow flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1=w800"
                                data-gdrive-id="1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1"
                                alt="Dấu hiệu nhận biết hệ thống gầm, thước lái và phanh cần kiểm tra sớm"
                                class="w-full h-full object-cover"
                                onerror="handleDriveImgError(this, 'Tin tuc 2')"
                            >
                        </div>
                        <div class="p-4 sm:p-5 flex flex-col flex-1">
                            <p class="text-[11px] font-semibold text-brand-red">Kỹ thuật máy – gầm • ECB CAR</p>
                            <h3 class="text-sm sm:text-base font-bold text-brand-navy mt-1.5 leading-snug">
                                Dấu hiệu hệ thống phanh, thước lái và gầm xe cần được kiểm tra ngay
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed flex-1">
                                Xe có tiếng kêu lục cục khi qua gờ giảm tốc, vô lăng lệch hoặc phanh phát ra tiếng rít là những cảnh báo quan trọng không nên bỏ qua.
                            </p>
                            <button type="button" onclick="openArticleModal(1)" class="mt-4 inline-flex items-center gap-1.5 text-xs sm:text-sm font-bold text-brand-navy hover:text-brand-red transition-colors">
                                <span>Đọc bài viết</span>
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
                            </button>
                        </div>
                    </article>

                    <!-- Bài viết 3 -->
                    <article data-category="dien-lanh" class="news-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-shadow flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI=w800"
                                data-gdrive-id="1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI"
                                alt="Cách bảo dưỡng điều hòa ô tô mát sâu và chẩn đoán lỗi ECU chính xác"
                                class="w-full h-full object-cover"
                                onerror="handleDriveImgError(this, 'Tin tuc 3')"
                            >
                        </div>
                        <div class="p-4 sm:p-5 flex flex-col flex-1">
                            <p class="text-[11px] font-semibold text-brand-red">Điện – Điều hòa ô tô • ECB CAR</p>
                            <h3 class="text-sm sm:text-base font-bold text-brand-navy mt-1.5 leading-snug">
                                Nguyên nhân điều hòa ô tô mát yếu &amp; tầm quan trọng của vệ sinh dàn lạnh
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed flex-1">
                                Bụi bẩn bám dày ở dàn lạnh, thiếu gas hoặc lốc lạnh hoạt động kém khiến điều hòa tốn xăng và có mùi hôi khó chịu trong khoang xe.
                            </p>
                            <button type="button" onclick="openArticleModal(2)" class="mt-4 inline-flex items-center gap-1.5 text-xs sm:text-sm font-bold text-brand-navy hover:text-brand-red transition-colors">
                                <span>Đọc bài viết</span>
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
                            </button>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- ===================================================== -->
        <!-- SECTION 10: FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ          -->
        <!-- ===================================================== -->
        <section id="form-bao-gia" class="w-full py-10 sm:py-14 bg-white">
            <div class="ecb-container">
                <div class="bg-brand-navy rounded-2xl overflow-hidden shadow-lg grid grid-cols-1 lg:grid-cols-12">
                    <!-- Cột thông tin hỗ trợ -->
                    <div class="lg:col-span-5 p-6 sm:p-8 lg:p-10 text-white flex flex-col justify-between bg-gradient-to-br from-brand-navy to-brand-blue">
                        <div class="space-y-4">
                            <p class="text-xs font-bold uppercase tracking-widest text-red-300">Tư vấn &amp; Đặt lịch nhanh</p>
                            <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold leading-snug">
                                GỬI YÊU CẦU BÁO GIÁ &amp; ĐẶT LỊCH SỬA CHỮA
                            </h2>
                            <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">
                                Để lại thông tin dòng xe và tình trạng gặp phải, cố vấn dịch vụ của <strong>ECB CAR</strong> sẽ liên hệ tư vấn kỹ thuật và gửi báo giá chi tiết trong thời gian sớm nhất.
                            </p>
                        </div>
                        <div class="mt-6 pt-6 border-t border-white/15 space-y-3 text-xs sm:text-sm">
                            <div class="flex items-start gap-2.5">
                                <span class="font-bold text-red-300 shrink-0">Địa chỉ:</span>
                                <span class="text-slate-100">Lô B2A1.08 khu đô thị FPT, Phường Ngũ Hành Sơn, TP Đà Nẵng</span>
                            </div>
                            <div class="flex items-center gap-2.5">
                                <span class="font-bold text-red-300 shrink-0">Hotline / Zalo:</span>
                                <a href="tel:0935006748" class="font-extrabold text-white text-base hover:text-red-300 transition-colors">0935.006.748</a>
                            </div>
                            <div class="flex items-center gap-2.5">
                                <span class="font-bold text-red-300 shrink-0">Giờ làm việc:</span>
                                <span class="text-slate-100">07:30 – 18:00 (Thứ 2 – Chủ Nhật) • Cứu hộ 24/7</span>
                            </div>
                        </div>
                    </div>

                    <!-- Cột Form nhập liệu -->
                    <div class="lg:col-span-7 p-6 sm:p-8 lg:p-10 bg-white">
                        <form id="quoteRequestForm" class="space-y-4">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="qName" class="block text-xs font-bold text-slate-700 mb-1.5">Họ và tên *</label>
                                    <input id="qName" name="name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm focus:outline-none focus:border-brand-navy focus:ring-1 focus:ring-brand-navy">
                                </div>
                                <div>
                                    <label for="qPhone" class="block text-xs font-bold text-slate-700 mb-1.5">Số điện thoại *</label>
                                    <input id="qPhone" name="phone" type="tel" required placeholder="VD: 0935.006.748" class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm focus:outline-none focus:border-brand-navy focus:ring-1 focus:ring-brand-navy">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="qCarModel" class="block text-xs font-bold text-slate-700 mb-1.5">Dòng xe / Đời xe</label>
                                    <input id="qCarModel" name="carModel" type="text" placeholder="VD: Mazda 3 2021, Toyota Vios..." class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm focus:outline-none focus:border-brand-navy focus:ring-1 focus:ring-brand-navy">
                                </div>
                                <div>
                                    <label for="qService" class="block text-xs font-bold text-slate-700 mb-1.5">Dịch vụ cần báo giá *</label>
                                    <select id="qService" name="service" required class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm bg-white focus:outline-none focus:border-brand-navy focus:ring-1 focus:ring-brand-navy">
                                        <option value="Bảo dưỡng định kỳ">Bảo dưỡng định kỳ (5.000km, 10.000km, 40.000km...)</option>
                                        <option value="Sửa chữa Động cơ – Hộp số">Sửa chữa Động cơ – Hộp số</option>
                                        <option value="Sửa chữa Hệ thống Gầm – Lái – Phanh">Sửa chữa Hệ thống Gầm – Lái – Phanh</option>
                                        <option value="Điện – Điện lạnh ô tô">Điện – Điện lạnh ô tô</option>
                                        <option value="Cứu hộ ô tô 24/7">Cứu hộ ô tô 24/7</option>
                                        <option value="Tư vấn hạng mục khác">Tư vấn hạng mục khác</option>
                                    </select>
                                </div>
                            </div>

                            <div>
                                <label for="qNote" class="block text-xs font-bold text-slate-700 mb-1.5">Mô tả tình trạng xe / Yêu cầu cụ thể</label>
                                <textarea id="qNote" name="note" rows="3" placeholder="Nhập tình trạng xe, thời gian dự kiến mang xe tới gara hoặc vị trí cần cứu hộ..." class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm focus:outline-none focus:border-brand-navy focus:ring-1 focus:ring-brand-navy"></textarea>
                            </div>

                            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pt-1">
                                <p class="text-[11px] text-slate-500">Thông tin của quý khách được bảo mật tuyệt đối.</p>
                                <button type="submit" class="px-6 py-3 rounded-lg bg-brand-red hover:bg-brand-redHover text-white text-sm font-bold shadow transition-colors">
                                    Gửi yêu cầu báo giá ngay
                                </button>
                            </div>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================== -->
        <!-- SECTION 11: LIÊN HỆ - GOOGLE MAP & FANPAGE TRANG CHỦ  -->
        <!-- ===================================================== -->
        <section id="lien-he" class="w-full py-10 sm:py-14 bg-brand-light border-t border-slate-200">
            <div class="ecb-container">
                <div class="text-center mb-7 sm:mb-10">
                    <h2 class="ux-section-title text-lg sm:text-2xl md:text-3xl font-extrabold text-brand-navy uppercase">
                        Bản đồ chỉ đường &amp; Fanpage ECB CAR
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mt-3 max-w-2xl mx-auto">
                        Lô B2A1.08 khu đô thị FPT, Phường Ngũ Hành Sơn, TP Đà Nẵng • Hotline: 0935.006.748
                    </p>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 sm:gap-6 items-stretch">
                    <!-- Cột Google Maps thực tế ngoài trang chủ -->
                    <div class="lg:col-span-7 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                        <div class="px-4 py-3 bg-brand-navy text-white flex items-center justify-between gap-2">
                            <span class="text-xs sm:text-sm font-bold">Vị trí Gara ECB CAR trên Google Maps</span>
                            <a href="https://www.google.com/maps/search/?api=1&query=L%C3%B4+B2A1.08+khu+%C4%91%C3%B4+th%E1%BB%8B+FPT,+Ph%C6%B0%E1%BB%9Dng+Ng%C5%A9+H%C3%A0nh+S%C6%A1n,+TP+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="text-[11px] sm:text-xs font-semibold text-red-300 hover:text-white underline whitespace-nowrap">
                                Mở Google Maps
                            </a>
                        </div>
                        <div class="w-full flex-1 min-h-[300px] sm:min-h-[360px] bg-slate-100">
                            <iframe
                                title="Bản đồ Google Map CÔNG TY TNHH TM&DV ECB CAR"
                                src="https://maps.google.com/maps?q=L%C3%B4%20B2A1.08%20Khu%20%C4%91%C3%B4%20th%E1%BB%8B%20FPT,%20Ng%C5%A9%20H%C3%A0nh%20S%C6%A1n,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full min-h-[300px] sm:min-h-[360px] border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                            ></iframe>
                        </div>
                    </div>

                    <!-- Cột Fanpage Facebook ngoài trang chủ -->
                    <div class="lg:col-span-5 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                        <div class="px-4 py-3 bg-[#1877F2] text-white flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2">
                                <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24">
                                    <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/>
                                </svg>
                                <span class="text-xs sm:text-sm font-bold">Fanpage Facebook ECB CAR</span>
                            </div>
                            <a href="https://www.facebook.com/search/top?q=ECB%20CAR%20Da%20Nang" target="_blank" rel="noopener noreferrer" class="text-[11px] sm:text-xs font-semibold text-white/90 hover:text-white underline whitespace-nowrap">
                                Theo dõi trang
                            </a>
                        </div>

                        <!-- Khung hiển thị Fanpage trực quan (tương thích tốt kể cả khi trình duyệt chặn iframe Facebook) -->
                        <div class="p-4 sm:p-5 flex-1 flex flex-col justify-between space-y-4">
                            <!-- Ảnh bìa Fanpage -->
                            <div class="relative rounded-xl overflow-hidden border border-slate-200 bg-brand-navy">
                                <img
                                    src="https://lh3.googleusercontent.com/d/1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr=w800"
                                    data-gdrive-id="1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr"
                                    alt="Ảnh bìa Fanpage ECB CAR"
                                    class="w-full h-36 sm:h-40 object-cover opacity-85"
                                    onerror="handleDriveImgError(this, 'Fanpage ECB CAR')"
                                >
                                <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent"></div>
                                <div class="absolute bottom-3 left-3 right-3 flex items-center gap-3">
                                    <img
                                        src="https://lh3.googleusercontent.com/d/1NwA8mnkpj00LBgA8aWpHx_glZZwST5zY=w256"
                                        data-gdrive-id="1NwA8mnkpj00LBgA8aWpHx_glZZwST5zY"
                                        alt="Avatar Fanpage ECB CAR"
                                        class="w-12 h-12 rounded-lg bg-white p-1 object-contain border border-white shadow shrink-0"
                                        onerror="handleDriveImgError(this, 'ECB')"
                                    >
                                    <div class="min-w-0 text-white">
                                        <p class="text-sm font-extrabold leading-tight truncate">ECB CAR - Gara Ô Tô Đà Nẵng</p>
                                        <p class="text-[11px] text-slate-200 truncate">Dịch vụ sửa chữa &amp; bảo dưỡng ô tô • KĐT FPT</p>
                                    </div>
                                </div>
                            </div>

                            <!-- Bài đăng nổi bật mô phỏng bảng tin Fanpage -->
                            <div class="space-y-2.5 text-xs text-slate-600 bg-slate-50 p-3.5 rounded-xl border border-slate-200">
                                <p class="font-bold text-brand-navy">Cập nhật hoạt động hằng ngày tại xưởng:</p>
                                <ul class="space-y-1.5 leading-relaxed">
                                    <li>• Hình ảnh bảo dưỡng định kỳ các mốc 5.000km – 40.000km</li>
                                    <li>• Chia sẻ ca sửa chữa máy, gầm, hộp số, điều hòa thực tế</li>
                                    <li>• Hỗ trợ tư vấn kỹ thuật và báo giá nhanh qua Messenger</li>
                                </ul>
                            </div>

                            <!-- Nút truy cập Fanpage & Nhắn tin -->
                            <div class="grid grid-cols-2 gap-2.5 pt-1">
                                <a href="https://www.facebook.com/search/top?q=ECB%20CAR%20Da%20Nang" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-lg bg-[#1877F2] hover:bg-[#145DBB] text-white text-xs font-bold transition-colors">
                                    <svg class="w-4 h-4 fill-current shrink-0" viewBox="0 0 24 24"><path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/></svg>
                                    <span>Xem Fanpage</span>
                                </a>
                                <a href="https://zalo.me/0935006748" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-lg bg-[#0068FF] hover:bg-[#0053CC] text-white text-xs font-bold transition-colors">
                                    <span>Nhắn tin Zalo</span>
                                </a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ========================================================= -->
    <!-- FOOTER (FLATSOME STYLE)                                   -->
    <!-- ========================================================= -->
    <footer class="w-full bg-brand-dark text-slate-300 pt-10 pb-6 border-t-4 border-brand-red">
        <div class="ecb-container">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-white/10">
                <!-- Cột 1: Thông tin công ty -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img
                            src="https://lh3.googleusercontent.com/d/1NwA8mnkpj00LBgA8aWpHx_glZZwST5zY=w256"
                            data-gdrive-id="1NwA8mnkpj00LBgA8aWpHx_glZZwST5zY"
                            alt="Logo CÔNG TY TNHH TM&DV ECB CAR"
                            class="h-10 w-auto bg-white rounded-md p-1 object-contain"
                            onerror="handleDriveImgError(this, 'ECB CAR')"
                        >
                        <div>
                            <p class="text-sm font-extrabold text-white">ECB CAR</p>
                            <p class="text-[11px] text-slate-400">ecbcar.com</p>
                        </div>
                    </div>
                    <p class="text-xs leading-relaxed text-slate-300">
                        <strong class="text-white">CÔNG TY TNHH TM&amp;DV ECB CAR</strong> – Trung tâm bảo dưỡng, sửa chữa kỹ thuật và cứu hộ ô tô 24/7 uy tín tại Khu đô thị FPT, Ngũ Hành Sơn, Đà Nẵng.
                    </p>
                </div>

                <!-- Cột 2: Dịch vụ sửa chữa -->
                <div>
                    <h3 class="text-sm font-bold text-white uppercase tracking-wide mb-3">Dịch vụ sửa chữa</h3>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#dv-bao-duong" class="hover:text-white transition-colors">• Bảo dưỡng định kỳ</a></li>
                        <li><a href="#dv-dong-co" class="hover:text-white transition-colors">• Sửa chữa Động cơ – Hộp số</a></li>
                        <li><a href="#dv-gam-lai-phanh" class="hover:text-white transition-colors">• Sửa chữa Hệ thống Gầm – Lái – Phanh</a></li>
                        <li><a href="#dv-dien-lanh" class="hover:text-white transition-colors">• Điện – Điện lạnh ô tô</a></li>
                        <li><a href="#dv-cuu-ho" class="hover:text-white transition-colors">• Cứu hộ ô tô 24/7</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Danh mục nhanh -->
                <div>
                    <h3 class="text-sm font-bold text-white uppercase tracking-wide mb-3">Danh mục trang web</h3>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#trang-chu" class="hover:text-white transition-colors">• Trang chủ</a></li>
                        <li><a href="#gioi-thieu" class="hover:text-white transition-colors">• Giới thiệu</a></li>
                        <li><a href="#bang-gia" class="hover:text-white transition-colors">• Bảng giá dịch vụ</a></li>
                        <li><a href="#tin-tuc" class="hover:text-white transition-colors">• Tin tức &amp; Cẩm nang</a></li>
                        <li><a href="#lien-he" class="hover:text-white transition-colors">• Liên hệ &amp; Bản đồ</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Thông tin liên hệ -->
                <div>
                    <h3 class="text-sm font-bold text-white uppercase tracking-wide mb-3">Thông tin liên hệ</h3>
                    <ul class="space-y-2 text-xs leading-relaxed">
                        <li><strong class="text-white">Địa chỉ:</strong> Lô B2A1.08 khu đô thị FPT, Phường Ngũ Hành Sơn, TP Đà Nẵng</li>
                        <li><strong class="text-white">Hotline / Zalo:</strong> <a href="tel:0935006748" class="text-red-400 font-bold hover:text-white">0935.006.748</a></li>
                        <li><strong class="text-white">Website:</strong> <a href="https://ecbcar.com" class="hover:text-white">ecbcar.com</a></li>
                        <li><strong class="text-white">Giờ mở cửa:</strong> 07:30 – 18:00 (Hằng ngày)</li>
                    </ul>
                </div>
            </div>

            <div class="pt-5 text-center text-xs text-slate-400">
                © 2026 CÔNG TY TNHH TM&amp;DV ECB CAR (ecbcar.com). All rights reserved.
            </div>
        </div>
    </footer>

    <!-- ========================================================= -->
    <!-- CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE           -->
    <!-- Tương thích hoàn hảo trên máy tính và điện thoại           -->
    <!-- ========================================================= -->
    <div class="fixed right-3 bottom-4 sm:right-5 sm:bottom-6 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/search/top?q=ECB%20CAR%20Da%20Nang" target="_blank" rel="noopener noreferrer" aria-label="Facebook ECB CAR" class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#145DBB] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition-all">
            <svg class="w-5 h-5 fill-current shrink-0" viewBox="0 0 24 24">
                <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/>
            </svg>
            <span class="hidden sm:inline text-xs font-bold pr-1">Facebook</span>
        </a>

        <!-- Nút Zalo -->
        <a href="https://zalo.me/0935006748" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo 0935.006.748" class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0053CC] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition-all">
            <span class="w-5 h-5 flex items-center justify-center font-extrabold text-[11px] bg-white text-[#0068FF] rounded-full shrink-0">Z</span>
            <span class="hidden sm:inline text-xs font-bold pr-1">Chat Zalo</span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0935006748" aria-label="Gọi Hotline 0935.006.748" class="pulse-hotline group flex items-center gap-2 bg-brand-red hover:bg-brand-redHover text-white rounded-full shadow-lg p-2.5 sm:px-4 sm:py-2.5 transition-all">
            <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
            </svg>
            <span class="hidden sm:inline text-xs font-extrabold tracking-wide pr-1">0935.006.748</span>
        </a>
    </div>

    <!-- ========================================================= -->
    <!-- MODAL CHI TIẾT DỊCH VỤ / BÀI VIẾT / THÔNG BÁO / LIGHTBOX   -->
    <!-- ========================================================= -->
    <div id="infoModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-4 bg-slate-900/70 backdrop-blur-xs">
        <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl border border-slate-200">
            <div class="sticky top-0 bg-brand-navy text-white px-5 py-3.5 flex items-center justify-between gap-3">
                <h3 id="modalTitle" class="text-sm sm:text-base font-bold leading-snug">Chi tiết</h3>
                <button id="closeInfoModal" type="button" aria-label="Đóng" class="p-1 rounded-lg hover:bg-white/15 shrink-0">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                    </svg>
                </button>
            </div>
            <div id="modalBody" class="p-5 sm:p-6 text-sm text-slate-700 space-y-4"></div>
        </div>
    </div>

    <!-- ========================================================= -->
    <!-- JAVASCRIPT: SLIDER 3S, TÌM KIẾM, BỘ LỌC, FORM, FALLBACK   -->
    <!-- ========================================================= -->
    <script>
        /**
         * Xử lý dự phòng tải ảnh từ Google Drive để ảnh luôn hiển thị ổn định
         */
        function handleDriveImgError(img, fallbackLabel) {
            try {
                const attempt = parseInt(img.dataset.attempt || '0', 10);
                const gdriveId = img.dataset.gdriveId;
                if (gdriveId && attempt === 0) {
                    img.dataset.attempt = '1';
                    img.src = 'https://drive.google.com/thumbnail?id=' + gdriveId + '&sz=w1000';
                    return;
                }
                if (gdriveId && attempt === 1) {
                    img.dataset.attempt = '2';
                    img.src = 'https://drive.google.com/uc?export=view&id=' + gdriveId;
                    return;
                }
                img.onerror = null;
                const text = encodeURIComponent(fallbackLabel || 'ECB CAR');
                img.src = 'https://placehold.co/800x600/0B1F3A/FFFFFF?text=' + text;
            } catch (e) {
                img.onerror = null;
            }
        }

        // Dữ liệu chi tiết 5 dịch vụ sửa chữa
        const serviceDetails = {
            'bao-duong': {
                title: 'Bảo dưỡng định kỳ ô tô',
                imgId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0',
                desc: 'Bảo dưỡng định kỳ theo đúng khuyến cáo nhà sản xuất giúp phát hiện sớm các hao mòn và đảm bảo xe vận hành an toàn, êm ái trên mọi cung đường.',
                items: [
                    'Thay nhớt động cơ, thay lọc nhớt, lọc gió động cơ và lọc gió điều hòa chính hãng.',
                    'Bảo dưỡng cấp nhỏ (5.000km), cấp trung bình (10.000km – 20.000km) và cấp lớn (40.000km – 80.000km).',
                    'Kiểm tra và châm bổ sung nước làm mát, dầu phanh, dầu trợ lực, nước rửa kính.',
                    'Kiểm tra tổng thể hệ thống phanh, lốp, ắc quy và khung gầm.'
                ]
            },
            'dong-co': {
                title: 'Sửa chữa Động cơ – Hộp số',
                imgId: '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX',
                desc: 'Chuyên chẩn đoán và xử lý triệt để các pan bệnh phức tạp trên động cơ xăng, động cơ dầu và hộp số tự động / số sàn.',
                items: [
                    'Đại tu máy, làm lại mặt máy, xử lý động cơ quá nhiệt, thổi gioăng quy lát.',
                    'Sửa chữa hộp số tự động (AT, CVT, DCT) và hộp số sàn bị giật, trượt số, trễ số.',
                    'Xử lý triệt để tình trạng chảy nhớt động cơ, chảy dầu phớt đuôi trục cơ.',
                    'Khắc phục xe máy yếu, rung giật, hao xăng, nổi đèn báo Check Engine.'
                ]
            },
            'gam-lai-phanh': {
                title: 'Sửa chữa Hệ thống Gầm – Lái – Phanh',
                imgId: '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0',
                desc: 'Đảm bảo độ đầm chắc, cân bằng và an toàn tối đa khi vận hành ở tốc độ cao hoặc địa hình xấu.',
                items: [
                    'Cân chỉnh thước lái, khắc phục vô lăng bị lệch, nặng lái hoặc chảy dầu thước lái.',
                    'Kiểm tra và thay thế phuộc giảm xóc, bát bèo, cao su cân bằng, cao su càng A.',
                    'Bảo dưỡng hệ thống phanh (thắng), vệ sinh cùm phanh, thay má phanh, láng đĩa phanh.',
                    'Thay rô-tuyn lái, rô-tuyn trụ đứng, bi moay-ơ loại bỏ tiếng kêu gầm.'
                ]
            },
            'dien-lanh': {
                title: 'Điện – Điện lạnh ô tô',
                imgId: '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ',
                desc: 'Trang bị máy đọc lỗi chẩn đoán chuyên hãng cùng thiết bị kiểm tra hệ thống điện – điều hòa chuyên dụng.',
                items: [
                    'Sửa chữa hệ thống điều hòa: kiểm tra rò rỉ, bơm gas lạnh đúng tiêu chuẩn, vệ sinh dàn lạnh khử mùi.',
                    'Chẩn đoán lỗi hệ thống điện thân xe, ABS, túi khí, cảm biến bằng máy đọc lỗi chuyên dụng.',
                    'Sửa chữa và bảo dưỡng hệ thống khởi động (củ đề), máy phát điện, hệ thống sạc ắc quy.',
                    'Xử lý chập cháy dây điện, lỗi đèn chiếu sáng, lên xuống kính.'
                ]
            },
            'cuu-ho': {
                title: 'Cứu hộ ô tô 24/7 tại Đà Nẵng',
                imgId: '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514',
                desc: 'Đội ngũ cứu hộ ECB CAR trực chiến 24/7, hỗ trợ nhanh chóng tại khu vực Ngũ Hành Sơn, FPT City và toàn TP Đà Nẵng.',
                items: [
                    'Kích bình ắc quy lưu động, kiểm tra và thay thế bình ắc quy tận nơi.',
                    'Hỗ trợ thay lốp dự phòng, xử lý sự cố thủng lốp khẩn cấp.',
                    'Cẩu kéo xe chết máy, gặp tai nạn hoặc ngập nước về xưởng sửa chữa an toàn.',
                    'Tư vấn hướng dẫn xử lý an toàn tạm thời miễn phí qua Hotline 0935.006.748.'
                ]
            }
        };

        // Dữ liệu nội dung 3 bài viết tin tức
        const articlesData = [
            {
                title: 'Lịch bảo dưỡng ô tô chuẩn theo từng mốc 5.000km, 10.000km và 40.000km',
                category: 'Bảo dưỡng định kỳ',
                imgId: '1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1',
                paragraphs: [
                    'Bảo dưỡng ô tô định kỳ đúng mốc là cách tốt nhất để duy trì hiệu suất vận hành và tránh những khoản chi phí sửa chữa lớn về sau.',
                    'Ở mốc 5.000km: Cần thay dầu nhớt động cơ, vệ sinh lọc gió động cơ và lọc gió điều hòa, kiểm tra mức nước làm mát, dầu phanh và áp suất 4 lốp xe.',
                    'Ở mốc 10.000km – 20.000km: Thay nhớt kèm lọc nhớt, đảo lốp định kỳ để lốp mòn đều, vệ sinh kiểm tra má phanh và hệ thống gầm treo.',
                    'Ở mốc 40.000km (cấp lớn): Thay lọc nhiên liệu, thay lọc gió động cơ & điều hòa, thay dầu phanh, kiểm tra bugi, dây curoa, vệ sinh kim phun và kiểm tra toàn diện hộp số.'
                ]
            },
            {
                title: 'Dấu hiệu hệ thống phanh, thước lái và gầm xe cần được kiểm tra ngay',
                category: 'Kỹ thuật máy – gầm',
                imgId: '1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1',
                paragraphs: [
                    'Hệ thống gầm, lái và phanh quyết định trực tiếp đến sự an toàn của người ngồi trên xe. Chủ xe nên mang xe tới gara kiểm tra ngay khi gặp các biểu hiện sau:',
                    '1. Phát ra tiếng kêu rít hoặc lạo xạo khi đạp phanh, bàn đạp phanh bị sâu hoặc rung giật – dấu hiệu má phanh mòn hoặc đĩa phanh cong vênh.',
                    '2. Xe bị nhao lái sang một bên khi đi thẳng, lốp mòn không đều hai bên mép – cần kiểm tra rô-tuyn và cân chỉnh thước lái kịp thời.',
                    '3. Gầm xe phát ra tiếng lục cục khi qua ổ gà hoặc gờ giảm tốc – thường do cao su càng A, rô-tuyn cân bằng hoặc phuộc giảm xóc đã xuống cấp.'
                ]
            },
            {
                title: 'Nguyên nhân điều hòa ô tô mát yếu & tầm quan trọng của vệ sinh dàn lạnh',
                category: 'Điện – Điều hòa ô tô',
                imgId: '1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI',
                paragraphs: [
                    'Thời tiết nắng nóng tại miền Trung và Đà Nẵng khiến hệ thống điều hòa ô tô luôn phải làm việc với cường độ cao. Nếu không vệ sinh định kỳ, điều hòa rất dễ mát kém và có mùi ẩm mốc.',
                    'Lọc gió điều hòa và dàn lạnh bám nhiều bụi bẩn sẽ cản trở luồng gió thổi ra cửa gió, đồng thời tạo môi trường cho nấm mốc phát triển gây ảnh hưởng sức khỏe.',
                    'Bên cạnh đó, hệ thống bị hở xì gas, dàn nóng bẩn hoặc lốc lạnh yếu cũng là nguyên nhân phổ biến khiến điều hòa không đủ lạnh khi xe dừng đèn đỏ.',
                    'Tại ECB CAR, kỹ thuật viên sẽ kiểm tra áp suất gas, vệ sinh dàn lạnh chuyên sâu và kiểm tra toàn bộ mạch điện điều khiển để trả lại không khí mát sâu cho xe của bạn.'
                ]
            }
        ];

        // Danh mục dữ liệu phục vụ ô tìm kiếm ở hàng trên
        const searchIndex = [
            { title: 'Bảo dưỡng định kỳ (5.000km, 10.000km, 40.000km)', desc: 'Thay nhớt, lọc nhớt, lọc gió theo cấp', target: '#dv-bao-duong' },
            { title: 'Sửa chữa Động cơ – Hộp số', desc: 'Đại tu máy, sửa hộp số tự động/số sàn, xử lý chảy nhớt, máy yếu', target: '#dv-dong-co' },
            { title: 'Sửa chữa Hệ thống Gầm – Lái – Phanh', desc: 'Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng phanh, rô-tuyn', target: '#dv-gam-lai-phanh' },
            { title: 'Điện – Điện lạnh ô tô', desc: 'Bơm gas, vệ sinh dàn lạnh, máy đọc lỗi ECU, khởi động/máy phát', target: '#dv-dien-lanh' },
            { title: 'Cứu hộ ô tô 24/7', desc: 'Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố', target: '#dv-cuu-ho' },
            { title: 'Bảng giá dịch vụ sửa chữa ô tô', desc: 'Tham khảo chi phí bảo dưỡng, máy gầm, điện lạnh, cứu hộ', target: '#bang-gia' },
            { title: 'Hình ảnh thực tế tại Gara ECB CAR', desc: 'Không gian xưởng tại Lô B2A1.08 KĐT FPT Đà Nẵng', target: '#hinh-anh-gara' },
            { title: 'Tin tức & Cẩm nang chăm sóc xe', desc: 'Kinh nghiệm bảo dưỡng, kiểm tra phanh gầm, điều hòa', target: '#tin-tuc' },
            { title: 'Liên hệ & Bản đồ Google Maps ECB CAR', desc: 'Địa chỉ, Hotline 0935.006.748, Fanpage Facebook', target: '#lien-he' }
        ];

        // Mở modal hiển thị chi tiết dịch vụ
        function openServiceDetail(key) {
            const data = serviceDetails[key];
            if (!data) return;
            const modal = document.getElementById('infoModal');
            document.getElementById('modalTitle').textContent = data.title;
            const listHtml = data.items.map(item => `<li class="flex items-start gap-2"><span class="text-brand-red font-bold">✓</span><span>${item}</span></li>`).join('');
            document.getElementById('modalBody').innerHTML = `
                <div class="rounded-xl overflow-hidden border border-slate-200 aspect-[16/9] bg-slate-100">
                    <img src="https://lh3.googleusercontent.com/d/${data.imgId}=w1000" data-gdrive-id="${data.imgId}" alt="${data.title}" class="w-full h-full object-cover" onerror="handleDriveImgError(this, '${data.title}')">
                </div>
                <p class="leading-relaxed text-slate-700">${data.desc}</p>
                <div class="bg-slate-50 rounded-xl p-4 border border-slate-200">
                    <p class="font-bold text-brand-navy mb-2">Hạng mục thực hiện tại ECB CAR:</p>
                    <ul class="space-y-2 text-xs sm:text-sm">${listHtml}</ul>
                </div>
                <div class="flex flex-wrap items-center justify-end gap-2.5 pt-2">
                    <a href="tel:0935006748" class="px-4 py-2.5 rounded-lg bg-brand-navy hover:bg-brand-blue text-white text-xs sm:text-sm font-bold transition-colors">Gọi 0935.006.748</a>
                    <button type="button" onclick="closeModal(); selectQuoteService('${data.title}')" class="px-4 py-2.5 rounded-lg bg-brand-red hover:bg-brand-redHover text-white text-xs sm:text-sm font-bold transition-colors">Yêu cầu báo giá</button>
                </div>
            `;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        // Mở modal đọc bài viết tin tức
        function openArticleModal(idx) {
            const art = articlesData[idx];
            if (!art) return;
            const modal = document.getElementById('infoModal');
            document.getElementById('modalTitle').textContent = art.category + ' • ECB CAR';
            const bodyParagraphs = art.paragraphs.map(p => `<p class="leading-relaxed">${p}</p>`).join('');
            document.getElementById('modalBody').innerHTML = `
                <h4 class="text-base sm:text-xl font-extrabold text-brand-navy leading-snug">${art.title}</h4>
                <div class="rounded-xl overflow-hidden border border-slate-200 aspect-[16/9] bg-slate-100">
                    <img src="https://lh3.googleusercontent.com/d/${art.imgId}=w1000" data-gdrive-id="${art.imgId}" alt="${art.title}" class="w-full h-full object-cover" onerror="handleDriveImgError(this, 'Tin tuc ECB CAR')">
                </div>
                <div class="space-y-3 text-slate-700">${bodyParagraphs}</div>
                <div class="pt-3 border-t border-slate-200 flex items-center justify-between gap-2">
                    <span class="text-xs text-slate-500">Hotline tư vấn: 0935.006.748</span>
                    <button type="button" onclick="closeModal(); selectQuoteService('Tư vấn hạng mục khác')" class="px-4 py-2 rounded-lg bg-brand-red hover:bg-brand-redHover text-white text-xs font-bold transition-colors">Đặt lịch kiểm tra xe</button>
                </div>
            `;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        // Mở xem ảnh lớn thực tế tại gara
        function openLightbox(imgId, caption) {
            const modal = document.getElementById('infoModal');
            document.getElementById('modalTitle').textContent = 'Hình ảnh thực tế tại Gara ECB CAR';
            document.getElementById('modalBody').innerHTML = `
                <div class="rounded-xl overflow-hidden border border-slate-200 bg-slate-900">
                    <img src="https://lh3.googleusercontent.com/d/${imgId}=w1400" data-gdrive-id="${imgId}" alt="${caption}" class="w-full max-h-[65vh] object-contain mx-auto" onerror="handleDriveImgError(this, 'ECB CAR')">
                </div>
                <p class="text-center text-xs sm:text-sm font-medium text-slate-600">${caption}</p>
            `;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeModal() {
            const modal = document.getElementById('infoModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        // Cuộn tới form báo giá và tự động chọn dịch vụ
        function selectQuoteService(serviceName) {
            const selectEl = document.getElementById('qService');
            const formSec = document.getElementById('form-bao-gia');
            if (selectEl) {
                let matched = false;
                for (let i = 0; i < selectEl.options.length; i++) {
                    if (serviceName.toLowerCase().includes(selectEl.options[i].value.toLowerCase().slice(0, 10))) {
                        selectEl.selectedIndex = i;
                        matched = true;
                        break;
                    }
                }
                if (!matched) {
                    const noteEl = document.getElementById('qNote');
                    if (noteEl && !noteEl.value) {
                        noteEl.value = 'Quan tâm dịch vụ: ' + serviceName;
                    }
                }
            }
            if (formSec) {
                formSec.scrollIntoView({ behavior: 'smooth' });
            }
        }

        document.addEventListener('DOMContentLoaded', function () {
            /* 1. BANNER TỰ TRƯỢT 2 ẢNH MỖI 3 GIÂY */
            const slides = document.querySelectorAll('#heroBannerSlider .ecb-slide');
            const dots = document.querySelectorAll('#heroBannerSlider .banner-dot');
            let currentSlide = 0;
            let bannerTimer = null;

            function showSlide(index) {
                currentSlide = (index + slides.length) % slides.length;
                slides.forEach((s, i) => {
                    s.classList.toggle('active', i === currentSlide);
                });
                dots.forEach((d, i) => {
                    if (i === currentSlide) {
                        d.classList.add('bg-brand-red', 'w-6');
                        d.classList.remove('bg-white/60', 'w-2.5');
                    } else {
                        d.classList.remove('bg-brand-red', 'w-6');
                        d.classList.add('bg-white/60', 'w-2.5');
                    }
                });
            }

            function startBannerAuto() {
                clearInterval(bannerTimer);
                bannerTimer = setInterval(() => showSlide(currentSlide + 1), 3000);
            }

            document.getElementById('bannerPrev')?.addEventListener('click', () => {
                showSlide(currentSlide - 1);
                startBannerAuto();
            });
            document.getElementById('bannerNext')?.addEventListener('click', () => {
                showSlide(currentSlide + 1);
                startBannerAuto();
            });
            dots.forEach(dot => {
                dot.addEventListener('click', () => {
                    showSlide(parseInt(dot.dataset.dot, 10));
                    startBannerAuto();
                });
            });

            // Hỗ trợ vuốt cảm ứng trên điện thoại cho banner
            let touchStartX = 0;
            const bannerEl = document.getElementById('heroBannerSlider');
            if (bannerEl) {
                bannerEl.addEventListener('touchstart', e => {
                    touchStartX = e.changedTouches[0].screenX;
                }, { passive: true });
                bannerEl.addEventListener('touchend', e => {
                    const diff = e.changedTouches[0].screenX - touchStartX;
                    if (Math.abs(diff) > 40) {
                        showSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
                        startBannerAuto();
                    }
                }, { passive: true });
            }
            startBannerAuto();

            /* 2. LOGO TỰ TRƯỢT MỖI 3 GIÂY */
            const logoTrack = document.getElementById('logoAutoTrack');
            let logoStep = 0;
            function slideLogos() {
                if (!logoTrack) return;
                const items = logoTrack.querySelectorAll('.logo-slide-item');
                if (!items.length) return;
                const visibleCount = window.innerWidth >= 1024 ? 6 : (window.innerWidth >= 640 ? 4 : 3);
                const maxStep = Math.max(0, items.length - visibleCount);
                logoStep = logoStep >= maxStep ? 0 : logoStep + 1;
                const itemWidthPercent = 100 / visibleCount;
                logoTrack.style.transform = `translateX(-${logoStep * itemWidthPercent}%)`;
            }
            setInterval(slideLogos, 3000);
            window.addEventListener('resize', () => {
                logoStep = 0;
                if (logoTrack) logoTrack.style.transform = 'translateX(0%)';
            });

            /* 3. MENU DI ĐỘNG (DRAWER) */
            const drawer = document.getElementById('mobileDrawer');
            const overlay = document.getElementById('mobileDrawerOverlay');
            function openDrawer() {
                drawer.classList.remove('-translate-x-full');
                overlay.classList.remove('hidden');
            }
            function closeDrawer() {
                drawer.classList.add('-translate-x-full');
                overlay.classList.add('hidden');
            }
            document.getElementById('mobileMenuBtn')?.addEventListener('click', openDrawer);
            document.getElementById('closeDrawerBtn')?.addEventListener('click', closeDrawer);
            overlay?.addEventListener('click', closeDrawer);
            document.querySelectorAll('.mobile-nav-link').forEach(link => {
                link.addEventListener('click', closeDrawer);
            });

            // Thu gọn/mở rộng menu con Dịch vụ trên di động
            const subToggle = document.getElementById('mobileSubToggle');
            const subList = document.getElementById('mobileSubList');
            const subIcon = document.getElementById('mobileSubIcon');
            subToggle?.addEventListener('click', () => {
                subList.classList.toggle('hidden');
                subIcon.classList.toggle('rotate-180');
            });

            /* 4. TÌM KIẾM TRÊN HEADER */
            const searchInput = document.getElementById('siteSearchInput');
            const searchDropdown = document.getElementById('searchResultsDropdown');
            const searchForm = document.getElementById('siteSearchForm');

            function renderSearchResults(query) {
                const q = query.trim().toLowerCase();
                if (!q) {
                    searchDropdown.classList.add('hidden');
                    searchDropdown.innerHTML = '';
                    return;
                }
                const matches = searchIndex.filter(item =>
                    item.title.toLowerCase().includes(q) || item.desc.toLowerCase().includes(q)
                );
                if (!matches.length) {
                    searchDropdown.innerHTML = `<div class="p-3 text-xs text-slate-500">Không tìm thấy kết quả phù hợp cho "${query}". Quý khách có thể gọi <strong>0935.006.748</strong> để được tư vấn trực tiếp.</div>`;
                } else {
                    searchDropdown.innerHTML = matches.map(m => `
                        <a href="${m.target}" class="search-result-link block px-3.5 py-2.5 hover:bg-slate-50 border-b border-slate-100 last:border-b-0">
                            <p class="text-xs font-bold text-brand-navy">${m.title}</p>
                            <p class="text-[11px] text-slate-500 mt-0.5">${m.desc}</p>
                        </a>
                    `).join('');
                }
                searchDropdown.classList.remove('hidden');
                searchDropdown.querySelectorAll('.search-result-link').forEach(a => {
                    a.addEventListener('click', () => {
                        searchDropdown.classList.add('hidden');
                    });
                });
            }

            searchInput?.addEventListener('input', e => renderSearchResults(e.target.value));
            searchForm?.addEventListener('submit', e => {
                e.preventDefault();
                renderSearchResults(searchInput.value);
            });
            document.addEventListener('click', e => {
                if (!searchForm?.contains(e.target) && !searchDropdown?.contains(e.target)) {
                    searchDropdown?.classList.add('hidden');
                }
            });

            /* 5. BỘ LỌC DANH MỤC BÀI VIẾT TRANG CHỦ */
            const catButtons = document.querySelectorAll('.news-cat-btn');
            const newsCards = document.querySelectorAll('.news-card');
            catButtons.forEach(btn => {
                btn.addEventListener('click', () => {
                    const selected = btn.dataset.newsCat;
                    catButtons.forEach(b => {
                        if (b === btn) {
                            b.className = 'news-cat-btn px-3.5 py-1.5 rounded-full text-xs font-semibold bg-brand-navy text-white transition-colors';
                        } else {
                            b.className = 'news-cat-btn px-3.5 py-1.5 rounded-full text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-navy transition-colors';
                        }
                    });
                    newsCards.forEach(card => {
                        if (selected === 'all' || card.dataset.category === selected) {
                            card.classList.remove('hidden');
                        } else {
                            card.classList.add('hidden');
                        }
                    });
                });
            });

            /* 6. XỬ LÝ FORM YÊU CẦU BÁO GIÁ (KHÔNG DÙNG ALERT) */
            const quoteForm = document.getElementById('quoteRequestForm');
            quoteForm?.addEventListener('submit', function (e) {
                e.preventDefault();
                const name = document.getElementById('qName').value.trim();
                const phone = document.getElementById('qPhone').value.trim();
                const car = document.getElementById('qCarModel').value.trim() || 'Chưa cung cấp';
                const service = document.getElementById('qService').value;

                const modal = document.getElementById('infoModal');
                document.getElementById('modalTitle').textContent = 'Gửi yêu cầu báo giá thành công';
                document.getElementById('modalBody').innerHTML = `
                    <div class="text-center space-y-3 py-2">
                        <div class="w-12 h-12 rounded-full bg-green-100 text-green-600 flex items-center justify-center mx-auto">
                            <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/>
                            </svg>
                        </div>
                        <p class="text-base font-extrabold text-brand-navy">Cảm ơn quý khách ${name}!</p>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                            <strong>CÔNG TY TNHH TM&amp;DV ECB CAR</strong> đã tiếp nhận yêu cầu báo giá dịch vụ <strong>${service}</strong> cho xe <strong>${car}</strong>. Chúng tôi sẽ gọi lại số <strong>${phone}</strong> trong vòng 15 phút.
                        </p>
                        <div class="pt-2">
                            <button type="button" onclick="closeModal()" class="px-5 py-2.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs sm:text-sm font-bold transition-colors">Đóng thông báo</button>
                        </div>
                    </div>
                `;
                modal.classList.remove('hidden');
                modal.classList.add('flex');
                quoteForm.reset();
            });

            /* 7. ĐÓNG MODAL KHI NHẤN NÚT ĐÓNG HOẶC NỀN NGOÀI */
            document.getElementById('closeInfoModal')?.addEventListener('click', closeModal);
            document.getElementById('infoModal')?.addEventListener('click', e => {
                if (e.target.id === 'infoModal') closeModal();
            });
        });
    </script>
</body>
</html>
