<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Gold ERP | Secure Login</title>
    
    <!-- Supabase SDK & Charts -->
    <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
    <script src="https://cdn.jsdelivr.net/npm/apexcharts"></script>
    
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;800&display=swap" rel="stylesheet">

    <style>
        :root {
            --bg: #050608; --card: #11141a; --accent: #FFD700; --dim: #717171; --border: rgba(255, 255, 255, 0.08);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Outfit', sans-serif; -webkit-tap-highlight-color: transparent; }
        body { background: var(--bg); color: #fff; overflow-x: hidden; padding-bottom: 100px; }

        /* Login Screen Styles */
        #login-container {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: var(--bg); z-index: 5000; display: flex;
            align-items: center; justify-content: center; padding: 20px;
        }
        .login-box {
            width: 100%; max-width: 350px; background: var(--card);
            border: 1px solid var(--border); border-radius: 20px; padding: 30px;
            text-align: center; box-shadow: 0 0 30px rgba(0,0,0,0.5);
        }
        .login-box h2 { color: var(--accent); margin-bottom: 20px; font-weight: 800; }
        .login-input { margin-bottom: 15px; }

        /* App Container (Hidden by default) */
        #app-container { display: none; }

        .glass-box { background: rgba(255,255,255,0.03); border: 1px solid var(--border); border-radius: 20px; padding: 20px; margin-bottom: 15px; }
        .tab-panel { display: none; padding: 20px; animation: slideIn 0.3s ease; }
        .tab-panel.active { display: block; }
        @keyframes slideIn { from { opacity: 0; transform: translateY(15px); } to { opacity: 1; transform: translateY(0); } }

        .header { padding: 45px 20px 20px; border-bottom: 1px solid var(--border); display: flex; justify-content: space-between; align-items: center; background: rgba(0,0,0,0.3); }
        .brand { font-size: 26px; font-weight: 800; background: linear-gradient(135deg, var(--accent), #fff); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }

        /* Card Rows */
        .card-row { display: flex; align-items: flex-start; gap: 12px; padding: 15px 0; border-bottom: 1px solid var(--border); cursor: pointer; }
        .card-row:last-child { border-bottom: none; }
        .card-img { width: 52px; height: 52px; border-radius: 14px; object-fit: cover; background: #222; border: 1px solid var(--border); }
        .info-col h4 { font-size: 16px; font-weight: 700; color: #eee; }
        .tag-row { font-size: 11px; display: flex; align-items: center; gap: 6px; margin-top: 5px; color: var(--dim); }

        /* Navigation */
        .nav-dock { position: fixed; bottom: 0; width: 100%; height: 85px; background: rgba(7,9,12,0.98); display: grid; grid-template-columns: repeat(5, 1fr); border-top: 1px solid var(--border); padding-bottom: 15px; z-index: 2000; backdrop-filter: blur(15px); }
        .nav-btn { background: none; border: none; color: #555; display: flex; flex-direction: column; align-items: center; justify-content: center; font-size: 10px; font-weight: 600; gap: 5px; }
        .nav-btn.active { color: #fff; }
        .nav-btn i { font-size: 22px; }
        .center-circle { position: relative; }
        .btn-plus { position: absolute; top: -18px; left: 50%; transform: translateX(-50%); width: 48px; height: 48px; background: #fff; color: #000; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 24px; box-shadow: 0 0 20px rgba(255,255,255,0.3); border: none; }

        /* Editor Modal */
        .overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.95); display: none; align-items: flex-end; z-index: 3000; padding: 20px; backdrop-filter: blur(5px); }
        .panel { background: #0b0c10; width: 100%; border-radius: 30px; padding: 30px; max-height: 85vh; overflow-y: auto; border: 1px solid var(--border); }
        label { font-size: 10px; font-weight: 800; color: var(--dim); display: block; margin-top: 12px; margin-bottom: 4px; text-transform: uppercase; }
        input, select, textarea { width: 100%; background: #15181e; border: 1px solid var(--border); padding: 13px; border-radius: 14px; color: #fff; outline: none; transition: 0.3s; font-size: 14px; }
        .save-btn { background: var(--accent); color: #000; padding: 18px; border-radius: 18px; border: none; width: 100%; font-weight: 800; font-size: 16px; margin-top: 25px; box-shadow: 0 10px 25px rgba(255,215,0,0.2); cursor: pointer; }
        
        .weight-grid { display: grid; grid-template-columns: 1fr 1fr 1fr 1fr; gap: 8px; }
        .photo-area { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin: 15px 0; }
        .upload-slot { border: 1px dashed #333; height: 110px; border-radius: 18px; display: flex; flex-direction: column; align-items: center; justify-content: center; position: relative; overflow: hidden; background: #0c0d12; }
        .upload-slot img { position: absolute; width: 100%; height: 100%; object-fit: cover; }

        /* --- VIEWER & PRINT STYLES --- */
        #viewer-overlay { align-items: center; justify-content: center; z-index: 3500; }
        #viewer-panel { background: #161920; border: 1px solid var(--border); padding: 0; overflow: hidden; max-height: 90vh; display: flex; flex-direction: column; width: 100%; max-width: 500px; border-radius: 20px; }
        
        .inv-header { background: var(--accent); color: #000; padding: 20px; display: flex; justify-content: space-between; align-items: center; }
        .inv-body { padding: 25px; overflow-y: auto; color: #ddd; background: #161920; }
        .inv-row { display: flex; justify-content: space-between; border-bottom: 1px solid rgba(255,255,255,0.1); padding: 12px 0; font-size: 14px; }
        .inv-row span:first-child { color: #888; font-weight: 600; }
        .inv-row span:last-child { font-weight: 700; text-align: right; color: #fff; }
        
        .inv-imgs { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 20px; }
        .inv-img-box { height: 120px; background: #000; border-radius: 10px; overflow: hidden; position: relative; cursor: zoom-in; border: 1px solid #333; }
        .inv-img-box img { width: 100%; height: 100%; object-fit: cover; }
        
        .inv-footer { padding: 20px; background: #0f1116; border-top: 1px solid var(--border); display: flex; gap: 10px; }

        /* Lightbox */
        #lightbox { position: fixed; inset: 0; background: rgba(0,0,0,0.98); z-index: 5000; display: none; align-items: center; justify-content: center; flex-direction: column; }
        #lightbox img { max-width: 95%; max-height: 80vh; object-fit: contain; border-radius: 10px; box-shadow: 0 0 30px rgba(255,255,255,0.1); }
        .close-zoom { color: #fff; font-size: 40px; margin-bottom: 20px; cursor: pointer; }

        /* Loader */
        #loading-overlay { position: fixed; inset: 0; background: #000; z-index: 9999; display: flex; align-items: center; justify-content: center; transition: 0.5s; display: none; }
        .loader { border: 4px solid #333; border-top: 4px solid var(--accent); border-radius: 50%; width: 40px; height: 40px; animation: spin 1s linear infinite; }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }

        @media print {
            body * { visibility: hidden; }
            #viewer-overlay, #viewer-overlay * { visibility: visible; }
            #viewer-overlay { position: fixed; left: 0; top: 0; width: 100%; height: 100%; background: white; color: black; padding: 0; display: flex !important; align-items: flex-start; }
            #viewer-panel { border: none; width: 100%; max-width: 100%; max-height: none; box-shadow: none; background: white; color: black; border-radius: 0; }
            .inv-header { background: #eee !important; color: #000 !important; border-bottom: 2px solid #000; -webkit-print-color-adjust: exact; }
            .inv-body { color: #000 !important; background: #fff !important; }
            .inv-row { border-bottom: 1px solid #ccc; }
            .inv-row span:first-child { color: #555; }
            .inv-row span:last-child { color: #000; }
            .no-print { display: none !important; }
            .inv-img-box { border: 1px solid #ccc; height: 150px; }
        }
    </style>
</head>
<body>

    <div id="loading-overlay"><div class="loader"></div></div>

    <!-- LOGIN SCREEN (NEW) -->
    <div id="login-container">
        <div class="login-box">
            <i class="fas fa-gem" style="font-size: 40px; color: var(--accent); margin-bottom: 15px;"></i>
            <h2>Gold ERP Login</h2>
            <input type="email" id="login-email" class="login-input" placeholder="Admin Email">
            <input type="password" id="login-pass" class="login-input" placeholder="Password">
            <button class="save-btn" onclick="handleLogin()">SECURE LOGIN</button>
            <p id="login-msg" style="color: red; font-size: 12px; margin-top: 15px;"></p>
        </div>
    </div>

    <!-- MAIN APP CONTAINER (Wrapped) -->
    <div id="app-container">
        <!-- Header -->
        <header class="header">
            <div>
                <h1 class="brand">Arif Gold ERP</h1>
                <p id="top-date-txt" style="font-size: 10px; color: var(--dim);"></p>
            </div>
            <div style="display:flex; gap:10px; align-items:center;">
                <div onclick="handleLogout()" style="width: 30px; height: 30px; background: rgba(255,0,0,0.1); border-radius: 50%; display: flex; align-items: center; justify-content: center; cursor: pointer;">
                    <i class="fas fa-power-off" style="color: red; font-size: 12px;"></i>
                </div>
                <div style="width: 40px; height: 40px; background: rgba(255,215,0,0.05); border-radius: 50%; display: flex; align-items: center; justify-content: center;">
                    <i class="fas fa-gem" style="color: var(--accent);"></i>
                </div>
            </div>
        </header>

        <!-- DASHBOARD -->
        <div id="v-home" class="tab-panel active">
            <div class="glass-box">
                <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:15px;">
                    <p style="font-size:11px; font-weight:800; color:var(--dim)">ORDER TREND (Daily)</p>
                    <button onclick="switchView('v-stats', document.getElementById('nb-stats'))" style="background:none; border:none; color:var(--accent); font-size:11px; font-weight:bold;">DETAILS</button>
                </div>
                <div id="lineChart"></div>
            </div>
            <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 15px;">
                <div class="glass-box" onclick="switchView('v-orders', document.getElementById('nb-orders'))">
                    <p style="font-size: 10px; color: var(--dim);">ACTIVE TABLE</p>
                    <h3 id="stat-active">...</h3>
                </div>
                <div class="glass-box" onclick="switchView('v-ledger', document.getElementById('nb-ledger'))">
                    <p style="font-size: 10px; color: var(--dim);">ARCHIVES</p>
                    <h3 id="stat-history">...</h3>
                </div>
            </div>
        </div>

        <!-- ORDERS -->
        <div id="v-orders" class="tab-panel">
            <h2 style="margin-bottom: 20px; font-weight: 800;">Working Deck</h2>
            <div class="glass-box" id="active-list-ui" style="padding: 0 15px;"></div>
        </div>

        <!-- ANALYTICS -->
        <div id="v-stats" class="tab-panel">
            <h2 style="margin-bottom: 20px; font-weight: 800;">Data Analysis</h2>
            <div class="glass-box">
                <h4 style="text-align: center; font-size: 12px; color:var(--accent); margin-bottom: 25px;">ITEM DISTRIBUTION (All Time)</h4>
                <div id="donutChart"></div>
            </div>
        </div>

        <!-- SEARCH -->
        <div id="v-search" class="tab-panel">
            <h2 style="margin-bottom: 10px;">Smart Ledger Lookup</h2>
            <div style="position: relative; margin-bottom: 20px;">
                <i class="fas fa-search" style="position: absolute; left: 16px; top: 18px; color: #444;"></i>
                <input type="text" id="masterSearch" onkeyup="executeSearch()" placeholder="Search Memo No, Name or Phone..." style="padding-left: 45px;">
            </div>
            <div id="search-result-display"></div>
        </div>

        <!-- LEDGER -->
        <div id="v-ledger" class="tab-panel">
            <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px;">
                <h2 style="font-weight: 800;">Business archives</h2>
                <button onclick="addPastArchive()" style="background:none; border: 1px solid var(--border); color:var(--accent); font-size:10px; padding: 4px 10px; border-radius: 10px;">ADD OLD LOG</button>
            </div>
            <div class="glass-box" id="ledger-list-ui" style="padding: 0 15px;"></div>
        </div>

        <!-- NAV DOCK -->
        <nav class="nav-dock no-print">
            <button id="nb-home" class="nav-btn active" onclick="switchView('v-home', this)"><i class="fas fa-house"></i>Home</button>
            <button id="nb-orders" class="nav-btn" onclick="switchView('v-orders', this)"><i class="fas fa-play"></i>Orders</button>
            <div class="center-circle">
                <button class="btn-plus shadow-xl" onclick="initAddForm()"><i class="fas fa-plus"></i></button>
            </div>
            <button id="nb-search" class="nav-btn" onclick="switchView('v-search', this)"><i class="fas fa-search-dollar"></i>Search</button>
            <button id="nb-ledger" class="nav-btn" onclick="switchView('v-ledger', this)"><i class="fas fa-receipt"></i>Ledger</button>
        </nav>
    </div>

    <!-- MODALS AND TEMPLATES (Same as before) -->
    <!-- 1. EDITOR MODAL -->
    <div class="overlay" id="editor-overlay">
        <div class="panel">
            <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 25px;">
                <h3 id="panel-head">Create Entry Sheet</h3>
                <i class="fas fa-times-circle" style="font-size: 24px; color: #222;" onclick="hideEditorModal()"></i>
            </div>
            
            <label>Order Photos</label>
            <div class="photo-area">
                <div class="upload-slot" onclick="document.getElementById('pickProd').click()">
                    <input type="file" id="pickProd" hidden accept="image/*" onchange="previewImage(this, 'viewProd', 'fileProd')">
                    <img id="viewProd" style="display: none;">
                    <i class="fas fa-gem"></i>
                    <span>Product</span>
                </div>
                <div class="upload-slot" onclick="document.getElementById('pickMemo').click()">
                    <input type="file" id="pickMemo" hidden accept="image/*" onchange="previewImage(this, 'viewMemo', 'fileMemo')">
                    <img id="viewMemo" style="display: none;">
                    <i class="fas fa-file-signature"></i>
                    <span>Memo</span>
                </div>
            </div>

            <input type="hidden" id="entry-id-raw">
            <input type="hidden" id="entry-db-raw">
            <input type="hidden" id="existing-prod-url">
            <input type="hidden" id="existing-memo-url">

            <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px;">
                <div><label>Memo No</label><input type="number" id="m-memo-no" placeholder="1050"></div>
                <div><label>Date</label><input type="date" id="m-memo-date"></div>
            </div>

            <label>Customer Identity</label>
            <input type="text" id="m-cust-name" placeholder="Full Client Name">
            <input type="number" id="m-cust-phone" placeholder="Contact Mobile">
            <input type="text" id="m-cust-addr" placeholder="Location/Area">

            <label>Jewelry Kind</label>
            <input type="text" id="m-item-name" placeholder="Ring, Chain, etc">
            
            <label>Weight Details (ওজন)</label>
            <div class="weight-grid">
                <input type="number" id="m-bhori" placeholder="ভরি" step="any">
                <input type="number" id="m-ana" placeholder="আনা" step="any">
                <input type="number" id="m-rati" placeholder="রতি" step="any">
                <input type="number" id="m-point" placeholder="পয়েন্ট" step="any">
            </div>

            <label>Workshop Details</label>
            <input type="text" id="m-artisan" placeholder="Karigor / Artisan name">
            
            <label>Finance & Notes</label>
            <textarea id="m-ledger-note" rows="5" placeholder="Total Cost, Advance Paid, Bal Due..."></textarea>

            <button class="save-btn" id="mainSubmit" onclick="runDataPublish()">SYNC TO SERVER</button>
            <button class="save-btn" style="background:#2ecc71; color:#000; display:none; margin-top:15px;" id="shipSubmit" onclick="runMoveToLedger()">MOVE TO DELIVERED</button>
            <button class="save-btn" style="background:none; border:1px solid red; color:red; margin-top:15px; display:none;" id="trashSubmit" onclick="runDeleteEntry()">ERASE FOREVER</button>
        </div>
    </div>

    <!-- 2. VIEWER MODAL -->
    <div class="overlay" id="viewer-overlay">
        <div id="viewer-panel">
            <div class="inv-header">
                <h3>MEMO <span id="v-memo-no"></span></h3>
                <div class="no-print">
                    <i class="fas fa-edit" onclick="editCurrentEntry()" style="font-size: 20px; cursor:pointer; margin-right: 15px;" title="Edit This Order"></i>
                    <i class="fas fa-times" onclick="document.getElementById('viewer-overlay').style.display='none'" style="font-size: 20px; cursor:pointer;"></i>
                </div>
            </div>
            
            <div class="inv-body">
                <div class="inv-row"><span>Date</span> <span id="v-date"></span></div>
                <div class="inv-row"><span>Customer</span> <span id="v-name"></span></div>
                <div class="inv-row"><span>Phone</span> <span id="v-phone"></span></div>
                <div class="inv-row"><span>Address</span> <span id="v-addr"></span></div>
                <hr style="border-color:rgba(255,255,255,0.1); margin:10px 0;">
                <div class="inv-row"><span>Item</span> <span id="v-item"></span></div>
                <div class="inv-row"><span>Weight</span> <span id="v-weight" style="color:var(--accent)"></span></div>
                <div class="inv-row"><span>Artisan</span> <span id="v-artisan"></span></div>
                
                <div style="background:rgba(255,255,255,0.05); padding:10px; border-radius:10px; margin-top:15px; font-size:13px; line-height:1.4;">
                    <span style="color:#888; display:block; margin-bottom:5px; font-size:10px; font-weight:800;">FINANCE NOTE:</span>
                    <span id="v-note"></span>
                </div>

                <div class="inv-imgs">
                    <div class="inv-img-box" onclick="zoomImage(document.getElementById('v-img-p').src)">
                        <img id="v-img-p" src="" alt="No Product Img">
                    </div>
                    <div class="inv-img-box" onclick="zoomImage(document.getElementById('v-img-m').src)">
                        <img id="v-img-m" src="" alt="No Memo Img">
                    </div>
                </div>
            </div>

            <div class="inv-footer no-print">
                <button class="save-btn" style="margin-top:0; background:#eee; color:#000;" onclick="window.print()"><i class="fas fa-print"></i> PRINT / PDF</button>
            </div>
        </div>
    </div>

    <!-- 3. LIGHTBOX -->
    <div id="lightbox">
        <div class="close-zoom" onclick="document.getElementById('lightbox').style.display='none'"><i class="fas fa-times-circle"></i></div>
        <img id="zoom-target" src="">
    </div>

    <script>
        // CONFIG - আপনার বর্তমান URL এবং KEY ঠিক আছে, পরিবর্তন করার দরকার নেই
        const SUPABASE_URL = 'https://bajzxjmlnxpouusuwwb.supabase.co';
        const SUPABASE_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImJhanp4am1vbG54cG91dXN1bndiIiwicm9sZSI6ImFub24iLCJpYXQiOjE3Njg5OTg2MzMsImV4cCI6MjA4NDU3NDYzM30.XvdksGoxyS1mWSzMs1z43bkZjkbIBgBO8yGG9AYPIHk';
        const BUCKET_NAME = 'gold_files'; 

        const { createClient } = supabase;
        const db = createClient(SUPABASE_URL, SUPABASE_KEY);

        let CORE = { active: [], archive: [] };
        let currentEntry = null;
        let fileProd = null;
        let fileMemo = null;

        // INIT: Check Auth State
        window.onload = async () => {
            toggleLoader(true);
            const today = new Date().toDateString();
            document.getElementById('top-date-txt').innerText = today;

            // Check if user is already logged in
            const { data: { session } } = await db.auth.getSession();
            
            if (session) {
                showApp();
                fetchAllData();
            } else {
                toggleLoader(false);
                document.getElementById('login-container').style.display = 'flex';
                document.getElementById('app-container').style.display = 'none';
            }

            // Listen for auth changes
            db.auth.onAuthStateChange((event, session) => {
                if (session) {
                    showApp();
                    fetchAllData();
                } else {
                    document.getElementById('app-container').style.display = 'none';
                    document.getElementById('login-container').style.display = 'flex';
                    toggleLoader(false);
                }
            });
        };

        function showApp() {
            document.getElementById('login-container').style.display = 'none';
            document.getElementById('app-container').style.display = 'block';
        }

        // --- AUTH FUNCTIONS ---
        async function handleLogin() {
            const email = document.getElementById('login-email').value;
            const pass = document.getElementById('login-pass').value;
            const msg = document.getElementById('login-msg');

            msg.innerText = "";
            toggleLoader(true);

            const { data, error } = await db.auth.signInWithPassword({
                email: email,
                password: pass
            });

            if (error) {
                msg.innerText = "Login Failed: " + error.message;
                toggleLoader(false);
            } else {
                // Success is handled by onAuthStateChange
            }
        }

        async function handleLogout() {
            if(confirm("Are you sure you want to logout?")) {
                toggleLoader(true);
                await db.auth.signOut();
                // Redirect handled by onAuthStateChange
            }
        }

        // --- DATA FUNCTIONS ---
        async function fetchAllData() {
            toggleLoader(true);
            try {
                let q1 = await db.from('gold_orders').select('*').order('created_at', { ascending: false });
                let q2 = await db.from('gold_ledger').select('*').order('created_at', { ascending: false });

                if(q1.error) throw q1.error;
                if(q2.error) throw q2.error;

                CORE.active = q1.data || [];
                CORE.archive = q2.data || [];

                renderAll();
                toggleLoader(false);

            } catch (err) {
                alert("Database Error: " + err.message);
                toggleLoader(false);
            }
        }

        function renderAll() {
            document.getElementById('stat-active').innerText = CORE.active.length;
            document.getElementById('stat-history').innerText = CORE.archive.length;
            renderChart();
            renderList('active-list-ui', CORE.active, 'gold_orders');
            renderList('ledger-list-ui', CORE.archive, 'gold_ledger');
        }

        function renderList(targetId, dataArray, sourceTable) {
            const container = document.getElementById(targetId);
            container.innerHTML = '';

            if(dataArray.length === 0) {
                container.innerHTML = `<p style="text-align:center; padding:20px; color:var(--dim)">No records found</p>`;
                return;
            }

            dataArray.forEach(item => {
                const thumb = item.img_product || 'https://placehold.co/100x100/111/444?text=No+Img';
                const html = `
                    <div class="card-row" onclick="openViewer('${item.id}', '${sourceTable}')">
                        <img src="${thumb}" class="card-img" loading="lazy">
                        <div class="info-col">
                            <h4>${item.item_name || 'Item'} <span style="font-weight:400; font-size:12px; color:var(--accent);">#${item.memo_no}</span></h4>
                            <div class="tag-row">
                                <span><i class="fas fa-user"></i> ${item.cust_name}</span>
                                <span style="margin-left:8px;"><i class="fas fa-calendar"></i> ${item.created_at ? item.created_at.split('T')[0] : ''}</span>
                            </div>
                        </div>
                    </div>
                `;
                container.innerHTML += html;
            });
        }

        // --- EDITOR LOGIC ---
        function initAddForm() {
            resetForm();
            document.getElementById('entry-db-raw').value = 'gold_orders'; 
            document.getElementById('panel-head').innerText = "New Order";
            document.getElementById('shipSubmit').style.display = 'none';
            document.getElementById('trashSubmit').style.display = 'none';
            document.getElementById('editor-overlay').style.display = 'flex';
        }

        function addPastArchive() {
            resetForm();
            document.getElementById('entry-db-raw').value = 'gold_ledger';
            document.getElementById('panel-head').innerText = "Add Past Record";
            document.getElementById('shipSubmit').style.display = 'none';
            document.getElementById('trashSubmit').style.display = 'none';
            document.getElementById('editor-overlay').style.display = 'flex';
        }

        function editCurrentEntry() {
            if(!currentEntry) return;
            const d = currentEntry;
            
            document.getElementById('viewer-overlay').style.display = 'none';
            document.getElementById('editor-overlay').style.display = 'flex';
            document.getElementById('panel-head').innerText = "Edit Entry";

            document.getElementById('entry-id-raw').value = d.id;
            
            const isOrder = CORE.active.find(x => x.id == d.id);
            const sourceDB = isOrder ? 'gold_orders' : 'gold_ledger';
            document.getElementById('entry-db-raw').value = sourceDB;

            if(sourceDB === 'gold_orders') {
                document.getElementById('shipSubmit').style.display = 'block';
            } else {
                document.getElementById('shipSubmit').style.display = 'none';
            }
            document.getElementById('trashSubmit').style.display = 'block';

            document.getElementById('m-memo-no').value = d.memo_no;
            document.getElementById('m-memo-date').value = d.created_at ? d.created_at.split('T')[0] : '';
            document.getElementById('m-cust-name').value = d.cust_name;
            document.getElementById('m-cust-phone').value = d.cust_phone;
            document.getElementById('m-cust-addr').value = d.cust_addr;
            document.getElementById('m-item-name').value = d.item_name;
            document.getElementById('m-bhori').value = d.weight_bhori;
            document.getElementById('m-ana').value = d.weight_ana;
            document.getElementById('m-rati').value = d.weight_rati;
            document.getElementById('m-point').value = d.weight_point;
            document.getElementById('m-artisan').value = d.artisan;
            document.getElementById('m-ledger-note').value = d.note;

            document.getElementById('existing-prod-url').value = d.img_product || '';
            document.getElementById('existing-memo-url').value = d.img_memo || '';
            
            if(d.img_product) {
                document.getElementById('viewProd').src = d.img_product;
                document.getElementById('viewProd').style.display = 'block';
            }
            if(d.img_memo) {
                document.getElementById('viewMemo').src = d.img_memo;
                document.getElementById('viewMemo').style.display = 'block';
            }
        }

        // --- ACTIONS ---
        async function runDataPublish() {
            toggleLoader(true);
            const id = document.getElementById('entry-id-raw').value;
            const table = document.getElementById('entry-db-raw').value;
            
            let urlProd = document.getElementById('existing-prod-url').value;
            let urlMemo = document.getElementById('existing-memo-url').value;

            if(fileProd) urlProd = await uploadFile(fileProd);
            if(fileMemo) urlMemo = await uploadFile(fileMemo);

            const payload = {
                memo_no: document.getElementById('m-memo-no').value,
                created_at: document.getElementById('m-memo-date').value || new Date(),
                cust_name: document.getElementById('m-cust-name').value,
                cust_phone: document.getElementById('m-cust-phone').value,
                cust_addr: document.getElementById('m-cust-addr').value,
                item_name: document.getElementById('m-item-name').value,
                weight_bhori: document.getElementById('m-bhori').value,
                weight_ana: document.getElementById('m-ana').value,
                weight_rati: document.getElementById('m-rati').value,
                weight_point: document.getElementById('m-point').value,
                artisan: document.getElementById('m-artisan').value,
                note: document.getElementById('m-ledger-note').value,
                img_product: urlProd,
                img_memo: urlMemo
            };

            let res;
            if(id) {
                res = await db.from(table).update(payload).eq('id', id);
            } else {
                res = await db.from(table).insert([payload]);
            }

            if(res.error) {
                alert("Save Failed: " + res.error.message);
            } else {
                hideEditorModal();
                fetchAllData();
            }
            toggleLoader(false);
        }

        async function runMoveToLedger() {
            if(!confirm("Complete this order and move to history?")) return;
            toggleLoader(true);
            const id = document.getElementById('entry-id-raw').value;
            
            const item = CORE.active.find(x => x.id == id);
            if(!item) return;

            const { id: _, ...dataToMove } = item; 
            
            const ins = await db.from('gold_ledger').insert([dataToMove]);
            if(ins.error) {
                alert("Move Failed: " + ins.error.message);
                toggleLoader(false);
                return;
            }

            await db.from('gold_orders').delete().eq('id', id);
            
            hideEditorModal();
            fetchAllData();
            switchView('v-ledger', document.getElementById('nb-ledger'));
        }

        async function runDeleteEntry() {
            if(!confirm("Permanently delete this record?")) return;
            toggleLoader(true);
            const id = document.getElementById('entry-id-raw').value;
            const table = document.getElementById('entry-db-raw').value;

            const { error } = await db.from(table).delete().eq('id', id);
            if(error) alert(error.message);
            
            hideEditorModal();
            fetchAllData();
        }

        async function uploadFile(file) {
            const fileName = Date.now() + '_' + Math.random().toString(36).substr(2, 9) + '.' + file.name.split('.').pop();
            const { data, error } = await db.storage.from(BUCKET_NAME).upload(fileName, file);
            if(error) {
                console.error("Upload fail", error);
                return null;
            }
            const { data: pubData } = db.storage.from(BUCKET_NAME).getPublicUrl(fileName);
            return pubData.publicUrl;
        }

        // --- VIEWER ---
        function openViewer(id, table) {
            const list = table === 'gold_orders' ? CORE.active : CORE.archive;
            const item = list.find(x => x.id == id);
            if(!item) return;
            currentEntry = item;

            document.getElementById('v-memo-no').innerText = item.memo_no || '--';
            document.getElementById('v-date').innerText = item.created_at ? item.created_at.split('T')[0] : '--';
            document.getElementById('v-name').innerText = item.cust_name || '--';
            document.getElementById('v-phone').innerText = item.cust_phone || '--';
            document.getElementById('v-addr').innerText = item.cust_addr || '--';
            document.getElementById('v-item').innerText = item.item_name || '--';
            
            const w = `${item.weight_bhori || 0} ভর, ${item.weight_ana || 0} আ, ${item.weight_rati || 0} র, ${item.weight_point || 0} প`;
            document.getElementById('v-weight').innerText = w;
            
            document.getElementById('v-artisan').innerText = item.artisan || '--';
            document.getElementById('v-note').innerText = item.note || 'No notes';

            const imgP = document.getElementById('v-img-p');
            const imgM = document.getElementById('v-img-m');
            
            if(item.img_product) {
                imgP.src = item.img_product;
                imgP.parentElement.style.display = 'block';
            } else {
                imgP.src = '';
                imgP.parentElement.style.display = 'none';
            }

            if(item.img_memo) {
                imgM.src = item.img_memo;
                imgM.parentElement.style.display = 'block';
            } else {
                imgM.src = '';
                imgM.parentElement.style.display = 'none';
            }

            document.getElementById('viewer-overlay').style.display = 'flex';
        }

        function previewImage(input, viewId, fileVarName) {
            if (input.files && input.files[0]) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    const img = document.getElementById(viewId);
                    img.src = e.target.result;
                    img.style.display = 'block';
                }
                reader.readAsDataURL(input.files[0]);
                if(fileVarName === 'fileProd') fileProd = input.files[0];
                if(fileVarName === 'fileMemo') fileMemo = input.files[0];
            }
        }

        function resetForm() {
            document.querySelectorAll('input, textarea').forEach(i => i.value = '');
            document.getElementById('viewProd').style.display = 'none';
            document.getElementById('viewMemo').style.display = 'none';
            fileProd = null;
            fileMemo = null;
        }

        function hideEditorModal() {
            document.getElementById('editor-overlay').style.display = 'none';
            resetForm();
        }

        function switchView(viewId, btn) {
            document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
            document.getElementById(viewId).classList.add('active');
            
            if(btn) {
                document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
            }
        }

        function zoomImage(src) {
            if(!src) return;
            document.getElementById('zoom-target').src = src;
            document.getElementById('lightbox').style.display = 'flex';
        }

        function toggleLoader(show) {
            document.getElementById('loading-overlay').style.display = show ? 'flex' : 'none';
        }

        function executeSearch() {
            const query = document.getElementById('masterSearch').value.toLowerCase();
            const resultBox = document.getElementById('search-result-display');
            resultBox.innerHTML = '';
            
            if(query.length < 2) return;

            const allData = [...CORE.active, ...CORE.archive];
            const hits = allData.filter(item => {
                const str = (item.memo_no + item.cust_name + item.cust_phone).toLowerCase();
                return str.includes(query);
            });

            hits.forEach(item => {
                const isArchived = CORE.archive.find(x => x.id == item.id);
                const table = isArchived ? 'gold_ledger' : 'gold_orders';
                const color = isArchived ? '#717171' : '#FFD700';
                
                const html = `
                    <div class="glass-box" onclick="openViewer('${item.id}', '${table}')" style="padding:10px; display:flex; gap:10px; align-items:center;">
                        <i class="fas fa-circle" style="font-size:8px; color:${color}"></i>
                        <div>
                            <h4 style="font-size:14px;">${item.cust_name}</h4>
                            <p style="font-size:11px; color:#888;">Memo: ${item.memo_no} | Phone: ${item.cust_phone}</p>
                        </div>
                    </div>
                `;
                resultBox.innerHTML += html;
            });
        }

        function renderChart() {
            const dates = CORE.active.slice(0, 7).map(x => x.created_at.split('T')[0]).reverse();
            // Mock data for demo visual
            const counts = [2,4,3,6,4,8,5]; 

            if(window.chartLine) window.chartLine.destroy();
            
            const options = {
                chart: { type: 'area', height: 100, toolbar: { show: false }, background: 'transparent' },
                series: [{ name: 'Orders', data: counts }],
                stroke: { curve: 'smooth', width: 2, colors: ['#FFD700'] },
                fill: { type: 'gradient', gradient: { shadeIntensity: 1, opacityFrom: 0.4, opacityTo: 0.0, stops: [0, 90, 100], colorStops: [{color: '#FFD700', offset:0, opacity:0.3}, {color: '#FFD700', offset:100, opacity:0}] } },
                dataLabels: { enabled: false },
                grid: { show: false },
                xaxis: { labels: { show: false }, axisBorder: { show: false }, axisTicks: { show: false } },
                yaxis: { show: false },
                theme: { mode: 'dark' }
            };
            window.chartLine = new ApexCharts(document.querySelector("#lineChart"), options);
            window.chartLine.render();

            const items = {};
            [...CORE.active, ...CORE.archive].forEach(i => {
                const k = i.item_name || 'Other';
                items[k] = (items[k] || 0) + 1;
            });
            
            if(window.chartDonut) window.chartDonut.destroy();
            const dOpt = {
                series: Object.values(items),
                labels: Object.keys(items),
                chart: { type: 'donut', height: 220, background: 'transparent' },
                colors: ['#FFD700', '#F39C12', '#E67E22', '#D35400', '#444'],
                legend: { position: 'bottom', fontSize: '11px', labels: { colors: '#aaa' } },
                stroke: { show: false },
                dataLabels: { enabled: false }
            };
            window.chartDonut = new ApexCharts(document.querySelector("#donutChart"), dOpt);
            window.chartDonut.render();
        }
    </script>
</body>
</html>
