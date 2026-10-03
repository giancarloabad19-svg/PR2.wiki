Welcome to the PR2 wiki!
<!DOCTYPE html>
 <html lang="en">
 <head>
     <meta charset="UTF-8">
     <meta name="viewport" content="width=device-width, initial-scale=1.0">
     <title>Smart Sari-Sari Store Inventory System</title>
     <style>
         * {
             margin: 0;
             padding: 0;
             box-sizing: border-box;
             font-family: 'Segoe UI', sans-serif;
         }
         body {
             background: #fff8e1;
             color: #333;
             padding-bottom: 30px;
         }
         .container {
             max-width: 480px;
             margin: 0 auto;
             background: #fff;
             min-height: 100vh;
             box-shadow: 0 0 10px rgba(0,0,0,0.1);
         }
         /* HEADER */
         .header {
             background: linear-gradient(135deg, #ff6f00, #e65100);
             color: white;
             padding: 20px;
             text-align: center;
         }
         .header h1 { font-size: 20px; font-weight: bold; }
         .header p { font-size: 13px; opacity: 0.9; margin-top: 4px; }
         /* STATS ROW */
         .stats-row {
             display: flex;
             flex-wrap: wrap;
             gap: 8px;
             padding: 15px;
         }
         .stat-card {
             flex: 1 1 30%;
             padding: 12px 8px;
             border-radius: 10px;
             text-align: center;
         }
         .stat-card.total { background: #e3f2fd; color: #0d47a1; }
         .stat-card.sales { background: #e8f5e9; color: #2e7d32; }
         .stat-card.profit { background: #f3e5f5; color: #7b1fa2; }
         .stat-card.expire { background: #ffebee; color: #b71c1c; }
         .stat-value { font-size: 18px; font-weight: bold; }
         .stat-label { font-size: 11px; margin-top: 2px; }
         /* ALERT BANNERS */
         .alert-box {
             margin: 12px;
             padding: 14px 16px;
             background: #ffebee;
             border-left: 4px solid #d32f2f;
             border-radius: 6px;
             display: none;
         }
         .alert-box.show { display: block; animation: pulse 1.5s infinite; }
         .warning-box {
             margin: 12px;
             padding: 12px 15px;
             background: #fff3e0;
             border-left: 4px solid #ff9800;
             border-radius: 6px;
             display: none;
         }
         .warning-box.show { display: block; }
         @keyframes pulse {
             0% { box-shadow: 0 0 0 rgba(211,47,47,0); }
             50% { box-shadow: 0 0 8px rgba(211,47,47,0.4); }
             100% { box-shadow: 0 0 0 rgba(211,47,47,0); }
         }
         /* FORM SECTIONS */
         .form-section {
             padding: 18px;
             background: #fafafa;
             margin: 12px;
             border-radius: 12px;
         }
         .form-title {
             font-size: 15px;
             font-weight: bold;
             margin-bottom: 14px;
             color: #e65100;
         }
         input, select, button {
             width: 100%;
             padding: 13px;
             margin: 7px 0;
             border: 1px solid #ddd;
             border-radius: 8px;
             font-size: 14px;
         }
         button {
             background: #ff6f00;
             color: white;
             border: none;
             font-weight: bold;
             cursor: pointer;
             margin-top: 10px;
         }
         button:hover { background: #e65100; }
         button.green { background: #43a047; }
         button.green:hover { background: #388e3c; }
         button.red { background: #e53935; }
         button.red:hover { background: #d32f2f; }
         /* CALCULATOR DISPLAY */
         .calc-display {
             background: #e8f5e9;
             padding: 15px;
             border-radius: 10px;
             margin-top: 10px;
         }
         .calc-row {
             display: flex;
             justify-content: space-between;
             padding: 6px 0;
             font-size: 14px;
         }
         .calc-row.total {
             border-top: 2px solid #c8e6c9;
             margin-top: 5px;
             padding-top: 10px;
             font-weight: bold;
             font-size: 16px;
             color: #2e7d32;
         }
         .calc-row.change {
             background: #fff9c4;
             margin: 8px -5px -5px;
             padding: 10px 5px;
             border-radius: 8px;
             font-weight: bold;
             font-size: 16px;
             color: #e65100;
         }
         .calc-row.profit {
             color: #7b1fa2;
             font-weight: bold;
         }
         /* TABLE */
         .table-container {
             margin: 12px;
             overflow-x: auto;
         }
         table {
             width: 100%;
             border-collapse: collapse;
             font-size: 13px;
         }
         th {
             background: #ff6f00;
             color: white;
             padding: 10px 6px;
             text-align: left;
         }
         td {
             padding: 10px 6px;
             border-bottom: 1px solid #eee;
         }
         tr.expired { background: #ffebee; color: #b71c1c; font-weight: 500; }
         tr.expiring { background: #fff3e0; color: #e65100; }
         tr.low-stock { background: #f1f8e9; }
         /* TABS */
         .tabs {
             display: flex;
             background: #f5f5f5;
             margin: 12px;
             border-radius: 10px;
             overflow: hidden;
         }
         .tab {
             flex: 1;
             padding: 11px;
             text-align: center;
             font-size: 13px;
             cursor: pointer;
             border-bottom: 3px solid transparent;
         }
         .tab.active {
             background: white;
             border-bottom: 3px solid #ff6f00;
             font-weight: bold;
             color: #e65100;
         }
         .tab-content { display: none; }
         .tab-content.active { display: block; }
         .delete-btn {
             background: #e53935;
             padding: 5px 8px;
             font-size: 11px;
             border-radius: 4px;
         }
         .expiry-badge {
             display: inline-block;
             padding: 2px 8px;
             border-radius: 10px;
             font-size: 11px;
             font-weight: bold;
         }
         .exp-bad { background: #ef5350; color: white; }
         .exp-soon { background: #ffb74d; color: #333; }
         .exp-ok { background: #a5d6a7; color: #1b5e20; }
         .reset-box {
             text-align: center;
             padding: 15px;
         }
     </style>
 </head>
 <body>
     <div class="container">
         <!-- HEADER -->
         <div class="header">
             <h1> Smart Sari-Sari Store Inventory</h1>
             <p>Auto Calculator · Profit · Daily Sales</p>
         </div>
         <!-- EXPIRED ALERT -->
         <div class="alert-box" id="expiredAlert">
             <strong> EXPIRED ITEM!</strong>
             <p class="alert-text" id="expiredList"></p>
         </div>
         <!--  LOW / EXPIRING WARNING -->
         <div class="warning-box" id="soonAlert">
             <strong> LOW STOCK / EXPIRING SOON:</strong>
             <p class="alert-text" id="soonList"></p>
         </div>
         <!-- MAIN STATS -->
         <div class="stats-row">
             <div class="stat-card total">
                 <div class="stat-value" id="totalItems">0</div>
                 <div class="stat-label">Items</div>
             </div>
             <div class="stat-card sales">
                 <div class="stat-value" id="dailySales">₱0</div>
                 <div class="stat-label">Today's Sales</div>
             </div>
             <div class="stat-card profit">
                 <div class="stat-value" id="dailyProfit">₱0</div>
                 <div class="stat-label">Total Profit</div>
             </div>
             <div class="stat-card expire">
                 <div class="stat-value" id="expireCount">0</div>
                 <div class="stat-label">Check & Fix</div>
             </div>
         </div>
         <!-- TABS -->
         <div class="tabs">
             <div class="tab active" data-tab="sell"> Sell & Calc</div>
             <div class="tab" data-tab="add"> Add Item</div>
             <div class="tab" data-tab="list">Inventory</div>
             <div class="tab" data-tab="report">Report</div>
         </div>
         <!-- ============================================== -->
         <!-- TAB 1: SELLING + AUTO CALCULATOR — MAIN FEATURE -->
         <!-- ============================================== -->
         <div class="tab-content active" id="sell">
             <div class="form-section">
                 <div class="form-title">🛒 Record Sale — Auto Calculate</div>
                 
                 <select id="sellItem" onchange="updateCalc()">
                     <option value="">Select Item</option>
                 </select>
                 <input type="number" id="sellQty" placeholder="Quantity Sold" min="1" value="1" oninput="updateCalc()">
                 <input type="number" id="costPrice" placeholder="Your Cost Price (per item)" step="0.50" min="0" oninput="updateCalc()">
                 <input type="number" id="cashGiven" placeholder="Money from Customer" step="1" min="0" oninput="updateCalc()">
                 <!-- AUTO CALCULATION DISPLAY -->
                 <div class="calc-display" id="calcDisplay" style="display:none;">
                     <div class="calc-row">
                         <span>Item:</span>
                         <span id="calcItemName">-</span>
                     </div>
                     <div class="calc-row">
                         <span>Selling Price:</span>
                         <span id="calcSellPrice">-</span>
                     </div>
                     <div class="calc-row">
                         <span>Quantity:</span>
                         <span id="calcQty">-</span>
                     </div>
                     <div class="calc-row">
                         <span>Subtotal:</span>
                         <span id="calcSubtotal">-</span>
                     </div>
                     <div class="calc-row profit">
                         <span>Profit Earned:</span>
                         <span id="calcProfit">-</span>
                     </div>
                     <div class="calc-row change">
                         <span> CHANGE to Give:</span>
                         <span id="calcChange">-</span>
                     </div>
                 </div>
                 <button class="green" onclick="confirmSale()"> CONFIRM SALE</button>
             </div>
         </div>
         <!-- TAB 2: ADD NEW ITEM -->
         <div class="tab-content" id="add">
             <div class="form-section">
                 <div class="form-title"> Add New Item to Inventory</div>
                 <input type="text" id="itemName" placeholder="Item Name" required>
                 <input type="number" id="itemCost" placeholder="Your Cost / Capital Price" required step="0.50" min="0">
                 <input type="number" id="itemPrice" placeholder="Selling Price" required step="0.50" min="0">
                 <input type="number" id="itemQty" placeholder="Quantity / Stock" required min="1">
                 <input type="date" id="itemExpiry" placeholder="Expiration Date">
                 <button onclick="addItem()">Add to Inventory</button>
             </div>
         </div>
         <!-- TAB 3: INVENTORY LIST -->
         <div class="tab-content" id="list">
             <div class="table-container">
                 <table id="inventoryTable">
                     <thead>
                         <tr>
                             <th>Item Name</th>
                             <th>Cost</th>
                             <th>Sell</th>
                             <th>Stock</th>
                             <th>Expiry</th>
                             <th>Status</th>
                             <th>Action</th>
                         </tr>
                     </thead>
                     <tbody id="invBody"></tbody>
                 </table>
             </div>
         </div>
         <!-- TAB 4: DAILY REPORT & RECONCILIATION -->
         <div class="tab-content" id="report">
             <div class="form-section">
                 <div class="form-title"> Daily Sales & Profit Report</div>
                 
                 <div class="calc-row" style="font-size:15px; padding:10px 0;">
                     <span>Total Sales Today:</span>
                     <span style="font-weight:bold; color:#2e7d32;" id="rptSales">₱0.00</span>
                 </div>
                 <div class="calc-row" style="font-size:15px; padding:10px 0;">
                     <span> Total Profit Earned:</span>
                     <span style="font-weight:bold; color:#7b1fa2;" id="rptProfit">₱0.00</span>
                 </div>
                 <div class="calc-row" style="font-size:14px; padding:8px 0; color:#666;">
                     <span>Total Items Sold:</span>
                     <span id="rptQty">0</span>
                 </div>
                 <hr style="margin:12px 0; border:none; border-top:1px dashed #ddd;">
                 
                 <div class="form-title" style="margin-top:10px;">Reconcile Your Cash</div>
                 <p style="font-size:12px; color:#666; margin-bottom:10px;">Check if your actual money matches the system total</p>
                 <input type="number" id="actualCash" placeholder="Actual Money You Have Now" step="1" min="0" oninput="checkBalance()">
                 <div class="calc-display" id="balanceResult" style="display:none;">
                     <div class="calc-row">
                         <span>System Expected:</span>
                         <span id="expCash">-</span>
                     </div>
                     <div class="calc-row">
                         <span>Your Actual Cash:</span>
                         <span id="actCash">-</span>
                     </div>
                     <div class="calc-row total" id="balanceStatus">
                         <span>Status:</span>
                         <span id="balanceText">-</span>
                     </div>
                 </div>
             </div>
             
             <div class="reset-box">
                 <button class="red" style="width:auto; padding:10px 20px; font-size:13px;" onclick="if(confirm(' Reset ALL daily sales & profit? Inventory will NOT be deleted.')){resetDailySales()}"> Start New Day</button>
             </div>
         </div>
     </div>
     <script>
         // ==============================================
         // DEFAULT INVENTORY — with Cost & Sell Price
         // ==============================================
         const defaultItems = [
             { id: 1, name: 'Kape (3-in-1)', cost: 7.00, price: 10.00, qty: 48, expiry: '2026-11-30', sold: 0 },
             { id: 2, name: 'Tinapay (Pandesal)', cost: 3.50, price: 5.00, qty: 6, expiry: '2026-09-23', sold: 0 },
             { id: 3, name: 'Itlog', cost: 8.00, price: 10.00, qty: 15, expiry: '2026-10-15', sold: 0 },
             { id: 4, name: 'Sardinas', cost: 14.00, price: 18.00, qty: 24, expiry: '2027-03-20', sold: 0 },
             { id: 5, name: 'Bigas (kilo)', cost: 50.00, price: 55.00, qty: 8, expiry: null, sold: 0 },
             { id: 6, name: 'Biskwit', cost: 9.00, price: 12.00, qty: 3, expiry: '2026-09-25', sold: 0 },
             { id: 7, name: 'Softdrinks', cost: 12.00, price: 15.00, qty: 30, expiry: '2026-12-10', sold: 0 },
             { id: 8, name: 'Tubig (Bote)', cost: 7.00, price: 10.00, qty: 50, expiry: '2027-01-05', sold: 0 },
             { id: 9, name: 'Suka', cost: 12.00, price: 15.00, qty: 2, expiry: '2026-09-18', sold: 0 },
             { id: 10, name: 'Toyomansi', cost: 16.00, price: 20.00, qty: 4, expiry: '2026-10-01', sold: 0 }
         ];
         // DAILY SALES TRACKING
         let inventory = JSON.parse(localStorage.getItem('invData')) || defaultItems;
         let dailySales = JSON.parse(localStorage.getItem('dailySales')) || {
             totalAmount: 0,    // total money earned from sales
             totalProfit: 0,    // total profit (sell - cost)
             totalQty: 0        // total items sold
         };
         function saveData() {
             localStorage.setItem('invData', JSON.stringify(inventory));
             localStorage.setItem('dailySales', JSON.stringify(dailySales));
         }
         // ==============================================
         // AUTO CALCULATOR — updates as you type
         // ==============================================
         function updateCalc() {
             const itemId = parseInt(document.getElementById('sellItem').value);
             const qty = parseInt(document.getElementById('sellQty').value) || 1;
             const costInput = parseFloat(document.getElementById('costPrice').value) || 0;
             const cashGiven = parseFloat(document.getElementById('cashGiven').value) || 0;
             const display = document.getElementById('calcDisplay');
             if (!itemId) {
                 display.style.display = 'none';
                 return;
             }
             const item = inventory.find(i => i.id === itemId);
             if (!item) return;
             const sellPrice = item.price;
             const costPerItem = costInput || item.cost; // use entered cost OR saved cost
             const subtotal = sellPrice * qty;
             const profitPerItem = sellPrice - costPerItem;
             const totalProfit = profitPerItem * qty;
             const change = cashGiven - subtotal;
             // Show calculation
             display.style.display = 'block';
             document.getElementById('calcItemName').textContent = item.name;
             document.getElementById('calcSellPrice').textContent = `₱${sellPrice.toFixed(2)} each`;
             document.getElementById('calcQty').textContent = `${qty} pc(s)`;
             document.getElementById('calcSubtotal').textContent = `₱${subtotal.toFixed(2)}`;
             document.getElementById('calcProfit').textContent = `₱${totalProfit.toFixed(2)}`;
             document.getElementById('calcChange').textContent = cashGiven >= subtotal ? `₱${change.toFixed(2)}` : ` Need ₱${(subtotal - cashGiven).toFixed(2)} more`;
         }
         // ==============================================
         // CONFIRM SALE — deduct stock + add to totals
         // ==============================================
         function confirmSale() {
             const itemId = parseInt(document.getElementById('sellItem').value);
             const qty = parseInt(document.getElementById('sellQty').value) || 1;
             const costInput = parseFloat(document.getElementById('costPrice').value) || 0;
             const cashGiven = parseFloat(document.getElementById('cashGiven').value) || 0;
             if (!itemId) { alert('Select an item first!'); return; }
             const item = inventory.find(i => i.id === itemId);
             if (!item) return;
             if (item.qty < qty) {
                 alert(`Not enough stock! Only ${item.qty} left.`);
                 return;
             }
             const subtotal = item.price * qty;
             const costPer = costInput || item.cost;
             const profit = (item.price - costPer) * qty;
             if (cashGiven < subtotal) {
                 alert(`Customer needs to pay at least ₱${subtotal.toFixed(2)}!\nShortage: ₱${(subtotal - cashGiven).toFixed(2)}`);
                 return;
             }
             // Deduct stock
             item.qty -= qty;
             item.sold += qty;
             // Add to daily totals
             dailySales.totalAmount += subtotal;
             dailySales.totalProfit += profit;
             dailySales.totalQty += qty;
             saveD