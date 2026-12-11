
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Khám Phá 3D: Hóa Học & Toán Học</title>
    <!-- Tải Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Tải Google Fonts: Inter & JetBrains Mono cho công thức -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet">
    <!-- Tải Three.js và OrbitControls -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
    
    <style>
        body {
            font-family: 'Inter', sans-serif;
            margin: 0;
            overflow: hidden;
            background-color: #050814;
            color: #f8fafc;
            user-select: none;
        }
        .font-mono-code {
            font-family: 'JetBrains Mono', monospace;
        }
        /* Hiệu ứng kính mờ (Glassmorphism) */
        .glass-panel {
            background: rgba(15, 23, 42, 0.65);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.37);
        }
        /* Nút bấm hiệu ứng phát sáng */
        .btn-glow {
            transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .btn-glow:hover {
            transform: translateY(-2px);
            box-shadow: 0 0 15px rgba(56, 189, 248, 0.5);
        }
        .btn-active-chem {
            background: linear-gradient(135deg, #0284c7, #2563eb);
            border-color: #38bdf8;
            box-shadow: 0 0 20px rgba(2, 132, 199, 0.6);
        }
        .btn-active-math {
            background: linear-gradient(135deg, #9333ea, #db2777);
            border-color: #f472b6;
            box-shadow: 0 0 20px rgba(219, 39, 119, 0.6);
        }
        canvas {
            display: block;
            width: 100vw;
            height: 100vh;
            outline: none;
        }
        /* Tùy chỉnh thanh cuộn nhỏ nếu màn hình quá bé */
        ::-webkit-scrollbar {
            width: 4px;
            height: 4px;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(255,255,255,0.2);
            border-radius: 4px;
        }
    </style>
</head>
<body class="relative w-screen h-screen overflow-hidden">

    <!-- Container chứa Canvas 3D -->
    <div id="canvas-container" class="absolute inset-0 z-0"></div>

    <!-- Giao diện điều khiển phía trên (Header & Chuyển chế độ) -->
    <header class="absolute top-4 left-4 right-4 z-10 flex flex-col md:flex-row justify-between items-center gap-3 pointer-events-none">
        <!-- Tiêu đề -->
        <div class="glass-panel px-5 py-3 rounded-2xl pointer-events-auto flex items-center gap-3">
            <div class="w-3 h-3 rounded-full bg-cyan-400 animate-ping"></div>
            <div>
                <h1 class="text-lg md:text-xl font-bold bg-clip-text text-transparent bg-gradient-to-r from-cyan-400 via-blue-400 to-purple-400">
                    Vũ Trụ Tri Thức 3D
                </h1>
                <p class="text-xs text-slate-400">Tương tác trực quan Hóa học & Toán học</p>
            </div>
        </div>

        <!-- Bộ chuyển đổi 2 chế độ chính -->
        <div class="glass-panel p-1.5 rounded-2xl pointer-events-auto flex gap-2">
            <button id="mode-chem-btn" onclick="switchMode('chem')" class="btn-glow btn-active-chem px-4 py-2.5 rounded-xl font-semibold text-sm flex items-center gap-2 text-white border border-transparent">
                <!-- Icon Nguyên tử -->
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z"></path></svg>
                <span>Chế Độ Hóa Học</span>
            </button>
            <button id="mode-math-btn" onclick="switchMode('math')" class="btn-glow px-4 py-2.5 rounded-xl font-semibold text-sm flex items-center gap-2 text-slate-300 hover:text-white border border-transparent">
                <!-- Icon Toán học / Khối 3D -->
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 10l-2 1m0 0l-2-1m2 1v2.5M20 7l-2 1m2-1l-2-1m2 1v2.5M14 4l-2-1-2 1M4 7l2-1M4 7l2 1M4 7v2.5M12 21l-2-1m2 1l2-1m-2 1v-2.5M6 18l-2-1v-2.5M18 18l2-1v-2.5"></path></svg>
                <span>Chế Độ Toán Học</span>
            </button>
        </div>
    </header>

    <!-- Bảng thông tin chi tiết bên trái (Card thông tin) -->
    <aside id="info-panel" class="absolute top-28 md:top-24 left-4 z-10 w-[calc(100vw-2rem)] sm:w-80 glass-panel p-5 rounded-2xl transition-all duration-300 pointer-events-auto">
        <div class="flex justify-between items-start mb-2">
            <span id="info-badge" class="text-xs font-bold uppercase tracking-wider px-2.5 py-1 rounded-full bg-cyan-500/20 text-cyan-300 border border-cyan-500/30">
                Phân tử học
            </span>
            <button onclick="toggleInfo()" class="text-slate-400 hover:text-white text-xs underline sm:hidden">Thu gọn</button>
        </div>
        <div id="info-content">
            <h2 id="item-title" class="text-2xl font-bold text-white mb-1">Nước (H₂O)</h2>
            <div id="item-formula" class="font-mono-code text-sm text-cyan-400 bg-slate-900/80 px-3 py-1.5 rounded-lg border border-slate-700/50 inline-block mb-3">
                Công thức: H₂O | Góc: 104.5°
            </div>
            <p id="item-desc" class="text-sm text-slate-300 leading-relaxed mb-4">
                Phân tử phân cực hình chữ V gồm 1 nguyên tử Oxy (đỏ) liên kết cộng hóa trị với 2 nguyên tử Hydro (trắng).
            </p>
            
            <!-- Chú thích màu sắc động -->
            <div id="legend-box" class="border-t border-slate-700/60 pt-3 flex flex-wrap gap-3 text-xs text-slate-300">
                <!-- Sẽ được điền bằng JS -->
            </div>
        </div>
    </aside>

    <!-- Thanh công cụ điều khiển phía dưới -->
    <footer class="absolute bottom-4 left-4 right-4 z-10 flex flex-col items-center gap-3 pointer-events-none">
        
        <!-- Danh sách lựa chọn đối tượng (Sub-menu) -->
        <div id="sub-controls" class="glass-panel p-2 rounded-2xl pointer-events-auto flex flex-wrap justify-center gap-2 max-w-full overflow-x-auto">
            <!-- Các nút chọn phân tử hoặc hàm toán học sẽ được render ở đây -->
        </div>

        <!-- Các nút tiện ích chung: Tự xoay, Reset góc nhìn, Đổi kiểu hiển thị -->
        <div class="glass-panel px-4 py-2 rounded-full pointer-events-auto flex items-center gap-4 text-xs font-medium text-slate-300">
            <button id="btn-autorotate" onclick="toggleAutoRotate()" class="flex items-center gap-1.5 text-cyan-400 hover:text-cyan-300 transition">
                <svg class="w-4 h-4 animate-spin" style="animation-duration: 6s;" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"></path></svg>
                <span id="autorotate-text">Tự động xoay: BẬT</span>
            </button>
            <span class="text-slate-600">|</span>
            <button onclick="resetCamera()" class="flex items-center gap-1.5 hover:text-white transition">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"></path></svg>
                <span>Đặt lại góc nhìn</span>
            </button>
            <span class="hidden sm:inline text-slate-600">|</span>
            <span class="hidden sm:inline text-slate-400">🖱️ Kéo để xoay • Cuộn để thu phóng</span>
        </div>
    </footer>

    <script>
        /**
         * KHỞI TẠO HỆ THỐNG THREE.JS VÀ CÁC BIẾN TOÀN CỤC
         */
        let scene, camera, renderer, controls;
        let currentGroup; // Nhóm chứa đối tượng 3D hiện tại (Phân tử hoặc Đồ thị toán)
        let starField;    // Hệ thống hạt không gian nền
        let currentMode = 'chem'; // 'chem' hoặc 'math'
        let currentSubItem = 'h2o';
        let autoRotate = true;
        let clock = new THREE.Clock();
        let isInfoCollapsed = false;

        // Màu chuẩn CPK cho các nguyên tố hóa học
        const ELEMENT_COLORS = {
            H: { color: 0xffffff, radius: 0.45, name: 'Hydro (H)', hex: '#ffffff' },
            C: { color: 0x334155, radius: 0.75, name: 'Carbon (C)', hex: '#475569' },
            O: { color: 0xef4444, radius: 0.70, name: 'Oxy (O)', hex: '#ef4444' },
            N: { color: 0x3b82f6, radius: 0.72, name: 'Nitơ (N)', hex: '#3b82f6' }
        };

        // Dữ liệu Hóa học
        const CHEM_DATA = {
            h2o: {
                title: 'Nước (H₂O)',
                formula: 'Công thức: H₂O | Góc liên kết: 104.5°',
                desc: 'Phân tử phân cực có cấu trúc hình chữ V (gấp khúc). Hai cặp electron tự do trên nguyên tử Oxy đẩy hai liên kết O-H lại gần nhau tạo thành góc 104.5°.',
                elements: ['O', 'H'],
                atoms: [
                    { el: 'O', pos: [0, 0.3, 0] },
                    { el: 'H', pos: [-1.15, -0.55, 0] },
                    { el: 'H', pos: [1.15, -0.55, 0] }
                ],
                bonds: [
                    { from: 0, to: 1, order: 1 },
                    { from: 0, to: 2, order: 1 }
                ]
            },
            ch4: {
                title: 'Metan (CH₄)',
                formula: 'Công thức: CH₄ | Góc liên kết: 109.5°',
                desc: 'Hydrocarbon đơn giản nhất với cấu trúc tứ diện đều hoàn hảo. Nguyên tử Carbon lai hóa sp³ nằm ở tâm, 4 nguyên tử Hydro nằm ở 4 đỉnh tứ diện.',
                elements: ['C', 'H'],
                atoms: [
                    { el: 'C', pos: [0, 0, 0] },
                    { el: 'H', pos: [1.1, 1.1, 1.1] },
                    { el: 'H', pos: [-1.1, -1.1, 1.1] },
                    { el: 'H', pos: [-1.1, 1.1, -1.1] },
                    { el: 'H', pos: [1.1, -1.1, -1.1] }
                ],
                bonds: [
                    { from: 0, to: 1, order: 1 },
                    { from: 0, to: 2, order: 1 },
                    { from: 0, to: 3, order: 1 },
                    { from: 0, to: 4, order: 1 }
                ]
            },
            co2: {
                title: 'Carbon Dioxide (CO₂)',
                formula: 'Công thức: O=C=O | Góc liên kết: 180°',
                desc: 'Phân tử có cấu trúc thẳng hàng (đường thẳng). Nguyên tử Carbon ở giữa tạo hai liên kết đôi bền vững với hai nguyên tử Oxy ở hai phía.',
                elements: ['C', 'O'],
                atoms: [
                    { el: 'C', pos: [0, 0, 0] },
                    { el: 'O', pos: [-1.8, 0, 0] },
                    { el: 'O', pos: [1.8, 0, 0] }
                ],
                bonds: [
                    { from: 0, to: 1, order: 2 },
                    { from: 0, to: 2, order: 2 }
                ]
            },
            c6h6: {
                title: 'Benzen (C₆H₆)',
                formula: 'Công thức: C₆H₆ | Góc liên kết: 120°',
                desc: 'Vòng thơm phẳng lục giác đều đặc trưng trong hóa hữu cơ. Các liên kết đơn và đôi xen kẽ tạo nên hệ thống electron π liên hợp cực kỳ bền vững.',
                elements: ['C', 'H'],
                atoms: (() => {
                    const list = [];
                    const rC = 1.6;
                    const rH = 2.8;
                    for (let i = 0; i < 6; i++) {
                        const angle = (i * Math.PI) / 3;
                        list.push({ el: 'C', pos: [rC * Math.cos(angle), 0, rC * Math.sin(angle)] });
                    }
                    for (let i = 0; i < 6; i++) {
                        const angle = (i * Math.PI) / 3;
                        list.push({ el: 'H', pos: [rH * Math.cos(angle), 0, rH * Math.sin(angle)] });
                    }
                    return list;
                })(),
                bonds: [
                    { from: 0, to: 1, order: 2 },
                    { from: 1, to: 2, order: 1 },
                    { from: 2, to: 3, order: 2 },
                    { from: 3, to: 4, order: 1 },
                    { from: 4, to: 5, order: 2 },
                    { from: 5, to: 0, order: 1 },
                    { from: 0, to: 6, order: 1 },
                    { from: 1, to: 7, order: 1 },
                    { from: 2, to: 8, order: 1 },
                    { from: 3, to: 9, order: 1 },
                    { from: 4, to: 10, order: 1 },
                    { from: 5, to: 11, order: 1 }
                ]
            }
        };

        // Dữ liệu Toán học
        const MATH_DATA = {
            wave: {
                title: 'Mặt Sóng Giao Thoa',
                formula: 'z = 1.5 · sin(√(x² + y²) - t)',
                desc: 'Đồ thị hàm số hai biến biểu diễn sự lan truyền của sóng tròn đồng tâm trong không gian 3 chiều. Màu sắc biến thiên theo biên độ cao độ z.',
                legend: [
                    { color: '#ec4899', label: 'Đỉnh sóng (z > 0)' },
                    { color: '#3b82f6', label: 'Nút sóng (z = 0)' },
                    { color: '#10b981', label: 'Đáy sóng (z < 0)' }
                ]
            },
            saddle: {
                title: 'Mặt Yên Ngựa (Paraboloid)',
                formula: 'z = (x² - y²) / 4',
                desc: 'Mặt bậc hai có độ cong âm (Hyperbolic Paraboloid). Tại gốc tọa độ (0,0,0) xuất hiện điểm yên ngựa: cực tiểu theo trục X nhưng lại là cực đại theo trục Y.',
                legend: [
                    { color: '#f43f5e', label: 'Vùng giá trị dương' },
                    { color: '#8b5cf6', label: 'Vùng giá trị âm' }
                ]
            },
            polyhedra: {
                title: 'Hình Học Đa Diện Lồng Nhau',
                formula: 'Khối 20 Mặt Đều (Icosahedron) & Tứ Diện',
                desc: 'Sự kết hợp của các khối đa diện đều Platon trong không gian Euclid: Khối 20 mặt đều bao bọc lấy khối bát diện và lõi năng lượng trung tâm.',
                legend: [
                    { color: '#06b6d4', label: 'Lưới Icosahedron (20 mặt)' },
                    { color: '#f59e0b', label: 'Khối Bát diện (8 mặt)' }
                ]
            },
            torus: {
                title: 'Nút Thắt Hình Xuyến (Torus Knot)',
                formula: 'r = 2 + cos(q·φ), z = sin(q·φ)',
                desc: 'Đường cong khép kín nằm trên bề mặt của một hình xuyến (Torus) trong không gian 3D, ứng dụng trong lý thuyết nút thắt (Knot Theory) và hình học vi phân.',
                legend: [
                    { color: '#a855f7', label: 'Cấu trúc đa tạp (p=3, q=4)' },
                    { color: '#38bdf8', label: 'Lưới tọa độ bề mặt' }
                ]
            }
        };

        /**
         * KHỞI TẠO CẢNH 3D
         */
        function initScene() {
            const container = document.getElementById('canvas-container');

            // 1. Scene
            scene = new THREE.Scene();
            scene.fog = new THREE.FogExp2(0x050814, 0.025);

            // 2. Camera
            camera = new THREE.PerspectiveCamera(50, window.innerWidth / window.innerHeight, 0.1, 1000);
            camera.position.set(0, 3.5, 8.5);

            // 3. Renderer
            renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
            renderer.toneMapping = THREE.ACESFilmicToneMapping;
            container.appendChild(renderer.domElement);

            // 4. Controls (Xoay, zoom mượt mà)
            controls = new THREE.OrbitControls(camera, renderer.domElement);
            controls.enableDamping = true;
            controls.dampingFactor = 0.06;
            controls.minDistance = 3;
            controls.maxDistance = 22;
            controls.autoRotate = autoRotate;
            controls.autoRotateSpeed = 1.8;

            // 5. Ánh sáng
            const ambientLight = new THREE.AmbientLight(0xffffff, 0.65);
            scene.add(ambientLight);

            const dirLight1 = new THREE.DirectionalLight(0x38bdf8, 1.2);
            dirLight1.position.set(5, 10, 7);
            scene.add(dirLight1);

            const dirLight2 = new THREE.DirectionalLight(0xf472b6, 0.9);
            dirLight2.position.set(-6, -5, -5);
            scene.add(dirLight2);

            const pointLight = new THREE.PointLight(0xffffff, 0.8, 25);
            pointLight.position.set(0, 4, 4);
            scene.add(pointLight);

            // 6. Tạo nền hạt không gian 3D
            createStarfield();

            // 7. Nhóm chứa đối tượng chính
            currentGroup = new THREE.Group();
            scene.add(currentGroup);

            // Khởi tạo giao diện mặc định (Hóa học - H2O)
            switchMode('chem');

            // Lắng nghe sự kiện thay đổi kích thước màn hình
            window.addEventListener('resize', onWindowResize);
        }

        /**
         * TẠO HIỆU ỨNG HẠT KHÔNG GIAN NỀN
         */
        function createStarfield() {
            const geometry = new THREE.BufferGeometry();
            const count = 1200;
            const positions = new Float32Array(count * 3);
            const colors = new Float32Array(count * 3);

            const colorPalette = [
                new THREE.Color(0x38bdf8), // Xanh cyan
                new THREE.Color(0x818cf8), // Tím nhạt
                new THREE.Color(0xf472b6), // Hồng
                new THREE.Color(0xffffff)  // Trắng
            ];

            for (let i = 0; i < count; i++) {
                positions[i * 3] = (Math.random() - 0.5) * 60;
                positions[i * 3 + 1] = (Math.random() - 0.5) * 60;
                positions[i * 3 + 2] = (Math.random() - 0.5) * 60;

                const col = colorPalette[Math.floor(Math.random() * colorPalette.length)];
                colors[i * 3] = col.r;
                colors[i * 3 + 1] = col.g;
                colors[i * 3 + 2] = col.b;
            }

            geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
            geometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));

            const material = new THREE.PointsMaterial({
                size: 0.14,
                vertexColors: true,
                transparent: true,
                opacity: 0.8
            });

            starField = new THREE.Points(geometry, material);
            scene.add(starField);
        }

        /**
         * XÓA ĐỐI TƯỢNG CŨ TRONG NHÓM HIỆN TẠI
         */
        function clearCurrentGroup() {
            while (currentGroup.children.length > 0) {
                const obj = currentGroup.children[0];
                if (obj.geometry) obj.geometry.dispose();
                if (obj.material) {
                    if (Array.isArray(obj.material)) obj.material.forEach(m => m.dispose());
                    else obj.material.dispose();
                }
                currentGroup.remove(obj);
            }
            currentGroup.rotation.set(0, 0, 0);
            currentGroup.userData = {}; // Xóa dữ liệu animation cũ
        }

        /**
         * CHUYỂN ĐỔI CHẾ ĐỘ (HÓA HỌC <-> TOÁN HỌC)
         */
        function switchMode(mode) {
            currentMode = mode;
            const chemBtn = document.getElementById('mode-chem-btn');
            const mathBtn = document.getElementById('mode-math-btn');
            const badge = document.getElementById('info-badge');
            const subControls = document.getElementById('sub-controls');

            if (mode === 'chem') {
                // Cập nhật style nút
                chemBtn.className = 'btn-glow btn-active-chem px-4 py-2.5 rounded-xl font-semibold text-sm flex items-center gap-2 text-white border';
                mathBtn.className = 'btn-glow px-4 py-2.5 rounded-xl font-semibold text-sm flex items-center gap-2 text-slate-300 hover:text-white border border-transparent';
                
                badge.textContent = 'Hóa Học Phân Tử';
                badge.className = 'text-xs font-bold uppercase tracking-wider px-2.5 py-1 rounded-full bg-cyan-500/20 text-cyan-300 border border-cyan-500/30';

                // Render các nút chọn phân tử
                subControls.innerHTML = `
                    <button onclick="selectSubItem('h2o')" id="sub-h2o" class="sub-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium transition">💧 Nước (H₂O)</button>
                    <button onclick="selectSubItem('ch4')" id="sub-ch4" class="sub-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium transition">🔥 Metan (CH₄)</button>
                    <button onclick="selectSubItem('co2')" id="sub-co2" class="sub-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium transition">💨 Carbon Dioxide (CO₂)</button>
                    <button onclick="selectSubItem('c6h6')" id="sub-c6h6" class="sub-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium transition">⬡ Benzen (C₆H₆)</button>
                `;
                selectSubItem('h2o');
            } else {
                // Cập nhật style nút
                mathBtn.className = 'btn-glow btn-active-math px-4 py-2.5 rounded-xl font-semibold text-sm flex items-center gap-2 text-white border';
                chemBtn.className = 'btn-glow px-4 py-2.5 rounded-xl font-semibold text-sm flex items-center gap-2 text-slate-300 hover:text-white border border-transparent';

                badge.textContent = 'Toán Học Không Gian';
                badge.className = 'text-xs font-bold uppercase tracking-wider px-2.5 py-1 rounded-full bg-pink-500/20 text-pink-300 border border-pink-500/30';

                // Render các nút chọn đồ thị toán học
                subControls.innerHTML = `
                    <button onclick="selectSubItem('wave')" id="sub-wave" class="sub-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium transition">🌊 Mặt Sóng 3D</button>
                    <button onclick="selectSubItem('saddle')" id="sub-saddle" class="sub-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium transition">🏇 Mặt Yên Ngựa</button>
                    <button onclick="selectSubItem('polyhedra')" id="sub-polyhedra" class="sub-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium transition">💎 Khối Đa Diện</button>
                    <button onclick="selectSubItem('torus')" id="sub-torus" class="sub-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium transition">🌀 Nút Hình Xuyến</button>
                `;
                selectSubItem('wave');
            }
        }

        /**
         * CHỌN ĐỐI TƯỢNG CON TRONG TỪNG CHẾ ĐỘ
         */
        function selectSubItem(key) {
            currentSubItem = key;

            // Highlight nút đang chọn
            document.querySelectorAll('.sub-btn').forEach(btn => {
                btn.classList.remove('bg-white/20', 'text-white', 'shadow-md', 'border', 'border-white/30');
                btn.classList.add('text-slate-300', 'hover:bg-white/10');
            });
            const activeBtn = document.getElementById(`sub-${key}`);
            if (activeBtn) {
                activeBtn.classList.remove('text-slate-300', 'hover:bg-white/10');
                activeBtn.classList.add('bg-white/20', 'text-white', 'shadow-md', 'border', 'border-white/30');
            }

            if (currentMode === 'chem') {
                buildMolecule(key);
            } else {
                buildMathModel(key);
            }
        }

        /**
         * DỰNG MÔ HÌNH PHÂN TỬ HÓA HỌC 3D
         */
        function buildMolecule(key) {
            clearCurrentGroup();
            const data = CHEM_DATA[key];

            // Cập nhật bảng thông tin
            document.getElementById('item-title').textContent = data.title;
            const formulaEl = document.getElementById('item-formula');
            formulaEl.textContent = data.formula;
            formulaEl.className = 'font-mono-code text-xs sm:text-sm text-cyan-300 bg-slate-900/80 px-3 py-1.5 rounded-lg border border-cyan-500/30 inline-block mb-3';
            document.getElementById('item-desc').textContent = data.desc;

            // Cập nhật chú thích nguyên tố
            const legendBox = document.getElementById('legend-box');
            legendBox.innerHTML = data.elements.map(elKey => {
                const el = ELEMENT_COLORS[elKey];
                return `<div class="flex items-center gap-1.5">
                    <span class="w-3 h-3 rounded-full inline-block shadow" style="background-color: ${el.hex};"></span>
                    <span>${el.name}</span>
                </div>`;
            }).join('');

            // 1. Tạo các quả cầu nguyên tử
            const atomPositions = [];
            data.atoms.forEach(atom => {
                const elInfo = ELEMENT_COLORS[atom.el];
                const geo = new THREE.SphereGeometry(elInfo.radius, 36, 36);
                const mat = new THREE.MeshPhysicalMaterial({
                    color: elInfo.color,
                    roughness: 0.2,
                    metalness: 0.1,
                    clearcoat: 0.8,
                    clearcoatRoughness: 0.1
                });
                const mesh = new THREE.Mesh(geo, mat);
                const posVec = new THREE.Vector3(...atom.pos);
                mesh.position.copy(posVec);
                atomPositions.push(posVec);

                // Thêm hào quang nhẹ quanh nguyên tử
                const glowGeo = new THREE.SphereGeometry(elInfo.radius * 1.15, 24, 24);
                const glowMat = new THREE.MeshBasicMaterial({
                    color: elInfo.color,
                    transparent: true,
                    opacity: 0.12,
                    side: THREE.BackSide
                });
                mesh.add(new THREE.Mesh(glowGeo, glowMat));

                currentGroup.add(mesh);
            });

            // 2. Tạo các thanh liên kết hóa học (Đơn hoặc Đôi)
            data.bonds.forEach(bond => {
                const start = atomPositions[bond.from];
                const end = atomPositions[bond.to];
                
                if (bond.order === 1) {
                    createCylinderBond(start, end, 0.11, 0x94a3b8);
                } else if (bond.order === 2) {
                    // Tính vector vuông góc để tách 2 thanh liên kết đôi
                    const dir = new THREE.Vector3().subVectors(end, start).normalize();
                    let up = new THREE.Vector3(0, 1, 0);
                    if (Math.abs(dir.y) > 0.9) up = new THREE.Vector3(0, 0, 1);
                    const offset = new THREE.Vector3().crossVectors(dir, up).normalize().multiplyScalar(0.14);

                    createCylinderBond(start.clone().add(offset), end.clone().add(offset), 0.08, 0x38bdf8);
                    createCylinderBond(start.clone().sub(offset), end.clone().sub(offset), 0.08, 0x38bdf8);
                }
            });

            // Thêm vòng electron mờ cho Benzen
            if (key === 'c6h6') {
                const ringGeo = new THREE.TorusGeometry(1.1, 0.04, 16, 64);
                const ringMat = new THREE.MeshBasicMaterial({ color: 0x38bdf8, transparent: true, opacity: 0.6 });
                const ringTop = new THREE.Mesh(ringGeo, ringMat);
                ringTop.rotation.x = Math.PI / 2;
                ringTop.position.y = 0.25;
                
                const ringBot = ringTop.clone();
                ringBot.position.y = -0.25;
                
                currentGroup.add(ringTop, ringBot);
            }
        }

        /**
         * HÀM HỖ TRỢ TẠO HÌNH TRỤ NỐI GIỮA 2 ĐIỂM 3D
         */
        function createCylinderBond(pointA, pointB, radius, colorHex) {
            const direction = new THREE.Vector3().subVectors(pointB, pointA);
            const length = direction.length();
            const geometry = new THREE.CylinderGeometry(radius, radius, length, 20);
            const material = new THREE.MeshStandardMaterial({
                color: colorHex,
                roughness: 0.3,
                metalness: 0.5,
                emissive: colorHex,
                emissiveIntensity: 0.2
            });
            const cylinder = new THREE.Mesh(geometry, material);

            // Đặt vị trí ở trung điểm và xoay hướng theo vector nối
            cylinder.position.copy(pointA).add(pointB).multiplyScalar(0.5);
            cylinder.quaternion.setFromUnitVectors(new THREE.Vector3(0, 1, 0), direction.clone().normalize());
            currentGroup.add(cylinder);
        }

        /**
         * DỰNG MÔ HÌNH ĐỒ THỊ & HÌNH HỌC TOÁN HỌC 3D
         */
        function buildMathModel(key) {
            clearCurrentGroup();
            const data = MATH_DATA[key];

            // Cập nhật thông tin UI
            document.getElementById('item-title').textContent = data.title;
            const formulaEl = document.getElementById('item-formula');
            formulaEl.textContent = data.formula;
            formulaEl.className = 'font-mono-code text-xs sm:text-sm text-pink-300 bg-slate-900/80 px-3 py-1.5 rounded-lg border border-pink-500/30 inline-block mb-3';
            document.getElementById('item-desc').textContent = data.desc;

            // Cập nhật chú thích
            const legendBox = document.getElementById('legend-box');
            legendBox.innerHTML = data.legend.map(item => `
                <div class="flex items-center gap-1.5">
                    <span class="w-3 h-3 rounded-full inline-block shadow" style="background-color: ${item.color};"></span>
                    <span>${item.label}</span>
                </div>
            `).join('');

            // Thêm hệ trục tọa độ mảnh (Axes) cho đồ thị hàm số
            if (key === 'wave' || key === 'saddle') {
                const axesHelper = new THREE.AxesHelper(3.8);
                axesHelper.material.transparent = true;
                axesHelper.material.opacity = 0.4;
                currentGroup.add(axesHelper);
            }

            if (key === 'wave') {
                // Tạo lưới mặt sóng động z = 1.2 * sin(r - t)
                const size = 6.5;
                const segments = 55;
                const geo = new THREE.PlaneGeometry(size, size, segments, segments);
                geo.rotateX(-Math.PI / 2); // Nằm ngang mặt phẳng XZ, chiều cao là Y

                // Thêm thuộc tính màu đỉnh (vertex colors)
                const count = geo.attributes.position.count;
                geo.setAttribute('color', new THREE.BufferAttribute(new Float32Array(count * 3), 3));

                const mat = new THREE.MeshStandardMaterial({
                    vertexColors: true,
                    wireframe: false,
                    side: THREE.DoubleSide,
                    roughness: 0.3,
                    metalness: 0.2
                });

                const wireMat = new THREE.MeshBasicMaterial({
                    color: 0xffffff,
                    wireframe: true,
                    transparent: true,
                    opacity: 0.15
                });

                const mesh = new THREE.Mesh(geo, mat);
                const wireMesh = new THREE.Mesh(geo, wireMat);
                
                currentGroup.add(mesh, wireMesh);
                currentGroup.userData = { type: 'wave', geometry: geo };
                updateWaveGeometry(geo, 0);

            } else if (key === 'saddle') {
                // Mặt yên ngựa z = (x^2 - y^2) / 4
                const size = 5.2;
                const segments = 45;
                const geo = new THREE.PlaneGeometry(size, size, segments, segments);
                geo.rotateX(-Math.PI / 2);

                const pos = geo.attributes.position;
                const colors = new Float32Array(pos.count * 3);
                const colorPos = new THREE.Color(0xf43f5e); // Hồng đỏ
                const colorNeg = new THREE.Color(0x3b82f6); // Xanh dương

                for (let i = 0; i < pos.count; i++) {
                    const x = pos.getX(i);
                    const z = pos.getZ(i);
                    const y = (x * x - z * z) / 3.2; // Chiều cao đồ thị
                    pos.setY(i, y);

                    // Tô màu gradient theo độ cao y
                    const t = THREE.MathUtils.clamp((y + 2.1) / 4.2, 0, 1);
                    const c = colorNeg.clone().lerp(colorPos, t);
                    colors[i * 3] = c.r;
                    colors[i * 3 + 1] = c.g;
                    colors[i * 3 + 2] = c.b;
                }
                geo.setAttribute('color', new THREE.BufferAttribute(colors, 3));
                geo.computeVertexNormals();

                const mat = new THREE.MeshStandardMaterial({
                    vertexColors: true,
                    side: THREE.DoubleSide,
                    roughness: 0.25,
                    metalness: 0.1
                });
                const wireMat = new THREE.MeshBasicMaterial({
                    color: 0xffffff,
                    wireframe: true,
                    transparent: true,
                    opacity: 0.22
                });

                currentGroup.add(new THREE.Mesh(geo, mat), new THREE.Mesh(geo, wireMat));

            } else if (key === 'polyhedra') {
                // Khối 20 mặt đều Icosahedron bên ngoài
                const icoGeo = new THREE.IcosahedronGeometry(2.5, 0);
                const icoWire = new THREE.WireframeGeometry(icoGeo);
                const icoLine = new THREE.LineSegments(icoWire, new THREE.LineBasicMaterial({ color: 0x06b6d4 }));

                // Thêm các đỉnh phát sáng tại 12 đỉnh của Icosahedron
                const verticesMat = new THREE.PointsMaterial({ color: 0x38bdf8, size: 0.22 });
                const verticesPoints = new THREE.Points(icoGeo, verticesMat);

                // Khối Bát diện đều (Octahedron) lồng bên trong
                const octGeo = new THREE.OctahedronGeometry(1.4, 0);
                const octMat = new THREE.MeshPhysicalMaterial({
                    color: 0xf59e0b,
                    transparent: true,
                    opacity: 0.35,
                    roughness: 0.1,
                    side: THREE.DoubleSide
                });
                const octMesh = new THREE.Mesh(octGeo, octMat);
                const octWire = new THREE.LineSegments(
                    new THREE.WireframeGeometry(octGeo),
                    new THREE.LineBasicMaterial({ color: 0xfbbf24 })
                );
                octMesh.add(octWire);

                // Lõi cầu trung tâm
                const coreMesh = new THREE.Mesh(
                    new THREE.SphereGeometry(0.45, 24, 24),
                    new THREE.MeshBasicMaterial({ color: 0xffffff })
                );

                currentGroup.add(icoLine, verticesPoints, octMesh, coreMesh);
                currentGroup.userData = { type: 'polyhedra', innerMesh: octMesh };

            } else if (key === 'torus') {
                // Nút thắt hình xuyến (Torus Knot)
                const knotGeo = new THREE.TorusKnotGeometry(1.7, 0.48, 160, 24, 3, 4);
                const knotMat = new THREE.MeshPhysicalMaterial({
                    color: 0xa855f7,
                    emissive: 0x581c87,
                    emissiveIntensity: 0.4,
                    roughness: 0.2,
                    metalness: 0.3,
                    clearcoat: 1.0
                });
                const knotMesh = new THREE.Mesh(knotGeo, knotMat);

                const wireMat = new THREE.MeshBasicMaterial({
                    color: 0x38bdf8,
                    wireframe: true,
                    transparent: true,
                    opacity: 0.2
                });
                const knotWire = new THREE.Mesh(knotGeo, wireMat);

                currentGroup.add(knotMesh, knotWire);
            }
        }

        /**
         * CẬP NHẬT CHUYỂN ĐỘNG SÓNG THEO THỜI GIAN THỰC
         */
        function updateWaveGeometry(geo, time) {
            const pos = geo.attributes.position;
            const colors = geo.attributes.color;
            const colorHigh = new THREE.Color(0xec4899); // Hồng neon
            const colorMid = new THREE.Color(0x3b82f6);  // Xanh dương
            const colorLow = new THREE.Color(0x10b981);  // Xanh ngọc

            for (let i = 0; i < pos.count; i++) {
                const x = pos.getX(i);
                const z = pos.getZ(i);
                const dist = Math.sqrt(x * x + z * z);
                const y = Math.sin(dist * 2.2 - time * 3.0) * Math.exp(-dist * 0.15) * 1.3;
                pos.setY(i, y);

                // Đổ màu theo độ cao y
                let c;
                if (y >= 0) {
                    c = colorMid.clone().lerp(colorHigh, THREE.MathUtils.clamp(y / 1.1, 0, 1));
                } else {
                    c = colorMid.clone().lerp(colorLow, THREE.MathUtils.clamp(-y / 1.1, 0, 1));
                }
                colors.setXYZ(i, c.r, c.g, c.b);
            }
            pos.needsUpdate = true;
            colors.needsUpdate = true;
            geo.computeVertexNormals();
        }

        /**
         * CÁC HÀM TIỆN ÍCH ĐIỀU KHIỂN GIAO DIỆN
         */
        function toggleAutoRotate() {
            autoRotate = !autoRotate;
            controls.autoRotate = autoRotate;
            const label = document.getElementById('autorotate-text');
            const btn = document.getElementById('btn-autorotate');
            if (autoRotate) {
                label.textContent = 'Tự động xoay: BẬT';
                btn.classList.replace('text-slate-400', 'text-cyan-400');
            } else {
                label.textContent = 'Tự động xoay: TẮT';
                btn.classList.replace('text-cyan-400', 'text-slate-400');
            }
        }

        function resetCamera() {
            camera.position.set(0, 3.5, 8.5);
            controls.target.set(0, 0, 0);
            controls.update();
        }

        function toggleInfo() {
            const content = document.getElementById('info-content');
            isInfoCollapsed = !isInfoCollapsed;
            content.style.display = isInfoCollapsed ? 'none' : 'block';
        }

        function onWindowResize() {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        }

        /**
         * VÒNG LẶP ANIMATION CHÍNH
         */
        function animate() {
            requestAnimationFrame(animate);

            const elapsedTime = clock.getElapsedTime();

            // Hiệu ứng chuyển động nhẹ cho nền sao
            if (starField) {
                starField.rotation.y = elapsedTime * 0.03;
            }

            // Hiệu ứng riêng cho từng mô hình Toán học động
            if (currentGroup && currentGroup.userData) {
                if (currentGroup.userData.type === 'wave') {
                    updateWaveGeometry(currentGroup.userData.geometry, elapsedTime);
                } else if (currentGroup.userData.type === 'polyhedra' && currentGroup.userData.innerMesh) {
                    currentGroup.userData.innerMesh.rotation.y = -elapsedTime * 0.8;
                    currentGroup.userData.innerMesh.rotation.x = elapsedTime * 0.5;
                }
            }

            controls.update();
            renderer.render(scene, camera);
        }

        // Khởi chạy ứng dụng khi tải xong trang
        window.onload = function () {
            initScene();
            animate();
        };
    </script>
</body>
</html>
