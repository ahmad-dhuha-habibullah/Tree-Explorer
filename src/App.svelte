<script>
    import { onMount } from 'svelte';
    import 'leaflet/dist/leaflet.css';
    import L from 'leaflet';

    let currentView = 'landing';
    let isAdmin = false;
    let adminPassword = '';
    let showAdminLogin = false;
    let currentLang = 'en';
    let map;
    let markersLayer;
    let newTreeMarker = null;

    let trees = [];
    let communityMembers = [];
    let users = [];
    let selectedTree = null;
    let selectedUser = null;
    let showTreeModal = false;
    let showUserModal = false;
    let editingTree = false;
    let editingUser = false;

    const translations = {
        // Nav & Buttons
        navMap: { en: 'Map', id: 'Peta' },
        navLearn: { en: 'Learn', id: 'Belajar' },
        navCommunity: { en: 'Community', id: 'Komunitas' },
        navAbout: { en: 'About', id: 'Tentang' },
        addTree: { en: 'Add Tree', id: 'Tambah Pohon' },
        
        // Landing Page
        heroTitle: { en: 'Discover Our', id: 'Temukan' },
        heroSubtitle: { en: 'Urban Forest', id: 'Hutan Kota' },
        heroDescription: { en: 'Join our community-driven mission to map, learn about, and protect the trees that make our cities beautiful and sustainable.', id: 'Bergabunglah dengan misi komunitas kami untuk memetakan, mempelajari, dan melindungi pohon-pohon yang membuat kota kita indah dan berkelanjutan.' },
        exploreMap: { en: 'Explore the Map', id: 'Jelajahi Peta' },
        learnAboutTrees: { en: 'Learn About Trees', id: 'Pelajari Pohon' },
        
        // Features
        featuresTitle: { en: 'How We\'re Making a Difference', id: 'Bagaimana Kami Membuat Perbedaan' },
        featuresDescription: { en: 'Our platform empowers communities to take action for urban forestry through technology, education, and collaboration.', id: 'Platform kami memberdayakan komunitas untuk mengambil tindakan untuk kehutanan perkotaan melalui teknologi, pendidikan, dan kolaborasi.' },
        feature1Title: { en: 'Interactive Mapping', id: 'Pemetaan Interaktif' },
        feature1Description: { en: 'Explore our comprehensive map of local trees with detailed information about species, locations, and environmental impact.', id: 'Jelajahi peta komprehensif pohon lokal dengan informasi detail tentang spesies, lokasi, dan dampak lingkungan.' },
        feature2Title: { en: 'Add New Trees', id: 'Tambah Pohon Baru' },
        feature2Description: { en: 'Contribute to our growing database by submitting information about trees in your neighborhood or local parks.', id: 'Berkontribusi pada database yang berkembang dengan mengirimkan informasi tentang pohon di lingkungan atau taman lokal Anda.' },
        feature3Title: { en: 'Learn & Discover', id: 'Belajar & Temukan' },
        feature3Description: { en: 'Access educational resources about local tree species, conservation practices, and environmental benefits.', id: 'Akses sumber daya pendidikan tentang spesies pohon lokal, praktik konservasi, dan manfaat lingkungan.' },
        startExploring: { en: 'Start Exploring', id: 'Mulai Menjelajahi' },
        submitTree: { en: 'Submit a Tree', id: 'Kirim Pohon' },
        startLearning: { en: 'Start Learning', id: 'Mulai Belajar' },
        
        // Gallery
        galleryTitle: { en: 'Our Work in Action', id: 'Pekerjaan Kami dalam Aksi' },
        galleryDescription: { en: 'See how our community is making a real difference in urban forestry and environmental conservation.', id: 'Lihat bagaimana komunitas kami membuat perbedaan nyata dalam kehutanan perkotaan dan konservasi lingkungan.' },
        galleryItem1: { en: 'Urban Forest', id: 'Hutan Kota' },
        galleryItem1Desc: { en: 'Beautiful city trees', id: 'Pohon kota yang indah' },
        galleryItem2: { en: 'Tree Mapping', id: 'Pemetaan Pohon' },
        galleryItem2Desc: { en: 'Interactive mapping', id: 'Pemetaan interaktif' },
        galleryItem3: { en: 'Community', id: 'Komunitas' },
        galleryItem3Desc: { en: 'Active participation', id: 'Partisipasi aktif' },
        galleryItem4: { en: 'Conservation', id: 'Konservasi' },
        galleryItem4Desc: { en: 'Protecting nature', id: 'Melindungi alam' },
        galleryItem5: { en: 'Education', id: 'Pendidikan' },
        galleryItem5Desc: { en: 'Learning together', id: 'Belajar bersama' },
        galleryItem6: { en: 'Research', id: 'Penelitian' },
        galleryItem6Desc: { en: 'Scientific study', id: 'Studi ilmiah' },
        
        // Stats
        statsTitle: { en: 'Our Impact So Far', id: 'Dampak Kami Sejauh Ini' },
        statsDescription: { en: 'Together, we\'re building a comprehensive database of urban trees and fostering environmental awareness.', id: 'Bersama-sama, kami membangun database komprehensif pohon perkotaan dan menumbuhkan kesadaran lingkungan.' },
        treesMapped: { en: 'Trees Mapped', id: 'Pohon Terpetakan' },
        communityMembers: { en: 'Community Members', id: 'Anggota Komunitas' },
        treeSpecies: { en: 'Tree Species', id: 'Spesies Pohon' },
        neighborhoods: { en: 'Neighborhoods', id: 'Lingkungan' },
        
        // Call to Action
        ctaTitle: { en: 'Ready to Make a Difference?', id: 'Siap Membuat Perbedaan?' },
        ctaDescription: { en: 'Join thousands of community members who are actively contributing to urban forest conservation and environmental education.', id: 'Bergabunglah dengan ribuan anggota komunitas yang secara aktif berkontribusi pada konservasi hutan perkotaan dan pendidikan lingkungan.' },
        startExploringNow: { en: 'Start Exploring Now', id: 'Mulai Menjelajahi Sekarang' },
        joinCommunity: { en: 'Join Our Community', id: 'Bergabung dengan Komunitas' },
        
        // Admin Panel
        adminPanel: { en: 'Admin Panel', id: 'Panel Admin' },
        adminLogin: { en: 'Admin Login', id: 'Login Admin' },
        adminPassword: { en: 'Admin Password', id: 'Kata Sandi Admin' },
        login: { en: 'Login', id: 'Masuk' },
        logout: { en: 'Logout', id: 'Keluar' },
        dashboard: { en: 'Dashboard', id: 'Dashboard' },
        manageTrees: { en: 'Manage Trees', id: 'Kelola Pohon' },
        manageUsers: { en: 'Manage Users', id: 'Kelola Pengguna' },
        addNew: { en: 'Add New', id: 'Tambah Baru' },
        edit: { en: 'Edit', id: 'Edit' },
        delete: { en: 'Delete', id: 'Hapus' },
        save: { en: 'Save', id: 'Simpan' },
        cancel: { en: 'Cancel', id: 'Batal' },
        confirmDelete: { en: 'Are you sure you want to delete this item?', id: 'Apakah Anda yakin ingin menghapus item ini?' },
        treeName: { en: 'Tree Name', id: 'Nama Pohon' },
        treeSpecies: { en: 'Tree Species', id: 'Spesies Pohon' },
        treeType: { en: 'Tree Type', id: 'Jenis Pohon' },
        treeDescription: { en: 'Description', id: 'Deskripsi' },
        treeGirth: { en: 'Girth (meters)', id: 'Lingkar (meter)' },
        treeLocation: { en: 'Location', id: 'Lokasi' },
        userName: { en: 'User Name', id: 'Nama Pengguna' },
        userEmail: { en: 'Email', id: 'Email' },
        userRole: { en: 'Role', id: 'Peran' },
        userPoints: { en: 'Points', id: 'Poin' },
        userBadges: { en: 'Badges', id: 'Lencana' },
        totalTrees: { en: 'Total Trees', id: 'Total Pohon' },
        totalUsers: { en: 'Total Users', id: 'Total Pengguna' },
        recentActivity: { en: 'Recent Activity', id: 'Aktivitas Terbaru' },
        // Sidebar
        filtersTitle: { en: 'Filters', id: 'Filter' },
        filterType: { en: 'Tree Type', id: 'Jenis Pohon' },
        filterTypeAll: { en: 'All', id: 'Semua' },
        filterTypeNative: { en: 'Native', id: 'Asli' },
        filterTypeFlowering: { en: 'Flowering', id: 'Berbunga' },
        filterTypeHeritage: { en: 'Heritage', id: 'Warisan' },
        filterTypeOther: { en: 'Other', id: 'Lainnya' },
        filterGirth: { en: 'Girth Size (meters)', id: 'Ukuran Lingkar (meter)' },
        filterGirthAll: { en: 'All', id: 'Semua' },
        filterGirthSmall: { en: 'Small (0.1 - 0.5m)', id: 'Kecil (0.1 - 0.5m)' },
        filterGirthMedium: { en: 'Medium (0.5 - 1.0m)', id: 'Sedang (0.5 - 1.0m)' },
        filterGirthLarge: { en: 'Large (1.0m+)', id: 'Besar (1.0m+)' },
        mappedTreesTitle: { en: 'Mapped Trees', id: 'Pohon Terpetakan' },
        // Learn Page
        learnTitle: { en: 'Learn About Local Trees', id: 'Belajar Tentang Pohon Lokal' },
        learnArticle1Title: { en: 'The Importance of Native Trees', id: 'Pentingnya Pohon Asli' },
        learnArticle1Content: { en: 'Native trees are crucial for our ecosystem. They provide food and shelter for local wildlife, require less water and maintenance once established, and are perfectly adapted to the local climate and soil conditions. Planting native trees helps restore biodiversity and creates a healthier environment for everyone.', id: 'Pohon asli sangat penting untuk ekosistem kita. Mereka menyediakan makanan dan tempat berlindung bagi satwa liar lokal, membutuhkan lebih sedikit air dan perawatan setelah tumbuh, dan sangat cocok dengan iklim serta kondisi tanah setempat. Menanam pohon asli membantu memulihkan keanekaragaman hayati dan menciptakan lingkungan yang lebih sehat bagi semua.' },
        learnArticle2Title: { en: 'How to Identify a Durian Tree', id: 'Cara Mengidentifikasi Pohon Durian' },
        learnArticle2Content: { en: 'The Durian tree (Durio zibethinus) is famous for its large, spiky fruit. Look for a tall tree, up to 50 meters, with a straight trunk. Its leaves are evergreen, oblong, and glossy green on top with a coppery-gold underside. The flowers are large and hang in clusters, and of course, the distinctive fruit is unmistakable!', id: 'Pohon Durian (Durio zibethinus) terkenal dengan buahnya yang besar dan berduri. Cari pohon tinggi hingga 50 meter dengan batang lurus. Daunnya hijau mengilap di atas dan keemasan di bawah. Bunganya besar dan menggantung bergerombol, dan tentu saja buahnya sangat khas!' },
        // Community Page
        communityTitle: { en: 'Community Leaderboard', id: 'Papan Peringkat Komunitas' },
        leaderboardRank: { en: 'Rank', id: 'Peringkat' },
        leaderboardUser: { en: 'User', id: 'Pengguna' },
        leaderboardPoints: { en: 'Points', id: 'Poin' },
        leaderboardBadges: { en: 'Badges', id: 'Lencana' },
        eventsTitle: { en: 'Upcoming Events', id: 'Acara Mendatang' },
        eventsContent: { en: "Join us for a community tree planting day on Saturday at 9 AM at the City Park! Gloves and tools will be provided. Let's make our city greener together.", id: 'Bergabunglah untuk hari penanaman pohon komunitas pada hari Sabtu pukul 9 pagi di Taman Kota! Sarung tangan dan alat akan disediakan. Mari kita hijaukan kota bersama.' },
        // About Page
        aboutTitle: { en: 'About Tree Explorer', id: 'Tentang Penjelajah Pohon' },
        aboutContent1: { en: 'Tree Explorer is a community-driven initiative to map, learn about, and protect the local trees that make our environment beautiful and healthy. Our goal is to raise awareness and encourage hands-on participation in urban forestry and conservation.', id: 'Penjelajah Pohon adalah inisiatif berbasis komunitas untuk memetakan, mempelajari, dan melindungi pohon-pohon lokal yang membuat lingkungan kita indah dan sehat. Tujuan kami adalah meningkatkan kesadaran dan mendorong partisipasi langsung dalam kehutanan kota dan konservasi.' },
        aboutContent2: { en: 'This application is a prototype developed in response to an RFQ for a community-focused environmental education platform. It demonstrates the core functionalities, including an interactive map, educational resources, and gamified community engagement.', id: 'Aplikasi ini adalah prototipe yang dikembangkan sebagai respons terhadap RFQ untuk platform pendidikan lingkungan yang berfokus pada komunitas. Ini menunjukkan fungsionalitas inti, termasuk peta interaktif, sumber daya edukasi, dan keterlibatan komunitas yang digamifikasi.' },
        maintenanceTitle: { en: 'Maintenance Notice', id: 'Pemberitahuan Pemeliharaan' },
        maintenanceContent: { en: 'There are no scheduled maintenance activities at this time. The platform is fully operational.', id: 'Tidak ada kegiatan pemeliharaan yang dijadwalkan saat ini. Platform beroperasi penuh.' },
        scamTitle: { en: 'Scam Alert', id: 'Peringatan Penipuan' },
        scamContent: { en: 'Please be aware: Our volunteers will never ask for personal financial information or donations via direct message. All official communications and fundraising will be done through our official website and channels. Stay safe!', id: 'Harap diperhatikan: Relawan kami tidak akan pernah meminta informasi keuangan pribadi atau donasi melalui pesan langsung. Semua komunikasi resmi dan penggalangan dana dilakukan melalui situs web dan saluran resmi kami. Tetap waspada!' },
        // Modal
        modalAddTitle: { en: 'Add a New Tree', id: 'Tambah Pohon Baru' },
        modalTreeName: { en: 'Tree Name (Common)', id: 'Nama Pohon (Umum)' },
        modalTreeSpecies: { en: 'Species (Scientific)', id: 'Spesies (Ilmiah)' },
        modalDescription: { en: 'Description', id: 'Deskripsi' },
        modalTreeType: { en: 'Tree Type', id: 'Jenis Pohon' },
        modalGirth: { en: 'Girth (meters)', id: 'Lingkar (meter)' },
        modalLocation: { en: 'Location', id: 'Lokasi' },
        modalLocationDesc: { en: 'Click on the map to set location.', id: 'Klik di peta untuk mengatur lokasi.' },
        modalCancel: { en: 'Cancel', id: 'Batal' },
        modalSubmit: { en: 'Submit Tree', id: 'Kirim Pohon' },
        // Toasts
        toastEnterAddMode: { en: 'Map is in add mode. Click to place your tree.', id: 'Peta dalam mode tambah. Klik untuk menempatkan pohon Anda.' },
        toastTreeAdded: { en: 'Tree added successfully!', id: 'Pohon berhasil ditambahkan!' },
        toastLocationNeeded: { en: 'Please set a location on the map.', id: 'Silakan atur lokasi di peta.' },
    };

    const t = (key) => (translations[key]?.[currentLang]) ?? translations[key]?.en ?? key;

    let filteredTrees = [];

    function setLanguage(lang) {
        currentLang = lang;
        // Update marker popup content to new language
        if (markersLayer) {
            markersLayer.eachLayer(layer => {
                const tree = trees.find(t => t.id === layer.treeId);
                if (tree) {
                    layer.bindPopup(createPopupContent(tree));
                }
            });
        }
        // Trigger UI updates that depend on language
        filteredTrees = getFilteredTrees();
    }

    function createPopupContent(tree) {
        const key = `filterType${tree.type.charAt(0).toUpperCase() + tree.type.slice(1)}`;
        const typeText = (translations[key] && translations[key][currentLang]) || tree.type;
        return `
            <div class="w-48">
                <img src="${tree.imageUrl}" alt="${tree.name}" class="w-full h-24 object-cover rounded-t-md">
                <div class="p-2">
                    <h4 class="font-bold text-md">${tree.name}</h4>
                    <p class="text-sm text-gray-600 italic">${tree.species}</p>
                    <p class="text-xs mt-1 text-gray-500">${tree.description}</p>
                    <span class="inline-block bg-gray-200 rounded-full px-2 py-0.5 text-xs font-semibold text-gray-700 mt-2">${typeText}</span>
                </div>
            </div>
        `;
    }

    function getTreeIcon(treeType) {
        const colors = {
            native: '#31572c',
            flowering: '#4f772d',
            heritage: '#90a955',
            other: '#6b7280',
            new: '#3b82f6'
        };
        const color = colors[treeType] || colors.other;
        return L.divIcon({
            html: `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="${color}" class="w-8 h-8 drop-shadow-lg"><path fill-rule="evenodd" d="M11.54 22.351l.07.04.028.016a.76.76 0 00.723 0l.028-.015.071-.041a16.975 16.975 0 005.16-4.212c1.58-2.677 1.954-5.55.973-8.118A8.442 8.442 0 0012 2a8.442 8.442 0 00-6.453 3.003 9.92 9.92 0 00-.973 8.118c1.233 2.933 3.516 5.25 5.16 6.34.208.129.421.238.636.328zM12 11a2.5 2.5 0 100-5 2.5 2.5 0 000 5z" clip-rule="evenodd" /></svg>`,
            className: '',
            iconSize: [32, 32],
            iconAnchor: [16, 32],
            popupAnchor: [0, -32]
        });
    }

    function renderMarkers(treeData) {
        if (!markersLayer) return;
        markersLayer.clearLayers();
        treeData.forEach(tree => {
            const marker = L.marker([tree.lat, tree.lng], { icon: getTreeIcon(tree.type) });
            marker.treeId = tree.id;
            marker.bindPopup(createPopupContent(tree));
            markersLayer.addLayer(marker);
        });
    }

    function getFilteredTrees() {
        const typeFilter = document.getElementById('tree-type')?.value || 'all';
        const girthFilter = document.getElementById('tree-girth')?.value || 'all';
        return trees.filter(tree => {
            const typeMatch = typeFilter === 'all' || tree.type === typeFilter;
            const girthMatch = (() => {
                if (girthFilter === 'all') return true;
                if (girthFilter.includes('+')) {
                    const min = parseFloat(girthFilter);
                    return tree.girth >= min;
                }
                const [min, max] = girthFilter.split('-').map(Number);
                return tree.girth >= min && tree.girth < max;
            })();
            return typeMatch && girthMatch;
        });
    }

    function updateMapAndList() {
        filteredTrees = getFilteredTrees();
        renderMarkers(filteredTrees);
    }

    function switchView(viewName) {
        currentView = viewName;
        if (viewName === 'map' && map) {
            setTimeout(() => map.invalidateSize(), 10);
        }
    }

    function showToast(msg) {
        const toast = document.getElementById('toast');
        const toastMessage = document.getElementById('toast-message');
        toastMessage.textContent = msg;
        toast.classList.remove('opacity-0');
        setTimeout(() => toast.classList.add('opacity-0'), 3000);
    }

    onMount(() => {
        // Port existing data
        trees = [
            { id: 1, lat: -6.1754, lng: 106.8272, name: 'Banyan Tree', species: 'Ficus benghalensis', type: 'heritage', girth: 3.5, description: 'An old heritage tree near the National Monument.', imageUrl: 'https://placehold.co/300x200/a3e635/ffffff?text=Banyan+Tree' },
            { id: 2, lat: -6.2297, lng: 106.809, name: 'Rain Tree', species: 'Albizia saman', type: 'native', girth: 1.8, description: 'A large canopy tree providing shade in Senayan.', imageUrl: 'https://placehold.co/300x200/a3e635/ffffff?text=Rain+Tree' },
            { id: 3, lat: -6.1256, lng: 106.88, name: 'Royal Poinciana', species: 'Delonix regia', type: 'flowering', girth: 1.2, description: 'Vibrant red flowers, located in a park in Kelapa Gading.', imageUrl: 'https://placehold.co/300x200/a3e635/ffffff?text=Flowering+Tree' },
        ];
        // Add generated trees similar to original
        const treeTypes = [
            { name: 'Angsana', species: 'Pterocarpus indicus', type: 'native' },
            { name: 'Rain Tree', species: 'Albizia saman', type: 'native' },
            { name: 'Mahogany', species: 'Swietenia mahagoni', type: 'native' },
            { name: 'Royal Poinciana', species: 'Delonix regia', type: 'flowering' },
            { name: 'Golden Shower', species: 'Cassia fistula', type: 'flowering' },
            { name: 'Sea Almond', species: 'Terminalia catappa', type: 'native' },
            { name: 'Tamarind Tree', species: 'Tamarindus indica', type: 'native' },
            { name: 'Pride of India', species: 'Lagerstroemia speciosa', type: 'flowering' }
        ];
        for (let i = 0; i < 60; i++) {
            const randomTree = treeTypes[Math.floor(Math.random() * treeTypes.length)];
            trees.push({
                id: trees.length + 1,
                lat: -6.09 - Math.random() * 0.27,
                lng: 106.7 + Math.random() * 0.25,
                name: randomTree.name,
                species: randomTree.species,
                type: randomTree.type,
                girth: parseFloat((Math.random() * 2 + 0.3).toFixed(1)),
                description: `A ${randomTree.name} tree in a residential or park area.`,
                imageUrl: `https://placehold.co/300x200/a3e635/ffffff?text=${randomTree.name.replace(/ /g, '+')}`
            });
        }

        communityMembers = [
            { rank: 1, name: 'Riris B.', points: 1250, badges: '🌳🌲🌿' },
            { rank: 2, name: 'Adi P.', points: 1100, badges: '🌳🌲' },
            { rank: 3, name: 'Citra W.', points: 950, badges: '🌳🌿' },
            { rank: 4, name: 'Budi S.', points: 800, badges: '🌳' },
            { rank: 5, name: 'Dewi K.', points: 720, badges: '🌳' },
        ];

        // Minimal translations used in popups and labels that we need dynamically
        Object.assign(translations, {
            filterTypeNative: { en: 'Native', id: 'Asli' },
            filterTypeFlowering: { en: 'Flowering', id: 'Berbunga' },
            filterTypeHeritage: { en: 'Heritage', id: 'Warisan' },
            filterTypeOther: { en: 'Other', id: 'Lainnya' },
            toastEnterAddMode: { en: 'Map is in add mode. Click to place your tree.', id: 'Peta dalam mode tambah. Klik untuk menempatkan pohon Anda.' },
            toastTreeAdded: { en: 'Tree added successfully!', id: 'Pohon berhasil ditambahkan!' },
            toastLocationNeeded: { en: 'Please set a location on the map.', id: 'Silakan atur lokasi di peta.' },
        });

        // Init map
        markersLayer = L.layerGroup();
        const light = L.tileLayer('https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}{r}.png', {
            attribution: '&copy; OpenStreetMap & CARTO', subdomains: 'abcd', maxZoom: 20
        });
        const dark = L.tileLayer('https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png', {
            attribution: '&copy; OpenStreetMap & CARTO', subdomains: 'abcd', maxZoom: 20
        });
        const satellite = L.tileLayer('https://{s}.google.com/vt/lyrs=s,h&x={x}&y={y}&z={z}', {
            maxZoom: 20, subdomains: ['mt0','mt1','mt2','mt3'], attribution: '&copy; Google Maps'
        });

        map = L.map('map', { center: [-6.1754, 106.8272], zoom: 12, layers: [light, markersLayer] });
        L.control.layers({ Light: light, Dark: dark, Satellite: satellite }, { Trees: markersLayer }).addTo(map);

        map.on('click', (e) => {
            const modal = document.getElementById('add-tree-modal');
            if (getComputedStyle(modal).display === 'flex') {
                if (newTreeMarker) map.removeLayer(newTreeMarker);
                newTreeMarker = L.marker(e.latlng, { icon: getTreeIcon('new') }).addTo(map);
                const loc = document.getElementById('tree-location-input');
                if (loc) loc.value = `${e.latlng.lat.toFixed(5)}, ${e.latlng.lng.toFixed(5)}`;
            }
        });

        filteredTrees = getFilteredTrees();
        renderMarkers(filteredTrees);
    });

    function handleAddTreeSubmit(event) {
        event.preventDefault();
        const location = document.getElementById('tree-location-input').value;
        if (!location) {
            showToast(translations.toastLocationNeeded[currentLang]);
            return;
        }
        const [lat, lng] = location.split(',').map(Number);
        const name = document.getElementById('tree-name-input').value;
        const species = document.getElementById('tree-species-input').value;
        const type = document.getElementById('tree-type-input').value;
        const girth = parseFloat(document.getElementById('tree-girth-input').value);
        const description = document.getElementById('tree-description-input').value;
        const newTree = { id: trees.length + 1, lat, lng, name, species, type, girth, description, imageUrl: `https://placehold.co/300x200/a3e635/ffffff?text=${name.replace(/ /g, '+')}` };
        trees = [...trees, newTree];
        closeModal();
        updateMapAndList();
        showToast(translations.toastTreeAdded[currentLang]);
        map.setView([newTree.lat, newTree.lng], 17);
    }

    function openModal() {
        const modal = document.getElementById('add-tree-modal');
        modal.style.display = 'flex';
        showToast(translations.toastEnterAddMode[currentLang]);
    }
    function closeModal() {
        const modal = document.getElementById('add-tree-modal');
        modal.style.display = 'none';
        const form = document.getElementById('add-tree-form');
        form?.reset();
        if (newTreeMarker) { map.removeLayer(newTreeMarker); newTreeMarker = null; }
    }

    // Admin Functions
    function adminLogin() {
        if (adminPassword === 'admin123') {
            isAdmin = true;
            adminPassword = '';
            loadAdminData();
            switchView('admin');
        } else {
            alert('Invalid admin password');
        }
    }

    function adminLogout() {
        isAdmin = false;
        currentView = 'landing';
    }

    function loadAdminData() {
        // Load users data (in a real app, this would come from a database)
        users = [
            { id: 1, name: 'John Doe', email: 'john@example.com', role: 'admin', points: 1500, badges: '🌳🌲🌿', joinDate: '2024-01-15' },
            { id: 2, name: 'Jane Smith', email: 'jane@example.com', role: 'user', points: 1200, badges: '🌳🌲', joinDate: '2024-02-01' },
            { id: 3, name: 'Bob Wilson', email: 'bob@example.com', role: 'user', points: 800, badges: '🌳', joinDate: '2024-02-15' },
            { id: 4, name: 'Alice Brown', email: 'alice@example.com', role: 'moderator', points: 1100, badges: '🌳🌿', joinDate: '2024-01-20' }
        ];
    }

    // Tree CRUD Functions
    function openTreeModal(tree = null) {
        selectedTree = tree;
        editingTree = tree !== null;
        showTreeModal = true;
        if (tree) {
            // Populate form with tree data
            document.getElementById('admin-tree-name')?.setAttribute('value', tree.name || '');
            document.getElementById('admin-tree-species')?.setAttribute('value', tree.species || '');
            document.getElementById('admin-tree-description')?.setAttribute('value', tree.description || '');
            document.getElementById('admin-tree-type')?.setAttribute('value', tree.type || '');
            document.getElementById('admin-tree-girth')?.setAttribute('value', tree.girth || '');
            document.getElementById('admin-tree-location')?.setAttribute('value', `${tree.lat}, ${tree.lng}` || '');
        }
    }

    function closeTreeModal() {
        showTreeModal = false;
        selectedTree = null;
        editingTree = false;
    }

    function saveTree() {
        const name = document.getElementById('admin-tree-name')?.value;
        const species = document.getElementById('admin-tree-species')?.value;
        const description = document.getElementById('admin-tree-description')?.value;
        const type = document.getElementById('admin-tree-type')?.value;
        const girth = parseFloat(document.getElementById('admin-tree-girth')?.value);
        const location = document.getElementById('admin-tree-location')?.value;
        
        if (!name || !type || !girth || !location) {
            alert('Please fill in all required fields');
            return;
        }

        const [lat, lng] = location.split(',').map(Number);
        
        if (editingTree) {
            // Update existing tree
            const index = trees.findIndex(t => t.id === selectedTree.id);
            if (index !== -1) {
                trees[index] = {
                    ...trees[index],
                    name,
                    species,
                    description,
                    type,
                    girth,
                    lat,
                    lng
                };
            }
        } else {
            // Add new tree
            const newTree = {
                id: Math.max(...trees.map(t => t.id), 0) + 1,
                name,
                species,
                description,
                type,
                girth,
                lat,
                lng,
                imageUrl: `https://placehold.co/300x200/a3e635/ffffff?text=${name.replace(/ /g, '+')}`
            };
            trees.push(newTree);
        }
        
        updateMapAndList();
        closeTreeModal();
    }

    function deleteTree(treeId) {
        if (confirm(t('confirmDelete'))) {
            trees = trees.filter(t => t.id !== treeId);
            updateMapAndList();
        }
    }

    // User CRUD Functions
    function openUserModal(user = null) {
        selectedUser = user;
        editingUser = user !== null;
        showUserModal = true;
        if (user) {
            // Populate form with user data
            document.getElementById('admin-user-name')?.setAttribute('value', user.name || '');
            document.getElementById('admin-user-email')?.setAttribute('value', user.email || '');
            document.getElementById('admin-user-role')?.setAttribute('value', user.role || '');
            document.getElementById('admin-user-points')?.setAttribute('value', user.points || '');
            document.getElementById('admin-user-badges')?.setAttribute('value', user.badges || '');
        }
    }

    function closeUserModal() {
        showUserModal = false;
        selectedUser = null;
        editingUser = false;
    }

    function saveUser() {
        const name = document.getElementById('admin-user-name')?.value;
        const email = document.getElementById('admin-user-email')?.value;
        const role = document.getElementById('admin-user-role')?.value;
        const points = parseInt(document.getElementById('admin-user-points')?.value);
        const badges = document.getElementById('admin-user-badges')?.value;
        
        if (!name || !email || !role) {
            alert('Please fill in all required fields');
            return;
        }

        if (editingUser) {
            // Update existing user
            const index = users.findIndex(u => u.id === selectedUser.id);
            if (index !== -1) {
                users[index] = {
                    ...users[index],
                    name,
                    email,
                    role,
                    points: points || 0,
                    badges: badges || ''
                };
            }
        } else {
            // Add new user
            const newUser = {
                id: Math.max(...users.map(u => u.id), 0) + 1,
                name,
                email,
                role,
                points: points || 0,
                badges: badges || '',
                joinDate: new Date().toISOString().split('T')[0]
            };
            users.push(newUser);
        }
        
        closeUserModal();
    }

    function deleteUser(userId) {
        if (confirm(t('confirmDelete'))) {
            users = users.filter(u => u.id !== userId);
        }
    }
