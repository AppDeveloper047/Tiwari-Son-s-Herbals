<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tiwari & Son's Herbals — सेल्स एवं कमीशन पोर्टल</title>
    <style>
        :root {
            --primary: #1b5e20;
            --primary-light: #4c8c4a;
            --secondary: #e65100;
            --bg: #f4f7f5;
            --card: #ffffff;
            --text: #263238;
        }
        * { box-sizing: border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        body { margin: 0; background: var(--bg); color: var(--text); }

        header {
            background: var(--primary); color: white; padding: 15px 20px;
            display: flex; justify-content: space-between; align-items: center; position: relative;
        }
        .header-right { display: flex; align-items: center; gap: 15px; }
        
        /* Secret Admin Red Dot */
        #admin-dot {
            width: 12px; height: 12px; background: #ff1744; border-radius: 50%;
            cursor: pointer; display: inline-block; border: 2px solid white;
            box-shadow: 0 0 6px rgba(255, 23, 68, 0.8);
        }

        nav {
            background: #2e7d32; display: flex; flex-wrap: wrap; padding: 5px 15px; gap: 5px;
        }
        nav button {
            background: transparent; color: white; border: none; border-radius: 4px;
            padding: 10px 14px; cursor: pointer; font-size: 14px; font-weight: bold;
        }
        nav button.active, nav button:hover { background: rgba(255,255,255,0.2); }

        .container { padding: 20px; max-width: 1300px; margin: auto; }
        .tab { display: none; }
        .tab.active { display: block; }

        .card {
            background: var(--card); padding: 20px; border-radius: 10px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.08); margin-bottom: 20px;
        }
        .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 15px; }
        .grid-3 { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 15px; }

        input, select, textarea {
            width: 100%; padding: 10px; margin: 6px 0; border: 1px solid #ccc;
            border-radius: 6px; font-size: 14px;
        }
        button {
            background: var(--primary); color: white; border: none; padding: 10px 16px;
            border-radius: 6px; cursor: pointer; font-size: 14px; font-weight: bold;
        }
        button:hover { background: var(--primary-light); }
        .btn-orange { background: var(--secondary); }
        .btn-danger { background: #c62828; }
        .btn-sm { padding: 5px 10px; font-size: 12px; }

        /* Top 3 Winners Circular */
        .winners-row {
            display: flex; justify-content: center; flex-wrap: wrap; gap: 25px; margin: 20px 0;
        }
        .winner-card {
            text-align: center; background: #fffdf5; border: 2px solid #fbc02d;
            border-radius: 15px; padding: 15px; width: 200px; position: relative;
        }
        .winner-badge {
            position: absolute; top: -12px; left: 50%; transform: translateX(-50%);
            background: #fbc02d; color: #000; padding: 3px 12px; border-radius: 20px; font-weight: bold; font-size: 12px;
        }
        .winner-img {
            width: 100px; height: 100px; border-radius: 50%; object-fit: cover;
            border: 4px solid var(--primary); margin: 10px auto; display: block; background: #e0e0e0;
        }

        /* Tables */
        .table-wrap { overflow-x: auto; }
        table { width: 100%; border-collapse: collapse; margin-top: 10px; font-size: 13px; }
        th, td { border: 1px solid #ddd; padding: 8px; text-align: left; }
        th { background: var(--primary); color: white; }

        /* Modals */
        .modal {
            display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.6); z-index: 1000; overflow-y: auto; padding: 20px;
        }
        .modal-box {
            background: white; max-width: 380px; margin: 80px auto; padding: 25px;
            border-radius: 10px; text-align: center; box-shadow: 0 10px 25px rgba(0,0,0,0.3);
        }
        .letter-paper {
            background: white; max-width: 800px; margin: auto; padding: 35px;
            border: 2px solid var(--primary); line-height: 1.7;
        }

        /* Print / PDF Styling */
        @media print {
            body * { visibility: hidden; }
            .print-active, .print-active * { visibility: visible; }
            .print-active { position: absolute; left: 0; top: 0; width: 100%; border: none; box-shadow: none; }
            .no-print { display: none !important; }
        }
    </style>
</head>
<body>

<!-- HEADER -->
<header>
    <div>
        <h3 style="margin:0;">🌿 Tiwari & Son's Herbals</h3>
        <small id="portal-mode-label">सेल्समैन पोर्टल</small>
    </div>
    <div class="header-right">
        <button id="admin-logout-btn" class="btn-danger btn-sm" style="display:none;" onclick="logoutAdmin()">एडमिन लॉगआउट</button>
        <span id="admin-dot" title="एडमिन लॉगिन" onclick="openAdminLogin()"></span>
    </div>
</header>

<!-- SALESMAN NAVIGATION (Default) -->
<nav id="salesman-nav">
    <button class="active" onclick="showTab('sm-dashboard', this)">डैशबोर्ड</button>
    <button onclick="showTab('sm-new-sale', this)">नई सेल एंट्री</button>
    <button onclick="showTab('sm-transactions', this)">पेमेंट ट्रांजेक्शन</button>
</nav>

<!-- ADMIN NAVIGATION (Hidden until login) -->
<nav id="admin-nav" style="display:none; background:#1565c0;">
    <button class="active" onclick="showTab('adm-dashboard', this)">एडमिन डैशबोर्ड</button>
    <button onclick="showTab('adm-sales-entry', this)">सेल्स एंट्री</button>
    <button onclick="showTab('adm-salesmen', this)">सेल्समैन रजिस्ट्रेशन</button>
    <button onclick="showTab('adm-payouts', this)">पेमेंट / बोनस प्रबंधन</button>
    <button onclick="showTab('adm-settings', this)">एडमिन सेटिंग्स</button>
</nav>

<div class="container">

    <!-- ==================== SALESMAN PORTAL ==================== -->

    <!-- Salesman Dashboard -->
    <div id="sm-dashboard" class="tab active">
        <div class="card">
            <h2 style="text-align:center; color:var(--primary);">🏆 टॉप 3 बेस्ट सेलर्स</h2>
            <div class="winners-row" id="sm-top-winners"></div>
        </div>
    </div>

    <!-- Salesman New Sale Entry -->
    <div id="sm-new-sale" class="tab">
        <div class="card">
            <h3>नई सेल एंट्री (Tiwari & Son's Herbals)</h3>
            <div class="grid-2">
                <div>
                    <label>अपना नाम (एम्पलाई आईडी के साथ):</label>
                    <select id="sale-salesman"></select>
                </div>
                <div>
                    <label>बिक्री की तारीख:</label>
                    <input type="date" id="sale-date">
                </div>
                <div>
                    <label>बोतल का साइज (Quantity):</label>
                    <select id="sale-product" onchange="updateSalePrice()"></select>
                </div>
                <div>
                    <label>कितनी बोतल बेची (संख्या):</label>
                    <input type="number" id="sale-qty" value="1" min="1" oninput="updateSalePrice()">
                </div>
                <div>
                    <label>कुल बिक्री मूल्य (₹):</label>
                    <input type="number" id="sale-amount" readonly style="background:#eee;">
                </div>
                <div>
                    <label>किसे बेचा गया?</label>
                    <select id="sale-type" onchange="toggleBuyerFields()">
                        <option value="shopkeeper">दुकानदार (Shopkeeper)</option>
                        <option value="customer">डायरेक्ट कस्टमर (Direct Customer)</option>
                    </select>
                </div>
            </div>

            <div id="buyer-shop" class="grid-2" style="background:#f9f9f9; padding:10px; border-radius:6px; margin-top:10px;">
                <input type="text" id="shop-name" placeholder="दुकान का नाम (Shop Name)">
                <input type="text" id="shop-owner" placeholder="दुकानदार का नाम">
                <input type="text" id="shop-mobile" placeholder="दुकानदार मोबाइल नंबर">
                <input type="text" id="shop-address" placeholder="दुकान का पूरा पता">
            </div>

            <div id="buyer-cust" class="grid-2" style="display:none; background:#f9f9f9; padding:10px; border-radius:6px; margin-top:10px;">
                <input type="text" id="cust-name" placeholder="कस्टमर का नाम">
                <input type="text" id="cust-mobile" placeholder="कस्टमर मोबाइल नंबर">
                <input type="text" id="cust-address" placeholder="कस्टमर का पूरा पता">
                <input type="text" id="cust-for" placeholder="ऑयल किसके लिए खरीदा गया">
            </div>

            <button style="margin-top:15px;" onclick="addSale()">सेल सेव करें & Google Sheet में भेजें</button>
        </div>
    </div>

    <!-- Salesman Payment Transactions (Read-Only + PDF) -->
    <div id="sm-transactions" class="tab">
        <div class="card">
            <h3>पेमेंट ट्रांजेक्शन (सिर्फ देखने और PDF डाउनलोड के लिए)</h3>
            <div class="grid-3">
                <div>
                    <label>एम्पलाई आईडी / नाम चुनें:</label>
                    <select id="tx-sm-filter" onchange="renderSMTransactions()"></select>
                </div>
                <div>
                    <label>कब से:</label>
                    <input type="date" id="tx-from" onchange="renderSMTransactions()">
                </div>
                <div>
                    <label>कब तक:</label>
                    <input type="date" id="tx-to" onchange="renderSMTransactions()">
                </div>
            </div>
            <button class="btn-orange" onclick="printSection('tx-print-area')">📄 PDF डाउनलोड / प्रिंट करें</button>

            <div id="tx-print-area" style="margin-top:15px;">
                <div style="text-align:center; margin-bottom:10px;">
                    <h3 style="margin:0; color:var(--primary);">Tiwari & Son's Herbals — पेमेंट ट्रांजेक्शन स्टेटमेंट</h3>
                    <small id="tx-summary-header"></small>
                </div>
                <div class="grid-3" id="tx-summary-cards" style="margin-bottom:10px;"></div>
                <div class="table-wrap">
                    <table id="tx-table">
                        <thead>
                            <tr>
                                <th>तारीख</th><th>एम्पलाई आईडी</th><th>विवरण (कमीशन / बोनस / रिवार्ड / भुगतान)</th>
                                <th>नोट</th><th>राशि (₹)</th>
                            </tr>
                        </thead>
                        <tbody></tbody>
                    </table>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== ADMIN PORTAL ==================== -->

    <!-- Admin Dashboard -->
    <div id="adm-dashboard" class="tab">
        <div class="card">
            <h2 style="text-align:center; color:var(--primary);">🏆 टॉप 3 बेस्ट सेलर्स</h2>
            <div class="winners-row" id="adm-top-winners"></div>
        </div>
        <div class="grid-3">
            <div class="card" style="text-align:center;">
                <h4>कुल बिक्री (राशि)</h4>
                <h2 id="stat-total-sales" style="color:var(--primary);">₹0</h2>
            </div>
            <div class="card" style="text-align:center;">
                <h4>कुल पेआउट (कमीशन + बोनस/रिवार्ड)</h4>
                <h2 id="stat-total-payout" style="color:var(--secondary);">₹0</h2>
            </div>
            <div class="card" style="text-align:center;">
                <h4>कुल बकाया राशि</h4>
                <h2 id="stat-total-due" style="color:#c62828;">₹0</h2>
            </div>
        </div>
    </div>

    <!-- Admin Sales Entry (Date-wise Employee Statement + Separate Columns + PDF) -->
    <div id="adm-sales-entry" class="tab">
        <div class="card">
            <h3>सेल्स एंट्री एवं एम्पलाई स्टेटमेंट</h3>
            <div class="grid-3">
                <div>
                    <label>एम्पलाई नाम (आईडी सहित):</label>
                    <select id="adm-sale-sm-filter" onchange="renderAdminSales()"></select>
                </div>
                <div>
                    <label>कब से:</label>
                    <input type="date" id="adm-filter-from" onchange="renderAdminSales()">
                </div>
                <div>
                    <label>कब तक:</label>
                    <input type="date" id="adm-filter-to" onchange="renderAdminSales()">
                </div>
            </div>
            <button class="btn-orange" onclick="printSection('adm-sales-print-area')">📄 PDF डाउनलोड / प्रिंट करें</button>
            <button onclick="exportSalesCSV()">📊 CSV डाउनलोड</button>

            <div id="adm-sales-print-area" style="margin-top:15px;">
                <h3 style="text-align:center; color:var(--primary); margin:5px 0;">Tiwari & Son's Herbals — सेल्स स्टेटमेंट</h3>
                <div class="table-wrap">
                    <table id="adm-sales-table">
                        <thead>
                            <tr>
                                <th>तारीख</th><th>एम्पलाई (ID)</th><th>प्रकार</th>
                                <th>ग्राहक का नाम</th><th>दुकान का नाम</th><th>मोबाइल नंबर</th><th>एड्रेस</th>
                                <th>बोतल</th><th>संख्या</th><th>कुल राशि</th><th>कमीशन</th>
                            </tr>
                        </thead>
                        <tbody></tbody>
                    </table>
                </div>
            </div>
        </div>
    </div>

    <!-- Admin Salesmen Registration -->
    <div id="adm-salesmen" class="tab">
        <div class="card">
            <h3>नया सेल्समैन रजिस्टर्ड करें (ऑटो ID + हिंदी ज्वाइनिंग लेटर)</h3>
            <div class="grid-2">
                <input type="text" id="sm-name" placeholder="पूरा नाम *">
                <input type="text" id="sm-mobile" placeholder="मोबाइल नंबर *">
                <input type="text" id="sm-address" placeholder="पूरा पता *">
                <input type="text" id="sm-aadhaar" placeholder="आधार (सुरक्षा हेतु ऑटो-रेडैक्टेड रहेगा)">
                <input type="text" id="sm-pan" placeholder="पैन कार्ड नंबर *">
                <input type="text" id="sm-bank" placeholder="बैंक का नाम *">
                <input type="text" id="sm-acc" placeholder="बैंक अकाउंट नंबर *">
                <input type="text" id="sm-ifsc" placeholder="बैंक IFSC कोड *">
                <div>
                    <label>कार्य का प्रकार:</label>
                    <select id="sm-type">
                        <option value="कमीशन आधारित (Commission Basis)">कमीशन आधारित</option>
                        <option value="सैलरी + कमीशन (Salary Basis)">सैलरी पर</option>
                    </select>
                </div>
                <input type="number" id="sm-salary" placeholder="मासिक सैलरी (यदि सैलरी पर हो तो)">
                <div>
                    <label>फोटो अपलोड करें:</label>
                    <input type="file" id="sm-photo" accept="image/*">
                </div>
            </div>
            <button style="margin-top:15px;" onclick="registerSalesman()">रजिस्टर करें & ज्वाइनिंग लेटर बनाएं</button>
        </div>

        <div class="card">
            <h3>पंजीकृत सेल्समैन सूची</h3>
            <div class="table-wrap">
                <table id="salesmen-table">
                    <thead>
                        <tr><th>ID</th><th>नाम</th><th>मोबाइल</th><th>प्रकार</th><th>पैन / बैंक</th><th>ज्वाइनिंग लेटर</th></tr>
                    </thead>
                    <tbody></tbody>
                </table>
            </div>
        </div>
    </div>

    <!-- Admin Payouts & Rewards -->
    <div id="adm-payouts" class="tab">
        <div class="card">
            <h3>पेमेंट, बोनस एवं रिवार्ड्स जोड़ें (केवल एडमिन)</h3>
            <div class="grid-3">
                <select id="pay-salesman"></select>
                <select id="pay-type">
                    <option value="paid">भुगतान किया (Paid Payment)</option>
                    <option value="bonus">एक्स्ट्रा बोनस जोड़ा (Bonus)</option>
                    <option value="reward">रिवार्ड राशि जोड़ी (Reward)</option>
                </select>
                <input type="number" id="pay-amount" placeholder="राशि (₹)">
            </div>
            <input type="text" id="pay-note" placeholder="विवरण (जैसे: दीपावली बोनस / फोनपे ट्रांजैक्शन)">
            <button onclick="addPayoutEntry()">एंट्री सेव करें</button>
        </div>
        <div class="card">
            <h3>सेल्समैन पेआउट समरी</h3>
            <div class="table-wrap">
                <table id="payout-table">
                    <thead>
                        <tr>
                            <th>ID</th><th>नाम</th><th>कुल सेल</th><th>कमीशन</th>
                            <th>बोनस/रिवार्ड</th><th>कुल पेआउट बना</th><th>कितना दे चुके</th><th>कितना बकाया</th>
                        </tr>
                    </thead>
                    <tbody></tbody>
                </table>
            </div>
        </div>
    </div>

    <!-- Admin Settings -->
    <div id="adm-settings" class="tab">
        <div class="grid-2">
            <div class="card">
                <h3>कमीशन स्लैब सेटिंग्स</h3>
                <label>दुकानदार (Shopkeeper) को सेल पर कमीशन (%):</label>
                <input type="number" id="comm-shop" value="15">
                <label>डायरेक्ट कस्टमर (Customer) को सेल पर कमीशन (%):</label>
                <input type="number" id="comm-cust" value="25">
                <button onclick="saveCommission()">कमीशन सेव करें</button>
            </div>
            <div class="card">
                <h3>Google Sheet सिंक सेटअप</h3>
                <label>Google Apps Script Web App URL (पहले से सेट है):</label>
                <input type="text" id="gsheet-url" placeholder="https://script.google.com/macros/s/..../exec">
                <button onclick="saveSheetUrl()">URL अपडेट करें</button>
            </div>
        </div>
        <div class="card">
            <h3>बोतल क्वांटिटी जोड़ें या डिलीट करें</h3>
            <div class="grid-3">
                <input type="text" id="prod-size" placeholder="नई क्वांटिटी (जैसे: 200ml)">
                <input type="number" id="prod-price" placeholder="मूल्य (₹)">
                <button onclick="addProduct()">नई क्वांटिटी जोड़ें</button>
            </div>
            <div class="table-wrap" style="margin-top:15px;">
                <table>
                    <thead><tr><th>बोतल साइज</th><th>मूल्य (₹)</th><th>हटाएं</th></tr></thead>
                    <tbody id="product-list-body"></tbody>
                </table>
            </div>
        </div>
    </div>
</div>

<!-- ADMIN LOGIN MODAL -->
<div id="login-modal" class="modal">
    <div class="modal-box">
        <h3 style="color:var(--primary); margin-top:0;">Tiwari & Son's Herbals<br><small>एडमिन लॉगिन</small></h3>
        <input type="text" id="login-id" placeholder="Admin ID">
        <input type="password" id="login-pass" placeholder="Password">
        <button style="width:100%; margin-top:10px;" onclick="loginAdmin()">लॉगिन करें</button>
        <button class="btn-danger" style="width:100%; margin-top:8px;" onclick="document.getElementById('login-modal').style.display='none'">बंद करें</button>
        <p id="login-err" style="color:red; font-size:13px;"></p>
    </div>
</div>

<!-- JOINING LETTER MODAL -->
<div id="letter-modal" class="modal">
    <div class="letter-paper" id="letter-paper-print">
        <div style="text-align:center; border-bottom:2px solid var(--primary); padding-bottom:10px;">
            <h2 style="margin:0; color:var(--primary);">Tiwari & Son's Herbals</h2>
            <p style="margin:5px 0;"><strong>नियुक्ति एवं ज्वाइनिंग पत्र (OFFER & JOINING LETTER)</strong></p>
        </div>
        <div id="letter-content" style="margin-top:20px;"></div>
        <div style="margin-top:40px; display:flex; justify-content:space-between;">
            <div><strong>हस्ताक्षर (कर्मचारी/सेल्समैन)</strong></div>
            <div><strong>अधिकृत हस्ताक्षर (Tiwari & Son's Herbals)</strong></div>
        </div>
    </div>
    <div class="no-print" style="text-align:center; margin-top:15px;">
        <button onclick="printSection('letter-paper-print')">🖨️ प्रिंट / PDF सेव करें</button>
        <button class="btn-danger" onclick="document.getElementById('letter-modal').style.display='none'">बंद करें</button>
    </div>
</div>

<script>
    // आपकी Google Apps Script Web App URL पहले से सेट कर दी गई है
    const DEFAULT_GSHEET_URL = "https://script.google.com/macros/s/AKfycbwDsnFaZFoepo2QBvXfDtU_uNx7LuJy1JjTKb5Yxhch9SpyBP0CPDzodSPks4kHZB5r/exec";

    let db = JSON.parse(localStorage.getItem('tiwari_herbals_db')) || {
        commShop: 15,
        commCust: 25,
        gsheetUrl: DEFAULT_GSHEET_URL,
        products: [
            { size: "60ml", price: 150 },
            { size: "100ml", price: 240 },
            { size: "150ml", price: 350 }
        ],
        salesmen: [],
        sales: [],
        payouts: []
    };

    // यदि पहले से सेव डेटा में URL खाली हो, तो डिफ़ॉल्ट URL सेट करें
    if (!db.gsheetUrl) {
        db.gsheetUrl = DEFAULT_GSHEET_URL;
        localStorage.setItem('tiwari_herbals_db', JSON.stringify(db));
    }

    function saveDB() {
        localStorage.setItem('tiwari_herbals_db', JSON.stringify(db));
        refreshUI();
    }

    // --- ADMIN LOGIN / LOGOUT ---
    function openAdminLogin() {
        document.getElementById('login-err').innerText = "";
        document.getElementById('login-modal').style.display = 'block';
    }
    function loginAdmin() {
        const id = document.getElementById('login-id').value.trim();
        const pass = document.getElementById('login-pass').value.trim();
        if (id === "Bhandar47" && pass === "047Bhandar") {
            document.getElementById('login-modal').style.display = 'none';
            document.getElementById('salesman-nav').style.display = 'none';
            document.getElementById('admin-nav').style.display = 'flex';
            document.getElementById('admin-dot').style.display = 'none';
            document.getElementById('admin-logout-btn').style.display = 'inline-block';
            document.getElementById('portal-mode-label').innerText = "एडमिन पैनल";
            showTab('adm-dashboard', document.querySelector('#admin-nav button'));
            refreshUI();
        } else {
            document.getElementById('login-err').innerText = "गलत आईडी या पासवर्ड!";
        }
    }
    function logoutAdmin() {
        document.getElementById('admin-nav').style.display = 'none';
        document.getElementById('salesman-nav').style.display = 'flex';
        document.getElementById('admin-dot').style.display = 'inline-block';
        document.getElementById('admin-logout-btn').style.display = 'none';
        document.getElementById('portal-mode-label').innerText = "सेल्समैन पोर्टल";
        showTab('sm-dashboard', document.querySelector('#salesman-nav button'));
    }

    // --- NAVIGATION ---
    function showTab(tabId, btn) {
        document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
        btn.parentElement.querySelectorAll('button').forEach(b => b.classList.remove('active'));
        document.getElementById(tabId).classList.add('active');
        btn.classList.add('active');
    }

    function printSection(elementId) {
        document.querySelectorAll('.print-active').forEach(el => el.classList.remove('print-active'));
        document.getElementById(elementId).classList.add('print-active');
        window.print();
        document.getElementById(elementId).classList.remove('print-active');
    }

    // --- PRODUCTS (ADD & DELETE) ---
    function addProduct() {
        const size = document.getElementById('prod-size').value.trim();
        const price = Number(document.getElementById('prod-price').value);
        if (!size || !price) return alert("कृपया साइज और मूल्य दोनों भरें।");
        db.products.push({ size, price });
        document.getElementById('prod-size').value = "";
        document.getElementById('prod-price').value = "";
        saveDB();
    }
    function deleteProduct(index) {
        if (confirm("क्या आप इस बोतल क्वांटिटी को डिलीट करना चाहते हैं?")) {
            db.products.splice(index, 1);
            saveDB();
        }
    }

    function saveCommission() {
        db.commShop = Number(document.getElementById('comm-shop').value) || 0;
        db.commCust = Number(document.getElementById('comm-cust').value) || 0;
        saveDB();
        alert("कमीशन स्लैब अपडेट हो गया!");
    }
    function saveSheetUrl() {
        db.gsheetUrl = document.getElementById('gsheet-url').value.trim();
        saveDB();
        alert("Google Sheet URL सेव हो गया!");
    }

    // --- SALESMAN REGISTRATION ---
    function registerSalesman() {
        const name = document.getElementById('sm-name').value.trim();
        const mobile = document.getElementById('sm-mobile').value.trim();
        const address = document.getElementById('sm-address').value.trim();
        const pan = document.getElementById('sm-pan').value.trim();
        const bank = document.getElementById('sm-bank').value.trim();
        const acc = document.getElementById('sm-acc').value.trim();
        const ifsc = document.getElementById('sm-ifsc').value.trim();
        const type = document.getElementById('sm-type').value;
        const salary = Number(document.getElementById('sm-salary').value) || 0;
        if (!name || !mobile) return alert("कृपया नाम और मोबाइल नंबर अवश्य भरें।");

        const id = "TSH" + String(1001 + db.salesmen.length);
        const photoInput = document.getElementById('sm-photo');

        const saveRecord = (photoData) => {
            const newSM = {
                id, name, mobile, address,
                aadhaar: "[Aadhaar Redacted]",
                pan, bank, acc, ifsc, type, salary,
                photo: photoData || "https://via.placeholder.com/100?text=User",
                date: new Date().toLocaleDateString('hi-IN')
            };
            db.salesmen.push(newSM);
            saveDB();
            openLetter(newSM);
            ['sm-name','sm-mobile','sm-address','sm-aadhaar','sm-pan','sm-bank','sm-acc','sm-ifsc','sm-salary'].forEach(i => document.getElementById(i).value = "");
        };

        if (photoInput.files && photoInput.files[0]) {
            const reader = new FileReader();
            reader.onload = e => saveRecord(e.target.result);
            reader.readAsDataURL(photoInput.files[0]);
        } else {
            saveRecord(null);
        }
    }

    function openLetter(sm) {
        const html = `
            <p><strong>दिनांक:</strong> ${sm.date} &nbsp;&nbsp;|&nbsp;&nbsp; <strong>एम्पलाई आईडी:</strong> ${sm.id}</p>
            <p>प्रिय <strong>${sm.name}</strong>,<br>मोबाइल: ${sm.mobile}<br>पता: ${sm.address}</p>
            <p>हमें आपको यह सूचित करते हुए अत्यंत हर्ष हो रहा है कि <strong>Tiwari & Son's Herbals</strong> के आयुर्वेदिक जोड़ों के दर्द के तेल के प्रचार एवं विक्रय हेतु आपका चयन <strong>${sm.type}</strong> पर किया गया है।</p>
            <ul>
                <li><strong>नियुक्ति का प्रकार:</strong> ${sm.type} ${sm.salary > 0 ? `(मासिक सैलरी: ₹${sm.salary})` : ''}</li>
                <li><strong>दुकानदार बिक्री पर कमीशन:</strong> ${db.commShop}%</li>
                <li><strong>डायरेक्ट कस्टमर बिक्री पर कमीशन:</strong> ${db.commCust}%</li>
                <li><strong>बैंक विवरण:</strong> ${sm.bank} | खाता सं.: ${sm.acc} | IFSC: ${sm.ifsc} | पैन: ${sm.pan}</li>
            </ul>
            <p><strong>नियम एवं शर्तें:</strong></p>
            <ol>
                <li>कंपनी के निर्धारित मूल्य पर ही उत्पादों की बिक्री करनी होगी।</li>
                <li>प्रत्येक बिक्री (दुकानदार या कस्टमर) की सही जानकारी पोर्टल में दर्ज करना अनिवार्य है।</li>
                <li>कमीशन, बोनस एवं रिवार्ड्स की गणना कंपनी के एडमिन पैनल के आंकड़ों के अनुसार मान्य होगी।</li>
                <li>किसी भी अनैतिक गतिविधि पर नियुक्ति तत्काल रद्द की जा सकती है।</li>
            </ol>`;
        document.getElementById('letter-content').innerHTML = html;
        document.getElementById('letter-modal').style.display = 'block';
    }

    // --- SALES ---
    function toggleBuyerFields() {
        const type = document.getElementById('sale-type').value;
        document.getElementById('buyer-shop').style.display = type === 'shopkeeper' ? 'grid' : 'none';
        document.getElementById('buyer-cust').style.display = type === 'customer' ? 'grid' : 'none';
    }
    function updateSalePrice() {
        const idx = document.getElementById('sale-product').value;
        const qty = Number(document.getElementById('sale-qty').value) || 0;
        if (db.products[idx]) {
            document.getElementById('sale-amount').value = db.products[idx].price * qty;
        }
    }
    function addSale() {
        const smId = document.getElementById('sale-salesman').value;
        if (!smId) return alert("पहले एडमिन पैनल से सेल्समैन रजिस्टर करें।");
        const sm = db.salesmen.find(s => s.id === smId);
        const date = document.getElementById('sale-date').value;
        const pIdx = document.getElementById('sale-product').value;
        const prod = db.products[pIdx];
        const qty = Number(document.getElementById('sale-qty').value);
        const amount = prod.price * qty;
        const type = document.getElementById('sale-type').value;
        const commRate = type === 'shopkeeper' ? db.commShop : db.commCust;
        const commission = Math.round((amount * commRate) / 100);

        let buyerInfo = type === 'shopkeeper' ? {
            shopName: document.getElementById('shop-name').value,
            name: document.getElementById('shop-owner').value,
            mobile: document.getElementById('shop-mobile').value,
            address: document.getElementById('shop-address').value
        } : {
            shopName: "-",
            name: document.getElementById('cust-name').value,
            mobile: document.getElementById('cust-mobile').value,
            address: document.getElementById('cust-address').value,
            boughtFor: document.getElementById('cust-for').value
        };

        const record = { date, smId, smName: sm.name, type, buyerInfo, size: prod.size, qty, amount, commission };
        db.sales.push(record);
        saveDB();

        if (db.gsheetUrl) {
            fetch(db.gsheetUrl, {
                method: 'POST', mode: 'no-cors',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(record)
            }).catch(e => console.log("Sheet Sync Error:", e));
        }
        alert("सेल सफलतापूर्वक दर्ज की गई और Google Sheet में भेजी गई!");
    }

    // --- PAYOUTS ---
    function addPayoutEntry() {
        const smId = document.getElementById('pay-salesman').value;
        const type = document.getElementById('pay-type').value;
        const amount = Number(document.getElementById('pay-amount').value);
        const note = document.getElementById('pay-note').value;
        if (!smId || !amount) return alert("सेल्समैन और राशि भरें।");
        db.payouts.push({ smId, type, amount, note, date: new Date().toISOString().split('T')[0] });
        document.getElementById('pay-amount').value = "";
        document.getElementById('pay-note').value = "";
        saveDB();
    }

    // --- RENDER UI ---
    function refreshUI() {
        document.getElementById('comm-shop').value = db.commShop;
        document.getElementById('comm-cust').value = db.commCust;
        document.getElementById('gsheet-url').value = db.gsheetUrl;

        document.getElementById('sale-product').innerHTML = db.products.map((p, i) => `<option value="${i}">${p.size} - ₹${p.price}</option>`).join('');
        document.getElementById('product-list-body').innerHTML = db.products.map((p, i) => `
            <tr><td>${p.size}</td><td>₹${p.price}</td><td><button class="btn-danger btn-sm" onclick="deleteProduct(${i})">डिलीट करें</button></td></tr>`).join('');
        updateSalePrice();

        const smOpts = db.salesmen.map(s => `<option value="${s.id}">${s.name} (${s.id})</option>`).join('');
        const smOptsAll = `<option value="ALL">सभी सेल्समैन (All)</option>` + smOpts;
        document.getElementById('sale-salesman').innerHTML = smOpts;
        document.getElementById('pay-salesman').innerHTML = smOpts;
        document.getElementById('tx-sm-filter').innerHTML = smOpts;
        document.getElementById('adm-sale-sm-filter').innerHTML = smOptsAll;

        document.querySelector('#salesmen-table tbody').innerHTML = db.salesmen.map((s, idx) => `
            <tr>
                <td>${s.id}</td><td>${s.name}</td><td>${s.mobile}</td><td>${s.type}</td>
                <td>PAN: ${s.pan}<br>${s.bank} (${s.ifsc})</td>
                <td><button class="btn-sm" onclick='openLetter(db.salesmen[${idx}])'>लेटर देखें</button></td>
            </tr>`).join('');

        let totalSalesAll = 0, totalPayoutAll = 0, totalDueAll = 0;
        const smStats = db.salesmen.map(s => {
            const mySales = db.sales.filter(x => x.smId === s.id);
            const salesAmt = mySales.reduce((a, b) => a + b.amount, 0);
            const commAmt = mySales.reduce((a, b) => a + b.commission, 0);
            const bonusAmt = db.payouts.filter(p => p.smId === s.id && (p.type === 'bonus' || p.type === 'reward')).reduce((a, b) => a + b.amount, 0);
            const paidAmt = db.payouts.filter(p => p.smId === s.id && p.type === 'paid').reduce((a, b) => a + b.amount, 0);
            const totalEarn = commAmt + bonusAmt;
            const due = totalEarn - paidAmt;
            totalSalesAll += salesAmt; totalPayoutAll += totalEarn; totalDueAll += due;
            return { ...s, salesAmt, commAmt, bonusAmt, totalEarn, paidAmt, due };
        });

        document.getElementById('stat-total-sales').innerText = "₹" + totalSalesAll;
        document.getElementById('stat-total-payout').innerText = "₹" + totalPayoutAll;
        document.getElementById('stat-total-due').innerText = "₹" + totalDueAll;

        document.querySelector('#payout-table tbody').innerHTML = smStats.map(s => `
            <tr>
                <td>${s.id}</td><td>${s.name}</td><td>₹${s.salesAmt}</td><td>₹${s.commAmt}</td>
                <td>₹${s.bonusAmt}</td><td><strong>₹${s.totalEarn}</strong></td><td>₹${s.paidAmt}</td>
                <td style="color:${s.due > 0 ? 'red' : 'green'}; font-weight:bold;">₹${s.due}</td>
            </tr>`).join('');

        const top3 = [...smStats].sort((a, b) => b.salesAmt - a.salesAmt).slice(0, 3);
        const badges = ["🥇 1st विनर", "🥈 2nd विनर", "🥉 3rd विनर"];
        const winnersHTML = top3.length ? top3.map((w, i) => `
            <div class="winner-card">
                <span class="winner-badge">${badges[i]}</span>
                <img src="${w.photo}" class="winner-img" alt="${w.name}">
                <h4 style="margin:5px 0;">${w.name}</h4>
                <p style="margin:0; color:var(--primary); font-weight:bold;">कुल सेल: ₹${w.salesAmt}</p>
            </div>`).join('') : "<p>अभी कोई सेल्समैन डेटा उपलब्ध नहीं है।</p>";
        document.getElementById('sm-top-winners').innerHTML = winnersHTML;
        document.getElementById('adm-top-winners').innerHTML = winnersHTML;

        renderAdminSales();
        renderSMTransactions();
    }

    function renderAdminSales() {
        const smId = document.getElementById('adm-sale-sm-filter').value;
        const from = document.getElementById('adm-filter-from').value;
        const to = document.getElementById('adm-filter-to').value;
        const filtered = db.sales.filter(s =>
            (!smId || smId === 'ALL' || s.smId === smId) &&
            (!from || s.date >= from) &&
            (!to || s.date <= to)
        );
        document.querySelector('#adm-sales-table tbody').innerHTML = filtered.map(s => `
            <tr>
                <td>${s.date}</td>
                <td>${s.smName} (${s.smId})</td>
                <td>${s.type === 'shopkeeper' ? 'दुकानदार' : 'कस्टमर'}</td>
                <td>${s.buyerInfo.name || '-'}</td>
                <td>${s.buyerInfo.shopName || '-'}</td>
                <td>${s.buyerInfo.mobile || '-'}</td>
                <td>${s.buyerInfo.address || '-'}</td>
                <td>${s.size}</td>
                <td>${s.qty}</td>
                <td>₹${s.amount}</td>
                <td>₹${s.commission}</td>
            </tr>`).join('');
    }

    function renderSMTransactions() {
        const smId = document.getElementById('tx-sm-filter').value;
        const from = document.getElementById('tx-from').value;
        const to = document.getElementById('tx-to').value;
        if (!smId) {
            document.querySelector('#tx-table tbody').innerHTML = "";
            document.getElementById('tx-summary-cards').innerHTML = "";
            return;
        }
        const sm = db.salesmen.find(s => s.id === smId);
        const mySales = db.sales.filter(s => s.smId === smId && (!from || s.date >= from) && (!to || s.date <= to));
        const myPayouts = db.payouts.filter(p => p.smId === smId && (!from || p.date >= from) && (!to || p.date <= to));

        let rows = [];
        let totComm = 0, totBonus = 0, totPaid = 0;

        mySales.forEach(s => {
            totComm += s.commission;
            rows.push({ date: s.date, id: smId, type: "सेल कमीशन", note: `${s.size} x ${s.qty} (${s.type === 'shopkeeper' ? 'दुकानदार' : 'कस्टमर'})`, amount: s.commission });
        });
        myPayouts.forEach(p => {
            if (p.type === 'paid') totPaid += p.amount;
            else totBonus += p.amount;
            const lbl = p.type === 'paid' ? 'भुगतान (Paid)' : (p.type === 'bonus' ? 'बोनस' : 'रिवार्ड');
            rows.push({ date: p.date, id: smId, type: lbl, note: p.note || '-', amount: p.amount });
        });
        rows.sort((a, b) => a.date.localeCompare(b.date));

        document.getElementById('tx-summary-header').innerText = `एम्पलाई: ${sm ? sm.name : ''} (${smId})`;
        document.getElementById('tx-summary-cards').innerHTML = `
            <div style="background:#e8f5e9;padding:10px;border-radius:6px;text-align:center;"><strong>कुल कमीशन:</strong> ₹${totComm}</div>
            <div style="background:#fff3e0;padding:10px;border-radius:6px;text-align:center;"><strong>बोनस/रिवार्ड:</strong> ₹${totBonus}</div>
            <div style="background:#e3f2fd;padding:10px;border-radius:6px;text-align:center;"><strong>भुगतान / बकाया:</strong> ₹${totPaid} / ₹${(totComm + totBonus) - totPaid}</div>
        `;
        document.querySelector('#tx-table tbody').innerHTML = rows.map(r => `
            <tr><td>${r.date}</td><td>${r.id}</td><td>${r.type}</td><td>${r.note}</td><td>₹${r.amount}</td></tr>`).join('');
    }

    function exportSalesCSV() {
        let csv = "तारीख,एम्पलाई,आईडी,प्रकार,ग्राहक का नाम,दुकान का नाम,मोबाइल,एड्रेस,बोतल,संख्या,कुल राशि,कमीशन\n";
        db.sales.forEach(s => {
            csv += `${s.date},${s.smName},${s.smId},${s.type},${s.buyerInfo.name},${s.buyerInfo.shopName || '-'},${s.buyerInfo.mobile},${s.buyerInfo.address},${s.size},${s.qty},${s.amount},${s.commission}\n`;
        });
        const a = document.createElement('a');
        a.href = 'data:text/csv;charset=utf-8,' + encodeURIComponent(csv);
        a.download = 'Tiwari_Herbals_Sales_Report.csv';
        a.click();
    }

    // Init
    document.getElementById('sale-date').valueAsDate = new Date();
    refreshUI();
</script>
</body>
</html>
