<!DOCTYPE html>
<html lang="vi" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bảng Tuần Hoàn Các Nguyên Tố Hóa Học (118 Nguyên Tố)</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    gridTemplateColumns: {
                        '18': 'repeat(18, minmax(58px, 1fr))',
                    }
                }
            }
        }
    </script>
    <style>
        /* Tùy chỉnh thanh cuộn mượt mà */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: rgba(15, 23, 42, 0.1);
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(100, 116, 139, 0.5);
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(100, 116, 139, 0.8);
        }

        /* Hiệu ứng thẻ nguyên tố */
        .element-card {
            transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
            user-select: none;
        }
        .element-card:hover {
            transform: scale(1.18);
            z-index: 30;
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.4), 0 8px 10px -6px rgba(0, 0, 0, 0.3);
        }
        .element-dimmed {
            opacity: 0.2;
            filter: grayscale(70%);
            transform: scale(0.96);
        }
        .element-dimmed:hover {
            opacity: 0.85;
            filter: grayscale(0%);
            transform: scale(1.1);
        }

        /* Animation cho Modal */
        @keyframes modalFadeIn {
            from { opacity: 0; transform: scale(0.95) translateY(10px); }
            to { opacity: 1; transform: scale(1) translateY(0); }
        }
        .modal-animate {
            animation: modalFadeIn 0.25s ease-out forwards;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-900 dark:bg-slate-950 dark:text-slate-100 min-h-screen flex flex-col transition-colors duration-300">

    <!-- Thanh điều hướng & Công cụ tìm kiếm -->
    <header class="sticky top-0 z-40 bg-white/85 dark:bg-slate-900/85 backdrop-blur-md border-b border-slate-200 dark:border-slate-800 shadow-sm">
        <div class="max-w-[1600px] mx-auto px-4 py-3 sm:px-6">
            <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
                
                <!-- Tiêu đề & Logo -->
                <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-indigo-500 via-purple-500 to-pink-500 flex items-center justify-center text-white font-bold text-xl shadow-lg">
                            <i class="fa-solid fa-atom fa-spin" style="--fa-animation-duration: 12s;"></i>
                        </div>
                        <div>
                            <h1 class="text-lg sm:text-xl font-extrabold tracking-tight bg-gradient-to-r from-indigo-600 to-cyan-500 dark:from-indigo-400 dark:to-cyan-300 bg-clip-text text-transparent">
                                Bảng Tuần Hoàn Hóa Học
                            </h1>
                            <p class="text-xs text-slate-500 dark:text-slate-400 font-medium">
                                Đầy đủ 118 nguyên tố • Chuẩn IUPAC & Tiếng Việt
                            </p>
                        </div>
                    </div>

                    <!-- Nút chuyển đổi giao diện Sáng/Tối trên Mobile -->
                    <button id="themeToggleMobile" class="lg:hidden p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700 transition" aria-label="Đổi giao diện">
                        <i class="fa-solid fa-sun dark:hidden text-amber-500"></i>
                        <i class="fa-solid fa-moon hidden dark:inline text-indigo-400"></i>
                    </button>
                </div>

                <!-- Thanh tìm kiếm & Bộ lọc trạng thái -->
                <div class="flex flex-wrap items-center gap-2.5 flex-1 lg:max-w-2xl lg:justify-end">
                    <!-- Ô tìm kiếm -->
                    <div class="relative flex-1 min-w-[220px]">
                        <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-sm"></i>
                        <input 
                            type="text" 
                            id="searchInput" 
                            placeholder="Tìm tên, ký hiệu (Fe, Vàng) hoặc số hiệu (26)..." 
                            class="w-full pl-10 pr-9 py-2 text-sm rounded-xl bg-slate-100 dark:bg-slate-800/90 border border-slate-200 dark:border-slate-700 focus:outline-none focus:ring-2 focus:ring-indigo-500 transition"
                        >
                        <button id="clearSearch" class="hidden absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600 dark:hover:text-slate-200">
                            <i class="fa-solid fa-circle-xmark"></i>
                        </button>
                    </div>

                    <!-- Bộ lọc trạng thái vật chất -->
                    <select id="stateFilter" class="px-3 py-2 text-sm rounded-xl bg-slate-100 dark:bg-slate-800/90 border border-slate-200 dark:border-slate-700 focus:outline-none focus:ring-2 focus:ring-indigo-500 cursor-pointer">
                        <option value="all">Tất cả trạng thái (25°C)</option>
                        <option value="Rắn">🧱 Thể Rắn (Solid)</option>
                        <option value="Lỏng">💧 Thể Lỏng (Liquid)</option>
                        <option value="Khí">💨 Thể Khí (Gas)</option>
                        <option value="Nhân tạo">⚛️ Tổng hợp / Chưa rõ</option>
                    </select>

                    <!-- Nút đặt lại bộ lọc -->
                    <button id="resetFilters" class="px-3.5 py-2 text-sm font-medium rounded-xl bg-indigo-50 dark:bg-indigo-950/60 text-indigo-600 dark:text-indigo-400 border border-indigo-200 dark:border-indigo-800/60 hover:bg-indigo-100 dark:hover:bg-indigo-900/60 transition flex items-center gap-1.5">
                        <i class="fa-solid fa-rotate-left text-xs"></i>
                        <span>Đặt lại</span>
                    </button>

                    <!-- Nút chuyển đổi giao diện Sáng/Tối Desktop -->
                    <button id="themeToggleDesktop" class="hidden lg:flex p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700 transition" title="Chuyển chế độ Sáng / Tối">
                        <i class="fa-solid fa-sun dark:hidden text-amber-500"></i>
                        <i class="fa-solid fa-moon hidden dark:inline text-indigo-400"></i>
                    </button>
                </div>
            </div>

            <!-- Chú giải nhóm nguyên tố (Bộ lọc tương tác) -->
            <div id="categoryLegend" class="mt-3 pt-2.5 border-t border-slate-200/70 dark:border-slate-800/70 flex flex-wrap items-center gap-1.5 sm:gap-2">
                <!-- Các nút nhóm nguyên tố sẽ được render tự động bằng JS -->
            </div>
        </div>
    </header>

    <!-- Khu vực nội dung chính: Bảng tuần hoàn -->
    <main class="flex-1 max-w-[1600px] w-full mx-auto px-3 sm:px-6 py-5 flex flex-col justify-center">
        
        <!-- Thông báo hướng dẫn cuộn ngang trên màn hình nhỏ -->
        <div class="xl:hidden mb-2 flex items-center justify-between text-xs text-slate-500 dark:text-slate-400 bg-slate-100 dark:bg-slate-900 px-3 py-1.5 rounded-lg">
            <span><i class="fa-solid fa-hand-pointer mr-1.5 text-indigo-500"></i>Nhấp vào nguyên tố để xem chi tiết</span>
            <span>Vuốt ngang để xem toàn bảng <i class="fa-solid fa-arrows-left-right ml-1"></i></span>
        </div>

        <!-- Khung chứa lưới Bảng tuần hoàn (cho phép cuộn ngang trên mobile/tablet) -->
        <div class="w-full overflow-x-auto pb-4 pt-2 px-1">
            <div class="min-w-[1120px] mx-auto">
                
                <!-- Nhãn số thứ tự Cột (Nhóm IA - VIIIA) -->
                <div class="grid grid-cols-18 gap-1.5 mb-1.5 text-center text-[11px] font-bold text-slate-400 dark:text-slate-500 select-none">
                    <div>1<br><span class="text-[9px] font-normal">IA</span></div>
                    <div>2<br><span class="text-[9px] font-normal">IIA</span></div>
                    <div>3<br><span class="text-[9px] font-normal">IIIB</span></div>
                    <div>4<br><span class="text-[9px] font-normal">IVB</span></div>
                    <div>5<br><span class="text-[9px] font-normal">VB</span></div>
                    <div>6<br><span class="text-[9px] font-normal">VIB</span></div>
                    <div>7<br><span class="text-[9px] font-normal">VIIB</span></div>
                    <div>8<br><span class="text-[9px] font-normal">VIIIB</span></div>
                    <div>9<br><span class="text-[9px] font-normal">VIIIB</span></div>
                    <div>10<br><span class="text-[9px] font-normal">VIIIB</span></div>
                    <div>11<br><span class="text-[9px] font-normal">IB</span></div>
                    <div>12<br><span class="text-[9px] font-normal">IIB</span></div>
                    <div>13<br><span class="text-[9px] font-normal">IIIA</span></div>
                    <div>14<br><span class="text-[9px] font-normal">IVA</span></div>
                    <div>15<br><span class="text-[9px] font-normal">VA</span></div>
                    <div>16<br><span class="text-[9px] font-normal">VIA</span></div>
                    <div>17<br><span class="text-[9px] font-normal">VIIA</span></div>
                    <div>18<br><span class="text-[9px] font-normal">VIIIA</span></div>
                </div>

                <!-- Lưới 18 cột chính của Bảng tuần hoàn -->
                <div id="periodicGrid" class="grid grid-cols-18 gap-1.5 relative">
                    <!-- 118 nguyên tố & 2 ô đánh dấu Lanthanide/Actinide sẽ được render tại đây -->
                </div>
            </div>
        </div>

        <!-- Thống kê nhanh bên dưới bảng -->
        <div class="mt-2 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-500 dark:text-slate-400 border-t border-slate-200 dark:border-slate-800/80 pt-3">
            <div id="filterStatusText">Hiển thị toàn bộ <strong class="text-slate-700 dark:text-slate-200">118</strong> nguyên tố hóa học.</div>
            <div class="flex items-center gap-4">
                <span><span class="inline-block w-2 h-2 rounded-full bg-emerald-500 mr-1"></span>Rắn</span>
                <span><span class="inline-block w-2 h-2 rounded-full bg-blue-500 mr-1"></span>Lỏng</span>
                <span><span class="inline-block w-2 h-2 rounded-full bg-amber-500 mr-1"></span>Khí</span>
                <span><span class="inline-block w-2 h-2 rounded-full bg-purple-500 mr-1"></span>Nhân tạo</span>
            </div>
        </div>
    </main>

    <!-- Hộp thoại (Modal) hiển thị thông tin chi tiết nguyên tố -->
    <div id="elementModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-950/75 backdrop-blur-sm" aria-modal="true" role="dialog">
        <div id="modalContent" class="modal-animate relative w-full max-w-2xl rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-2xl overflow-hidden">
            
            <!-- Header của Modal với màu động theo nhóm nguyên tố -->
            <div id="modalHeaderBanner" class="p-6 text-white relative overflow-hidden">
                <!-- Họa tiết nền mờ -->
                <div id="modalBgSymbol" class="absolute -right-4 -bottom-8 text-9xl font-black opacity-15 select-none pointer-events-none">
                    Fe
                </div>

                <div class="flex items-start justify-between relative z-10">
                    <div class="flex items-center gap-4 sm:gap-5">
                        <!-- Ô biểu tượng nguyên tố lớn -->
                        <div class="w-20 h-20 sm:w-24 sm:h-24 rounded-2xl bg-white/20 backdrop-blur-md border border-white/30 flex flex-col items-center justify-center shadow-inner">
                            <span id="modalAtomicNumber" class="text-xs sm:text-sm font-mono font-bold opacity-90">26</span>
                            <span id="modalSymbol" class="text-3xl sm:text-4xl font-extrabold tracking-tight my-0.5">Fe</span>
                            <span id="modalAtomicMass" class="text-[11px] font-mono opacity-90">55.845</span>
                        </div>

                        <!-- Tên và phân loại -->
                        <div>
                            <span id="modalCategoryBadge" class="inline-block px-2.5 py-0.5 rounded-full text-xs font-semibold bg-black/25 backdrop-blur-sm mb-1.5">
                                Kim loại chuyển tiếp
                            </span>
                            <h2 id="modalNameVi" class="text-2xl sm:text-3xl font-extrabold tracking-tight">Sắt</h2>
                            <p id="modalNameEn" class="text-sm sm:text-base font-medium opacity-90">Tên quốc tế: Iron</p>
                        </div>
                    </div>

                    <!-- Nút đóng Modal -->
                    <button id="closeModalBtn" class="w-9 h-9 rounded-xl bg-black/20 hover:bg-black/40 text-white flex items-center justify-center transition" aria-label="Đóng">
                        <i class="fa-solid fa-xmark text-lg"></i>
                    </button>
                </div>
            </div>

            <!-- Nội dung chi tiết bên trong Modal -->
            <div class="p-6 space-y-5 max-h-[75vh] overflow-y-auto">
                
                <!-- Lưới thông số kỹ thuật -->
                <div class="grid grid-cols-2 sm:grid-cols-3 gap-3">
                    <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/80 dark:border-slate-700/70">
                        <div class="text-xs text-slate-500 dark:text-slate-400 mb-0.5">Số hiệu nguyên tử (Z)</div>
                        <div id="modalZVal" class="font-mono font-bold text-base text-slate-800 dark:text-slate-100">26</div>
                    </div>
                    <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/80 dark:border-slate-700/70">
                        <div class="text-xs text-slate-500 dark:text-slate-400 mb-0.5">Nguyên tử khối (u)</div>
                        <div id="modalMassVal" class="font-mono font-bold text-base text-slate-800 dark:text-slate-100">55.845</div>
                    </div>
                    <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/80 dark:border-slate-700/70">
                        <div class="text-xs text-slate-500 dark:text-slate-400 mb-0.5">Trạng thái (ở 25°C)</div>
                        <div id="modalStateVal" class="font-bold text-base text-slate-800 dark:text-slate-100">Rắn</div>
                    </div>
                    <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/80 dark:border-slate-700/70">
                        <div class="text-xs text-slate-500 dark:text-slate-400 mb-0.5">Chu kỳ</div>
                        <div id="modalPeriodVal" class="font-bold text-base text-slate-800 dark:text-slate-100">Chu kỳ 4</div>
                    </div>
                    <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/80 dark:border-slate-700/70">
                        <div class="text-xs text-slate-500 dark:text-slate-400 mb-0.5">Nhóm / Phân nhóm</div>
                        <div id="modalGroupVal" class="font-bold text-base text-slate-800 dark:text-slate-100">Nhóm 8 (VIIIB)</div>
                    </div>
                    <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/80 dark:border-slate-700/70">
                        <div class="text-xs text-slate-500 dark:text-slate-400 mb-0.5">Phân lớp (Block)</div>
                        <div id="modalBlockVal" class="font-mono font-bold text-base text-slate-800 dark:text-slate-100">Khối d</div>
                    </div>
                </div>

                <!-- Cấu hình Electron & Phân bố lớp vỏ -->
                <div class="p-4 rounded-xl bg-indigo-50/70 dark:bg-indigo-950/30 border border-indigo-200/80 dark:border-indigo-800/50">
                    <div class="flex items-center justify-between mb-1.5">
                        <span class="text-xs font-bold uppercase tracking-wider text-indigo-600 dark:text-indigo-400">
                            <i class="fa-solid fa-orbit mr-1.5"></i>Cấu hình Electron
                        </span>
                        <span id="modalShellsVal" class="text-xs font-mono text-slate-500 dark:text-slate-400">Lớp e: 2, 8, 14, 2</span>
                    </div>
                    <div id="modalElectronConfig" class="font-mono text-base sm:text-lg font-semibold text-slate-800 dark:text-slate-100">
                        [Ar] 3d⁶ 4s²
                    </div>
                </div>

                <!-- Mô tả & Ứng dụng thực tế -->
                <div class="space-y-2">
                    <h3 class="text-sm font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400 flex items-center gap-1.5">
                        <i class="fa-solid fa-flask-vial text-indigo-500"></i> Đặc điểm & Ứng dụng thực tiễn
                    </h3>
                    <p id="modalDescription" class="text-sm sm:text-base leading-relaxed text-slate-700 dark:text-slate-300 bg-slate-50 dark:bg-slate-800/40 p-4 rounded-xl border border-slate-200/60 dark:border-slate-800">
                        Mô tả chi tiết về nguyên tố...
                    </p>
                </div>

                <!-- Điều hướng nguyên tố trước / sau -->
                <div class="pt-2 flex items-center justify-between border-t border-slate-200 dark:border-slate-800">
                    <button id="prevElementBtn" class="px-3.5 py-2 rounded-xl text-sm font-medium bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 transition flex items-center gap-2">
                        <i class="fa-solid fa-arrow-left"></i>
                        <span id="prevElementLabel">Trước</span>
                    </button>
                    <button id="nextElementBtn" class="px-3.5 py-2 rounded-xl text-sm font-medium bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 transition flex items-center gap-2">
                        <span id="nextElementLabel">Tiếp</span>
                        <i class="fa-solid fa-arrow-right"></i>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <script>
        /**
         * ĐỊNH NGHĨA CÁC NHÓM NGUYÊN TỐ HÓA HỌC & BẢNG MÀU PHÂN LOẠI
         */
        const CATEGORIES = {
            'nonmetal': {
                name: 'Phi kim hoạt động',
                cardClass: 'bg-emerald-100/90 dark:bg-emerald-950/80 border-emerald-400 dark:border-emerald-600 text-emerald-950 dark:text-emerald-100',
                badgeClass: 'bg-emerald-600 text-white',
                bannerClass: 'from-emerald-600 to-teal-700',
                dotColor: 'bg-emerald-500'
            },
            'noble-gas': {
                name: 'Khí hiếm',
                cardClass: 'bg-cyan-100/90 dark:bg-cyan-950/80 border-cyan-400 dark:border-cyan-600 text-cyan-950 dark:text-cyan-100',
                badgeClass: 'bg-cyan-600 text-white',
                bannerClass: 'from-cyan-600 to-sky-700',
                dotColor: 'bg-cyan-500'
            },
            'alkali-metal': {
                name: 'Kim loại kiềm',
                cardClass: 'bg-rose-100/90 dark:bg-rose-950/80 border-rose-400 dark:border-rose-600 text-rose-950 dark:text-rose-100',
                badgeClass: 'bg-rose-600 text-white',
                bannerClass: 'from-rose-600 to-red-700',
                dotColor: 'bg-rose-500'
            },
            'alkaline-earth': {
                name: 'Kim loại kiềm thổ',
                cardClass: 'bg-orange-100/90 dark:bg-orange-950/80 border-orange-400 dark:border-orange-600 text-orange-950 dark:text-orange-100',
                badgeClass: 'bg-orange-600 text-white',
                bannerClass: 'from-orange-500 to-amber-700',
                dotColor: 'bg-orange-500'
            },
            'metalloid': {
                name: 'Á kim',
                cardClass: 'bg-teal-100/90 dark:bg-teal-950/80 border-teal-400 dark:border-teal-600 text-teal-950 dark:text-teal-100',
                badgeClass: 'bg-teal-600 text-white',
                bannerClass: 'from-teal-600 to-emerald-700',
                dotColor: 'bg-teal-500'
            },
            'halogen': {
                name: 'Halogen',
                cardClass: 'bg-lime-100/90 dark:bg-lime-950/80 border-lime-400 dark:border-lime-600 text-lime-950 dark:text-lime-100',
                badgeClass: 'bg-lime-600 text-white',
                bannerClass: 'from-lime-600 to-green-700',
                dotColor: 'bg-lime-500'
            },
            'transition-metal': {
                name: 'Kim loại chuyển tiếp',
                cardClass: 'bg-blue-100/90 dark:bg-blue-950/80 border-blue-400 dark:border-blue-600 text-blue-950 dark:text-blue-100',
                badgeClass: 'bg-blue-600 text-white',
                bannerClass: 'from-blue-600 to-indigo-700',
                dotColor: 'bg-blue-500'
            },
            'post-transition': {
                name: 'Kim loại yếu (Sau chuyển tiếp)',
                cardClass: 'bg-indigo-100/90 dark:bg-indigo-950/80 border-indigo-400 dark:border-indigo-600 text-indigo-950 dark:text-indigo-100',
                badgeClass: 'bg-indigo-600 text-white',
                bannerClass: 'from-indigo-600 to-violet-700',
                dotColor: 'bg-indigo-500'
            },
            'lanthanide': {
                name: 'Họ Lanthanide',
                cardClass: 'bg-fuchsia-100/90 dark:bg-fuchsia-950/80 border-fuchsia-400 dark:border-fuchsia-600 text-fuchsia-950 dark:text-fuchsia-100',
                badgeClass: 'bg-fuchsia-600 text-white',
                bannerClass: 'from-fuchsia-600 to-purple-700',
                dotColor: 'bg-fuchsia-500'
            },
            'actinide': {
                name: 'Họ Actinide',
                cardClass: 'bg-purple-100/90 dark:bg-purple-950/80 border-purple-400 dark:border-purple-600 text-purple-950 dark:text-purple-100',
                badgeClass: 'bg-purple-600 text-white',
                bannerClass: 'from-purple-600 to-pink-700',
                dotColor: 'bg-purple-500'
            },
            'unknown': {
                name: 'Chưa xác định tính chất',
                cardClass: 'bg-slate-200/90 dark:bg-slate-800/90 border-slate-400 dark:border-slate-600 text-slate-900 dark:text-slate-100',
                badgeClass: 'bg-slate-600 text-white',
                bannerClass: 'from-slate-600 to-slate-800',
                dotColor: 'bg-slate-500'
            }
        };

        /**
         * DỮ LIỆU ĐẦY ĐỦ 118 NGUYÊN TỐ HÓA HỌC
         * Cấu trúc mảng: [z, sym, nameVi, nameEn, mass, cat, period, group, col, row, state, config, desc]
         */
        const RAW_ELEMENTS = [
            [1, "H", "Hiđro", "Hydrogen", "1.008", "nonmetal", 1, "1 (IA)", 1, 1, "Khí", "1s¹", "Nguyên tố nhẹ nhất và phổ biến nhất trong vũ trụ (~75% khối lượng). Là thành phần chính của nước, hợp chất hữu cơ, nhiên liệu tên lửa và pin nhiên liệu sạch."],
            [2, "He", "Heli", "Helium", "4.0026", "noble-gas", 1, "18 (VIIIA)", 18, 1, "Khí", "1s²", "Khí hiếm nhẹ thứ hai, không cháy, có nhiệt độ sôi thấp nhất (-268.9°C). Dùng làm chất làm lạnh siêu dẫn trong máy chụp cộng hưởng từ (MRI), khinh khí cầu và hàn hồ quang."],
            [3, "Li", "Liti", "Lithium", "6.94", "alkali-metal", 2, "1 (IA)", 1, 2, "Rắn", "[He] 2s¹", "Kim loại nhẹ nhất trong tất cả các chất rắn. Là thành phần cốt lõi của pin Lithium-ion cho điện thoại, laptop, xe điện và hợp kim hàng không siêu nhẹ."],
            [4, "Be", "Berili", "Beryllium", "9.0122", "alkaline-earth", 2, "2 (IIA)", 2, 2, "Rắn", "[He] 2s²", "Kim loại kiềm thổ cứng, nhẹ, điểm nóng chảy cao và trong suốt với tia X. Dùng làm cửa sổ ống phát tia X, linh kiện vệ tinh, kính viễn vọng không gian James Webb."],
            [5, "B", "Bo", "Boron", "10.81", "metalloid", 2, "13 (IIIA)", 13, 2, "Rắn", "[He] 2s² 2p¹", "Á kim cứng có khả năng hấp thụ neutron mạnh. Dùng sản xuất thủy tinh chịu nhiệt borosilicate (Pyrex), sợi thủy tinh, nam châm Neodymium và thanh điều khiển lò phản ứng hạt nhân."],
            [6, "C", "Cacbon", "Carbon", "12.011", "nonmetal", 2, "14 (IVA)", 14, 2, "Rắn", "[He] 2s² 2p²", "Nền tảng hóa học của mọi sự sống trên Trái Đất. Tồn tại ở nhiều dạng thù hình như kim cương, than chì (graphite), graphene và ống nano cacbon với ứng dụng vô tận."],
            [7, "N", "Nitơ", "Nitrogen", "14.007", "nonmetal", 2, "15 (VA)", 15, 2, "Khí", "[He] 2s² 2p³", "Chiếm khoảng 78% bầu khí quyển Trái Đất. Là thành phần thiết yếu của axit amin, protein, DNA; được dùng sản xuất phân đạm (amoniac), bảo quản thực phẩm và làm lạnh sâu (nitơ lỏng)."],
            [8, "O", "Oxi", "Oxygen", "15.999", "nonmetal", 2, "16 (VIA)", 16, 2, "Khí", "[He] 2s² 2p⁴", "Chiếm ~21% khí quyển và là nguyên tố phổ biến nhất trong vỏ Trái Đất. Duy trì sự hô hấp của sinh vật, quá trình đốt cháy, luyện thép và hỗ trợ y tế."],
            [9, "F", "Flo", "Fluorine", "18.998", "halogen", 2, "17 (VIIA)", 17, 2, "Khí", "[He] 2s² 2p⁵", "Phi kim có độ âm điện lớn nhất và hoạt động hóa học mạnh nhất. Dùng sản xuất nhựa chống dính Teflon (PTFE), kem đánh răng ngừa sâu răng (fluoride) và làm giàu urani."],
            [10, "Ne", "Neon", "Neon", "20.180", "noble-gas", 2, "18 (VIIIA)", 18, 2, "Khí", "[He] 2s² 2p⁶", "Khí hiếm phát ra ánh sáng đỏ cam rực rỡ khi phóng điện qua ống chân không. Được sử dụng rộng rãi trong đèn bảng hiệu quảng cáo neon, đèn báo điện áp cao và laser heli-neon."],
            [11, "Na", "Natri", "Sodium", "22.990", "alkali-metal", 3, "1 (IA)", 1, 3, "Rắn", "[Ne] 3s¹", "Kim loại kiềm mềm, phản ứng mãnh liệt với nước. Muối ăn (NaCl) thiết yếu cho sự sống; natri còn dùng trong đèn hơi natri chiếu sáng đường phố và chất truyền nhiệt lò phản ứng."],
            [12, "Mg", "Magie", "Magnesium", "24.305", "alkaline-earth", 3, "2 (IIA)", 2, 3, "Rắn", "[Ne] 3s²", "Kim loại kết cấu nhẹ thứ ba, cháy sáng chói với ngọn lửa trắng. Dùng chế tạo hợp kim nhôm-magie cho ô tô, máy bay, pháo sáng và là nguyên tố trung tâm của chất diệp lục."],
            [13, "Al", "Nhôm", "Aluminium", "26.982", "post-transition", 3, "13 (IIIA)", 13, 3, "Rắn", "[Ne] 3s² 3p¹", "Kim loại phổ biến nhất trong vỏ Trái Đất. Nhẹ, bền, chống ăn mòn tốt nhờ lớp oxit bảo vệ; ứng dụng rộng rãi từ vỏ máy bay, dây dẫn điện đến bao bì và xây dựng."],
            [14, "Si", "Silic", "Silicon", "28.085", "metalloid", 3, "14 (IVA)", 14, 3, "Rắn", "[Ne] 3s² 3p²", "Nguyên tố phổ biến thứ hai trong vỏ Trái Đất. Là vật liệu bán dẫn nền tảng của toàn bộ ngành công nghiệp điện tử (vi mạch, chip máy tính), pin mặt trời và thủy tinh."],
            [15, "P", "Photpho", "Phosphorus", "30.974", "nonmetal", 3, "15 (VA)", 15, 3, "Rắn", "[Ne] 3s² 3p³", "Thiết yếu cho sự sống (cấu tạo nên DNA, RNA, ATP và xương răng). Được dùng chủ yếu để sản xuất phân bón lân, diêm an toàn, chất tẩy rửa và hợp kim đồng photpho."],
            [16, "S", "Lưu huỳnh", "Sulfur", "32.06", "nonmetal", 3, "16 (VIA)", 16, 3, "Rắn", "[Ne] 3s² 3p⁴", "Phi kim màu vàng chanh đặc trưng. Nguyên liệu chính để sản xuất axit sunfuric (H₂SO₄), lưu hóa cao su làm lốp xe, thuốc súng, phân bón và dược phẩm."],
            [17, "Cl", "Clo", "Chlorine", "35.45", "halogen", 3, "17 (VIIA)", 17, 3, "Khí", "[Ne] 3s² 3p⁵", "Khí màu vàng lục có mùi hắc, tính oxi hóa mạnh. Dùng khử trùng nước sinh hoạt và bể bơi, sản xuất nhựa PVC, chất tẩy trắng và nhiều hóa chất hữu cơ."],
            [18, "Ar", "Argon", "Argon", "39.948", "noble-gas", 3, "18 (VIIIA)", 18, 3, "Khí", "[Ne] 3s² 3p⁶", "Khí hiếm phổ biến nhất trong khí quyển Trái Đất (~0.93%). Dùng làm khí trơ bảo vệ trong hàn kim loại, bơm đầy bóng đèn sợi đốt và cửa sổ kính cách nhiệt."],
            [19, "K", "Kali", "Potassium", "39.098", "alkali-metal", 4, "1 (IA)", 1, 4, "Rắn", "[Ar] 4s¹", "Kim loại kiềm mềm, phản ứng mạnh với nước sinh khí hiđro. Rất quan trọng đối với dẫn truyền thần kinh ở người và là một trong ba nguyên tố dinh dưỡng đa lượng (NPK) cho cây trồng."],
            [20, "Ca", "Canxi", "Calcium", "40.078", "alkaline-earth", 4, "2 (IIA)", 2, 4, "Rắn", "[Ar] 4s²", "Kim loại phổ biến thứ năm trong vỏ Trái Đất. Thành phần cấu tạo chính của xương, răng, vỏ sò; hợp chất của canxi (đá vôi, xi măng, thạch cao) là vật liệu xây dựng không thể thiếu."],
            [21, "Sc", "Scandi", "Scandium", "44.956", "transition-metal", 4, "3 (IIIB)", 3, 4, "Rắn", "[Ar] 3d¹ 4s²", "Kim loại chuyển tiếp nhẹ màu trắng bạc. Khi pha một lượng nhỏ vào nhôm sẽ tạo hợp kim siêu bền chịu nhiệt dùng cho khung máy bay chiến đấu và dụng cụ thể thao cao cấp."],
            [22, "Ti", "Titan", "Titanium", "47.867", "transition-metal", 4, "4 (IVB)", 4, 4, "Rắn", "[Ar] 3d² 4s²", "Kim loại nổi tiếng với tỷ lệ độ bền trên khối lượng cao nhất, chống ăn mòn tuyệt vời và tương thích sinh học. Dùng làm động cơ phản lực, tàu vũ trụ, khớp nhân tạo và cấy ghép nha khoa."],
            [23, "V", "Vanadi", "Vanadium", "50.942", "transition-metal", 4, "5 (VB)", 5, 4, "Rắn", "[Ar] 3d³ 4s²", "Kim loại cứng màu xám bạc. Chủ yếu dùng làm phụ gia tạo thép hợp kim vanadi siêu bền cho trục khuỷu, bánh răng và dùng trong pin lưu trữ năng lượng dòng chảy vanadi."],
            [24, "Cr", "Crom", "Chromium", "51.996", "transition-metal", 4, "6 (VIB)", 6, 4, "Rắn", "[Ar] 3d⁵ 4s¹", "Kim loại cứng nhất trong các kim loại nguyên chất, có độ bóng cao. Là thành phần bắt buộc của thép không gỉ (Inox) và dùng để mạ crom bảo vệ, trang trí bề mặt kim loại."],
            [25, "Mn", "Mangan", "Manganese", "54.938", "transition-metal", 4, "7 (VIIB)", 7, 4, "Rắn", "[Ar] 3d⁵ 4s²", "Rất cần thiết trong luyện kim để khử lưu huỳnh, khử oxi và tăng độ cứng cho thép (thép đường ray, két sắt). Ngoài ra còn dùng trong pin kiềm khô và pin xe điện."],
            [26, "Fe", "Sắt", "Iron", "55.845", "transition-metal", 4, "8 (VIIIB)", 8, 4, "Rắn", "[Ar] 3d⁶ 4s²", "Kim loại quan trọng nhất của nền văn minh nhân loại, chiếm ~95% tổng sản lượng kim loại toàn cầu để sản xuất gang và thép. Trong sinh học, sắt nằm ở nhân hemoglobin vận chuyển oxi trong máu."],
            [27, "Co", "Coban", "Cobalt", "58.933", "transition-metal", 4, "9 (VIIIB)", 9, 4, "Rắn", "[Ar] 3d⁷ 4s²", "Kim loại từ tính màu xám xanh. Dùng chế tạo siêu hợp kim chịu nhiệt trong tuabin phản lực, điện cực dương pin Lithium-ion, nam châm vĩnh cửu và sắc tố xanh coban cho gốm sứ."],
            [28, "Ni", "Niken", "Nickel", "58.693", "transition-metal", 4, "10 (VIIIB)", 10, 4, "Rắn", "[Ar] 3d⁸ 4s²", "Kim loại màu trắng bạc chống oxi hóa tốt. Dùng sản xuất thép không gỉ, tiền xu, hợp kim chịu nhiệt, mạ chống gỉ và là thành phần quan trọng trong pin sạc thế hệ mới."],
            [29, "Cu", "Đồng", "Copper", "63.546", "transition-metal", 4, "11 (IB)", 11, 4, "Rắn", "[Ar] 3d¹⁰ 4s¹", "Kim loại màu đỏ cam đặc trưng với độ dẫn điện và dẫn nhiệt đứng thứ hai (chỉ sau bạc). Được sử dụng rộng rãi làm dây cáp điện, động cơ điện, ống dẫn nước và hợp kim đồng thau/đồng thiếc."],
            [30, "Zn", "Kẽm", "Zinc", "65.38", "transition-metal", 4, "12 (IIB)", 12, 4, "Rắn", "[Ar] 3d¹⁰ 4s²", "Dùng chủ yếu để mạ kẽm nhúng nóng chống gỉ sét cho thép, chế tạo đồng thau (hợp kim Cu-Zn), vỏ pin kẽm-cacbon và là vi chất thiết yếu cho hệ miễn dịch của con người."],
            [31, "Ga", "Gali", "Gallium", "69.723", "post-transition", 4, "13 (IIIA)", 13, 4, "Rắn", "[Ar] 3d¹⁰ 4s² 4p¹", "Kim loại mềm màu bạc có điểm nóng chảy rất thấp (29.76°C), có thể tan chảy ngay trên lòng bàn tay. Hợp chất Gali arsenua (GaAs) và Gali nitrua (GaN) dùng trong đèn LED, chip tần số cao và bộ sạc nhanh."],
            [32, "Ge", "Gemani", "Germanium", "72.630", "metalloid", 4, "14 (IVA)", 14, 4, "Rắn", "[Ar] 3d¹⁰ 4s² 4p²", "Á kim bán dẫn màu trắng xám. Từng dùng làm transistor đầu tiên; ngày nay dùng chủ yếu trong cáp quang viễn thông, ống kính hồng ngoại nhìn đêm và pin mặt trời hiệu suất cao."],
            [33, "As", "Asen (Thạch tín)", "Arsenic", "74.922", "metalloid", 4, "15 (VA)", 15, 4, "Rắn", "[Ar] 3d¹⁰ 4s² 4p³", "Á kim nổi tiếng với độc tính cao. Tuy nhiên, ở dạng tinh khiết cao, asen là chất pha tạp bán dẫn quan trọng (GaAs) cho vi mạch tốc độ cao và điốt laser."],
            [34, "Se", "Selen", "Selenium", "78.971", "nonmetal", 4, "16 (VIA)", 16, 4, "Rắn", "[Ar] 3d¹⁰ 4s² 4p⁴", "Phi kim có tính quang dẫn (độ dẫn điện tăng khi có ánh sáng chiếu vào). Dùng trong máy photocopy, tế bào quang điện, khử màu thủy tinh và là vi khoáng chất chống oxi hóa."],
            [35, "Br", "Brom", "Bromine", "79.904", "halogen", 4, "17 (VIIA)", 17, 4, "Lỏng", "[Ar] 3d¹⁰ 4s² 4p⁵", "Là phi kim duy nhất tồn tại ở thể lỏng ở nhiệt độ phòng (chất lỏng màu nâu đỏ bốc khói, mùi xốc). Dùng sản xuất chất chống cháy, thuốc trừ sâu, dược phẩm và hóa chất nhiếp ảnh."],
            [36, "Kr", "Krypton", "Krypton", "83.798", "noble-gas", 4, "18 (VIIIA)", 18, 4, "Khí", "[Ar] 3d¹⁰ 4s² 4p⁶", "Khí hiếm không màu, phát ánh sáng trắng rực rỡ trong ống phóng điện. Dùng trong đèn flash nhiếp ảnh tốc độ cao, đèn chiếu sáng sân bay và laser excimer phẫu thuật mắt."],
            [37, "Rb", "Rubidi", "Rubidium", "85.468", "alkali-metal", 5, "1 (IA)", 1, 5, "Rắn", "[Kr] 5s¹", "Kim loại kiềm rất mềm, tự bốc cháy trong không khí và phản ứng nổ với nước. Dùng trong đồng hồ nguyên tử độ chính xác cao, tế bào quang điện và nghiên cứu ngưng tụ Bose-Einstein."],
            [38, "Sr", "Stronti", "Strontium", "87.62", "alkaline-earth", 5, "2 (IIA)", 2, 5, "Rắn", "[Kr] 5s²", "Kim loại kiềm thổ màu vàng bạc. Muối stronti tạo ra ngọn lửa màu đỏ thẫm rực rỡ nên được dùng làm pháo hoa, pháo hiệu cứu nạn và kem đánh răng cho răng nhạy cảm."],
            [39, "Y", "Ytri", "Yttrium", "88.906", "transition-metal", 5, "3 (IIIB)", 3, 5, "Rắn", "[Kr] 4d¹ 5s²", "Kim loại chuyển tiếp thường xếp cùng nhóm đất hiếm. Dùng làm chất phát quang đỏ trên màn hình TV, laser YAG cắt kim loại/y tế và chất siêu dẫn nhiệt độ cao (YBCO)."],
            [40, "Zr", "Zirconi", "Zirconium", "91.224", "transition-metal", 5, "4 (IVB)", 4, 5, "Rắn", "[Kr] 4d² 5s²", "Kim loại chống ăn mòn cực tốt và hầu như không hấp thụ neutron nhiệt, nên là vật liệu lý tưởng làm vỏ bọc thanh nhiên liệu hạt nhân. Oxit của nó (Zirconia) làm răng sứ và đá quý nhân tạo."],
            [41, "Nb", "Niobi", "Niobium", "92.906", "transition-metal", 5, "5 (VB)", 5, 5, "Rắn", "[Kr] 4d⁴ 5s¹", "Kim loại mềm màu xám. Hợp kim niobi-titan là vật liệu siêu dẫn tiêu chuẩn dùng để chế tạo nam châm trong máy chụp MRI và máy gia tốc hạt LHC."],
            [42, "Mo", "Molipden", "Molybdenum", "95.95", "transition-metal", 5, "6 (VIB)", 6, 5, "Rắn", "[Kr] 4d⁵ 5s¹", "Kim loại có điểm nóng chảy rất cao (2,623°C). Dùng làm phụ gia tăng cường độ cứng và chịu nhiệt cho thép kết cấu, mũi khoan, chất bôi trơn MoS₂ và enzyme sinh học."],
            [43, "Tc", "Tecneti", "Technetium", "98", "transition-metal", 5, "7 (VIIB)", 7, 5, "Rắn", "[Kr] 4d⁵ 5s²", "Là nguyên tố nhẹ nhất không có đồng vị bền (tất cả đều phóng xạ) và là nguyên tố nhân tạo đầu tiên được điều chế. Đồng vị Tc-99m cực kỳ quan trọng trong chẩn đoán hình ảnh y học hạt nhân."],
            [44, "Ru", "Ruteni", "Ruthenium", "101.07", "transition-metal", 5, "8 (VIIIB)", 8, 5, "Rắn", "[Kr] 4d⁷ 5s¹", "Kim loại hiếm thuộc nhóm bạch kim. Dùng làm lớp phủ tiếp điểm điện chống mài mòn, điện trở chip, chất xúc tác hóa học hiệu suất cao và tăng mật độ lưu trữ ổ cứng."],
            [45, "Rh", "Rodi", "Rhodium", "102.91", "transition-metal", 5, "9 (VIIIB)", 9, 5, "Rắn", "[Kr] 4d⁸ 5s¹", "Một trong những kim loại quý hiếm và đắt giá nhất thế giới, phản xạ ánh sáng cực tốt. Ứng dụng chính là bộ chuyển đổi xúc tác khử khí thải độc hại trên ô tô và mạ trang sức vàng trắng."],
            [46, "Pd", "Paladi", "Palladium", "106.42", "transition-metal", 5, "10 (VIIIB)", 10, 5, "Rắn", "[Kr] 4d¹⁰", "Kim loại quý thuộc nhóm bạch kim có khả năng hấp thụ khí hiđro gấp 900 lần thể tích của nó. Dùng rộng rãi trong bộ xúc tác khí thải ô tô, tinh chế hiđro, linh kiện điện tử và nha khoa."],
            [47, "Ag", "Bạc", "Silver", "107.87", "transition-metal", 5, "11 (IB)", 11, 5, "Rắn", "[Kr] 4d¹⁰ 5s¹", "Kim loại có độ dẫn điện, dẫn nhiệt và độ phản xạ ánh sáng cao nhất trong tất cả các kim loại. Dùng làm trang sức, tiền xu, tiếp điểm điện tử cao cấp, pin mặt trời và chất kháng khuẩn."],
            [48, "Cd", "Cadimi", "Cadmium", "112.41", "transition-metal", 5, "12 (IIB)", 12, 5, "Rắn", "[Kr] 4d¹⁰ 5s²", "Kim loại mềm màu trắng xanh có độc tính cao. Từng dùng nhiều trong pin sạc Ni-Cd và sơn màu vàng/đỏ; nay hạn chế dùng, chủ yếu trong pin mặt trời màng mỏng CdTe và thanh kiểm soát lò phản ứng."],
            [49, "In", "Indi", "Indium", "114.82", "post-transition", 5, "13 (IIIA)", 13, 5, "Rắn", "[Kr] 4d¹⁰ 5s² 5p¹", "Kim loại rất mềm, có thể cắt bằng dao. Hợp chất Indium Tin Oxide (ITO) vừa dẫn điện vừa trong suốt nên là thành phần không thể thiếu trên mọi màn hình cảm ứng điện thoại và TV LCD."],
            [50, "Sn", "Thiếc", "Tin", "118.71", "post-transition", 5, "14 (IVA)", 14, 5, "Rắn", "[Kr] 4d¹⁰ 5s² 5p²", "Kim loại màu trắng bạc dễ dát mỏng, chống ăn mòn. Dùng để tráng hộp đựng thực phẩm (sắt tây), làm hợp kim hàn mạch điện tử (thiếc hàn không chì) và hợp kim đồng thiếc."],
            [51, "Sb", "Antimon", "Antimony", "121.76", "metalloid", 5, "15 (VA)", 15, 5, "Rắn", "[Kr] 4d¹⁰ 5s² 5p³", "Á kim giòn màu xám bạc. Hợp chất antimon trioxit được dùng rộng rãi làm chất chống cháy trong nhựa, vải bọc nội thất; ngoài ra còn dùng làm cứng chì trong ắc quy."],
            [52, "Te", "Telu", "Tellurium", "127.60", "metalloid", 5, "16 (VIA)", 16, 5, "Rắn", "[Kr] 4d¹⁰ 5s² 5p⁴", "Á kim hiếm có ánh kim bạc. Dùng trong pin mặt trời màng mỏng Cadimi Telurua (CdTe), thiết bị nhiệt điện làm lạnh và pha vào thép/đồng để dễ gia công cơ khí."],
            [53, "I", "Iot", "Iodine", "126.90", "halogen", 5, "17 (VIIA)", 17, 5, "Rắn", "[Kr] 4d¹⁰ 5s² 5p⁵", "Halogen rắn màu tím đen, dễ thăng hoa thành hơi màu tím. Thiết yếu cho tuyến giáp sản xuất hormone (bổ sung vào muối iot), dùng làm thuốc sát trùng vết thương (cồn iot) và chất cản quang y tế."],
            [54, "Xe", "Xenon", "Xenon", "131.29", "noble-gas", 5, "18 (VIIIA)", 18, 5, "Khí", "[Kr] 4d¹⁰ 5s² 5p⁶", "Khí hiếm nặng, phát ánh sáng xanh lam rực rỡ. Dùng làm đèn pha ô tô Xenon cường độ cao, đèn chiếu rạp phim IMAX, thuốc gây mê y tế và nhiên liệu đẩy ion cho tàu vũ trụ."],
            [55, "Cs", "Xesi", "Caesium", "132.91", "alkali-metal", 6, "1 (IA)", 1, 6, "Rắn", "[Xe] 6s¹", "Kim loại kiềm mềm màu vàng nhạt, nóng chảy ở 28.5°C và hoạt động hóa học mạnh nhất trong các kim loại bền. Tần số dao động của nguyên tử Xesi-133 được dùng định nghĩa chuẩn đơn vị giây (s) quốc tế."],
            [56, "Ba", "Bari", "Barium", "137.33", "alkaline-earth", 6, "2 (IIA)", 2, 6, "Rắn", "[Xe] 6s²", "Kim loại kiềm thổ mềm màu bạc. Hợp chất Bari sunfat (BaSO₄) không tan và cản tia X nên dùng làm thuốc cản quang chụp X-quang đường tiêu hóa; muối bari tạo màu xanh lục cho pháo hoa."],
            // Họ Lanthanide (57 - 71)
            [57, "La", "Lantan", "Lanthanum", "138.91", "lanthanide", 6, "Họ Lanthanide", 3, 9, "Rắn", "[Xe] 5d¹ 6s²", "Nguyên tố mở đầu họ Lanthanide (đất hiếm). Dùng chế tạo thủy tinh chiết suất cao cho ống kính máy ảnh chuyên nghiệp, điện cực pin NiMH trên xe hybrid và xúc tác lọc dầu."],
            [58, "Ce", "Xeri", "Cerium", "140.12", "lanthanide", 6, "Họ Lanthanide", 4, 9, "Rắn", "[Xe] 4f¹ 5d¹ 6s²", "Nguyên tố đất hiếm phổ biến nhất. Dùng làm đá lửa bật lửa (hợp kim ferrocerium), bột đánh bóng kính quang học độ mịn cao và chất xúc tác trong bộ lọc khí thải ô tô."],
            [59, "Pr", "Prazeodim", "Praseodymium", "140.91", "lanthanide", 6, "Họ Lanthanide", 5, 9, "Rắn", "[Xe] 4f³ 6s²", "Kim loại đất hiếm màu bạc mềm. Dùng tạo hợp kim cường độ cao cho động cơ máy bay, nam châm vĩnh cửu mạnh và chế tạo kính bảo hộ thợ thổi thủy tinh nhờ lọc tia hồng ngoại/vàng."],
            [60, "Nd", "Neodim", "Neodymium", "144.24", "lanthanide", 6, "Họ Lanthanide", 6, 9, "Rắn", "[Xe] 4f⁴ 6s²", "Nổi tiếng toàn cầu với hợp kim Nd₂Fe₁₄B tạo ra nam châm vĩnh cửu mạnh nhất hiện nay. Không thể thiếu trong động cơ xe điện, tuabin gió, loa tai nghe và ổ cứng máy tính."],
            [61, "Pm", "Prometi", "Promethium", "145", "lanthanide", 6, "Họ Lanthanide", 7, 9, "Rắn", "[Xe] 4f⁵ 6s²", "Là nguyên tố duy nhất trong họ Lanthanide hoàn toàn phóng xạ và cực kỳ hiếm trong tự nhiên. Dùng chế tạo pin hạt nhân siêu nhỏ cho tàu thăm dò vũ trụ và sơn phát quang."],
            [62, "Sm", "Samari", "Samarium", "150.36", "lanthanide", 6, "Họ Lanthanide", 8, 9, "Rắn", "[Xe] 4f⁶ 6s²", "Dùng chế tạo nam châm Samari-Coban (SmCo) chịu được nhiệt độ rất cao mà không mất từ tính (dùng trong tên lửa, hàng không) và đồng vị Sm-153 điều trị giảm đau ung thư xương."],
            [63, "Eu", "Europi", "Europium", "151.96", "lanthanide", 6, "Họ Lanthanide", 9, 9, "Rắn", "[Xe] 4f⁷ 6s²", "Kim loại đất hiếm hoạt động hóa học mạnh nhất. Là chất phát quang màu đỏ và xanh lam không thể thiếu trong màn hình TV, đèn huỳnh quang tiết kiệm điện và mực chống làm giả tiền Euro."],
            [64, "Gd", "Gadolini", "Gadolinium", "157.25", "lanthanide", 6, "Họ Lanthanide", 10, 9, "Rắn", "[Xe] 4f⁷ 5d¹ 6s²", "Có tính thuận từ rất mạnh và khả năng bắt neutron nhiệt cao nhất trong các nguyên tố bền. Được tiêm làm thuốc tương phản từ (chất cản từ) giúp tăng độ nét hình ảnh chụp MRI."],
            [65, "Tb", "Terbi", "Terbium", "158.93", "lanthanide", 6, "Họ Lanthanide", 11, 9, "Rắn", "[Xe] 4f⁹ 6s²", "Kim loại đất hiếm mềm màu bạc. Tạo ra ánh sáng phát quang màu xanh lục rực rỡ trong màn hình thiết bị điện tử và dùng trong hợp kim từ giảo Terfenol-D cho cảm biến sóng âm sonar."],
            [66, "Dy", "Disprozi", "Dysprosium", "162.50", "lanthanide", 6, "Họ Lanthanide", 12, 9, "Rắn", "[Xe] 4f¹⁰ 6s²", "Được pha thêm vào nam châm Neodymium để giúp nam châm giữ được từ tính ở nhiệt độ vận hành cao bên trong động cơ xe điện và máy phát điện tuabin gió."],
            [67, "Ho", "Honmi", "Holmium", "164.93", "lanthanide", 6, "Họ Lanthanide", 13, 9, "Rắn", "[Xe] 4f¹¹ 6s²", "Sở hữu mômen từ tự nhiên lớn nhất trong tất cả các nguyên tố hóa học. Dùng để tập trung từ trường cực mạnh và làm laser y tế tán sỏi thận, phẫu thuật tuyến tiền liệt."],
            [68, "Er", "Erbi", "Erbium", "167.26", "lanthanide", 6, "Họ Lanthanide", 14, 9, "Rắn", "[Xe] 4f¹² 6s²", "Ion Er³⁺ khuếch đại tín hiệu ánh sáng hồng ngoại cực kỳ hiệu quả, là trái tim của bộ khuếch đại sợi quang (EDFA) giúp truyền tải internet tốc độ cao xuyên đại dương."],
            [69, "Tm", "Tuli", "Thulium", "168.93", "lanthanide", 6, "Họ Lanthanide", 15, 9, "Rắn", "[Xe] 4f¹³ 6s²", "Nguyên tố đất hiếm ít phổ biến thứ hai. Khi chiếu xạ trong lò phản ứng hạt nhân, nó phát ra tia X mềm nên được dùng làm nguồn phát tia X di động gọn nhẹ trong y tế và công nghiệp."],
            [70, "Yb", "Yterbi", "Ytterbium", "173.05", "lanthanide", 6, "Họ Lanthanide", 16, 9, "Rắn", "[Xe] 4f¹⁴ 6s²", "Dùng làm chất pha tạp trong laser sợi quang công suất lớn dùng cắt hàn công nghiệp, đồng hồ nguyên tử mạng quang học thế hệ mới và cải thiện độ bền thép không gỉ."],
            [71, "Lu", "Luteti", "Lutetium", "174.97", "lanthanide", 6, "Họ Lanthanide", 17, 9, "Rắn", "[Xe] 4f¹⁴ 5d¹ 6s²", "Nguyên tố cuối cùng, nặng nhất và cứng nhất trong họ Lanthanide. Dùng làm chất xúc tác lọc hóa dầu, tinh thể nhấp nháy trong máy quét y tế PET và đồng vị Lu-177 điều trị ung thư."],
            // Tiếp tục Chu kỳ 6
            [72, "Hf", "Hafni", "Hafnium", "178.49", "transition-metal", 6, "4 (IVB)", 4, 6, "Rắn", "[Xe] 4f¹⁴ 5d² 6s²", "Trái ngược với Zirconi, Hafni hấp thụ neutron cực mạnh nên dùng làm thanh điều khiển trong lò phản ứng hạt nhân tàu ngầm và làm lớp cách điện cổng trong vi xử lý bán dẫn siêu nhỏ."],
            [73, "Ta", "Tantan", "Tantalum", "180.95", "transition-metal", 6, "5 (VB)", 5, 6, "Rắn", "[Xe] 4f¹⁴ 5d³ 6s²", "Kim loại màu xám xanh chống ăn mòn axit gần như tuyệt đối và tương thích hoàn hảo với cơ thể người. Dùng làm tụ điện tantan siêu nhỏ trong smartphone và dụng cụ phẫu thuật cấy ghép."],
            [74, "W", "Vonfram", "Tungsten", "183.84", "transition-metal", 6, "6 (VIB)", 6, 6, "Rắn", "[Xe] 4f¹⁴ 5d⁴ 6s²", "Có điểm nóng chảy cao nhất trong tất cả các kim loại nguyên chất (3,422°C). Dùng làm dây tóc bóng đèn, điện cực hàn TIG, hợp kim siêu cứng Vonfram cacbua (mũi khoan, dao cắt) và xuyên giáp."],
            [75, "Re", "Reni", "Rhenium", "186.21", "transition-metal", 6, "7 (VIIB)", 7, 6, "Rắn", "[Xe] 4f¹⁴ 5d⁵ 6s²", "Một trong những nguyên tố hiếm nhất trong vỏ Trái Đất với điểm nóng chảy đứng thứ 3 (3,186°C). Dùng chế tạo siêu hợp kim cho cánh tuabin động cơ phản lực và chất xúc tác sản xuất xăng không chì."],
            [76, "Os", "Osimi", "Osmium", "190.23", "transition-metal", 6, "8 (VIIIB)", 8, 6, "Rắn", "[Xe] 4f¹⁴ 5d⁶ 6s²", "Là nguyên tố tự nhiên có khối lượng riêng lớn nhất (nặng nhất: 22.59 g/cm³, gấp đôi chì). Hợp kim của osimi siêu cứng, dùng làm ngòi bút máy cao cấp, kim máy quay đĩa và tiếp điểm điện."],
            [77, "Ir", "Iridi", "Iridium", "192.22", "transition-metal", 6, "9 (VIIIB)", 9, 6, "Rắn", "[Xe] 4f¹⁴ 5d⁷ 6s²", "Kim loại chống ăn mòn tốt nhất được biết đến (không bị hòa tan kể cả trong nước cường toan). Dùng làm bugi đánh lửa tuổi thọ cao, nồi nấu tinh thể ở nhiệt độ cực cao và dấu vết tầng địa chất khủng long."],
            [78, "Pt", "Bạch kim (Platin)", "Platinum", "195.08", "transition-metal", 6, "10 (VIIIB)", 10, 6, "Rắn", "[Xe] 4f¹⁴ 5d⁹ 6s¹", "Kim loại quý hiếm, nặng, dẻo và trơ về mặt hóa học. Được dùng làm trang sức cao cấp, bộ xúc tác xử lý khí thải ô tô, điện cực pin nhiên liệu hiđro và thuốc hóa trị ung thư (Cisplatin)."],
            [79, "Au", "Vàng", "Gold", "196.97", "transition-metal", 6, "11 (IB)", 11, 6, "Rắn", "[Xe] 4f¹⁴ 5d¹⁰ 6s¹", "Kim loại quý có màu vàng óng đặc trưng, không bao giờ bị xỉn màu hay gỉ sét, dát mỏng được tới mức bán trong suốt. Ngoài làm trang sức và dự trữ tài chính, vàng dùng làm chân kết nối vi mạch và phủ kính tàu vũ trụ."],
            [80, "Hg", "Thủy ngân", "Mercury", "200.59", "transition-metal", 6, "12 (IIB)", 12, 6, "Lỏng", "[Xe] 4f¹⁴ 5d¹⁰ 6s²", "Là kim loại duy nhất tồn tại ở thể lỏng ở nhiệt độ phòng. Từng dùng rộng rãi trong nhiệt kế, huyết áp kế và đèn huỳnh quang; hiện đang được thay thế dần do độc tính thần kinh cao."],
            [81, "Tl", "Tali", "Thallium", "204.38", "post-transition", 6, "13 (IIIA)", 13, 6, "Rắn", "[Xe] 4f¹⁴ 5d¹⁰ 6s² 6p¹", "Kim loại mềm màu xám trông giống chì nhưng cực kỳ độc hại. Hợp chất của tali dùng trong cảm biến hồng ngoại, thủy tinh chiết suất cao và đồng vị Tl-201 dùng chẩn đoán bệnh tim mạch."],
            [82, "Pb", "Chì", "Lead", "207.2", "post-transition", 6, "14 (IVA)", 14, 6, "Rắn", "[Xe] 4f¹⁴ 5d¹⁰ 6s² 6p²", "Kim loại nặng, mềm, dễ uốn và hấp thụ bức xạ ion hóa rất tốt. Dùng chủ yếu trong ắc quy chì-axit cho ô tô, tấm chắn tia X trong bệnh viện và phòng thí nghiệm hạt nhân."],
            [83, "Bi", "Bitmut", "Bismuth", "208.98", "post-transition", 6, "15 (VA)", 15, 6, "Rắn", "[Xe] 4f¹⁴ 5d¹⁰ 6s² 6p³", "Kim loại nặng nhưng hầu như không độc hại, nổi tiếng với tinh thể bậc thang óng ánh bảy sắc cầu vồng. Dùng thay thế chì trong hợp kim hàn, đạn săn và làm thuốc chữa đau dạ dày (Pepto-Bismol)."],
            [84, "Po", "Poloni", "Polonium", "209", "metalloid", 6, "16 (VIA)", 16, 6, "Rắn", "[Xe] 4f¹⁴ 5d¹⁰ 6s² 6p⁴", "Nguyên tố phóng xạ mạnh được Marie và Pierre Curie phát hiện năm 1898 và đặt tên theo quê hương Ba Lan. Dùng làm nguồn nhiệt cho vệ tinh vũ trụ và chổi khử tĩnh điện công nghiệp."],
            [85, "At", "Astatin", "Astatine", "210", "halogen", 6, "17 (VIIA)", 17, 6, "Rắn", "[Xe] 4f¹⁴ 5d¹⁰ 6s² 6p⁵", "Nguyên tố tự nhiên hiếm nhất trên Trái Đất (ước tính toàn bộ vỏ Trái Đất chỉ chứa chưa đầy 1 gam tại một thời điểm). Đồng vị At-211 đang được nghiên cứu đầy hứa hẹn trong xạ trị ung thư nhắm trúng đích."],
            [86, "Rn", "Radon", "Radon", "222", "noble-gas", 6, "18 (VIIIA)", 18, 6, "Khí", "[Xe] 4f¹⁴ 5d¹⁰ 6s² 6p⁶", "Khí hiếm phóng xạ không màu, không mùi, sinh ra tự nhiên từ sự phân rã của urani trong đất đá. Có thể tích tụ trong tầng hầm nhà ở và là nguyên nhân gây ung thư phổi đứng thứ hai sau thuốc lá."],
            // Chu kỳ 7
            [87, "Fr", "Franxi", "Francium", "223", "alkali-metal", 7, "1 (IA)", 1, 7, "Rắn", "[Rn] 7s¹", "Kim loại kiềm phóng xạ cực kỳ không bền (chu kỳ bán rã dài nhất chỉ 22 phút). Chỉ tồn tại ở lượng vết cực nhỏ trong quặng urani và được dùng thuần túy cho nghiên cứu vật lý nguyên tử."],
            [88, "Ra", "Radi", "Radium", "226", "alkaline-earth", 7, "2 (IIA)", 2, 7, "Rắn", "[Rn] 7s²", "Kim loại kiềm thổ phóng xạ phát ánh sáng xanh mờ trong bóng tối, do vợ chồng Curie tìm ra. Xưa từng dùng làm sơn dạ quang mặt đồng hồ; nay đồng vị Ra-223 dùng điều trị ung thư di căn xương."],
            // Họ Actinide (89 - 103)
            [89, "Ac", "Actini", "Actinium", "227", "actinide", 7, "Họ Actinide", 3, 10, "Rắn", "[Rn] 6d¹ 7s²", "Nguyên tố mở đầu họ Actinide, phóng xạ mạnh gấp 150 lần Radi nên phát ánh sáng xanh lam nhạt. Đồng vị Ac-225 là nguồn phát hạt alpha đầy tiềm năng trong điều trị ung thư."],
            [90, "Th", "Thori", "Thorium", "232.04", "actinide", 7, "Họ Actinide", 4, 10, "Rắn", "[Rn] 6d² 7s²", "Kim loại phóng xạ yếu nhưng phổ biến gấp 3-4 lần Urani trong vỏ Trái Đất. Là nhiên liệu hạt nhân thay thế an toàn và sạch hơn (lò phản ứng muối nóng chảy Thori) và dùng trong hợp kim magie chịu nhiệt."],
            [91, "Pa", "Protactini", "Protactinium", "231.04", "actinide", 7, "Họ Actinide", 5, 10, "Rắn", "[Rn] 5f² 6d¹ 7s²", "Kim loại actinide màu xám bạc sáng bóng, phóng xạ mạnh và cực kỳ hiếm gặp trong tự nhiên. Hiện nay chủ yếu được chiết xuất từ chất thải hạt nhân để phục vụ nghiên cứu khoa học cơ bản."],
            [92, "U", "Urani", "Uranium", "238.03", "actinide", 7, "Họ Actinide", 6, 10, "Rắn", "[Rn] 5f³ 6d¹ 7s²", "Nguyên tố nặng nhất tồn tại với lượng đáng kể trong tự nhiên. Đồng vị U-235 có khả năng phân hạch dây chuyền, là nguồn nhiên liệu chính cho các nhà máy điện hạt nhân trên toàn thế giới."],
            [93, "Np", "Neptuni", "Neptunium", "237", "actinide", 7, "Họ Actinide", 7, 10, "Rắn", "[Rn] 5f⁴ 6d¹ 7s²", "Nguyên tố siêu urani đầu tiên được tổng hợp nhân tạo (năm 1940), đặt tên theo sao Hải Vương (Neptune). Dùng làm tiền chất sản xuất Plutoni-238 cho tàu vũ trụ và thiết bị phát hiện neutron."],
            [94, "Pu", "Plutoni", "Plutonium", "244", "actinide", 7, "Họ Actinide", 8, 10, "Rắn", "[Rn] 5f⁶ 7s²", "Nguyên tố phóng xạ nặng màu xám bạc. Đồng vị Pu-239 dùng trong lò phản ứng hạt nhân; trong khi Pu-238 sinh nhiệt ổn định nên dùng làm pin hạt nhân (RTG) cho tàu thăm dò Voyager, Curiosity và Perseverance trên sao Hỏa."],
            [95, "Am", "Americi", "Americium", "243", "actinide", 7, "Họ Actinide", 9, 10, "Rắn", "[Rn] 5f⁷ 7s²", "Nguyên tố tổng hợp quen thuộc nhất trong đời sống hằng ngày: một lượng siêu nhỏ Americi-241 được đặt bên trong các đầu báo khói gia đình để ion hóa không khí và phát hiện khói cháy."],
            [96, "Cm", "Curi", "Curium", "247", "actinide", 7, "Họ Actinide", 10, 10, "Rắn", "[Rn] 5f⁷ 6d¹ 7s²", "Đặt theo tên Marie và Pierre Curie. Phóng xạ mạnh đến mức tự phát sáng đỏ tía trong bóng tối. Dùng làm nguồn phát tia alpha trong máy quang phổ phân tích thành phần đất đá trên các robot thám hiểm sao Hỏa."],
            [97, "Bk", "Berkeli", "Berkelium", "247", "actinide", 7, "Họ Actinide", 11, 10, "Rắn", "[Rn] 5f⁹ 7s²", "Được tổng hợp lần đầu tại Đại học California, Berkeley (Mỹ). Chỉ được sản xuất với lượng tính bằng miligam trong lò phản ứng hạt nhân, đóng vai trò bia bắn phá để tổng hợp các nguyên tố siêu nặng như Tennessine."],
            [98, "Cf", "Californi", "Californium", "251", "actinide", 7, "Họ Actinide", 12, 10, "Rắn", "[Rn] 5f¹⁰ 7s²", "Đồng vị Cf-252 là nguồn phát neutron cực mạnh (1 microgam phát ra 170 triệu neutron mỗi phút). Dùng để khởi động lò phản ứng hạt nhân, quét phát hiện mìn, kiểm tra mối hàn máy bay và xạ trị ung thư."],
            [99, "Es", "Einsteini", "Einsteinium", "252", "actinide", 7, "Họ Actinide", 13, 10, "Rắn", "[Rn] 5f¹¹ 7s²", "Được phát hiện trong tàn dư vụ thử bom nhiệt hạch đầu tiên năm 1952 và đặt theo tên nhà vật lý Albert Einstein. Dùng để nghiên cứu tính chất hóa học của các nguyên tố siêu nặng."],
            [100, "Fm", "Fecmi", "Fermium", "257", "actinide", 7, "Họ Actinide", 14, 10, "Rắn", "[Rn] 5f¹² 7s²", "Đặt theo tên nhà vật lý Enrico Fermi. Đây là nguyên tố nặng nhất có thể được tạo ra bằng cách bắn phá neutron vào các nguyên tố nhẹ hơn; chưa từng được điều chế ở dạng kim loại nguyên chất nhìn thấy được."],
            [101, "Md", "Mendelevi", "Mendelevium", "258", "actinide", 7, "Họ Actinide", 15, 10, "Rắn", "[Rn] 5f¹³ 7s²", "Đặt theo tên Dmitri Mendeleev — cha đẻ của Bảng tuần hoàn hóa học. Được tổng hợp bằng máy gia tốc hạt từ từng nguyên tử một và chỉ dùng trong nghiên cứu khoa học."],
            [102, "No", "Nobeli", "Nobelium", "259", "actinide", 7, "Họ Actinide", 16, 10, "Rắn", "[Rn] 5f¹⁴ 7s²", "Đặt theo tên Alfred Nobel (nhà phát minh thuốc nổ và người sáng lập giải Nobel). Là nguyên tố tổng hợp có chu kỳ bán rã ngắn, chỉ tồn tại trong các phòng thí nghiệm hạt nhân."],
            [103, "Lr", "Lorenxi", "Lawrencium", "266", "actinide", 7, "Họ Actinide", 17, 10, "Rắn", "[Rn] 5f¹⁴ 7s² 7p¹", "Nguyên tố cuối cùng của họ Actinide, đặt theo tên Ernest Lawrence (nhà phát minh máy gia tốc Cyclotron). Chỉ được tạo ra với số lượng vài nguyên tử trong các thí nghiệm vật lý hạt nhân."],
            // Các nguyên tố siêu nặng Chu kỳ 7 (104 - 118)
            [104, "Rf", "Rutherfordi", "Rutherfordium", "267", "transition-metal", 7, "4 (IVB)", 4, 7, "Nhân tạo", "[Rn] 5f¹⁴ 6d² 7s²", "Nguyên tố siêu nặng đầu tiên sau họ Actinide, đặt theo tên nhà vật lý Ernest Rutherford. Tất cả các đồng vị đều phóng xạ mạnh với chu kỳ bán rã từ vài mili-giây đến hơn 1 giờ."],
            [105, "Db", "Dubni", "Dubnium", "268", "transition-metal", 7, "5 (VB)", 5, 7, "Nhân tạo", "[Rn] 5f¹⁴ 6d³ 7s²", "Đặt theo tên thị trấn Dubna (Nga), nơi đặt Viện Liên hiệp Nghiên cứu Hạt nhân (JINR) nổi tiếng. Chỉ dùng cho mục đích nghiên cứu hóa học nguyên tố siêu nặng."],
            [106, "Sg", "Seaborgi", "Seaborgium", "269", "transition-metal", 7, "6 (VIB)", 6, 7, "Nhân tạo", "[Rn] 5f¹⁴ 6d⁴ 7s²", "Đặt theo tên nhà hóa học Glenn T. Seaborg — người đầu tiên được đặt tên cho một nguyên tố hóa học khi vẫn còn sống. Tính chất hóa học tương tự Vonfram và Molipden."],
            [107, "Bh", "Bohri", "Bohrium", "270", "transition-metal", 7, "7 (VIIB)", 7, 7, "Nhân tạo", "[Rn] 5f¹⁴ 6d⁵ 7s²", "Đặt theo tên nhà vật lý Đan Mạch Niels Bohr (người đặt nền móng cho mô hình nguyên tử lượng tử). Đồng vị bền nhất Bh-270 có chu kỳ bán rã khoảng 61 giây."],
            [108, "Hs", "Hassi", "Hassium", "269", "transition-metal", 7, "8 (VIIIB)", 8, 7, "Nhân tạo", "[Rn] 5f¹⁴ 6d⁶ 7s²", "Đặt theo tên bang Hessen (Đức), nơi tọa lạc trung tâm nghiên cứu ion nặng GSI tại Darmstadt. Về mặt lý thuyết, Hassi là kim loại có khối lượng riêng cực lớn (có thể tới 40.7 g/cm³)."],
            [109, "Mt", "Meitneri", "Meitnerium", "278", "unknown", 7, "9 (VIIIB)", 9, 7, "Nhân tạo", "[Rn] 5f¹⁴ 6d⁷ 7s²", "Đặt theo tên nhà vật lý nữ Lise Meitner — người đồng phát hiện hiện tượng phân hạch hạt nhân. Nguyên tố nhân tạo cực kỳ không bền, chu kỳ bán rã chỉ vài giây."],
            [110, "Ds", "Darmstadti", "Darmstadtium", "281", "unknown", 7, "10 (VIIIB)", 10, 7, "Nhân tạo", "[Rn] 5f¹⁴ 6d⁸ 7s²", "Được tổng hợp năm 1994 tại thành phố Darmstadt (Đức) bằng cách bắn phá hạt nhân chì bằng ion niken. Chỉ tồn tại trong tích tắc rồi phân rã alpha."],
            [111, "Rg", "Roentgeni", "Roentgenium", "282", "unknown", 7, "11 (IB)", 11, 7, "Nhân tạo", "[Rn] 5f¹⁴ 6d⁹ 7s²", "Đặt theo tên Wilhelm Röntgen — nhà vật lý phát hiện ra tia X. Nằm cùng cột với Đồng, Bạc, Vàng nên được dự đoán có màu ánh kim đẹp mắt nếu tồn tại đủ lâu."],
            [112, "Cn", "Copernixi", "Copernicium", "285", "unknown", 7, "12 (IIB)", 12, 7, "Nhân tạo", "[Rn] 5f¹⁴ 6d¹⁰ 7s²", "Đặt theo tên nhà thiên văn học Nicolaus Copernicus. Do hiệu ứng tương đối tính của lớp vỏ electron, Copernixi được dự đoán là kim loại dễ bay hơi ở nhiệt độ phòng giống như thủy ngân."],
            [113, "Nh", "Nihoni", "Nihonium", "286", "unknown", 7, "13 (IIIA)", 13, 7, "Nhân tạo", "[Rn] 5f¹⁴ 6d¹⁰ 7s² 7p¹", "Là nguyên tố đầu tiên được phát hiện tại châu Á (viện RIKEN, Nhật Bản) và đặt tên theo 'Nihon' (tên tiếng Nhật của nước Nhật)."],
            [114, "Fl", "Flerovi", "Flerovium", "289", "unknown", 7, "14 (IVA)", 14, 7, "Nhân tạo", "[Rn] 5f¹⁴ 6d¹⁰ 7s² 7p²", "Đặt theo tên Phòng thí nghiệm Phản ứng Hạt nhân Flerov (Nga). Nằm gần 'đảo bền vững' lý thuyết của vật lý hạt nhân, thể hiện tính trơ hóa học gần giống khí hiếm."],
            [115, "Mc", "Moscovi", "Moscovium", "290", "unknown", 7, "15 (VA)", 15, 7, "Nhân tạo", "[Rn] 5f¹⁴ 6d¹⁰ 7s² 7p³", "Đặt theo tên vùng Moscow (Nga) nơi diễn ra các thí nghiệm tổng hợp thành công vào năm 2003. Chỉ tồn tại khoảng vài trăm mili-giây trước khi phân rã thành Nihoni."],
            [116, "Lv", "Livermori", "Livermorium", "293", "unknown", 7, "16 (VIA)", 16, 7, "Nhân tạo", "[Rn] 5f¹⁴ 6d¹⁰ 7s² 7p⁴", "Đặt theo tên Phòng thí nghiệm Quốc gia Lawrence Livermore (California, Mỹ) để vinh danh sự hợp tác Mỹ - Nga trong việc khám phá các nguyên tố siêu nặng."],
            [117, "Ts", "Tennessine", "Tennessine", "294", "unknown", 7, "17 (VIIA)", 17, 7, "Nhân tạo", "[Rn] 5f¹⁴ 6d¹⁰ 7s² 7p⁵", "Là nguyên tố được tổng hợp gần đây nhất (năm 2010), đặt theo tên bang Tennessee (Mỹ) nơi có Phòng thí nghiệm Quốc gia Oak Ridge cung cấp vật liệu bia Berkeli."],
            [118, "Og", "Oganesson", "Oganesson", "294", "unknown", 7, "18 (VIIIA)", 18, 7, "Nhân tạo", "[Rn] 5f¹⁴ 6d¹⁰ 7s² 7p⁶", "Nguyên tố nặng nhất trong Bảng tuần hoàn hiện nay, đặt theo tên nhà vật lý hạt nhân Yuri Oganessian. Dù nằm ở cột khí hiếm, hiệu ứng tương đối tính khiến nó được dự đoán là chất rắn ở điều kiện thường."]
        ];

        // Chuyển đổi dữ liệu thô thành mảng đối tượng có cấu trúc rõ ràng
        const ELEMENTS = RAW_ELEMENTS.map(item => ({
            z: item[0],
            symbol: item[1],
            nameVi: item[2],
            nameEn: item[3],
            mass: item[4],
            category: item[5],
            period: item[6],
            group: item[7],
            col: item[8],
            row: item[9],
            state: item[10],
            config: item[11],
            description: item[12]
        }));

        // Biến trạng thái ứng dụng
        let activeCategory = 'all';
        let activeState = 'all';
        let searchQuery = '';
        let currentModalZ = null;

        // Tham chiếu các phần tử DOM
        const periodicGrid = document.getElementById('periodicGrid');
        const categoryLegend = document.getElementById('categoryLegend');
        const searchInput = document.getElementById('searchInput');
        const clearSearchBtn = document.getElementById('clearSearch');
        const stateFilter = document.getElementById('stateFilter');
        const resetFiltersBtn = document.getElementById('resetFilters');
        const filterStatusText = document.getElementById('filterStatusText');
        const elementModal = document.getElementById('elementModal');

        /**
         * Hàm chuẩn hóa chuỗi tiếng Việt không dấu để tìm kiếm thông minh
         */
        function normalizeText(str) {
            return str.toLowerCase()
                .normalize('NFD')
                .replace(/[\u0300-\u036f]/g, '')
                .replace(/đ/g, 'd')
                .trim();
        }

        /**
         * Tính toán phân bố số electron trên từng lớp (K, L, M, N, O, P, Q)
         */
        function getElectronShells(z) {
            // Bảng phân bố lớp vỏ chuẩn cho 118 nguyên tố
            const standardShells = {
                1:[1],2:[2],
                3:[2,1],4:[2,2],5:[2,3],6:[2,4],7:[2,5],8:[2,6],9:[2,7],10:[2,8],
                11:[2,8,1],12:[2,8,2],13:[2,8,3],14:[2,8,4],15:[2,8,5],16:[2,8,6],17:[2,8,7],18:[2,8,8],
                19:[2,8,8,1],20:[2,8,8,2],21:[2,8,9,2],22:[2,8,10,2],23:[2,8,11,2],24:[2,8,13,1],25:[2,8,13,2],26:[2,8,14,2],27:[2,8,15,2],28:[2,8,16,2],29:[2,8,18,1],30:[2,8,18,2],31:[2,8,18,3],32:[2,8,18,4],33:[2,8,18,5],34:[2,8,18,6],35:[2,8,18,7],36:[2,8,18,8],
                37:[2,8,18,8,1],38:[2,8,18,8,2],39:[2,8,18,9,2],40:[2,8,18,10,2],41:[2,8,18,12,1],42:[2,8,18,13,1],43:[2,8,18,13,2],44:[2,8,18,15,1],45:[2,8,18,16,1],46:[2,8,18,18],47:[2,8,18,18,1],48:[2,8,18,18,2],49:[2,8,18,18,3],50:[2,8,18,18,4],51:[2,8,18,18,5],52:[2,8,18,18,6],53:[2,8,18,18,7],54:[2,8,18,18,8],
                55:[2,8,18,18,8,1],56:[2,8,18,18,8,2],57:[2,8,18,18,9,2],58:[2,8,18,19,9,2],59:[2,8,18,21,8,2],60:[2,8,18,22,8,2],61:[2,8,18,23,8,2],62:[2,8,18,24,8,2],63:[2,8,18,25,8,2],64:[2,8,18,25,9,2],65:[2,8,18,27,8,2],66:[2,8,18,28,8,2],67:[2,8,18,29,8,2],68:[2,8,18,30,8,2],69:[2,8,18,31,8,2],70:[2,8,18,32,8,2],71:[2,8,18,32,9,2],72:[2,8,18,32,10,2],73:[2,8,18,32,11,2],74:[2,8,18,32,12,2],75:[2,8,18,32,13,2],76:[2,8,18,32,14,2],77:[2,8,18,32,15,2],78:[2,8,18,32,17,1],79:[2,8,18,32,18,1],80:[2,8,18,32,18,2],81:[2,8,18,32,18,3],82:[2,8,18,32,18,4],83:[2,8,18,32,18,5],84:[2,8,18,32,18,6],85:[2,8,18,32,18,7],86:[2,8,18,32,18,8],
                87:[2,8,18,32,18,8,1],88:[2,8,18,32,18,8,2],89:[2,8,18,32,18,9,2],90:[2,8,18,32,18,10,2],91:[2,8,18,32,20,9,2],92:[2,8,18,32,21,9,2],93:[2,8,18,32,22,9,2],94:[2,8,18,32,24,8,2],95:[2,8,18,32,25,8,2],96:[2,8,18,32,25,9,2],97:[2,8,18,32,27,8,2],98:[2,8,18,32,28,8,2],99:[2,8,18,32,29,8,2],100:[2,8,18,32,30,8,2],101:[2,8,18,32,31,8,2],102:[2,8,18,32,32,8,2],103:[2,8,18,32,32,8,3],104:[2,8,18,32,32,10,2],105:[2,8,18,32,32,11,2],106:[2,8,18,32,32,12,2],107:[2,8,18,32,32,13,2],108:[2,8,18,32,32,14,2],109:[2,8,18,32,32,15,2],110:[2,8,18,32,32,16,2],111:[2,8,18,32,32,17,2],112:[2,8,18,32,32,18,2],113:[2,8,18,32,32,18,3],114:[2,8,18,32,32,18,4],115:[2,8,18,32,32,18,5],116:[2,8,18,32,32,18,6],117:[2,8,18,32,32,18,7],118:[2,8,18,32,32,18,8]
            };
            return (standardShells[z] || []).join(', ');
        }

        /**
         * Xác định khối phân lớp (Block s, p, d, f)
         */
        function getElementBlock(el) {
            if (el.category === 'lanthanide' || el.category === 'actinide') return 'Khối f';
            if (el.col === 1 || el.col === 2 || el.z === 2) return 'Khối s';
            if (el.col >= 13 && el.col <= 18) return 'Khối p';
            return 'Khối d';
        }

        /**
         * Render thanh chú giải & lọc nhóm nguyên tố
         */
        function renderCategoryLegend() {
            let html = `
                <button data-cat="all" class="cat-btn px-2.5 py-1 rounded-lg text-xs font-semibold transition flex items-center gap-1.5 border ${activeCategory === 'all' ? 'bg-slate-800 text-white dark:bg-white dark:text-slate-900 border-transparent shadow-sm' : 'bg-slate-100 dark:bg-slate-800/70 text-slate-600 dark:text-slate-300 border-slate-200 dark:border-slate-700 hover:bg-slate-200 dark:hover:bg-slate-700'}">
                    <span>Tất cả (118)</span>
                </button>
            `;

            Object.entries(CATEGORIES).forEach(([key, info]) => {
                const isActive = activeCategory === key;
                html += `
                    <button data-cat="${key}" class="cat-btn px-2.5 py-1 rounded-lg text-xs font-medium transition flex items-center gap-1.5 border ${isActive ? 'ring-2 ring-indigo-500 font-bold bg-white dark:bg-slate-800 border-indigo-500 text-slate-900 dark:text-white shadow-sm' : 'bg-white/60 dark:bg-slate-800/50 text-slate-700 dark:text-slate-300 border-slate-200 dark:border-slate-700/80 hover:bg-white dark:hover:bg-slate-800'}">
                        <span class="w-2.5 h-2.5 rounded-full ${info.dotColor}"></span>
                        <span>${info.name}</span>
                    </button>
                `;
            });

            categoryLegend.innerHTML = html;

            // Gắn sự kiện click cho các nút lọc nhóm
            document.querySelectorAll('.cat-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    const selectedCat = btn.getAttribute('data-cat');
                    activeCategory = (activeCategory === selectedCat && selectedCat !== 'all') ? 'all' : selectedCat;
                    renderCategoryLegend();
                    applyFilters();
                });
            });
        }

        /**
         * Render toàn bộ lưới Bảng tuần hoàn 118 nguyên tố
         */
        function renderPeriodicTable() {
            const fragment = document.createDocumentFragment();

            // Render nhãn số thứ tự Chu kỳ (1 -> 7) ở bên trái
            for (let p = 1; p <= 7; p++) {
                const periodLabel = document.createElement('div');
                periodLabel.style.gridRow = p;
                periodLabel.style.gridColumn = 1;
                periodLabel.className = 'pointer-events-none flex items-center justify-start -ml-3 text-[10px] font-bold text-slate-400 dark:text-slate-600';
                periodLabel.textContent = p;
                fragment.appendChild(periodLabel);
            }

            // Ô đánh dấu vị trí Họ Lanthanide (57-71) ở hàng 6, cột 3
            const laPlaceholder = document.createElement('div');
            laPlaceholder.style.gridRow = 6;
            laPlaceholder.style.gridColumn = 3;
            laPlaceholder.className = 'rounded-lg border border-dashed border-fuchsia-400/80 dark:border-fuchsia-600/70 bg-fuchsia-50/40 dark:bg-fuchsia-950/30 flex flex-col items-center justify-center p-1 text-center cursor-pointer hover:bg-fuchsia-100/70 dark:hover:bg-fuchsia-900/50 transition';
            laPlaceholder.innerHTML = `
                <span class="text-[10px] font-mono font-bold text-fuchsia-700 dark:text-fuchsia-300">57–71</span>
                <span class="text-[10px] font-semibold text-fuchsia-800 dark:text-fuchsia-200 leading-tight mt-0.5">Lanthanide</span>
            `;
            laPlaceholder.title = 'Nhấp để lọc Họ Lanthanide (57–71)';
            laPlaceholder.addEventListener('click', () => {
                activeCategory = activeCategory === 'lanthanide' ? 'all' : 'lanthanide';
                renderCategoryLegend();
                applyFilters();
            });
            fragment.appendChild(laPlaceholder);

            // Ô đánh dấu vị trí Họ Actinide (89-103) ở hàng 7, cột 3
            const acPlaceholder = document.createElement('div');
            acPlaceholder.style.gridRow = 7;
            acPlaceholder.style.gridColumn = 3;
            acPlaceholder.className = 'rounded-lg border border-dashed border-purple-400/80 dark:border-purple-600/70 bg-purple-50/40 dark:bg-purple-950/30 flex flex-col items-center justify-center p-1 text-center cursor-pointer hover:bg-purple-100/70 dark:hover:bg-purple-900/50 transition';
            acPlaceholder.innerHTML = `
                <span class="text-[10px] font-mono font-bold text-purple-700 dark:text-purple-300">89–103</span>
                <span class="text-[10px] font-semibold text-purple-800 dark:text-purple-200 leading-tight mt-0.5">Actinide</span>
            `;
            acPlaceholder.title = 'Nhấp để lọc Họ Actinide (89–103)';
            acPlaceholder.addEventListener('click', () => {
                activeCategory = activeCategory === 'actinide' ? 'all' : 'actinide';
                renderCategoryLegend();
                applyFilters();
            });
            fragment.appendChild(acPlaceholder);

            // Khoảng trống phân tách giữa bảng chính (hàng 1-7) và 2 hàng f-block (hàng 9-10)
            const spacer = document.createElement('div');
            spacer.style.gridRow = 8;
            spacer.style.gridColumn = '1 / span 18';
            spacer.className = 'h-3 flex items-center pl-14 text-[10px] font-semibold tracking-wider uppercase text-slate-400 dark:text-slate-500';
            spacer.innerHTML = '<span><i class="fa-solid fa-turn-down mr-1.5"></i>Các nguyên tố phân lớp f (Đất hiếm & Phóng xạ)</span>';
            fragment.appendChild(spacer);

            // Render từng thẻ nguyên tố (1 -> 118)
            ELEMENTS.forEach(el => {
                const catStyle = CATEGORIES[el.category] || CATEGORIES['unknown'];
                
                // Chấm chỉ thị trạng thái vật chất ở góc trên bên phải
                let stateDot = 'bg-emerald-500';
                if (el.state === 'Lỏng') stateDot = 'bg-blue-500';
                else if (el.state === 'Khí') stateDot = 'bg-amber-500';
                else if (el.state === 'Nhân tạo') stateDot = 'bg-purple-500';

                const card = document.createElement('button');
                card.type = 'button';
                card.id = `el-${el.z}`;
                card.style.gridColumn = el.col;
                card.style.gridRow = el.row;
                card.className = `element-card relative rounded-lg border p-1.5 flex flex-col justify-between text-left focus:outline-none focus:ring-2 focus:ring-indigo-500 ${catStyle.cardClass}`;
                card.setAttribute('aria-label', `${el.z} - ${el.nameVi} (${el.symbol})`);

                card.innerHTML = `
                    <div class="w-full flex items-center justify-between leading-none">
                        <span class="text-[10px] font-mono font-bold opacity-85">${el.z}</span>
                        <span class="w-1.5 h-1.5 rounded-full ${stateDot}" title="Trạng thái: ${el.state}"></span>
                    </div>
                    <div class="text-base sm:text-lg font-extrabold tracking-tight leading-tight my-0.5 text-center">
                        ${el.symbol}
                    </div>
                    <div class="w-full text-center leading-none">
                        <div class="text-[9.5px] font-semibold truncate w-full" title="${el.nameVi} (${el.nameEn})">
                            ${el.nameVi}
                        </div>
                        <div class="text-[8.5px] font-mono opacity-75 mt-0.5 truncate">
                            ${el.mass}
                        </div>
                    </div>
                `;

                card.addEventListener('click', () => openElementModal(el.z));
                fragment.appendChild(card);
            });

            periodicGrid.innerHTML = '';
            periodicGrid.appendChild(fragment);
        }

        /**
         * Áp dụng bộ lọc tìm kiếm, nhóm nguyên tố và trạng thái vật chất
         */
        function applyFilters() {
            const normQuery = normalizeText(searchQuery);
            let matchCount = 0;

            ELEMENTS.forEach(el => {
                const card = document.getElementById(`el-${el.z}`);
                if (!card) return;

                // Kiểm tra khớp nhóm nguyên tố
                const matchCat = (activeCategory === 'all' || el.category === activeCategory);

                // Kiểm tra khớp trạng thái
                const matchState = (activeState === 'all' || el.state === activeState);

                // Kiểm tra khớp từ khóa tìm kiếm (số hiệu, ký hiệu, tên tiếng Việt hoặc tiếng Anh)
                let matchSearch = true;
                if (normQuery !== '') {
                    const zStr = String(el.z);
                    const symNorm = normalizeText(el.symbol);
                    const nameViNorm = normalizeText(el.nameVi);
                    const nameEnNorm = normalizeText(el.nameEn);

                    matchSearch = (
                        zStr === normQuery ||
                        zStr.startsWith(normQuery) ||
                        symNorm.includes(normQuery) ||
                        nameViNorm.includes(normQuery) ||
                        nameEnNorm.includes(normQuery)
                    );
                }

                const isMatch = matchCat && matchState && matchSearch;
                if (isMatch) {
                    card.classList.remove('element-dimmed');
                    matchCount++;
                } else {
                    card.classList.add('element-dimmed');
                }
            });

            // Cập nhật thông báo trạng thái lọc
            if (activeCategory === 'all' && activeState === 'all' && normQuery === '') {
                filterStatusText.innerHTML = `Hiển thị toàn bộ <strong class="text-slate-700 dark:text-slate-200">118</strong> nguyên tố hóa học.`;
            } else {
                filterStatusText.innerHTML = `Tìm thấy <strong class="text-indigo-600 dark:text-indigo-400">${matchCount}</strong> / 118 nguyên tố phù hợp với bộ lọc.`;
            }
        }

        /**
         * Mở Modal hiển thị chi tiết nguyên tố theo số hiệu nguyên tử Z
         */
        function openElementModal(z) {
            const el = ELEMENTS.find(item => item.z === z);
            if (!el) return;

            currentModalZ = z;
            const catStyle = CATEGORIES[el.category] || CATEGORIES['unknown'];

            // Cập nhật màu nền Header của Modal
            const banner = document.getElementById('modalHeaderBanner');
            banner.className = `p-6 text-white relative overflow-hidden bg-gradient-to-br ${catStyle.bannerClass}`;

            // Điền thông tin vào các trường
            document.getElementById('modalBgSymbol').textContent = el.symbol;
            document.getElementById('modalAtomicNumber').textContent = el.z;
            document.getElementById('modalSymbol').textContent = el.symbol;
            document.getElementById('modalAtomicMass').textContent = el.mass;
            document.getElementById('modalCategoryBadge').textContent = catStyle.name;
            document.getElementById('modalNameVi').textContent = el.nameVi;
            document.getElementById('modalNameEn').textContent = `Tên quốc tế: ${el.nameEn}`;

            document.getElementById('modalZVal').textContent = el.z;
            document.getElementById('modalMassVal').textContent = `${el.mass} u`;
            document.getElementById('modalStateVal').textContent = el.state;
            document.getElementById('modalPeriodVal').textContent = `Chu kỳ ${el.period}`;
            document.getElementById('modalGroupVal').textContent = el.group.startsWith('Họ') ? el.group : `Nhóm ${el.group}`;
            document.getElementById('modalBlockVal').textContent = getElementBlock(el);

            document.getElementById('modalElectronConfig').textContent = el.config;
            document.getElementById('modalShellsVal').textContent = `Lớp vỏ e: ${getElectronShells(el.z)}`;
            document.getElementById('modalDescription').textContent = el.description;

            // Cập nhật nút điều hướng Trước / Tiếp
            const prevEl = ELEMENTS.find(item => item.z === z - 1);
            const nextEl = ELEMENTS.find(item => item.z === z + 1);
            const prevBtn = document.getElementById('prevElementBtn');
            const nextBtn = document.getElementById('nextElementBtn');

            if (prevEl) {
                prevBtn.disabled = false;
                prevBtn.classList.remove('opacity-40', 'cursor-not-allowed');
                document.getElementById('prevElementLabel').textContent = `${prevEl.z}. ${prevEl.nameVi} (${prevEl.symbol})`;
            } else {
                prevBtn.disabled = true;
                prevBtn.classList.add('opacity-40', 'cursor-not-allowed');
                document.getElementById('prevElementLabel').textContent = 'Đầu bảng';
            }

            if (nextEl) {
                nextBtn.disabled = false;
                nextBtn.classList.remove('opacity-40', 'cursor-not-allowed');
                document.getElementById('nextElementLabel').textContent = `${nextEl.z}. ${nextEl.nameVi} (${nextEl.symbol})`;
            } else {
                nextBtn.disabled = true;
                nextBtn.classList.add('opacity-40', 'cursor-not-allowed');
                document.getElementById('nextElementLabel').textContent = 'Cuối bảng';
            }

            // Hiển thị Modal
            elementModal.classList.remove('hidden');
            elementModal.classList.add('flex');
        }

        /**
         * Đóng Modal chi tiết
         */
        function closeElementModal() {
            elementModal.classList.add('hidden');
            elementModal.classList.remove('flex');
            currentModalZ = null;
        }

        /**
         * Khởi tạo các sự kiện tương tác
         */
        function initEvents() {
            // Tìm kiếm theo thời gian thực
            searchInput.addEventListener('input', (e) => {
                searchQuery = e.target.value;
                clearSearchBtn.classList.toggle('hidden', searchQuery === '');
                applyFilters();
            });

            // Xóa nhanh ô tìm kiếm
            clearSearchBtn.addEventListener('click', () => {
                searchInput.value = '';
                searchQuery = '';
                clearSearchBtn.classList.add('hidden');
                searchInput.focus();
                applyFilters();
            });

            // Lọc theo trạng thái vật chất
            stateFilter.addEventListener('change', (e) => {
                activeState = e.target.value;
                applyFilters();
            });

            // Đặt lại tất cả bộ lọc
            resetFiltersBtn.addEventListener('click', () => {
                activeCategory = 'all';
                activeState = 'all';
                searchQuery = '';
                searchInput.value = '';
                stateFilter.value = 'all';
                clearSearchBtn.classList.add('hidden');
                renderCategoryLegend();
                applyFilters();
            });

            // Chuyển đổi giao diện Sáng / Tối
            const toggleTheme = () => {
                document.documentElement.classList.toggle('dark');
            };
            document.getElementById('themeToggleDesktop').addEventListener('click', toggleTheme);
            document.getElementById('themeToggleMobile').addEventListener('click', toggleTheme);

            // Sự kiện Modal
            document.getElementById('closeModalBtn').addEventListener('click', closeElementModal);
            elementModal.addEventListener('click', (e) => {
                if (e.target === elementModal) closeElementModal();
            });

            document.getElementById('prevElementBtn').addEventListener('click', () => {
                if (currentModalZ && currentModalZ > 1) openElementModal(currentModalZ - 1);
            });

            document.getElementById('nextElementBtn').addEventListener('click', () => {
                if (currentModalZ && currentModalZ < 118) openElementModal(currentModalZ + 1);
            });

            // Phím tắt bàn phím (ESC để đóng Modal, Mũi tên Trái/Phải để chuyển nguyên tố)
            document.addEventListener('keydown', (e) => {
                if (!elementModal.classList.contains('hidden')) {
                    if (e.key === 'Escape') closeElementModal();
                    if (e.key === 'ArrowLeft' && currentModalZ > 1) openElementModal(currentModalZ - 1);
                    if (e.key === 'ArrowRight' && currentModalZ < 118) openElementModal(currentModalZ + 1);
                }
            });
        }

        // Khởi chạy ứng dụng khi tải trang
        window.addEventListener('DOMContentLoaded', () => {
            renderCategoryLegend();
            renderPeriodicTable();
            initEvents();
        });
    </script>
</body>
</html>
