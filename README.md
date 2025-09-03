<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Agricultural Helper - विवसाय उतवी</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        .card {
            transition: all 0.3s ease;
        }
        .card:hover {
            transform: translateY(-4px);
            box-shadow: 0 15px 35px -5px rgba(0, 0, 0, 0.15);
        }
        .gradient-bg {
            background: linear-gradient(135deg, #059669 0%, #1d4ed8 50%, #7c3aed 100%);
        }
        .icon {
            width: 2rem;
            height: 2rem;
            stroke: currentColor;
            stroke-width: 2;
            fill: none;
        }
        .small-icon {
            width: 1rem;
            height: 1rem;
            stroke: currentColor;
            stroke-width: 2;
            fill: none;
        }
        .very-small-icon {
            width: 0.75rem;
            height: 0.75rem;
            stroke: currentColor;
            stroke-width: 2;
            fill: none;
        }
        .hidden {
            display: none;
        }
        .speaking-indicator {
            animation: pulse 2s infinite;
        }
        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }
        .price-trend-up {
            color: #10b981;
        }
        .price-trend-down {
            color: #ef4444;
        }
        .glass-effect {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }
        .star-rating {
            color: #fbbf24;
        }
    </style>
</head>
<body class="bg-gradient-to-br from-green-50 to-blue-50 min-h-screen">
    <div class="max-w-2xl mx-auto p-4">
        <!-- Header -->
        <div class="flex justify-between items-center mb-4">
            <h1 class="text-3xl font-bold text-green-700" id="appTitle">Agricultural Helper</h1>
            <div class="flex items-center space-x-2">
                <select id="stateSelect" class="bg-white text-gray-800 px-2 py-1 rounded text-sm border">
                    <option value="tamil_nadu">Tamil Nadu</option>
                    <option value="karnataka">Karnataka</option>
                    <option value="punjab">Punjab</option>
                    <option value="maharashtra">Maharashtra</option>
                </select>
                <select id="languageSelect" class="bg-white text-gray-800 px-3 py-1 rounded text-sm border">
                    <option value="english">English</option>
                    <option value="tamil">தமிழ்</option>
                    <option value="hindi">हिंदी</option>
                    <option value="kannada">ಕನ್ನಡ</option>
                </select>
            </div>
        </div>
        
        <!-- Voice Input Section -->
        <div class="mb-6 flex items-center space-x-2">
            <button id="voiceBtn" class="p-3 rounded-full bg-gradient-to-r from-green-500 to-blue-500 hover:from-green-600 hover:to-blue-600 transition-all duration-300">
                <svg class="w-5 h-5 text-blue" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11a7 7 0 01-7 7m0 0a7 7 0 01-7-7m7 7v4m0 0H8m4 0h4m-4-8a3 3 0 01-3-3V5a3 3 0 116 0v6a3 3 0 01-3 3z"></path>
                </svg>
            </button>
            <input type="text" id="voiceInput" placeholder="Speak your query..." class="flex-1 px-4 py-2 border rounded-lg focus:ring-2 focus:ring-green-500 focus:border-transparent">
            <button id="searchBtn" class="bg-gradient-to-r from-blue-500 to-purple-500 text-white px-4 py-2 rounded-lg hover:from-blue-600 hover:to-purple-600 transition-all duration-300">
                <svg class="w-4 h-4 inline" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path>
                </svg>
            </button>
        </div>
        
        <!-- Speaking Indicator -->
        <div id="speakingIndicator" class="mb-4 text-blue-600 font-semibold bg-blue-50 p-3 rounded-lg hidden speaking-indicator">
            <span id="speakingText">Speaking:</span> <span id="currentSpeaking"></span>
        </div>
        
        <!-- Main Content -->
        <div id="mainContent">
            <!-- Home Page -->
            <div id="homePage" class="space-y-6">
                <div class="gradient-bg p-8 rounded-xl text-gray text-center glass-effect">
                    <h1 class="text-3xl font-bold mb-3" id="appSubtitle">Your Smart Farming Companion</h1>
                    <p class="text-lg opacity-90" id="appDescription">Market prices, equipment, laborers, and government schemes</p>
                </div>
                
                <div class="grid grid-cols-2 gap-4">
                    <button onclick="showPage('markets')" class="card bg-white p-6 rounded-xl shadow-lg border-l-4 border-green-500 hover:border-green-600">
                        <svg class="icon w-10 h-10 text-green-500 mb-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6"></path>
                        </svg>
                        <h3 class="font-bold text-gray-800 text-lg" id="marketPricesBtn">Market Prices</h3>
                        <p class="text-sm text-gray-600 mt-1" id="realTimePrice">Real-time pricing</p>
                    </button>
                    
                    <button onclick="showPage('laborers')" class="card bg-white p-6 rounded-xl shadow-lg border-l-4 border-orange-500 hover:border-orange-600">
                        <svg class="icon w-10 h-10 text-orange-500 mb-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"></path>
                        </svg>
                        <h3 class="font-bold text-gray-800 text-lg" id="laborersBtn">Laborers</h3>
                        <p class="text-sm text-gray-600 mt-1" id="availableWorkers">Available workers</p>
                    </button>
                    
                    <button onclick="showPage('equipment')" class="card bg-white p-6 rounded-xl shadow-lg border-l-4 border-purple-500 hover:border-purple-600">
                        <svg class="icon w-10 h-10 text-purple-500 mb-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z"></path>
                        </svg>
                        <h3 class="font-bold text-gray-800 text-lg" id="equipmentBtn">Equipment</h3>
                        <p class="text-sm text-gray-600 mt-1" id="rentalServices">Rental services</p>
                    </button>
                    
                    <button onclick="showPage('shops')" class="card bg-white p-6 rounded-xl shadow-lg border-l-4 border-indigo-500 hover:border-indigo-600">
                        <svg class="icon w-10 h-10 text-indigo-500 mb-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4"></path>
                        </svg>
                        <h3 class="font-bold text-gray-800 text-lg" id="agriShopsBtn">Agri Shops</h3>
                        <p class="text-sm text-gray-600 mt-1" id="seedsFertilizers">Seeds & supplies</p>
                    </button>
                </div>
                
                <button onclick="showPage('schemes')" class="w-full bg-gradient-to-r from-yellow-500 via-orange-500 to-red-500 text-white p-6 rounded-xl font-bold text-lg hover:from-yellow-600 hover:via-orange-600 hover:to-red-600 flex items-center justify-center transition-all duration-300">
                    <svg class="w-8 h-8 mr-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1"></path>
                    </svg>
                    <span id="govSchemesBtn">Government Schemes</span>
                </button>
            </div>
            
            <!-- Market Prices Page -->
            <div id="marketsPage" class="space-y-4 hidden">
                <div class="flex justify-between items-center mb-6">
                    <h2 class="text-2xl font-bold text-gray-800" id="marketPricesTitle">Market Prices</h2>
                    <select id="districtSelect" class="bg-white border rounded-lg px-4 py-2 focus:ring-2 focus:ring-green-500">
                        <!-- Options will be populated based on selected state -->
                    </select>
                </div>
                <div class="text-sm text-gray-600 mb-4 flex items-center">
                    <svg class="very-small-icon mr-2 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path>
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path>
                    </svg>
                    <span id="selectedDistrict"></span> - <span id="todayText">Today</span>
                </div>
                <div id="marketPricesList" class="space-y-4">
                    <!-- Market prices will be populated here -->
                </div>
            </div>
            
            <!-- Laborers Page -->
            <div id="laborersPage" class="space-y-4 hidden">
                <h2 class="text-2xl font-bold text-gray-800 mb-6" id="laborersTitle">Laborers</h2>
                <div id="laborersList" class="space-y-4">
                    <!-- Laborers will be populated here -->
                </div>
            </div>
            
            <!-- Equipment Page -->
            <div id="equipmentPage" class="space-y-4 hidden">
                <h2 class="text-2xl font-bold text-gray-800 mb-6" id="equipmentTitle">Agricultural Equipment</h2>
                <div id="equipmentList" class="space-y-4">
                    <!-- Equipment will be populated here -->
                </div>
            </div>
            
            <!-- Shops Page -->
            <div id="shopsPage" class="space-y-4 hidden">
                <h2 class="text-2xl font-bold text-gray-800 mb-6" id="shopsTitle">Agri Shops</h2>
                <div id="shopsList" class="space-y-4">
                    <!-- Shops will be populated here -->
                </div>
            </div>
            
            <!-- Schemes Page -->
            <div id="schemesPage" class="space-y-4 hidden">
                <h2 class="text-2xl font-bold text-gray-800 mb-6" id="schemesTitle">Government Schemes</h2>
                <div id="schemesList" class="space-y-4">
                    <!-- Schemes will be populated here -->
                </div>
            </div>
        </div>
        
        <!-- Home Button -->
        <div class="mt-8 flex justify-center">
            <button onclick="showPage('home')" class="bg-gradient-to-r from-green-600 to-blue-600 text-white px-8 py-3 rounded-xl hover:from-green-700 hover:to-blue-700 flex items-center font-semibold transition-all duration-300">
                <svg class="small-icon mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
                </svg>
                <span id="homeBtn">Home</span>
            </button>
        </div>
    </div>

    <script>
        // Global variables
        let currentPage = 'home';
        let currentLanguage = 'english';
        let currentState = 'tamil_nadu';
        let selectedDistrict = '';
        let isListening = false;

        // Translation data for 4 languages
        const translations = {
            english: {
                appTitle: "Agricultural Helper",
                appSubtitle: "Your Smart Farming Companion",
                appDescription: "Market prices, equipment, laborers, and government schemes",
                marketPrices: "Market Prices",
                realTimePrice: "Real-time pricing",
                laborers: "Laborers",
                availableWorkers: "Available workers",
                equipment: "Equipment",
                rentalServices: "Rental services",
                agriShops: "Agri Shops",
                seedsFertilizers: "Seeds & supplies",
                govSchemes: "Government Schemes",
                home: "Home",
                voicePlaceholder: "Speak your query...",
                speaking: "Speaking:",
                today: "Today",
                price: "Price",
                available: "Available",
                contact: "Contact",
                perKg: "per kg",
                perDay: "per day",
                perHour: "per hour",
                callNow: "Call Now",
                location: "Location",
                busy: "Busy",
                rating: "Rating",
                specialty: "Specialty",
                eligibility: "Eligibility",
                amount: "Amount",
                description: "Description"
            },
            tamil: {
                appTitle: "விவசாய உதவி",
                appSubtitle: "உங்கள் நவீன விவசாய துணை",
                appDescription: "சந்தை விலை, கருவிகள், தொழிலாளர்கள் மற்றும் அரசு திட்டங்கள்",
                marketPrices: "சந்தை விலை",
                realTimePrice: "நேரடி விலை",
                laborers: "தொழிலாளர்கள்",
                availableWorkers: "கிடைக்கும் வேலையாட்கள்",
                equipment: "கருவிகள்",
                rentalServices: "வாடகை சேவைகள்",
                agriShops: "விவசாய கடைகள்",
                seedsFertilizers: "விதைகள் மற்றும் பொருட்கள்",
                govSchemes: "அரசு திட்டங்கள்",
                home: "முகப்பு",
                voicePlaceholder: "உங்கள் கேள்வியைக் கூறுங்கள்...",
                speaking: "பேசுகிறது:",
                today: "இன்று",
                price: "விலை",
                available: "கிடைக்கிறது",
                contact: "தொடர்பு",
                perKg: "கிலோ",
                perDay: "நாள்",
                perHour: "மணி நேரம்",
                callNow: "இப்போது அழைக்கவும்",
                location: "இடம்",
                busy: "பிஸி",
                rating: "மதிப்பீடு",
                specialty: "சிறப்பு",
                eligibility: "தகுதி",
                amount: "தொகை",
                description: "விளக்கம்"
            },
            hindi: {
                appTitle: "कृषि सहायक",
                appSubtitle: "आपका स्मार्ट खेती साथी",
                appDescription: "बाजार मूल्य, उपकरण, मजदूर और सरकारी योजनाएं",
                marketPrices: "बाजार मूल्य",
                realTimePrice: "रियल-टाइम मूल्य",
                laborers: "मजदूर",
                availableWorkers: "उपलब्ध कार्यकर्ता",
                equipment: "उपकरण",
                rentalServices: "किराया सेवाएं",
                agriShops: "कृषि दुकानें",
                seedsFertilizers: "बीज और आपूर्ति",
                govSchemes: "सरकारी योजनाएं",
                home: "घर",
                voicePlaceholder: "अपना प्रश्न बोलें...",
                speaking: "बोल रहा है:",
                today: "आज",
                price: "मूल्य",
                available: "उपलब्ध",
                contact: "संपर्क",
                perKg: "प्रति किलो",
                perDay: "प्रति दिन",
                perHour: "प्रति घंटा",
                callNow: "अभी कॉल करें",
                location: "स्थान",
                busy: "व्यस्त",
                rating: "रेटिंग",
                specialty: "विशेषता",
                eligibility: "योग्यता",
                amount: "राशि",
                description: "विवरण"
            },
            kannada: {
                appTitle: "ಕೃಷಿ ಸಹಾಯಕ",
                appSubtitle: "ನಿಮ್ಮ ಸ್ಮಾರ್ಟ್ ಕೃಷಿ ಸಂಗಾತಿ",
                appDescription: "ಮಾರುಕಟ್ಟೆ ಬೆಲೆಗಳು, ಉಪಕರಣಗಳು, ಕಾರ್ಮಿಕರು ಮತ್ತು ಸರ್ಕಾರಿ ಯೋಜನೆಗಳು",
                marketPrices: "ಮಾರುಕಟ್ಟೆ ಬೆಲೆಗಳು",
                realTimePrice: "ನೈಜ ಸಮಯ ಬೆಲೆ",
                laborers: "ಕಾರ್ಮಿಕರು",
                availableWorkers: "ಲಭ್ಯವಿರುವ ಕೆಲಸಗಾರರು",
                equipment: "ಉಪಕರಣಗಳು",
                rentalServices: "ಬಾಡಿಗೆ ಸೇವೆಗಳು",
                agriShops: "ಕೃಷಿ ಅಂಗಡಿಗಳು",
                seedsFertilizers: "ಬೀಜಗಳು ಮತ್ತು ಪೂರೈಕೆಗಳು",
                govSchemes: "ಸರ್ಕಾರಿ ಯೋಜನೆಗಳು",
                home: "ಮನೆ",
                voicePlaceholder: "ನಿಮ್ಮ ಪ್ರಶ್ನೆಯನ್ನು ಹೇಳಿ...",
                speaking: "ಮಾತನಾಡುತ್ತಿದೆ:",
                today: "ಇಂದು",
                price: "ಬೆಲೆ",
                available: "ಲಭ್ಯ",
                contact: "ಸಂಪರ್ಕ",
                perKg: "ಪ್ರತಿ ಕಿಲೋ",
                perDay: "ಪ್ರತಿ ದಿನ",
                perHour: "ಪ್ರತಿ ಗಂಟೆ",
                callNow: "ಈಗ ಕರೆ ಮಾಡಿ",
                location: "ಸ್ಥಳ",
                busy: "ಕಾರ್ಯನಿರತ",
                rating: "ರೇಟಿಂಗ್",
                specialty: "ವಿಶೇಷತೆ",
                eligibility: "ಅರ್ಹತೆ",
                amount: "ಮೊತ್ತ",
                description: "ವಿವರಣೆ"
            }
        };

        // States and districts data
        const stateDistricts = {
            tamil_nadu: {
                name: "Tamil Nadu",
                districts: ["Chennai", "Coimbatore", "Madurai", "Trichy"]
            },
            karnataka: {
                name: "Karnataka",
                districts: ["Bangalore", "Mysore", "Hubli", "Mangalore"]
            },
            punjab: {
                name: "Punjab",
                districts: ["Ludhiana", "Amritsar", "Jalandhar", "Patiala"]
            },
            maharashtra: {
                name: "Maharashtra",
                districts: ["Mumbai", "Pune", "Nashik", "Aurangabad"]
            }
        };

        // Enhanced market data for 4 states with 4 districts each
        const marketData = {
            tamil_nadu: {
                Chennai: [
                    { name: "Rice", tamil: "அரிசி", hindi: "चावल", kannada: "ಅಕ್ಕಿ", price: 45, unit: "kg", change: "+2%" },
                    { name: "Wheat", tamil: "கோதுமை", hindi: "गेहूं", kannada: "ಗೋಧಿ", price: 35, unit: "kg", change: "-1%" },
                    { name: "Tomato", tamil: "தக்காளி", hindi: "टमाटर", kannada: "ಟೊಮೇಟೊ", price: 25, unit: "kg", change: "+5%" },
                    { name: "Onion", tamil: "வெங்காயம்", hindi: "प्याज", kannada: "ಈರುಳ್ಳಿ", price: 30, unit: "kg", change: "+3%" },
                    { name: "Potato", tamil: "உருளைக்கிழங்கு", hindi: "आलू", kannada: "ಆಲೂಗಡ್ಡೆ", price: 28, unit: "kg", change: "-2%" }
                ],
                Coimbatore: [
                    { name: "Rice", tamil: "அரிசி", hindi: "चावल", kannada: "ಅಕ್ಕಿ", price: 42, unit: "kg", change: "+1%" },
                    { name: "Cotton", tamil: "பருத்தி", hindi: "कपास", kannada: "ಹತ್ತಿ", price: 5200, unit: "quintal", change: "+3%" },
                    { name: "Turmeric", tamil: "மஞ்சள்", hindi: "हल्दी", kannada: "ಅರಿಶಿನ", price: 8500, unit: "quintal", change: "+7%" },
                    { name: "Coconut", tamil: "தேங்காய்", hindi: "नारियल", kannada: "ತೆಂಗಿನಕಾಯಿ", price: 12, unit: "piece", change: "+2%" }
                ],
                Madurai: [
                    { name: "Jasmine", tamil: "மல்லிகை", hindi: "चमेली", kannada: "ಮಲ್ಲಿಗೆ", price: 180, unit: "kg", change: "+4%" },
                    { name: "Banana", tamil: "வாழைப்பழம்", hindi: "केला", kannada: "ಬಾಳೆಹಣ್ಣು", price: 35, unit: "dozen", change: "+1%" },
                    { name: "Mango", tamil: "மாம்பழம்", hindi: "आम", kannada: "ಮಾವು", price: 60, unit: "kg", change: "+8%" }
                ],
                Trichy: [
                    { name: "Sugarcane", tamil: "கரும்பு", hindi: "गन्ना", kannada: "ಕಬ್ಬು", price: 2800, unit: "ton", change: "+2%" },
                    { name: "Groundnut", tamil: "நிலக்கடலை", hindi: "मूंगफली", kannada: "ಕಡಲೆಕಾಯಿ", price: 6500, unit: "quintal", change: "+5%" },
                    { name: "Chilli", tamil: "மிளகாய்", hindi: "मिर्च", kannada: "ಮೆಣಸಿನಕಾಯಿ", price: 120, unit: "kg", change: "+10%" }
                ]
            },
            karnataka: {
                Bangalore: [
                    { name: "Rice", tamil: "அரிசி", hindi: "चावल", kannada: "ಅಕ್ಕಿ", price: 48, unit: "kg", change: "+3%" },
                    { name: "Ragi", tamil: "கேழ்வரகு", hindi: "रागी", kannada: "ರಾಗಿ", price: 38, unit: "kg", change: "+2%" },
                    { name: "Tomato", tamil: "தக்காளி", hindi: "टमाटर", kannada: "ಟೊಮೇಟೊ", price: 28, unit: "kg", change: "+6%" }
                ],
                Mysore: [
                    { name: "Coffee", tamil: "காபி", hindi: "कॉफी", kannada: "ಕಾಫಿ", price: 280, unit: "kg", change: "+4%" },
                    { name: "Sandalwood", tamil: "சந்தனம்", hindi: "चंदन", kannada: "ಗಂಧ", price: 8500, unit: "kg", change: "+5%" },
                    { name: "Coconut", tamil: "தேங்காய்", hindi: "नारियल", kannada: "ತೆಂಗಿನಕಾಯಿ", price: 15, unit: "piece", change: "+3%" }
                ],
                Hubli: [
                    { name: "Cotton", tamil: "பருத்தி", hindi: "कपास", kannada: "ಹತ್ತಿ", price: 5400, unit: "quintal", change: "+4%" },
                    { name: "Sunflower", tamil: "சூரியகாந்தி", hindi: "सूरजमुखी", kannada: "ಸೂರ್ಯಕಾಂತಿ", price: 4200, unit: "quintal", change: "+3%" },
                    { name: "Jowar", tamil: "சோளம்", hindi: "ज्वार", kannada: "ಜೋಳ", price: 32, unit: "kg", change: "+2%" }
                ],
                Mangalore: [
                    { name: "Cashew", tamil: "முந்திரி", hindi: "काजू", kannada: "ಗೋಡಂಬಿ", price: 180, unit: "kg", change: "+8%" },
                    { name: "Arecanut", tamil: "பாக்கு", hindi: "सुपारी", kannada: "ಅಡಿಕೆ", price: 320, unit: "kg", change: "+5%" },
                    { name: "Coconut", tamil: "தேங்காய்", hindi: "नारियल", kannada: "ತೆಂಗಿನಕಾಯಿ", price: 14, unit: "piece", change: "+3%" }
                ]
            },
            punjab: {
                Ludhiana: [
                    { name: "Wheat", tamil: "கோதுமை", hindi: "गेहूं", kannada: "ಗೋಧಿ", price: 2200, unit: "quintal", change: "+2%" },
                    { name: "Rice", tamil: "அரிசி", hindi: "चावल", kannada: "ಅಕ್ಕಿ", price: 2400, unit: "quintal", change: "+3%" },
                    { name: "Potato", tamil: "உருளைக்கிழங்கு", hindi: "आलू", kannada: "ಆಲೂಗಡ್ಡೆ", price: 12, unit: "kg", change: "-5%" }
                ],
                Amritsar: [
                    { name: "Wheat", tamil: "கோதுமை", hindi: "गेहूं", kannada: "ಗೋಧಿ", price: 2250, unit: "quintal", change: "+3%" },
                    { name: "Maize", tamil: "சோளம்", hindi: "मक्का", kannada: "ಜೋಳ", price: 1800, unit: "quintal", change: "+2%" },
                    { name: "Mustard", tamil: "கடுகு", hindi: "सरसों", kannada: "ಸಾಸಿವೆ", price: 5200, unit: "quintal", change: "+4%" }
                ],
                Jalandhar: [
                    { name: "Wheat", tamil: "கோதுமை", hindi: "गेहूं", kannada: "ಗೋಧಿ", price: 2180, unit: "quintal", change: "+1%" },
                    { name: "Rice", tamil: "அரிசி", hindi: "चावल", kannada: "ಅಕ್ಕಿ", price: 2350, unit: "quintal", change: "+2%" },
                    { name: "Sugarcane", tamil: "கரும்பு", hindi: "गन्ना", kannada: "ಕಬ್ಬು", price: 3200, unit: "ton", change: "+3%" }
                ],
                Patiala: [
                    { name: "Wheat", tamil: "கோதுமை", hindi: "गेहूं", kannada: "ಗೋಧಿ", price: 2220, unit: "quintal", change: "+2%" },
                    { name: "Barley", tamil: "பார்லி", hindi: "जौ", kannada: "ಬಾರ್ಲಿ", price: 1800, unit: "quintal", change: "+1%" },
                    { name: "Sunflower", tamil: "சூரியகாந்தி", hindi: "सूरजमुखी", kannada: "ಸೂರ್ಯಕಾಂತಿ", price: 4500, unit: "quintal", change: "+4%" }
                ]
            },
            maharashtra: {
                Mumbai: [
                    { name: "Rice", tamil: "அரிசி", hindi: "चावल", kannada: "ಅಕ್ಕಿ", price: 50, unit: "kg", change: "+4%" },
                    { name: "Wheat", tamil: "கோதுமை", hindi: "गेहूं", kannada: "ಗೋಧಿ", price: 38, unit: "kg", change: "+2%" },
                    { name: "Onion", tamil: "வெங்காயம்", hindi: "प्याज", kannada: "ಈರುಳ್ಳಿ", price: 35, unit: "kg", change: "+15%" }
                ],
                Pune: [
                    { name: "Sugar", tamil: "சீனி", hindi: "चीनी", kannada: "ಸಕ್ಕರೆ", price: 42, unit: "kg", change: "+3%" },
                    { name: "Grapes", tamil: "திராட்சை", hindi: "अंगूर", kannada: "ದ್ರಾಕ್ಷಿ", price: 80, unit: "kg", change: "+8%" },
                    { name: "Pomegranate", tamil: "மாதுளை", hindi: "अनार", kannada: "ದಾಳಿಂಬೆ", price: 120, unit: "kg", change: "+6%" }
                ],
                Nashik: [
                    { name: "Grapes", tamil: "திராட்சை", hindi: "अंगूर", kannada: "ದ್ರಾಕ್ಷಿ", price: 75, unit: "kg", change: "+7%" },
                    { name: "Onion", tamil: "வெங்காயம்", hindi: "प्याज", kannada: "ಈರುಳ್ಳಿ", price: 28, unit: "kg", change: "+12%" },
                    { name: "Tomato", tamil: "தக்காளி", hindi: "टमाटर", kannada: "ಟೊಮೇಟೊ", price: 22, unit: "kg", change: "+5%" }
                ],
                Aurangabad: [
                    { name: "Cotton", tamil: "பருத்தி", hindi: "कपास", kannada: "ಹತ್ತಿ", price: 5600, unit: "quintal", change: "+5%" },
                    { name: "Soybean", tamil: "சோயா பீன்", hindi: "सोयाबीन", kannada: "ಸೋಯಾಬೀನ್", price: 3800, unit: "quintal", change: "+3%" },
                    { name: "Turmeric", tamil: "மஞ்சள்", hindi: "हल्दी", kannada: "ಅರಿಶಿನ", price: 8200, unit: "quintal", change: "+6%" }
                ]
            }
        };

        // Agricultural equipment data
        const equipmentData = {
            tamil_nadu: [
                { 
                    name: "Tractor", 
                    tamil: "டிராக்டர்", 
                    hindi: "ट्रैक्टर", 
                    kannada: "ಟ್ರ್ಯಾಕ್ಟರ್", 
                    price: 1500, 
                    unit: "day", 
                    contact: "Ramesh - 9876543210",
                    rating: 4.2,
                    available: true
                },
                { 
                    name: "Seed Drill", 
                    tamil: "விதை துரப்பணம்", 
                    hindi: "बीज ड्रिल", 
                    kannada: "ಬೀಜ ಡ್ರಿಲ್", 
                    price: 800, 
                    unit: "day", 
                    contact: "Kumar - 8765432109",
                    rating: 3.8,
                    available: true
                },
                { 
                    name: "Harvester", 
                    tamil: "அறுவடை இயந்திரம்", 
                    hindi: "हार्वेस्टर", 
                    kannada: "ಹಾರ್ವೆಸ್ಟರ್", 
                    price: 2500, 
                    unit: "day", 
                    contact: "FarmTech - 7654321098",
                    rating: 4.5,
                    available: false
                }
            ],
            karnataka: [
                { 
                    name: "Tractor", 
                    tamil: "டிராக்டர்", 
                    hindi: "ट्रैक्टर", 
                    kannada: "ಟ್ರ್ಯಾಕ್ಟರ್", 
                    price: 1600, 
                    unit: "day", 
                    contact: "Rajesh - 9123456780",
                    rating: 4.3,
                    available: true
                },
                { 
                    name: "Rotavator", 
                    tamil: "ரோட்டாவேட்டர்", 
                    hindi: "रोटावेटर", 
                    kannada: "ರೊಟಾವೇಟರ್", 
                    price: 1200, 
                    unit: "day", 
                    contact: "AgriMach - 8234567890",
                    rating: 4.0,
                    available: true
                },
                { 
                    name: "Seed Drill", 
                    tamil: "விதை துரப்பணம்", 
                    hindi: "बीज ड्रिल", 
                    kannada: "ಬೀಜ ಡ್ರಿಲ್", 
                    price: 850, 
                    unit: "day", 
                    contact: "Vijay - 7345678901",
                    rating: 3.9,
                    available: true
                }
            ],
            punjab: [
                { 
                    name: "Combine Harvester", 
                    tamil: "காம்பைன் அறுவடை இயந்திரம்", 
                    hindi: "कंबाइन हार्वेस्टर", 
                    kannada: "ಕಾಂಬೈನ್ ಹಾರ್ವೆಸ್ಟರ್", 
                    price: 3000, 
                    unit: "day", 
                    contact: "Singh Farms - 9876501234",
                    rating: 4.7,
                    available: true
                },
                { 
                    name: "Tractor", 
                    tamil: "டிராக்டர்", 
                    hindi: "ट्रैक्टर", 
                    kannada: "ಟ್ರ್ಯಾಕ್ಟರ್", 
                    price: 1400, 
                    unit: "day", 
                    contact: "Jaspreet - 8765012345",
                    rating: 4.1,
                    available: true
                },
                { 
                    name: "Thresher", 
                    tamil: "திர்ஷர்", 
                    hindi: "थ्रेशर", 
                    kannada: "ತ್ರೆಶರ್", 
                    price: 1000, 
                    unit: "day", 
                    contact: "Gill Agro - 7650123456",
                    rating: 3.7,
                    available: false
                }
            ],
            maharashtra: [
                { 
                    name: "Tractor", 
                    tamil: "டிராக்டர்", 
                    hindi: "ट्रैक्टर", 
                    kannada: "ಟ್ರ್ಯಾಕ್ಟರ್", 
                    price: 1700, 
                    unit: "day", 
                    contact: "Patil Agri - 9123405678",
                    rating: 4.4,
                    available: true
                },
                { 
                    name: "Sprayer", 
                    tamil: "தெளிப்பான்", 
                    hindi: "स्प्रेयर", 
                    kannada: "ಸ್ಪ್ರೇಯರ್", 
                    price: 600, 
                    unit: "day", 
                    contact: "AgroCare - 8234056789",
                    rating: 3.5,
                    available: true
                },
                { 
                    name: "Seed Drill", 
                    tamil: "விதை துரப்பணம்", 
                    hindi: "बीज ड्रिल", 
                    kannada: "ಬೀಜ ಡ್ರಿಲ್", 
                    price: 900, 
                    unit: "day", 
                    contact: "Deshmukh - 7340567890",
                    rating: 4.0,
                    available: true
                }
            ]
        };

        // Laborers data
        const laborersData = {
            tamil_nadu: [
                { 
                    name: "Muthu", 
                    contact: "9876543210", 
                    specialty: "Harvesting", 
                    tamilSpecialty: "அறுவடை", 
                    hindiSpecialty: "कटाई", 
                    kannadaSpecialty: "ಕಟಾವು",
                    rate: 400, 
                    unit: "day", 
                    available: true,
                    rating: 4.0
                },
                { 
                    name: "Raju", 
                    contact: "8765432109", 
                    specialty: "Plowing", 
                    tamilSpecialty: "உழவு", 
                    hindiSpecialty: "जुताई", 
                    kannadaSpecialty: "ಉಳುವುದು",
                    rate: 350, 
                    unit: "day", 
                    available: true,
                    rating: 3.8
                },
                { 
                    name: "Sundar", 
                    contact: "7654321098", 
                    specialty: "Planting", 
                    tamilSpecialty: "நடவு", 
                    hindiSpecialty: "रोपण", 
                    kannadaSpecialty: "ನೆಡುವಿಕೆ",
                    rate: 300, 
                    unit: "day", 
                    available: false,
                    rating: 4.2
                },
                { 
                    name: "Kannan", 
                    contact: "6543210987", 
                    specialty: "Irrigation", 
                    tamilSpecialty: "பாசனம்", 
                    hindiSpecialty: "सिंचाई", 
                    kannadaSpecialty: "ನೀರಾವರಿ",
                    rate: 450, 
                    unit: "day", 
                    available: true,
                    rating: 4.5
                }
            ],
            karnataka: [
                { 
                    name: "Ramesh", 
                    contact: "9123456780", 
                    specialty: "Harvesting", 
                    tamilSpecialty: "அறுவடை", 
                    hindiSpecialty: "कटाई", 
                    kannadaSpecialty: "ಕಟಾವು",
                    rate: 420, 
                    unit: "day", 
                    available: true,
                    rating: 4.1
                },
                { 
                    name: "Suresh", 
                    contact: "8234567890", 
                    specialty: "Pruning", 
                    tamilSpecialty: "கத்தரித்தல்", 
                    hindiSpecialty: "छंटाई", 
                    kannadaSpecialty: "ಕತ್ತರಿಸುವುದು",
                    rate: 380, 
                    unit: "day", 
                    available: true,
                    rating: 3.9
                },
                { 
                    name: "Mahesh", 
                    contact: "7345678901", 
                    specialty: "Weeding", 
                    tamilSpecialty: "களை களையல்", 
                    hindiSpecialty: "निराई", 
                    kannadaSpecialty: "ಕಳೆ ತೆಗೆಯುವುದು",
                    rate: 320, 
                    unit: "day", 
                    available: true,
                    rating: 4.0
                },
                { 
                    name: "Ganesh", 
                    contact: "6456789012", 
                    specialty: "Fertilizing", 
                    tamilSpecialty: "உரமிடுதல்", 
                    hindiSpecialty: "खाद डालना", 
                    kannadaSpecialty: "ಗೊಬ್ಬರ ಹಾಕುವುದು",
                    rate: 400, 
                    unit: "day", 
                    available: false,
                    rating: 4.3
                }
            ],
            punjab: [
                { 
                    name: "Jagdeep", 
                    contact: "9876501234", 
                    specialty: "Harvesting", 
                    tamilSpecialty: "அறுவடை", 
                    hindiSpecialty: "कटाई", 
                    kannadaSpecialty: "ಕಟಾವು",
                    rate: 450, 
                    unit: "day", 
                    available: true,
                    rating: 4.2
                },
                { 
                    name: "Gurpreet", 
                    contact: "8765012345", 
                    specialty: "Plowing", 
                    tamilSpecialty: "உழவு", 
                    hindiSpecialty: "जुताई", 
                    kannadaSpecialty: "ಉಳುವುದು",
                    rate: 400, 
                    unit: "day", 
                    available: true,
                    rating: 4.0
                },
                { 
                    name: "Balwinder", 
                    contact: "7650123456", 
                    specialty: "Sowing", 
                    tamilSpecialty: "விதைப்பு", 
                    hindiSpecialty: "बुवाई", 
                    kannadaSpecialty: "ಬಿತ್ತನೆ",
                    rate: 380, 
                    unit: "day", 
                    available: true,
                    rating: 3.8
                },
                { 
                    name: "Harpreet", 
                    contact: "6541234567", 
                    specialty: "Irrigation", 
                    tamilSpecialty: "பாசனம்", 
                    hindiSpecialty: "सिंचाई", 
                    kannadaSpecialty: "ನೀರಾವರಿ",
                    rate: 420, 
                    unit: "day", 
                    available: false,
                    rating: 4.4
                }
            ],
            maharashtra: [
                { 
                    name: "Raju", 
                    contact: "9123405678", 
                    specialty: "Harvesting", 
                    tamilSpecialty: "அறுவடை", 
                    hindiSpecialty: "कटाई", 
                    kannadaSpecialty: "ಕಟಾವು",
                    rate: 400, 
                    unit: "day", 
                    available: true,
                    rating: 4.0
                },
                { 
                    name: "Vijay", 
                    contact: "8234056789", 
                    specialty: "Pruning", 
                    tamilSpecialty: "கத்தரித்தல்", 
                    hindiSpecialty: "छंटाई", 
                    kannadaSpecialty: "ಕತ್ತರಿಸುವುದು",
                    rate: 350, 
                    unit: "day", 
                    available: true,
                    rating: 3.7
                },
                { 
                    name: "Sanjay", 
                    contact: "7340567890", 
                    specialty: "Weeding", 
                    tamilSpecialty: "களை களையல்", 
                    hindiSpecialty: "निराई", 
                    kannadaSpecialty: "ಕಳೆ ತೆಗೆಯುವುದು",
                    rate: 300, 
                    unit: "day", 
                    available: true,
                    rating: 3.9
                },
                { 
                    name: "Dinesh", 
                    contact: "6450678901", 
                    specialty: "Fertilizing", 
                    tamilSpecialty: "உரமிடுதல்", 
                    hindiSpecialty: "खाद डालना", 
                    kannadaSpecialty: "ಗೊಬ್ಬರ ಹಾಕುವುದು",
                    rate: 380, 
                    unit: "day", 
                    available: false,
                    rating: 4.1
                }
            ]
        };

        // Agri shops data
        const shopsData = {
            tamil_nadu: [
                { 
                    name: "Green Fields Seeds", 
                    type: "seeds", 
                    tamilType: "விதைகள்", 
                    hindiType: "बीज", 
                    kannadaType: "ಬೀಜಗಳು",
                    contact: "9876543210", 
                    location: "Chennai", 
                    rating: 4.3
                },
                { 
                    name: "Organic Farm Solutions", 
                    type: "organic_fertilizer", 
                    tamilType: "கரிம உரம்", 
                    hindiType: "जैविक खाद", 
                    kannadaType: "ಸಾವಯವ ಗೊಬ್ಬರ",
                    contact: "8765432109", 
                    location: "Coimbatore", 
                    rating: 4.5
                },
                { 
                    name: "Agro Chemicals Ltd", 
                    type: "chemical_fertilizer", 
                    tamilType: "வேதியியல் உரம்", 
                    hindiType: "रासायनिक खाद", 
                    kannadaType: "ರಾಸಾಯನಿಕ ಗೊಬ್ಬರ",
                    contact: "7654321098", 
                    location: "Madurai", 
                    rating: 3.9
                },
                { 
                    name: "Cattle Mart", 
                    type: "cattle", 
                    tamilType: "கால்நடை", 
                    hindiType: "पशु", 
                    kannadaType: "ಪಶು",
                    contact: "6543210987", 
                    location: "Trichy", 
                    rating: 4.1
                }
            ],
            karnataka: [
                { 
                    name: "Seed World", 
                    type: "seeds", 
                    tamilType: "விதைகள்", 
                    hindiType: "बीज", 
                    kannadaType: "ಬೀಜಗಳು",
                    contact: "9123456780", 
                    location: "Bangalore", 
                    rating: 4.2
                },
                { 
                    name: "Organic Harvest", 
                    type: "organic_fertilizer", 
                    tamilType: "கரிம உரம்", 
                    hindiType: "जैविक खाद", 
                    kannadaType: "ಸಾವಯವ ಗೊಬ್ಬರ",
                    contact: "8234567890", 
                    location: "Mysore", 
                    rating: 4.6
                },
                { 
                    name: "Agri Chem Solutions", 
                    type: "chemical_fertilizer", 
                    tamilType: "வேதியியல் உரம்", 
                    hindiType: "रासायनिक खाद", 
                    kannadaType: "ರಾಸಾಯನಿಕ ಗೊಬ್ಬರ",
                    contact: "7345678901", 
                    location: "Hubli", 
                    rating: 4.0
                },
                { 
                    name: "Livestock Center", 
                    type: "cattle", 
                    tamilType: "கால்நடை", 
                    hindiType: "पशु", 
                    kannadaType: "ಪಶು",
                    contact: "6456789012", 
                    location: "Mangalore", 
                    rating: 4.3
                }
            ],
            punjab: [
                { 
                    name: "Punjab Seeds", 
                    type: "seeds", 
                    tamilType: "விதைகள்", 
                    hindiType: "बीज", 
                    kannadaType: "ಬೀಜಗಳು",
                    contact: "9876501234", 
                    location: "Ludhiana", 
                    rating: 4.1
                },
                { 
                    name: "Organic Punjab", 
                    type: "organic_fertilizer", 
                    tamilType: "கரிம உரம்", 
                    hindiType: "जैविक खाद", 
                    kannadaType: "ಸಾವಯವ ಗೊಬ್ಬರ",
                    contact: "8765012345", 
                    location: "Amritsar", 
                    rating: 4.4
                },
                { 
                    name: "Agro Chemicals Punjab", 
                    type: "chemical_fertilizer", 
                    tamilType: "வேதியியல் உரம்", 
                    hindiType: "रासायनिक खाद", 
                    kannadaType: "ರಾಸಾಯನಿಕ ಗೊಬ್ಬರ",
                    contact: "7650123456", 
                    location: "Jalandhar", 
                    rating: 3.8
                },
                { 
                    name: "Punjab Cattle Farm", 
                    type: "cattle", 
                    tamilType: "கால்நடை", 
                    hindiType: "पशु", 
                    kannadaType: "ಪಶು",
                    contact: "6541234567", 
                    location: "Patiala", 
                    rating: 4.2
                }
            ],
            maharashtra: [
                { 
                    name: "Maharashtra Seeds", 
                    type: "seeds", 
                    tamilType: "விதைகள்", 
                    hindiType: "बीज", 
                    kannadaType: "ಬೀಜಗಳು",
                    contact: "9123405678", 
                    location: "Mumbai", 
                    rating: 4.0
                },
                { 
                    name: "Organic Maharashtra", 
                    type: "organic_fertilizer", 
                    tamilType: "கரிம உரம்", 
                    hindiType: "जैविक खाद", 
                    kannadaType: "ಸಾವಯವ ಗೊಬ್ಬರ",
                    contact: "8234056789", 
                    location: "Pune", 
                    rating: 4.5
                },
                { 
                    name: "Agro Chem Maharashtra", 
                    type: "chemical_fertilizer", 
                    tamilType: "வேதியியல் உரம்", 
                    hindiType: "रासायनिक खाद", 
                    kannadaType: "ರಾಸಾಯನಿಕ ಗೊಬ್ಬರ",
                    contact: "7340567890", 
                    location: "Nashik", 
                    rating: 3.9
                },
                { 
                    name: "Maharashtra Livestock", 
                    type: "cattle", 
                    tamilType: "கால்நடை", 
                    hindiType: "पशु", 
                    kannadaType: "ಪಶು",
                    contact: "6450678901", 
                    location: "Aurangabad", 
                    rating: 4.3
                }
            ]
        };

        // Government schemes data
        const schemesData = {
            tamil_nadu: [
                { 
                    name: "Chief Minister's Dryland Farming Scheme", 
                    tamilName: "முதலமைச்சர் வறண்ட நிலம் விவசாய திட்டம்", 
                    hindiName: "मुख्यमंत्री शुष्क भूमि कृषि योजना", 
                    kannadaName: "ಮುಖ್ಯಮಂತ್ರಿ ಶುಷ್ಕ ಭೂಮಿ ಕೃಷಿ ಯೋಜನೆ",
                    description: "Financial assistance for farmers in dryland areas",
                    tamilDescription: "வறண்ட நிலங்களில் உள்ள விவசாயிகளுக்கு நிதி உதவி",
                    hindiDescription: "शुष्क भूमि क्षेत्रों में किसानों के लिए वित्तीय सहायता",
                    kannadaDescription: "ಶುಷ್ಕ ಭೂಮಿ ಪ್ರದೇಶಗಳಲ್ಲಿ ರೈತರಿಗೆ ಹಣಕಾಸು ಸಹಾಯ",
                    eligibility: "Farmers with dryland holdings",
                    amount: "₹15,000 per acre"
                },
                { 
                    name: "Tamil Nadu Organic Farming Scheme", 
                    tamilName: "தமிழ்நாடு கரிம விவசாய திட்டம்", 
                    hindiName: "तमिलनाडु जैविक खेती योजना", 
                    kannadaName: "ತಮಿಳುನಾಡು ಸಾವಯವ ಕೃಷಿ ಯೋಜನೆ",
                    description: "Subsidy for farmers adopting organic farming practices",
                    tamilDescription: "கரிம விவசாய முறைகளை ஏற்கும் விவசாயிகளுக்கு மானியம்",
                    hindiDescription: "जैविक खेती अपनाने वाले किसानों के लिए सब्सिडी",
                    kannadaDescription: "ಸಾವಯವ ಕೃಷಿ ಪದ್ಧತಿಗಳನ್ನು ಅಳವಡಿಸಿಕೊಳ್ಳುವ ರೈತರಿಗೆ ಸಬ್ಸಿಡಿ",
                    eligibility: "Farmers practicing organic farming",
                    amount: "₹25,000 per acre"
                }
            ],
            karnataka: [
                { 
                    name: "Krishi Bhagya Scheme", 
                    tamilName: "கிருஷி பாக்யா திட்டம்", 
                    hindiName: "कृषि भाग्य योजना", 
                    kannadaName: "ಕೃಷಿ ಭಾಗ್ಯ ಯೋಜನೆ",
                    description: "Promotes water conservation and efficient irrigation",
                    tamilDescription: "நீர் பாதுகாப்பு மற்றும் திறமையான பாசனத்தை ஊக்குவிக்கிறது",
                    hindiDescription: "जल संरक्षण और कुशल सिंचाई को बढ़ावा देता है",
                    kannadaDescription: "ನೀರಿನ ಸಂರಕ್ಷಣೆ ಮತ್ತು ಸಮರ್ಥನೀಯ ನೀರಾವರಿಯನ್ನು ಪ್ರೋತ್ಸಾಹಿಸುತ್ತದೆ",
                    eligibility: "Farmers with small land holdings",
                    amount: "₹50,000 per farmer"
                },
                { 
                    name: "Bhoochetana Scheme", 
                    tamilName: "பூச்சேதனா திட்டம்", 
                    hindiName: "भूचेतना योजना", 
                    kannadaName: "ಭೂಚೇತನ ಯೋಜನೆ",
                    description: "Soil health improvement and nutrient management",
                    tamilDescription: "மண் ஆரோக்கிய மேம்பாடு மற்றும் ஊட்டச்சத்து மேலாண்மை",
                    hindiDescription: "मृदा स्वास्थ्य सुधार और पोषक तत्व प्रबंधन",
                    kannadaDescription: "ಮಣ್ಣಿನ ಆರೋಗ್ಯ ಸುಧಾರಣೆ ಮತ್ತು ಪೋಷಕಾಂಶ ನಿರ್ವಹಣೆ",
                    eligibility: "All farmers in Karnataka",
                    amount: "₹10,000 per acre"
                }
            ],
            punjab: [
                { 
                    name: "Pradhan Mantri Fasal Bima Yojana", 
                    tamilName: "பிரதம மந்திரி பயிர் காப்பீட்டு திட்டம்", 
                    hindiName: "प्रधानमंत्री फसल बीमा योजना", 
                    kannadaName: "ಪ್ರಧಾನ ಮಂತ್ರಿ ಬೆಳೆ ವಿಮಾ ಯೋಜನೆ",
                    description: "Crop insurance scheme against natural calamities",
                    tamilDescription: "இயற்கை பேரழிவுகளுக்கு எதிராக பயிர் காப்பீட்டு திட்டம்",
                    hindiDescription: "प्राकृतिक आपदाओं के खिलाफ फसल बीमा योजना",
                    kannadaDescription: "ನೈಸರ್ಗಿಕ ವಿಪತ್ತುಗಳ ವಿರುದ್ಧ ಬೆಳೆ ವಿಮಾ ಯೋಜನೆ",
                    eligibility: "All farmers in Punjab",
                    amount: "Premium subsidy up to 90%"
                },
                { 
                    name: "Punjab Solar Pump Scheme", 
                    tamilName: "பஞ்சாப் சூரிய பம்ப் திட்டம்", 
                    hindiName: "पंजाब सोलर पंप योजना", 
                    kannadaName: "ಪಂಜಾಬ್ ಸೌರ ಪಂಪ್ ಯೋಜನೆ",
                    description: "Subsidy for solar-powered irrigation pumps",
                    tamilDescription: "சூரிய ஆற்றல் மூலம் இயங்கும் பாசன பம்புகளுக்கான மானியம்",
                    hindiDescription: "सौर ऊर्जा चालित सिंचाई पंपों के लिए सब्सिडी",
                    kannadaDescription: "ಸೌರಶಕ್ತಿ ನೀರಾವರಿ ಪಂಪುಗಳಿಗೆ ಸಬ್ಸಿಡಿ",
                    eligibility: "Farmers with minimum 1 acre land",
                    amount: "75% subsidy on solar pumps"
                }
            ],
            maharashtra: [
                { 
                    name: "Mahatma Jyotiba Phule Shetkari Karjmukti Yojana", 
                    tamilName: "மகாத்மா ஜோதிபா புலே விவசாயி கடன் விடுதலை திட்டம்", 
                    hindiName: "महात्मा ज्योतिबा फुले शेतकरी कर्जमुक्ति योजना", 
                    kannadaName: "ಮಹಾತ್ಮ ಜ್ಯೋತಿಬಾ ಫುಲೆ ರೈತ ಸಾಲವಿಮೋಚನ ಯೋಜನೆ",
                    description: "Loan waiver scheme for farmers",
                    tamilDescription: "விவசாயிகளுக்கான கடன் மன்னிப்பு திட்டம்",
                    hindiDescription: "किसानों के लिए ऋण माफी योजना",
                    kannadaDescription: "ರೈತರಿಗೆ ಸಾಲ ಮನ್ನಾ ಯೋಜನೆ",
                    eligibility: "Small and marginal farmers",
                    amount: "Up to ₹1.5 lakh loan waiver"
                },
                { 
                    name: "Maharashtra Micro Irrigation Scheme", 
                    tamilName: "மகாராஷ்டிரா மைக்ரோ பாசன திட்டம்", 
                    hindiName: "महाराष्ट्र सूक्ष्म सिंचाई योजना", 
                    kannadaName: "ಮಹಾರಾಷ್ಟ್ರ ಸೂಕ್ಷ್ಮ ನೀರಾವರಿ ಯೋಜನೆ",
                    description: "Promotes drip and sprinkler irrigation systems",
                    tamilDescription: "டிரிப் மற்றும் ஸ்பிரிங்ளர் பாசன அமைப்புகளை ஊக்குவிக்கிறது",
                    hindiDescription: "ड्रिप और स्प्रिंकलर सिंचाई प्रणाली को बढ़ावा देता है",
                    kannadaDescription: "ಟ್ರಿಪ್ ಮತ್ತು ಸಿಂಪರಣೆ ನೀರಾವರಿ ವ್ಯವಸ್ಥೆಗಳನ್ನು ಪ್ರೋತ್ಸಾಹಿಸುತ್ತದೆ",
                    eligibility: "Farmers with minimum 0.5 acre land",
                    amount: "55% subsidy on micro irrigation"
                }
            ]
        };

        // Initialize the app
        document.addEventListener('DOMContentLoaded', function() {
            // Set up event listeners
            document.getElementById('languageSelect').addEventListener('change', function() {
                currentLanguage = this.value;
                translatePage();
            });

            document.getElementById('stateSelect').addEventListener('change', function() {
                currentState = this.value;
                updateDistricts();
                // Update all data when state changes
                if (currentPage === 'markets') {
                    showMarketPrices();
                } else if (currentPage === 'laborers') {
                    showLaborers();
                } else if (currentPage === 'equipment') {
                    showEquipment();
                } else if (currentPage === 'shops') {
                    showShops();
                } else if (currentPage === 'schemes') {
                    showSchemes();
                }
            });

            document.getElementById('districtSelect').addEventListener('change', function() {
                selectedDistrict = this.value;
                showMarketPrices();
            });

            document.getElementById('voiceBtn').addEventListener('click', toggleVoiceInput);
            document.getElementById('searchBtn').addEventListener('click', handleSearch);

            // Initialize the app
            updateDistricts();
            translatePage();
        });

        // Update districts dropdown based on selected state
        function updateDistricts() {
            const districtSelect = document.getElementById('districtSelect');
            districtSelect.innerHTML = '';
            
            const districts = stateDistricts[currentState].districts;
            districts.forEach(district => {
                const option = document.createElement('option');
                option.value = district;
                option.textContent = district;
                districtSelect.appendChild(option);
            });
            
            selectedDistrict = districts[0];
        }

        // Translate the page based on selected language
        function translatePage() {
            const lang = translations[currentLanguage];
            
            // Update all elements with translation
            document.getElementById('appTitle').textContent = lang.appTitle;
            document.getElementById('appSubtitle').textContent = lang.appSubtitle;
            document.getElementById('appDescription').textContent = lang.appDescription;
            document.getElementById('marketPricesBtn').textContent = lang.marketPrices;
            document.getElementById('realTimePrice').textContent = lang.realTimePrice;
            document.getElementById('laborersBtn').textContent = lang.laborers;
            document.getElementById('availableWorkers').textContent = lang.availableWorkers;
            document.getElementById('equipmentBtn').textContent = lang.equipment;
            document.getElementById('rentalServices').textContent = lang.rentalServices;
            document.getElementById('agriShopsBtn').textContent = lang.agriShops;
            document.getElementById('seedsFertilizers').textContent = lang.seedsFertilizers;
            document.getElementById('govSchemesBtn').textContent = lang.govSchemes;
            document.getElementById('homeBtn').textContent = lang.home;
            document.getElementById('voiceInput').placeholder = lang.voicePlaceholder;
            document.getElementById('speakingText').textContent = lang.speaking;
            document.getElementById('todayText').textContent = lang.today;
            
            // Update page titles if they're visible
            if (!document.getElementById('marketsPage').classList.contains('hidden')) {
                document.getElementById('marketPricesTitle').textContent = lang.marketPrices;
            }
            if (!document.getElementById('laborersPage').classList.contains('hidden')) {
                document.getElementById('laborersTitle').textContent = lang.laborers;
            }
            if (!document.getElementById('equipmentPage').classList.contains('hidden')) {
                document.getElementById('equipmentTitle').textContent = lang.equipment;
            }
            if (!document.getElementById('shopsPage').classList.contains('hidden')) {
                document.getElementById('shopsTitle').textContent = lang.agriShops;
            }
            if (!document.getElementById('schemesPage').classList.contains('hidden')) {
                document.getElementById('schemesTitle').textContent = lang.govSchemes;
            }
            
            // Update dynamic content based on current page
            if (currentPage === 'markets') {
                showMarketPrices();
            } else if (currentPage === 'laborers') {
                showLaborers();
            } else if (currentPage === 'equipment') {
                showEquipment();
            } else if (currentPage === 'shops') {
                showShops();
            } else if (currentPage === 'schemes') {
                showSchemes();
            }
        }

        // Show the selected page and hide others
        function showPage(page) {
            currentPage = page;
            
            // Hide all pages
            document.getElementById('homePage').classList.add('hidden');
            document.getElementById('marketsPage').classList.add('hidden');
            document.getElementById('laborersPage').classList.add('hidden');
            document.getElementById('equipmentPage').classList.add('hidden');
            document.getElementById('shopsPage').classList.add('hidden');
            document.getElementById('schemesPage').classList.add('hidden');
            
            // Show the selected page
            if (page === 'home') {
                document.getElementById('homePage').classList.remove('hidden');
            } else if (page === 'markets') {
                document.getElementById('marketsPage').classList.remove('hidden');
                showMarketPrices();
            } else if (page === 'laborers') {
                document.getElementById('laborersPage').classList.remove('hidden');
                showLaborers();
            } else if (page === 'equipment') {
                document.getElementById('equipmentPage').classList.remove('hidden');
                showEquipment();
            } else if (page === 'shops') {
                document.getElementById('shopsPage').classList.remove('hidden');
                showShops();
            } else if (page === 'schemes') {
                document.getElementById('schemesPage').classList.remove('hidden');
                showSchemes();
            }
            
            // Update page titles in case language changed
            translatePage();
        }

        // Show market prices for selected district
        function showMarketPrices() {
            const lang = translations[currentLanguage];
            const marketPricesList = document.getElementById('marketPricesList');
            marketPricesList.innerHTML = '';
            
            document.getElementById('selectedDistrict').textContent = selectedDistrict;
            
            const prices = marketData[currentState][selectedDistrict];
            if (!prices) return;
            
            prices.forEach(item => {
                const priceCard = document.createElement('div');
                priceCard.className = 'card bg-white p-4 rounded-lg shadow border-l-4 border-green-500';
                
                // Get the name in current language
                let itemName = item.name;
                if (currentLanguage === 'tamil') itemName = item.tamil;
                else if (currentLanguage === 'hindi') itemName = item.hindi;
                else if (currentLanguage === 'kannada') itemName = item.kannada;
                
                // Determine price trend class
                const trendClass = item.change.startsWith('+') ? 'price-trend-up' : 'price-trend-down';
                
                priceCard.innerHTML = `
                    <div class="flex justify-between items-center">
                        <h3 class="font-bold text-gray-800">${itemName}</h3>
                        <span class="text-sm font-semibold ${trendClass}">${item.change}</span>
                    </div>
                    <div class="mt-2 flex justify-between items-center">
                        <span class="text-gray-600 text-sm">${lang.price}</span>
                        <span class="font-bold">₹${item.price} <span class="text-gray-500 text-sm">/${item.unit === 'kg' ? lang.perKg : item.unit === 'day' ? lang.perDay : ''}</span></span>
                    </div>
                `;
                
                marketPricesList.appendChild(priceCard);
            });
        }

        // Show laborers for selected state
        function showLaborers() {
            const lang = translations[currentLanguage];
            const laborersList = document.getElementById('laborersList');
            laborersList.innerHTML = '';
            
            const laborers = laborersData[currentState];
            if (!laborers) return;
            
            laborers.forEach(laborer => {
                const laborerCard = document.createElement('div');
                laborerCard.className = 'card bg-white p-4 rounded-lg shadow border-l-4 border-orange-500';
                
                // Get specialty in current language
                let specialty = laborer.specialty;
                if (currentLanguage === 'tamil') specialty = laborer.tamilSpecialty;
                else if (currentLanguage === 'hindi') specialty = laborer.hindiSpecialty;
                else if (currentLanguage === 'kannada') specialty = laborer.kannadaSpecialty;
                
                // Determine availability
                const availableText = laborer.available ? lang.available : lang.busy;
                const availableClass = laborer.available ? 'text-green-500' : 'text-red-500';
                
                laborerCard.innerHTML = `
                    <div class="flex justify-between items-start">
                        <div>
                            <h3 class="font-bold text-gray-800">${laborer.name}</h3>
                            <p class="text-sm text-gray-600 mt-1">${specialty}</p>
                        </div>
                        <div class="flex items-center">
                            <svg class="w-4 h-4 text-yellow-500 mr-1" fill="currentColor" viewBox="0 0 20 20">
                                <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"></path>
                            </svg>
                            <span class="text-sm text-gray-600">${laborer.rating}</span>
                        </div>
                    </div>
                    <div class="mt-3 flex justify-between items-center">
                        <span class="text-sm ${availableClass}">${availableText}</span>
                        <span class="font-bold">₹${laborer.rate} <span class="text-gray-500 text-sm">/${lang.perDay}</span></span>
                    </div>
                    <div class="mt-3 flex justify-between items-center">
                        <span class="text-sm text-gray-600">${lang.contact}: ${laborer.contact}</span>
                        <button class="bg-green-500 text-white px-3 py-1 rounded text-sm hover:bg-green-600 transition-colors">
                            ${lang.callNow}
                        </button>
                    </div>
                `;
                
                laborersList.appendChild(laborerCard);
            });
        }

        // Show agricultural equipment for selected state
        function showEquipment() {
            const lang = translations[currentLanguage];
            const equipmentList = document.getElementById('equipmentList');
            equipmentList.innerHTML = '';
            
            const equipment = equipmentData[currentState];
            if (!equipment) return;
            
            equipment.forEach(item => {
                const equipmentCard = document.createElement('div');
                equipmentCard.className = 'card bg-white p-4 rounded-lg shadow border-l-4 border-purple-500';
                
                // Get name in current language
                let itemName = item.name;
                if (currentLanguage === 'tamil') itemName = item.tamil;
                else if (currentLanguage === 'hindi') itemName = item.hindi;
                else if (currentLanguage === 'kannada') itemName = item.kannada;
                
                // Determine availability
                const availableText = item.available ? lang.available : lang.busy;
                const availableClass = item.available ? 'text-green-500' : 'text-red-500';
                
                equipmentCard.innerHTML = `
                    <div class="flex justify-between items-start">
                        <div>
                            <h3 class="font-bold text-gray-800">${itemName}</h3>
                            <p class="text-sm text-gray-600 mt-1">${item.contact}</p>
                        </div>
                        <div class="flex items-center">
                            <svg class="w-4 h-4 text-yellow-500 mr-1" fill="currentColor" viewBox="0 0 20 20">
                                <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"></path>
                            </svg>
                            <span class="text-sm text-gray-600">${item.rating}</span>
                        </div>
                    </div>
                    <div class="mt-3 flex justify-between items-center">
                        <span class="text-sm ${availableClass}">${availableText}</span>
                        <span class="font-bold">₹${item.price} <span class="text-gray-500 text-sm">/${lang.perDay}</span></span>
                    </div>
                    <div class="mt-3 flex justify-end">
                        <button class="bg-blue-500 text-white px-3 py-1 rounded text-sm hover:bg-blue-600 transition-colors">
                            ${lang.callNow}
                        </button>
                    </div>
                `;
                
                equipmentList.appendChild(equipmentCard);
            });
        }

        // Show agricultural shops for selected state
        function showShops() {
            const lang = translations[currentLanguage];
            const shopsList = document.getElementById('shopsList');
            shopsList.innerHTML = '';
            
            const shops = shopsData[currentState];
            if (!shops) return;
            
            shops.forEach(shop => {
                const shopCard = document.createElement('div');
                shopCard.className = 'card bg-white p-4 rounded-lg shadow border-l-4 border-indigo-500';
                
                // Get shop type in current language
                let shopType = '';
                if (currentLanguage === 'tamil') shopType = shop.tamilType;
                else if (currentLanguage === 'hindi') shopType = shop.hindiType;
                else if (currentLanguage === 'kannada') shopType = shop.kannadaType;
                else {
                    // English
                    if (shop.type === 'seeds') shopType = 'Seeds';
                    else if (shop.type === 'organic_fertilizer') shopType = 'Organic Fertilizer';
                    else if (shop.type === 'chemical_fertilizer') shopType = 'Chemical Fertilizer';
                    else if (shop.type === 'cattle') shopType = 'Cattle';
                }
                
                shopCard.innerHTML = `
                    <div class="flex justify-between items-start">
                        <div>
                            <h3 class="font-bold text-gray-800">${shop.name}</h3>
                            <p class="text-sm text-gray-600 mt-1">${shopType}</p>
                        </div>
                        <div class="flex items-center">
                            <svg class="w-4 h-4 text-yellow-500 mr-1" fill="currentColor" viewBox="0 0 20 20">
                                <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"></path>
                            </svg>
                            <span class="text-sm text-gray-600">${shop.rating}</span>
                        </div>
                    </div>
                    <div class="mt-3 flex justify-between items-center">
                        <span class="text-sm text-gray-600">
                            <svg class="very-small-icon inline mr-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path>
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path>
                            </svg>
                            ${shop.location}
                        </span>
                        <span class="text-sm text-gray-600">${lang.contact}: ${shop.contact}</span>
                    </div>
                    <div class="mt-3 flex justify-end">
                        <button class="bg-indigo-500 text-white px-3 py-1 rounded text-sm hover:bg-indigo-600 transition-colors">
                            ${lang.callNow}
                        </button>
                    </div>
                `;
                
                shopsList.appendChild(shopCard);
            });
        }

        // Show government schemes for selected state
        function showSchemes() {
            const lang = translations[currentLanguage];
            const schemesList = document.getElementById('schemesList');
            schemesList.innerHTML = '';
            
            const schemes = schemesData[currentState];
            if (!schemes) return;
            
            schemes.forEach(scheme => {
                const schemeCard = document.createElement('div');
                schemeCard.className = 'card bg-white p-4 rounded-lg shadow border-l-4 border-yellow-500';
                
                // Get scheme name and description in current language
                let schemeName = scheme.name;
                let schemeDesc = scheme.description;
                if (currentLanguage === 'tamil') {
                    schemeName = scheme.tamilName;
                    schemeDesc = scheme.tamilDescription;
                } else if (currentLanguage === 'hindi') {
                    schemeName = scheme.hindiName;
                    schemeDesc = scheme.hindiDescription;
                } else if (currentLanguage === 'kannada') {
                    schemeName = scheme.kannadaName;
                    schemeDesc = scheme.kannadaDescription;
                }
                
                schemeCard.innerHTML = `
                    <h3 class="font-bold text-gray-800">${schemeName}</h3>
                    <p class="text-sm text-gray-600 mt-2">${schemeDesc}</p>
                    <div class="mt-3 grid grid-cols-2 gap-2">
                        <div>
                            <span class="text-xs text-gray-500">${lang.eligibility}</span>
                            <p class="text-sm">${scheme.eligibility}</p>
                        </div>
                        <div>
                            <span class="text-xs text-gray-500">${lang.amount}</span>
                            <p class="text-sm">${scheme.amount}</p>
                        </div>
                    </div>
                    <div class="mt-3 flex justify-end">
                        <button class="bg-yellow-500 text-white px-3 py-1 rounded text-sm hover:bg-yellow-600 transition-colors">
                            Apply Now
                        </button>
                    </div>
                `;
                
                schemesList.appendChild(schemeCard);
            });
        }

        // Toggle voice input
        function toggleVoiceInput() {
            if (!isListening) {
                startVoiceInput();
            } else {
                stopVoiceInput();
            }
        }

        // Start voice input
        function startVoiceInput() {
            // In a real app, this would use the Web Speech API
            // For this demo, we'll simulate it with a text input
            isListening = true;
            document.getElementById('voiceBtn').classList.add('bg-red-500');
            document.getElementById('voiceBtn').classList.remove('bg-gradient-to-r');
            document.getElementById('speakingIndicator').classList.remove('hidden');
            
            // Simulate listening with sample queries
            const sampleQueries = [
                "Show me market prices",
                "Find laborers",
                "Where can I rent a tractor?",
                "Government schemes",
                "Seed shops near me"
            ];
            
            let i = 0;
            const interval = setInterval(() => {
                if (i >= sampleQueries.length) {
                    clearInterval(interval);
                    stopVoiceInput();
                    return;
                }
                
                document.getElementById('currentSpeaking').textContent = sampleQueries[i];
                document.getElementById('voiceInput').value = sampleQueries[i];
                i++;
            }, 2000);
        }

        // Stop voice input
        function stopVoiceInput() {
            isListening = false;
            document.getElementById('voiceBtn').classList.remove('bg-red-500');
            document.getElementById('voiceBtn').classList.add('bg-gradient-to-r');
            document.getElementById('speakingIndicator').classList.add('hidden');
        }

        // Handle search
        function handleSearch() {
            const query = document.getElementById('voiceInput').value.toLowerCase();
            
            if (query.includes('market') || query.includes('price')) {
                showPage('markets');
            } else if (query.includes('labor') || query.includes('worker')) {
                showPage('laborers');
            } else if (query.includes('equip') || query.includes('tractor') || query.includes('drill') || query.includes('harvester')) {
                showPage('equipment');
            } else if (query.includes('shop') || query.includes('seed') || query.includes('fertilizer') || query.includes('cattle')) {
                showPage('shops');
            } else if (query.includes('scheme') || query.includes('government') || query.includes('subsidy')) {
                showPage('schemes');
            } else {
                showPage('home');
            }
        }
    </script>
</body>
</html>