</script>

<div class="bg-nparks-cream text-nparks-forest antialiased flex flex-col h-screen">
    <header class="sticky top-0 bg-nparks-green shadow-lg z-30 w-full">
        <div class="w-full px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                <button on:click={() => switchView('landing')} class="cursor-pointer">
                    <h1 class="text-xl font-bold text-white hover:text-nparks-mint transition-colors">Tree Explorer</h1>
                </button>
                <nav class="hidden md:flex items-center justify-center flex-1 space-x-8">
                    <button class="font-medium text-nparks-mint hover:text-white transition-colors" class:selected={currentView==='landing'} on:click={() => switchView('landing')}>Home</button>
                    <button class="font-medium text-nparks-mint hover:text-white transition-colors" class:selected={currentView==='map'} on:click={() => switchView('map')}>{t('navMap')}</button>
                    <button class="font-medium text-nparks-mint hover:text-white transition-colors" class:selected={currentView==='learn'} on:click={() => switchView('learn')}>{t('navLearn')}</button>
                    <button class="font-medium text-nparks-mint hover:text-white transition-colors" class:selected={currentView==='community'} on:click={() => switchView('community')}>{t('navCommunity')}</button>
                    <button class="font-medium text-nparks-mint hover:text-white transition-colors" class:selected={currentView==='about'} on:click={() => switchView('about')}>{t('navAbout')}</button>
                    {#if isAdmin}
                        <button class="font-medium text-nparks-mint hover:text-white transition-colors" class:selected={currentView==='admin'} on:click={() => switchView('admin')}>{t('adminPanel')}</button>
                    {/if}
                </nav>
                <div class="flex items-center space-x-4">
                    <div class="relative">
                        <select id="language-switcher" class="block w-full bg-transparent border border-nparks-mint text-white hover:border-white px-4 py-2 pr-8 rounded-md shadow-sm text-sm focus:outline-none focus:ring-2 focus:ring-nparks-mint focus:border-nparks-mint" bind:value={currentLang} on:change={(e)=>setLanguage(e.target.value)}>
                            <option value="en" class="text-black">English</option>
                            <option value="id" class="text-black">Bahasa Indonesia</option>
                        </select>
                    </div>
                    <button id="add-tree-btn-main" class="hidden md:flex items-center btn-primary text-white px-4 py-2 rounded-md transition-colors" on:click={openModal}>
                        {t('addTree')}
                    </button>
                    <button id="add-tree-btn-mobile" class="md:hidden inline-flex items-center btn-primary text-white px-3 py-2 rounded-md transition-colors" on:click={openModal}>
                        {t('addTree')}
                    </button>
                    {#if !isAdmin}
                        <button class="hidden md:flex items-center text-nparks-mint hover:text-white px-3 py-2 rounded-md transition-colors" on:click={() => switchView('admin')}>
                            {t('adminLogin')}
                        </button>
                        <button class="md:hidden inline-flex items-center text-nparks-mint hover:text-white px-3 py-2 rounded-md transition-colors" on:click={() => switchView('admin')}>
                            {t('adminLogin')}
                        </button>
                    {:else}
                        <button class="hidden md:flex items-center text-nparks-mint hover:text-white px-3 py-2 rounded-md transition-colors" on:click={adminLogout}>
                            {t('logout')}
                        </button>
                        <button class="md:hidden inline-flex items-center text-nparks-mint hover:text-white px-3 py-2 rounded-md transition-colors" on:click={adminLogout}>
                            {t('logout')}
                        </button>
                    {/if}
                </div>
            </div>
        </div>
    </header>

    <main class="flex-1 flex flex-col md:flex-row overflow-hidden">
        <!-- Landing Page -->
        <div class="view w-full overflow-y-auto" class:hidden={currentView!=='landing'}>
            <!-- Hero Section -->
            <section class="hero-gradient min-h-screen flex items-center justify-center relative overflow-hidden">
                <!-- Background Images -->
                <div class="absolute inset-0 opacity-20">
                    <img src="https://images.unsplash.com/photo-1441974231531-c6227db76b6e?ixlib=rb-4.0.3&auto=format&fit=crop&w=2071&q=80" alt="Forest" class="w-full h-full object-cover">
                </div>
                
                <div class="container mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
                    <div class="text-center max-w-4xl mx-auto">
                        <div class="animate-fadeInUp">
                            <h1 class="playfair text-5xl md:text-7xl font-bold text-white mb-6 leading-tight">
                                {t('heroTitle')}
                                <span class="block text-nparks-mint">{t('heroSubtitle')}</span>
                            </h1>
                            <p class="text-xl md:text-2xl text-nparks-mint mb-8 max-w-3xl mx-auto leading-relaxed">
                                {t('heroDescription')}
                            </p>
                            <div class="flex flex-col sm:flex-row gap-4 justify-center items-center">
                                <button 
                                    class="btn-primary text-white px-8 py-4 rounded-lg text-lg font-semibold hover-lift flex items-center"
                                    on:click={() => switchView('map')}
                                >
                                    <svg class="h-6 w-6 mr-2" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-.553-.894L15 4m0 13V4m0 0L9 7"/>
                                    </svg>
                                    {t('exploreMap')}
                                </button>
                                <button 
                                    class="btn-secondary text-white px-8 py-4 rounded-lg text-lg font-semibold hover-lift flex items-center"
                                    on:click={() => switchView('learn')}
                                >
                                    <svg class="h-6 w-6 mr-2" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.746 0 3.332.477 4.5 1.253v13C19.832 18.477 18.246 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/>
                                    </svg>
                                    {t('learnAboutTrees')}
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- Features Section -->
            <section class="py-20 feature-gradient">
                <div class="container mx-auto px-4 sm:px-6 lg:px-8">
                    <div class="text-center mb-16">
                        <h2 class="playfair text-4xl md:text-5xl font-bold text-nparks-forest mb-6">
                            {t('featuresTitle')}
                        </h2>
                        <p class="text-xl text-nparks-brown max-w-3xl mx-auto">
                            {t('featuresDescription')}
                        </p>
                    </div>
                    
                    <div class="grid md:grid-cols-3 gap-8 max-w-6xl mx-auto">
                        <!-- Feature 1: Interactive Map -->
                        <div class="bg-white p-8 rounded-2xl shadow-lg hover-lift text-center border border-nparks-mint/20">
                            <div class="mb-6">
                                <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80" alt="Interactive Map" class="w-full h-48 object-cover rounded-lg">
                            </div>
                            <h3 class="text-2xl font-bold text-nparks-forest mb-4">{t('feature1Title')}</h3>
                            <p class="text-nparks-brown mb-6">
                                {t('feature1Description')}
                            </p>
                            <button 
                                class="btn-primary text-white px-6 py-3 rounded-lg font-semibold"
                                on:click={() => switchView('map')}
                            >
                                {t('startExploring')}
                            </button>
                        </div>

                        <!-- Feature 2: Community Contribution -->
                        <div class="bg-white p-8 rounded-2xl shadow-lg hover-lift text-center border border-nparks-mint/20">
                            <div class="mb-6">
                                <img src="https://images.unsplash.com/photo-1441974231531-c6227db76b6e?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80" alt="Community Contribution" class="w-full h-48 object-cover rounded-lg">
                            </div>
                            <h3 class="text-2xl font-bold text-nparks-forest mb-4">{t('feature2Title')}</h3>
                            <p class="text-nparks-brown mb-6">
                                {t('feature2Description')}
                            </p>
                            <button 
                                class="btn-primary text-white px-6 py-3 rounded-lg font-semibold"
                                on:click={() => { switchView('map'); setTimeout(() => openModal(), 100); }}
                            >
                                {t('submitTree')}
                            </button>
                        </div>

                        <!-- Feature 3: Education -->
                        <div class="bg-white p-8 rounded-2xl shadow-lg hover-lift text-center border border-nparks-mint/20">
                            <div class="mb-6">
                                <img src="https://images.unsplash.com/photo-1447752875215-b2761acb3c5d?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80" alt="Education" class="w-full h-48 object-cover rounded-lg">
                            </div>
                            <h3 class="text-2xl font-bold text-nparks-forest mb-4">{t('feature3Title')}</h3>
                            <p class="text-nparks-brown mb-6">
                                {t('feature3Description')}
                            </p>
                            <button 
                                class="btn-primary text-white px-6 py-3 rounded-lg font-semibold"
                                on:click={() => switchView('learn')}
                            >
                                {t('startLearning')}
                            </button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- Gallery Section -->
            <section class="py-20 bg-white">
                <div class="container mx-auto px-4 sm:px-6 lg:px-8">
                    <div class="text-center mb-16">
                        <h2 class="playfair text-4xl md:text-5xl font-bold text-nparks-forest mb-6">
                            {t('galleryTitle')}
                        </h2>
                        <p class="text-xl text-nparks-brown max-w-3xl mx-auto">
                            {t('galleryDescription')}
                        </p>
                    </div>
                    
                    <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6 max-w-6xl mx-auto">
                        <div class="relative group overflow-hidden rounded-2xl shadow-lg hover-lift">
                            <img src="https://images.unsplash.com/photo-1441974231531-c6227db76b6e?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Urban Forest" class="w-full h-64 object-cover group-hover:scale-105 transition-transform duration-300">
                            <div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300">
                                <div class="absolute bottom-4 left-4 text-white">
                                    <h3 class="text-lg font-semibold">{t('galleryItem1')}</h3>
                                    <p class="text-sm">{t('galleryItem1Desc')}</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="relative group overflow-hidden rounded-2xl shadow-lg hover-lift">
                            <img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Tree Mapping" class="w-full h-64 object-cover group-hover:scale-105 transition-transform duration-300">
                            <div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300">
                                <div class="absolute bottom-4 left-4 text-white">
                                    <h3 class="text-lg font-semibold">{t('galleryItem2')}</h3>
                                    <p class="text-sm">{t('galleryItem2Desc')}</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="relative group overflow-hidden rounded-2xl shadow-lg hover-lift">
                            <img src="https://images.unsplash.com/photo-1447752875215-b2761acb3c5d?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Community" class="w-full h-64 object-cover group-hover:scale-105 transition-transform duration-300">
                            <div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300">
                                <div class="absolute bottom-4 left-4 text-white">
                                    <h3 class="text-lg font-semibold">{t('galleryItem3')}</h3>
                                    <p class="text-sm">{t('galleryItem3Desc')}</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="relative group overflow-hidden rounded-2xl shadow-lg hover-lift">
                            <img src="https://images.unsplash.com/photo-1441974231531-c6227db76b6e?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Conservation" class="w-full h-64 object-cover group-hover:scale-105 transition-transform duration-300">
                            <div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300">
                                <div class="absolute bottom-4 left-4 text-white">
                                    <h3 class="text-lg font-semibold">{t('galleryItem4')}</h3>
                                    <p class="text-sm">{t('galleryItem4Desc')}</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="relative group overflow-hidden rounded-2xl shadow-lg hover-lift">
                            <img src="https://images.unsplash.com/photo-1472214103451-9374bd1c798e?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Education" class="w-full h-64 object-cover group-hover:scale-105 transition-transform duration-300">
                            <div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300">
                                <div class="absolute bottom-4 left-4 text-white">
                                    <h3 class="text-lg font-semibold">{t('galleryItem5')}</h3>
                                    <p class="text-sm">{t('galleryItem5Desc')}</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="relative group overflow-hidden rounded-2xl shadow-lg hover-lift">
                            <img src="https://images.unsplash.com/photo-1559757148-5c350d0d3c56?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Research" class="w-full h-64 object-cover group-hover:scale-105 transition-transform duration-300">
                            <div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300">
                                <div class="absolute bottom-4 left-4 text-white">
                                    <h3 class="text-lg font-semibold">{t('galleryItem6')}</h3>
                                    <p class="text-sm">{t('galleryItem6Desc')}</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- Stats Section -->
            <section class="py-20 bg-nparks-cream">
                <div class="container mx-auto px-4 sm:px-6 lg:px-8">
                    <div class="text-center mb-16">
                        <h2 class="playfair text-4xl md:text-5xl font-bold text-nparks-forest mb-6">
                            {t('statsTitle')}
                        </h2>
                        <p class="text-xl text-nparks-brown max-w-3xl mx-auto">
                            {t('statsDescription')}
                        </p>
                    </div>
                    
                    <div class="grid md:grid-cols-4 gap-8 max-w-4xl mx-auto">
                        <div class="text-center">
                            <div class="text-5xl font-bold text-nparks-green mb-2">500+</div>
                            <div class="text-lg text-nparks-brown">{t('treesMapped')}</div>
                        </div>
                        <div class="text-center">
                            <div class="text-5xl font-bold text-nparks-earth mb-2">1,200+</div>
                            <div class="text-lg text-nparks-brown">{t('communityMembers')}</div>
                        </div>
                        <div class="text-center">
                            <div class="text-5xl font-bold text-nparks-olive mb-2">50+</div>
                            <div class="text-lg text-nparks-brown">{t('treeSpecies')}</div>
                        </div>
                        <div class="text-center">
                            <div class="text-5xl font-bold text-nparks-sage mb-2">25+</div>
                            <div class="text-lg text-nparks-brown">{t('neighborhoods')}</div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- Call to Action Section -->
            <section class="py-20 hero-gradient">
                <div class="container mx-auto px-4 sm:px-6 lg:px-8">
                    <div class="text-center max-w-4xl mx-auto">
                        <h2 class="playfair text-4xl md:text-5xl font-bold text-white mb-6">
                            {t('ctaTitle')}
                        </h2>
                        <p class="text-xl text-nparks-mint mb-8 max-w-2xl mx-auto">
                            {t('ctaDescription')}
                        </p>
                        <div class="flex flex-col sm:flex-row gap-4 justify-center items-center">
                            <button 
                                class="bg-white text-nparks-forest px-8 py-4 rounded-lg text-lg font-semibold hover:bg-nparks-mint/10 transition-all duration-300 hover-lift flex items-center"
                                on:click={() => switchView('map')}
                            >
                                <svg class="h-6 w-6 mr-2" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-.553-.894L15 4m0 13V4m0 0L9 7"/>
                                </svg>
                                {t('startExploringNow')}
                            </button>
                            <button 
                                class="border-2 border-white text-white px-8 py-4 rounded-lg text-lg font-semibold hover:bg-white hover:text-nparks-forest transition-all duration-300 hover-lift flex items-center"
                                on:click={() => switchView('community')}
                            >
                                <svg class="h-6 w-6 mr-2" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"/>
                                </svg>
                                {t('joinCommunity')}
                            </button>
                        </div>
                    </div>
                </div>
            </section>
        </div>

        <div class="view flex-1 flex flex-col md:flex-row" class:hidden={currentView!=='map'}>
            <aside id="sidebar" class="w-full md:w-80 lg:w-96 bg-nparks-cream p-4 overflow-y-auto custom-scrollbar flex flex-col shadow-lg z-20 transition-all duration-300 ease-in-out border-r border-nparks-mint/20">
                <div class="flex-shrink-0">
                    <h2 class="text-lg font-bold text-nparks-forest">Filters</h2>
                    <div class="mt-4">
                        <label for="tree-type" class="block text-sm font-medium text-nparks-brown">Tree Type</label>
                        <select id="tree-type" class="mt-1 block w-full pl-3 pr-10 py-2 text-base border-nparks-sage focus:outline-none focus:ring-nparks-green focus:border-nparks-green sm:text-sm rounded-md bg-white" on:change={updateMapAndList}>
                            <option value="all">All</option>
                            <option value="native">Native</option>
                            <option value="flowering">Flowering</option>
                            <option value="heritage">Heritage</option>
                        </select>
                    </div>
                    <div class="mt-4">
                        <label for="tree-girth" class="block text-sm font-medium text-nparks-brown">Girth Size (meters)</label>
                        <select id="tree-girth" class="mt-1 block w-full pl-3 pr-10 py-2 text-base border-nparks-sage focus:outline-none focus:ring-nparks-green focus:border-nparks-green sm:text-sm rounded-md bg-white" on:change={updateMapAndList}>
                            <option value="all">All</option>
                            <option value="0-0.5">Small (0.1 - 0.5m)</option>
                            <option value="0.5-1.0">Medium (0.5 - 1.0m)</option>
                            <option value="1.0+">Large (1.0m+)</option>
                        </select>
                    </div>
                    <div class="mt-6 border-t border-nparks-sage pt-4">
                        <div class="flex justify-between items-center">
                            <h3 class="text-md font-bold text-nparks-forest">Mapped Trees</h3>
                            <span id="tree-count" class="text-sm font-medium bg-nparks-green text-white px-2.5 py-0.5 rounded-full">{filteredTrees.length}</span>
                        </div>
                    </div>
                </div>
                <div id="tree-list" class="flex-1 mt-4 space-y-2 overflow-y-auto custom-scrollbar">
                    {#if filteredTrees.length === 0}
                    <p class="text-center text-nparks-sage mt-4">No trees found matching criteria.</p>
                    {:else}
                    {#each filteredTrees as tree}
                        <div role="button" tabindex="0" class="p-3 bg-white rounded-lg cursor-pointer hover:bg-nparks-mint/20 border border-transparent hover:border-nparks-green transition-all duration-200" on:click={() => { map.setView([tree.lat, tree.lng], 17); markersLayer.eachLayer(layer => { if (layer.treeId === tree.id) layer.openPopup(); }); }} on:keydown={(e)=>{ if(e.key==='Enter' || e.key===' ') { e.preventDefault(); map.setView([tree.lat, tree.lng], 17); markersLayer.eachLayer(layer => { if (layer.treeId === tree.id) layer.openPopup(); }); } }}>
                            <h4 class="font-semibold text-nparks-forest">{tree.name}</h4>
                            <p class="text-sm text-nparks-brown italic">{tree.species}</p>
                        </div>
                    {/each}
                    {/if}
                </div>
            </aside>
            <div id="map" class="flex-1 h-64 md:h-auto"></div>
        </div>

        <div class="view w-full p-4 md:p-8 overflow-y-auto custom-scrollbar bg-nparks-cream" class:hidden={currentView!=='learn'}>
            <div class="max-w-4xl mx-auto">
                <h1 class="text-3xl font-bold mb-6 text-nparks-forest">Learn About Local Trees</h1>
                <div class="space-y-8">
                    <div class="bg-white p-6 rounded-lg shadow border border-nparks-mint/20">
                        <h2 class="text-2xl font-semibold mb-3 text-nparks-green">The Importance of Native Trees</h2>
                        <p class="text-nparks-brown">Native trees are crucial for our ecosystem. They provide food and shelter for local wildlife, require less water and maintenance once established, and are perfectly adapted to the local climate and soil conditions. Planting native trees helps restore biodiversity and creates a healthier environment for everyone.</p>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow border border-nparks-mint/20">
                        <h2 class="text-2xl font-semibold mb-3 text-nparks-green">How to Identify a Durian Tree</h2>
                        <p class="text-nparks-brown">The Durian tree (Durio zibethinus) is famous for its large, spiky fruit. Look for a tall tree, up to 50 meters, with a straight trunk. Its leaves are evergreen, oblong, and glossy green on top with a coppery-gold underside. The flowers are large and hang in clusters, and of course, the distinctive fruit is unmistakable!</p>
                    </div>
                </div>
            </div>
        </div>

        <div class="view w-full p-4 md:p-8 overflow-y-auto custom-scrollbar bg-nparks-cream" class:hidden={currentView!=='community'}>
            <div class="max-w-4xl mx-auto">
                <h1 class="text-3xl font-bold mb-6 text-nparks-forest">Community Leaderboard</h1>
                <div class="bg-white rounded-lg shadow overflow-hidden border border-nparks-mint/20">
                    <table class="min-w-full divide-y divide-nparks-sage">
                        <thead class="bg-nparks-mint/10">
                            <tr>
                                <th class="px-6 py-3 text-left text-xs font-medium text-nparks-brown uppercase tracking-wider">Rank</th>
                                <th class="px-6 py-3 text-left text-xs font-medium text-nparks-brown uppercase tracking-wider">User</th>
                                <th class="px-6 py-3 text-left text-xs font-medium text-nparks-brown uppercase tracking-wider">Points</th>
                                <th class="px-6 py-3 text-left text-xs font-medium text-nparks-brown uppercase tracking-wider">Badges</th>
                            </tr>
                        </thead>
                        <tbody class="bg-white divide-y divide-nparks-sage">
                            {#each communityMembers as member}
                            <tr class="hover:bg-nparks-mint/5">
                                <td class="px-6 py-4 whitespace-nowrap text-sm font-medium text-nparks-forest">{member.rank}</td>
                                <td class="px-6 py-4 whitespace-nowrap text-sm text-nparks-brown">{member.name}</td>
                                <td class="px-6 py-4 whitespace-nowrap text-sm text-nparks-brown">{member.points}</td>
                                <td class="px-6 py-4 whitespace-nowrap text-2xl">{member.badges}</td>
                            </tr>
                            {/each}
                        </tbody>
                    </table>
                </div>
                <div class="mt-8 bg-white p-6 rounded-lg shadow border border-nparks-mint/20">
                    <h2 class="text-2xl font-semibold mb-3 text-nparks-green">Upcoming Events</h2>
                    <p class="text-nparks-brown">Join us for a community tree planting day on Saturday at 9 AM at the City Park! Gloves and tools will be provided. Let's make our city greener together.</p>
                </div>
            </div>
        </div>

        <div class="view w-full p-4 md:p-8 overflow-y-auto custom-scrollbar bg-nparks-cream" class:hidden={currentView!=='about'}>
            <div class="max-w-4xl mx-auto bg-white p-8 rounded-lg shadow border border-nparks-mint/20">
                <h1 class="text-3xl font-bold mb-4 text-nparks-forest">About Tree Explorer</h1>
                <p class="mb-4 text-nparks-brown">Tree Explorer is a community-driven initiative to map, learn about, and protect the local trees that make our environment beautiful and healthy. Our goal is to raise awareness and encourage hands-on participation in urban forestry and conservation.</p>
                <p class="text-nparks-brown">This application is a prototype developed in response to an RFQ for a community-focused environmental education platform. It demonstrates the core functionalities, including an interactive map, educational resources, and gamified community engagement.</p>
                <div class="mt-6 border-t border-nparks-sage pt-6">
                    <h2 class="text-xl font-semibold mb-3 text-nparks-green">Maintenance Notice</h2>
                    <p class="text-nparks-brown">There are no scheduled maintenance activities at this time. The platform is fully operational.</p>
                </div>
                <div class="mt-6 border-t border-nparks-sage pt-6">
                    <h2 class="text-xl font-semibold mb-3 text-red-600">Scam Alert</h2>
                    <p class="text-nparks-brown">Please be aware: Our volunteers will never ask for personal financial information or donations via direct message. All official communications and fundraising will be done through our official website and channels. Stay safe!</p>
                </div>
            </div>
        </div>

        <!-- Admin Panel -->
        <div class="view w-full overflow-y-auto bg-nparks-cream" class:hidden={currentView!=='admin'}>
            {#if !isAdmin}
                <div class="min-h-screen flex items-center justify-center">
                    <div class="bg-white p-8 rounded-lg shadow-lg border border-nparks-mint/20 max-w-md w-full">
                        <h2 class="text-2xl font-bold text-nparks-forest mb-6 text-center">{t('adminLogin')}</h2>
                        <div class="space-y-4">
                            <div>
                                <label for="admin-password" class="block text-sm font-medium text-nparks-brown mb-2">{t('adminPassword')}</label>
                                <input type="password" id="admin-password" bind:value={adminPassword} class="w-full px-3 py-2 border border-nparks-sage rounded-md focus:outline-none focus:ring-2 focus:ring-nparks-green focus:border-nparks-green" placeholder="Enter admin password">
                            </div>
                            <button on:click={adminLogin} class="w-full btn-primary text-white py-2 rounded-md font-semibold">
                                {t('login')}
                            </button>
                        </div>
                    </div>
                </div>
            {:else}
                <div class="p-6">
                    <div class="max-w-7xl mx-auto">
                        <!-- Admin Header -->
                        <div class="mb-8">
                            <h1 class="text-3xl font-bold text-nparks-forest mb-2">{t('adminPanel')}</h1>
                            <p class="text-nparks-brown">Manage trees and users in your Tree Explorer system</p>
                        </div>

                        <!-- Dashboard Stats -->
                        <div class="grid md:grid-cols-4 gap-6 mb-8">
                            <div class="bg-white p-6 rounded-lg shadow border border-nparks-mint/20">
                                <div class="text-3xl font-bold text-nparks-green mb-2">{trees.length}</div>
                                <div class="text-nparks-brown">{t('totalTrees')}</div>
                            </div>
                            <div class="bg-white p-6 rounded-lg shadow border border-nparks-mint/20">
                                <div class="text-3xl font-bold text-nparks-earth mb-2">{users.length}</div>
                                <div class="text-nparks-brown">{t('totalUsers')}</div>
                            </div>
                            <div class="bg-white p-6 rounded-lg shadow border border-nparks-mint/20">
                                <div class="text-3xl font-bold text-nparks-olive mb-2">{trees.filter(t => t.type === 'native').length}</div>
                                <div class="text-nparks-brown">Native Trees</div>
                            </div>
                            <div class="bg-white p-6 rounded-lg shadow border border-nparks-mint/20">
                                <div class="text-3xl font-bold text-nparks-sage mb-2">{users.filter(u => u.role === 'admin').length}</div>
                                <div class="text-nparks-brown">Admins</div>
                            </div>
                        </div>

                        <!-- Admin Navigation Tabs -->
                        <div class="bg-white rounded-lg shadow border border-nparks-mint/20 mb-6">
                            <div class="border-b border-nparks-sage">
                                <nav class="flex space-x-8 px-6">
                                    <button class="py-4 px-1 border-b-2 border-nparks-green font-medium text-nparks-forest" on:click={() => switchView('admin')}>
                                        {t('dashboard')}
                                    </button>
                                    <button class="py-4 px-1 border-b-2 border-transparent font-medium text-nparks-brown hover:text-nparks-forest" on:click={() => switchView('admin-trees')}>
                                        {t('manageTrees')}
                                    </button>
                                    <button class="py-4 px-1 border-b-2 border-transparent font-medium text-nparks-brown hover:text-nparks-forest" on:click={() => switchView('admin-users')}>
                                        {t('manageUsers')}
                                    </button>
                                </nav>
                            </div>
                        </div>

                        <!-- Tree Management -->
                        {#if currentView === 'admin-trees'}
                            <div class="bg-white rounded-lg shadow border border-nparks-mint/20">
                                <div class="p-6 border-b border-nparks-sage">
                                    <div class="flex justify-between items-center">
                                        <h2 class="text-xl font-semibold text-nparks-forest">{t('manageTrees')}</h2>
                                        <button on:click={() => openTreeModal()} class="btn-primary text-white px-4 py-2 rounded-md">
                                            {t('addNew')} Tree
                                        </button>
                                    </div>
                                </div>
                                <div class="overflow-x-auto">
                                    <table class="min-w-full divide-y divide-nparks-sage">
                                        <thead class="bg-nparks-mint/10">
                                            <tr>
                                                <th class="px-6 py-3 text-left text-xs font-medium text-nparks-brown uppercase tracking-wider">Name</th>
                                                <th class="px-6 py-3 text-left text-xs font-medium text-nparks-brown uppercase tracking-wider">Species</th>
                                                <th class="px-6 py-3 text-left text-xs font-medium text-nparks-brown uppercase tracking-wider">Type</th>
                                                <th class="px-6 py-3 text-left text-xs font-medium text-nparks-brown uppercase tracking-wider">Girth</th>
                                                <th class="px-6 py-3 text-left text-xs font-medium text-nparks-brown uppercase tracking-wider">Location</th>
                                                <th class="px-6 py-3 text-left text-xs font-medium text-nparks-brown uppercase tracking-wider">Actions</th>
                                            </tr>
                                        </thead>
                                        <tbody class="bg-white divide-y divide-nparks-sage">
                                            {#each trees as tree}
                                                <tr class="hover:bg-nparks-mint/5">
                                                    <td class="px-6 py-4 whitespace-nowrap text-sm font-medium text-nparks-forest">{tree.name}</td>
                                                    <td class="px-6 py-4 whitespace-nowrap text-sm text-nparks-brown">{tree.species}</td>
                                                    <td class="px-6 py-4 whitespace-nowrap text-sm text-nparks-brown capitalize">{tree.type}</td>
                                                    <td class="px-6 py-4 whitespace-nowrap text-sm text-nparks-brown">{tree.girth}m</td>
                                                    <td class="px-6 py-4 whitespace-nowrap text-sm text-nparks-brown">{tree.lat.toFixed(4)}, {tree.lng.toFixed(4)}</td>
                                                    <td class="px-6 py-4 whitespace-nowrap text-sm font-medium">
                                                        <button on:click={() => openTreeModal(tree)} class="text-nparks-green hover:text-nparks-forest mr-3">{t('edit')}</button>
                                                        <button on:click={() => deleteTree(tree.id)} class="text-red-600 hover:text-red-800">{t('delete')}</button>
                                                    </td>
                                                </tr>
                                            {/each}
                                        </tbody>
                                    </table>
                                </div>
                            </div>
                        {/if}

                        <!-- User Management -->
                        {#if currentView === 'admin-users'}
                            <div class="bg-white rounded-lg shadow border border-nparks-mint/20">
                                <div class="p-6 border-b border-nparks-sage">
                                    <div class="flex justify-between items-center">
                                        <h2 class="text-xl font-semibold text-nparks-forest">{t('manageUsers')}</h2>
                                        <button on:click={() => openUserModal()} class="btn-primary text-white px-4 py-2 rounded-md">
                                            {t('addNew')} User
                                        </button>
                                    </div>
                                </div>
                                <div class="overflow-x-auto">
                                    <table class="min-w-full divide-y divide-nparks-sage">
                                        <thead class="bg-nparks-mint/10">
                                            <tr>
                                                <th class="px-6 py-3 text-left text-xs font-medium text-nparks-brown uppercase tracking-wider">Name</th>
                                                <th class="px-6 py-3 text-left text-xs font-medium text-nparks-brown uppercase tracking-wider">Email</th>
                                                <th class="px-6 py-3 text-left text-xs font-medium text-nparks-brown uppercase tracking-wider">Role</th>
                                                <th class="px-6 py-3 text-left text-xs font-medium text-nparks-brown uppercase tracking-wider">Points</th>
                                                <th class="px-6 py-3 text-left text-xs font-medium text-nparks-brown uppercase tracking-wider">Badges</th>
                                                <th class="px-6 py-3 text-left text-xs font-medium text-nparks-brown uppercase tracking-wider">Actions</th>
                                            </tr>
                                        </thead>
                                        <tbody class="bg-white divide-y divide-nparks-sage">
                                            {#each users as user}
                                                <tr class="hover:bg-nparks-mint/5">
                                                    <td class="px-6 py-4 whitespace-nowrap text-sm font-medium text-nparks-forest">{user.name}</td>
                                                    <td class="px-6 py-4 whitespace-nowrap text-sm text-nparks-brown">{user.email}</td>
                                                    <td class="px-6 py-4 whitespace-nowrap text-sm text-nparks-brown capitalize">{user.role}</td>
                                                    <td class="px-6 py-4 whitespace-nowrap text-sm text-nparks-brown">{user.points}</td>
                                                    <td class="px-6 py-4 whitespace-nowrap text-sm text-nparks-brown">{user.badges}</td>
                                                    <td class="px-6 py-4 whitespace-nowrap text-sm font-medium">
                                                        <button on:click={() => openUserModal(user)} class="text-nparks-green hover:text-nparks-forest mr-3">{t('edit')}</button>
                                                        <button on:click={() => deleteUser(user.id)} class="text-red-600 hover:text-red-800">{t('delete')}</button>
                                                    </td>
                                                </tr>
                                            {/each}
                                        </tbody>
                                    </table>
                                </div>
                            </div>
                        {/if}
                    </div>
                </div>
            {/if}
        </div>
    </main>

    <div id="add-tree-modal" class="fixed inset-0 bg-black bg-opacity-50 hidden items-center justify-center z-[1000] p-4 pointer-events-none">
        <div class="bg-white rounded-lg shadow-xl w-full max-w-lg p-6 relative pointer-events-auto border border-nparks-mint/20">
            <button id="close-modal-btn" aria-label="Close" class="absolute top-4 right-4 text-nparks-sage hover:text-nparks-brown" on:click={closeModal}>
                <svg class="h-6 w-6" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" /></svg>
            </button>
            <h3 class="text-2xl font-bold mb-4 text-nparks-forest">Add a New Tree</h3>
            <form id="add-tree-form" class="space-y-4" on:submit|preventDefault={handleAddTreeSubmit}>
                <div>
                    <label for="tree-name-input" class="block text-sm font-medium text-nparks-brown">Tree Name (Common)</label>
                    <input type="text" id="tree-name-input" required class="mt-1 block w-full border border-nparks-sage rounded-md shadow-sm py-2 px-3 focus:outline-none focus:ring-nparks-green focus:border-nparks-green">
                </div>
                <div>
                    <label for="tree-species-input" class="block text-sm font-medium text-nparks-brown">Species (Scientific)</label>
                    <input type="text" id="tree-species-input" class="mt-1 block w-full border border-nparks-sage rounded-md shadow-sm py-2 px-3 focus:outline-none focus:ring-nparks-green focus:border-nparks-green">
                </div>
                <div>
                    <label for="tree-description-input" class="block text-sm font-medium text-nparks-brown">Description</label>
                    <textarea id="tree-description-input" rows="3" class="mt-1 block w-full border border-nparks-sage rounded-md shadow-sm py-2 px-3 focus:outline-none focus:ring-nparks-green focus:border-nparks-green"></textarea>
                </div>
                <div>
                    <label for="tree-type-input" class="block text-sm font-medium text-nparks-brown">Tree Type</label>
                    <select id="tree-type-input" required class="mt-1 block w-full border border-nparks-sage rounded-md shadow-sm py-2 px-3 focus:outline-none focus:ring-nparks-green focus:border-nparks-green">
                        <option value="native">Native</option>
                        <option value="flowering">Flowering</option>
                        <option value="heritage">Heritage</option>
                        <option value="other">Other</option>
                    </select>
                </div>
                <div>
                    <label for="tree-girth-input" class="block text-sm font-medium text-nparks-brown">Girth (meters)</label>
                    <input type="number" step="0.1" min="0" id="tree-girth-input" required class="mt-1 block w-full border border-nparks-sage rounded-md shadow-sm py-2 px-3 focus:outline-none focus:ring-nparks-green focus:border-nparks-green">
                </div>
                <div>
                    <label for="tree-location-input" class="block text-sm font-medium text-nparks-brown">Location</label>
                    <p class="text-sm text-nparks-sage">Click on the map to set location.</p>
                    <input type="text" id="tree-location-input" readonly required class="mt-1 block w-full border bg-nparks-cream border-nparks-sage rounded-md shadow-sm py-2 px-3">
                </div>
                <div class="flex justify-end pt-4">
                    <button type="button" id="cancel-modal-btn" class="btn-secondary text-nparks-brown px-4 py-2 rounded-md mr-2" on:click={closeModal}>Cancel</button>
                    <button type="submit" class="btn-primary text-white px-4 py-2 rounded-md">Submit Tree</button>
                </div>
            </form>
        </div>
    </div>

    <div id="toast" class="fixed bottom-5 right-5 bg-nparks-green text-white py-2 px-4 rounded-lg shadow-lg opacity-0 transition-opacity duration-300 z-50">
        <p id="toast-message"></p>
    </div>

    <!-- Admin Tree Modal -->
    {#if showTreeModal}
        <div class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-[1000] p-4">
            <div class="bg-white rounded-lg shadow-xl w-full max-w-lg p-6 relative border border-nparks-mint/20">
                <button on:click={closeTreeModal} class="absolute top-4 right-4 text-nparks-sage hover:text-nparks-brown" aria-label="Close modal">
                    <svg class="h-6 w-6" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" /></svg>
                </button>
                <h3 class="text-2xl font-bold mb-4 text-nparks-forest">
                    {editingTree ? 'Edit Tree' : 'Add New Tree'}
                </h3>
                <form on:submit|preventDefault={saveTree} class="space-y-4">
                    <div>
                        <label for="admin-tree-name" class="block text-sm font-medium text-nparks-brown mb-2">{t('treeName')} *</label>
                        <input type="text" id="admin-tree-name" required class="w-full px-3 py-2 border border-nparks-sage rounded-md focus:outline-none focus:ring-2 focus:ring-nparks-green focus:border-nparks-green">
                    </div>
                    <div>
                        <label for="admin-tree-species" class="block text-sm font-medium text-nparks-brown mb-2">{t('treeSpecies')}</label>
                        <input type="text" id="admin-tree-species" class="w-full px-3 py-2 border border-nparks-sage rounded-md focus:outline-none focus:ring-2 focus:ring-nparks-green focus:border-nparks-green">
                    </div>
                    <div>
                        <label for="admin-tree-description" class="block text-sm font-medium text-nparks-brown mb-2">{t('treeDescription')}</label>
                        <textarea id="admin-tree-description" rows="3" class="w-full px-3 py-2 border border-nparks-sage rounded-md focus:outline-none focus:ring-2 focus:ring-nparks-green focus:border-nparks-green"></textarea>
                    </div>
                    <div>
                        <label for="admin-tree-type" class="block text-sm font-medium text-nparks-brown mb-2">{t('treeType')} *</label>
                        <select id="admin-tree-type" required class="w-full px-3 py-2 border border-nparks-sage rounded-md focus:outline-none focus:ring-2 focus:ring-nparks-green focus:border-nparks-green">
                            <option value="native">Native</option>
                            <option value="flowering">Flowering</option>
                            <option value="heritage">Heritage</option>
                            <option value="other">Other</option>
                        </select>
                    </div>
                    <div>
                        <label for="admin-tree-girth" class="block text-sm font-medium text-nparks-brown mb-2">{t('treeGirth')} *</label>
                        <input type="number" step="0.1" min="0" id="admin-tree-girth" required class="w-full px-3 py-2 border border-nparks-sage rounded-md focus:outline-none focus:ring-2 focus:ring-nparks-green focus:border-nparks-green">
                    </div>
                    <div>
                        <label for="admin-tree-location" class="block text-sm font-medium text-nparks-brown mb-2">{t('treeLocation')} *</label>
                        <input type="text" id="admin-tree-location" required class="w-full px-3 py-2 border border-nparks-sage rounded-md focus:outline-none focus:ring-2 focus:ring-nparks-green focus:border-nparks-green" placeholder="lat, lng (e.g., -6.1754, 106.8272)">
                    </div>
                    <div class="flex justify-end pt-4 space-x-3">
                        <button type="button" on:click={closeTreeModal} class="btn-secondary text-nparks-brown px-4 py-2 rounded-md">
                            {t('cancel')}
                        </button>
                        <button type="submit" class="btn-primary text-white px-4 py-2 rounded-md">
                            {t('save')}
                        </button>
                    </div>
                </form>
            </div>
        </div>
    {/if}

    <!-- Admin User Modal -->
    {#if showUserModal}
        <div class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-[1000] p-4">
            <div class="bg-white rounded-lg shadow-xl w-full max-w-lg p-6 relative border border-nparks-mint/20">
                <button on:click={closeUserModal} class="absolute top-4 right-4 text-nparks-sage hover:text-nparks-brown" aria-label="Close modal">
                    <svg class="h-6 w-6" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" /></svg>
                </button>
                <h3 class="text-2xl font-bold mb-4 text-nparks-forest">
                    {editingUser ? 'Edit User' : 'Add New User'}
                </h3>
                <form on:submit|preventDefault={saveUser} class="space-y-4">
                    <div>
                        <label for="admin-user-name" class="block text-sm font-medium text-nparks-brown mb-2">{t('userName')} *</label>
                        <input type="text" id="admin-user-name" required class="w-full px-3 py-2 border border-nparks-sage rounded-md focus:outline-none focus:ring-2 focus:ring-nparks-green focus:border-nparks-green">
                    </div>
                    <div>
                        <label for="admin-user-email" class="block text-sm font-medium text-nparks-brown mb-2">{t('userEmail')} *</label>
                        <input type="email" id="admin-user-email" required class="w-full px-3 py-2 border border-nparks-sage rounded-md focus:outline-none focus:ring-2 focus:ring-nparks-green focus:border-nparks-green">
                    </div>
                    <div>
                        <label for="admin-user-role" class="block text-sm font-medium text-nparks-brown mb-2">{t('userRole')} *</label>
                        <select id="admin-user-role" required class="w-full px-3 py-2 border border-nparks-sage rounded-md focus:outline-none focus:ring-2 focus:ring-nparks-green focus:border-nparks-green">
                            <option value="user">User</option>
                            <option value="moderator">Moderator</option>
                            <option value="admin">Admin</option>
                        </select>
                    </div>
                    <div>
                        <label for="admin-user-points" class="block text-sm font-medium text-nparks-brown mb-2">{t('userPoints')}</label>
                        <input type="number" min="0" id="admin-user-points" class="w-full px-3 py-2 border border-nparks-sage rounded-md focus:outline-none focus:ring-2 focus:ring-nparks-green focus:border-nparks-green">
                    </div>
                    <div>
                        <label for="admin-user-badges" class="block text-sm font-medium text-nparks-brown mb-2">{t('userBadges')}</label>
                        <input type="text" id="admin-user-badges" class="w-full px-3 py-2 border border-nparks-sage rounded-md focus:outline-none focus:ring-2 focus:ring-nparks-green focus:border-nparks-green" placeholder="🌳🌲🌿">
                    </div>
                    <div class="flex justify-end pt-4 space-x-3">
                        <button type="button" on:click={closeUserModal} class="btn-secondary text-nparks-brown px-4 py-2 rounded-md">
                            {t('cancel')}
                        </button>
                        <button type="submit" class="btn-primary text-white px-4 py-2 rounded-md">
                            {t('save')}
                        </button>
                    </div>
                </form>
            </div>
        </div>
    {/if}
</div>

<style>
    .custom-scrollbar::-webkit-scrollbar { width: 6px; }
    .custom-scrollbar::-webkit-scrollbar-track { background: #f1f1f1; border-radius: 10px; }
    .custom-scrollbar::-webkit-scrollbar-thumb { background: #888; border-radius: 10px; }
    .custom-scrollbar::-webkit-scrollbar-thumb:hover { background: #555; }
    
    /* Navigation selected state */
    button.selected {
        color: white !important;
        border-bottom: 2px solid #C8E6C9;
    }
    
    /* moved to global Leaflet CSS; not needed in component scope */
</style>


