# SS-DYNAMIC-FIX-PHONE-AND-LAPTOP-INSPECTION-REPORT
SS DYNAMIC FIX PHONE AND LAPTOP INSPECTION REPORT
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SS DYNAMIC FIX - Diagnostic & Inspection System</title>

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        brand: {
                            red: '#FF0033',
                            darkRed: '#99001C',
                            black: '#0A0A0C',
                            card: '#121216',
                            border: '#2A2A35'
                        }
                    }
                }
            }
        }
    </script>

    <!-- FontAwesome & html2pdf -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>

    <style>
        body {
            background-color: #0A0A0C;
            color: #E2E8F0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-image: 
                radial-gradient(circle at 10% 20%, rgba(255, 0, 51, 0.05) 0%, transparent 20%),
                radial-gradient(circle at 90% 80%, rgba(255, 0, 51, 0.05) 0%, transparent 20%);
        }
        
        /* Custom Checkbox Styling */
        .check-card {
            transition: all 0.2s ease;
        }
        .check-card:hover {
            border-color: #FF0033;
            background-color: rgba(255, 0, 51, 0.05);
        }
        input[type="checkbox"]:checked + label {
            color: #FF0033;
            font-weight: 600;
        }
        
        /* Printable invoice styling overrides */
        @media print {
            .no-print { display: none !important; }
            .print-only { display: block !important; }
            body { background: white; color: black; }
        }
    </style>
</head>
<body class="min-h-screen pb-12">

    <!-- HEADER / HERO -->
    <header class="border-b border-brand-border bg-brand-card/90 backdrop-blur sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 py-4 flex flex-wrap justify-between items-center gap-4">
            <div class="flex items-center gap-3">
                <div class="w-12 h-12 bg-brand-red rounded-lg flex items-center justify-center text-white text-2xl font-black shadow-lg shadow-brand-red/30">
                    SS
                </div>
                <div>
                    <h1 class="text-xl font-black tracking-wider text-white">SS DYNAMIC FIX</h1>
                    <p class="text-xs text-brand-red font-semibold tracking-widest uppercase">Phone & Laptop Service Repair Specialist</p>
                </div>
            </div>
            
            <div class="text-right text-xs text-gray-400 border-l border-brand-border pl-4 hidden md:block">
                <p><i class="fa-solid fa-location-dot text-brand-red mr-1"></i> No 2, Bangunan Terminal Bas, Kompleks AG Sentral</p>
                <p>78000 Alor Gajah, Melaka | <i class="fa-solid fa-phone text-brand-red mr-1"></i> +6011-51453147</p>
            </div>

            <div class="flex gap-2">
                <button onclick="generatePDF()" class="bg-gradient-to-r from-red-600 to-brand-red hover:brightness-110 text-white font-bold py-2 px-4 rounded-lg text-sm flex items-center gap-2 shadow-md transition">
                    <i class="fa-solid fa-file-pdf"></i> Export PDF
                </button>
                <button onclick="sendWhatsApp()" class="bg-green-600 hover:bg-green-500 text-white font-bold py-2 px-4 rounded-lg text-sm flex items-center gap-2 shadow-md transition">
                    <i class="fa-brands fa-whatsapp text-lg"></i> Send WhatsApp
                </button>
            </div>
        </div>
    </header>

    <main class="max-w-7xl mx-auto px-4 mt-6 grid grid-cols-1 lg:grid-cols-12 gap-6" id="diagnosticForm">
        
        <!-- MAIN FORM AREA (8 COLS) -->
        <div class="lg:col-span-8 space-y-6">

            <!-- SECTION C: CUSTOMER & DEVICE DETAILS -->
            <section class="bg-brand-card border border-brand-border rounded-xl p-6 relative overflow-hidden">
                <div class="absolute top-0 left-0 w-1 h-full bg-brand-red"></div>
                <h2 class="text-lg font-bold text-white mb-4 flex items-center gap-2">
                    <i class="fa-solid fa-clipboard-user text-brand-red"></i> Customer & Device Details
                </h2>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs text-gray-400 mb-1">Customer Name</label>
                        <input type="text" id="custName" class="w-full bg-brand-black border border-brand-border rounded-lg px-3 py-2 text-sm text-white focus:border-brand-red focus:outline-none" placeholder="e.g. Ahmad Razak">
                    </div>
                    <div>
                        <label class="block text-xs text-gray-400 mb-1">Phone Number (WhatsApp)</label>
                        <input type="text" id="custPhone" class="w-full bg-brand-black border border-brand-border rounded-lg px-3 py-2 text-sm text-white focus:border-brand-red focus:outline-none" placeholder="60123456789">
                    </div>
                    <div>
                        <label class="block text-xs text-gray-400 mb-1">Device Type</label>
                        <select id="deviceType" onchange="toggleDeviceTab(this.value)" class="w-full bg-brand-black border border-brand-border rounded-lg px-3 py-2 text-sm text-white focus:border-brand-red focus:outline-none">
                            <option value="phone">📱 Smartphone</option>
                            <option value="laptop">💻 Laptop</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs text-gray-400 mb-1">Brand & Model</label>
                        <input type="text" id="deviceModel" class="w-full bg-brand-black border border-brand-border rounded-lg px-3 py-2 text-sm text-white focus:border-brand-red focus:outline-none" placeholder="e.g. iPhone 13 Pro / ASUS ROG">
                    </div>
                    <div>
                        <label class="block text-xs text-gray-400 mb-1">IMEI / Serial Number</label>
                        <input type="text" id="deviceSN" class="w-full bg-brand-black border border-brand-border rounded-lg px-3 py-2 text-sm text-white focus:border-brand-red focus:outline-none" placeholder="SN / IMEI">
                    </div>
                    <div>
                        <label class="block text-xs text-gray-400 mb-1">Date Received</label>
                        <input type="date" id="dateReceived" class="w-full bg-brand-black border border-brand-border rounded-lg px-3 py-2 text-sm text-white focus:border-brand-red focus:outline-none">
                    </div>
                </div>
            </section>

            <!-- DIAGNOSTIC CHECKLIST TABS -->
            <section class="bg-brand-card border border-brand-border rounded-xl p-6 relative">
                
                <!-- TAB SELECTOR -->
                <div class="flex border-b border-brand-border mb-6">
                    <button id="tabPhoneBtn" onclick="toggleDeviceTab('phone')" class="py-2 px-6 border-b-2 border-brand-red text-brand-red font-bold flex items-center gap-2">
                        <i class="fa-solid fa-mobile-screen"></i> Phone Inspection
                    </button>
                    <button id="tabLaptopBtn" onclick="toggleDeviceTab('laptop')" class="py-2 px-6 border-b-2 border-transparent text-gray-400 hover:text-white font-bold flex items-center gap-2">
                        <i class="fa-solid fa-laptop"></i> Laptop Inspection
                    </button>
                </div>

                <!-- A. PHONE INSPECTION CHECKLIST -->
                <div id="phoneInspectionArea" class="space-y-6">
                    <!-- Dynamic rendering by JS -->
                </div>

                <!-- B. LAPTOP INSPECTION CHECKLIST -->
                <div id="laptopInspectionArea" class="space-y-6 hidden">
                    <!-- Dynamic rendering by JS -->
                </div>
            </section>
        </div>

        <!-- SIDEBAR: DIAGNOSTIC TESTING & SUMMARY (4 COLS) -->
        <div class="lg:col-span-4 space-y-6">

            <!-- DIAGNOSTIC TESTING PERFORMED -->
            <section class="bg-brand-card border border-brand-border rounded-xl p-6">
                <h3 class="text-md font-bold text-white mb-3 flex items-center gap-2">
                    <i class="fa-solid fa-microscope text-brand-red"></i> Diagnostic Testing Done
                </h3>
                <div class="grid grid-cols-1 gap-2 text-xs" id="diagTestingContainer">
                    <!-- Rendered by JS -->
                </div>
            </section>

            <!-- TECHNICIAN DIAGNOSIS & BILLING -->
            <section class="bg-brand-card border border-brand-border rounded-xl p-6 space-y-4">
                <h3 class="text-md font-bold text-white flex items-center gap-2">
                    <i class="fa-solid fa-user-gear text-brand-red"></i> Lab Analysis & Summary
                </h3>

                <div>
                    <label class="block text-xs text-gray-400 mb-1">Customer Complaint</label>
                    <textarea id="custComplaint" rows="2" class="w-full bg-brand-black border border-brand-border rounded-lg p-2 text-xs text-white focus:border-brand-red focus:outline-none" placeholder="Details..."></textarea>
                </div>

                <div>
                    <label class="block text-xs text-gray-400 mb-1">Technician Diagnosis</label>
                    <textarea id="techDiagnosis" rows="2" class="w-full bg-brand-black border border-brand-border rounded-lg p-2 text-xs text-white focus:border-brand-red focus:outline-none" placeholder="Detailed lab finding..."></textarea>
                </div>

                <div>
                    <label class="block text-xs text-gray-400 mb-1">Recommended Repair</label>
                    <textarea id="recRepair" rows="2" class="w-full bg-brand-black border border-brand-border rounded-lg p-2 text-xs text-white focus:border-brand-red focus:outline-none" placeholder="Action plan / parts needed..."></textarea>
                </div>

                <div>
                    <label class="block text-xs text-gray-400 mb-1">Estimated Repair Cost (RM)</label>
                    <input type="number" id="estCost" class="w-full bg-brand-black border border-brand-border rounded-lg p-2 text-sm text-brand-red font-bold focus:border-brand-red focus:outline-none" placeholder="0.00">
                </div>

                <div>
                    <label class="block text-xs text-gray-400 mb-1">Final Repair Status</label>
                    <select id="finalStatus" class="w-full bg-brand-black border border-brand-border rounded-lg p-2 text-xs text-white focus:border-brand-red focus:outline-none">
                        <option>Repair Recommended</option>
                        <option>Waiting Customer Approval</option>
                        <option>Repair In Progress</option>
                        <option>Repair Completed</option>
                        <option>No Fault Found</option>
                        <option>Cannot Repair</option>
                        <option>Parts Required</option>
                        <option>Customer Declined Repair</option>
                    </select>
                </div>

                <div>
                    <label class="block text-xs text-gray-400 mb-1">Assigned Technician</label>
                    <input type="text" id="techName" class="w-full bg-brand-black border border-brand-border rounded-lg p-2 text-xs text-white focus:border-brand-red focus:outline-none" placeholder="Technician Name">
                </div>
            </section>

        </div>
    </main>

    <!-- HIDDEN PDF TEMPLATE (Strict Red & Black Styling for Invoice/Report Generation) -->
    <div id="pdfTemplate" class="hidden p-8 bg-white text-black text-xs font-sans">
        <div class="flex justify-between items-center border-b-2 border-red-600 pb-4 mb-4">
            <div>
                <h1 class="text-2xl font-black text-red-600 tracking-wider">SS DYNAMIC FIX</h1>
                <p class="font-bold text-gray-800">PHONE & LAPTOP REPAIR SPECIALIST CENTER</p>
                <p class="text-xs text-gray-600">No 2, Bangunan Terminal Bas, Kompleks AG Sentral, 78000 Alor Gajah, Melaka</p>
                <p class="text-xs text-gray-600">Contact: +6011-51453147</p>
            </div>
            <div class="text-right">
                <span class="text-lg font-bold bg-black text-white px-3 py-1 rounded">DIAGNOSTIC REPORT</span>
                <p class="mt-2 text-xs text-gray-500" id="pdfDate"></p>
            </div>
        </div>

        <div class="grid grid-cols-2 gap-4 mb-4 bg-gray-50 p-3 rounded border border-gray-200">
            <div>
                <p><strong>Customer Name:</strong> <span id="pdfCustName"></span></p>
                <p><strong>Contact:</strong> <span id="pdfCustPhone"></span></p>
                <p><strong>Date Received:</strong> <span id="pdfDateReceived"></span></p>
            </div>
            <div>
                <p><strong>Device Type:</strong> <span id="pdfDeviceType"></span></p>
                <p><strong>Brand / Model:</strong> <span id="pdfDeviceModel"></span></p>
                <p><strong>IMEI / Serial No:</strong> <span id="pdfDeviceSN"></span></p>
            </div>
        </div>

        <div class="mb-4">
            <h3 class="font-bold text-red-600 border-b border-gray-300 mb-2 uppercase">Identified Faults & Selected Checklist Items</h3>
            <div id="pdfSelectedChecklist" class="grid grid-cols-2 gap-2 text-xs"></div>
        </div>

        <div class="mb-4 bg-gray-50 p-3 rounded border border-gray-200 space-y-2">
            <p><strong>Customer Complaint:</strong> <span id="pdfCustComplaint"></span></p>
            <p><strong>Technician Diagnosis:</strong> <span id="pdfTechDiagnosis"></span></p>
            <p><strong>Recommended Repair:</strong> <span id="pdfRecRepair"></span></p>
            <p><strong>Status:</strong> <span id="pdfFinalStatus" class="font-bold text-red-600"></span></p>
        </div>

        <div class="flex justify-between items-center border-t border-gray-300 pt-4 mt-6">
            <div>
                <p><strong>Estimated Cost:</strong> <span id="pdfEstCost" class="text-lg font-bold text-red-600"></span></p>
                <p class="text-xs text-gray-500">Technician: <span id="pdfTechName"></span></p>
            </div>
            <div class="text-center w-40">
                <div class="border-b border-black h-8"></div>
                <p class="text-xs mt-1">Customer Signature</p>
            </div>
        </div>
    </div>

    <!-- SCRIPT DATA & FUNCTIONALITY -->
    <script>
        const phoneData = {
            "1. Physical Condition": ["Body / Housing", "Frame / Chassis", "Back Glass / Back Cover", "LCD / OLED Screen", "Tempered Glass", "Camera Lens", "Camera Module", "Power Button", "Volume Button", "Silent / Mute Switch", "Charging Port", "SIM Tray", "Speaker / Earpiece", "Microphone", "Water / Liquid Damage", "Screw / Missing Parts"],
            "2. Power & Boot": ["Cannot Power ON", "No Power", "Bootloop", "Restart / Random Restart", "Stuck at Logo", "Freeze / Hang", "Auto Shutdown", "High Current Consumption", "Current Leakage", "Short Circuit", "Overheating"],
            "3. Charging & Battery": ["Cannot Charging", "Slow Charging", "Intermittent Charging", "Charging Disconnect", "Battery Not Detected", "Battery Weak", "Battery Swollen", "Charging Port Damaged", "USB / Charging IC Problem", "Charging Current Abnormal"],
            "4. Display & Touch": ["LCD Cracked", "LCD Broken", "No Display", "Black Screen", "White Screen", "Flickering", "Lines on Screen", "Dead Pixel", "Touch Not Working", "Ghost Touch", "Partial Touch", "Backlight Problem", "Display Dim"],
            "5. Motherboard": ["Motherboard No Power", "Short Circuit", "VCC_MAIN Short", "Current Leak", "IC Damage", "Capacitor Short", "Resistor / Coil Problem", "Corrosion", "Water Damage", "Solder Joint Problem", "Component Missing", "Previous Repair Damage"],
            "6. Network & Communication": ["No Service", "SIM Not Detected", "Invalid SIM", "No IMEI", "Wi-Fi Problem", "Bluetooth Problem", "Mobile Data Problem", "Signal Weak", "Network Drop"],
            "7. Camera & Audio": ["Front Camera", "Rear Camera", "Camera Not Working", "Camera Blur", "Flashlight", "Speaker", "Earpiece", "Microphone", "Recording Audio", "Vibration"],
            "8. Biometric & Sensors": ["Face ID", "Fingerprint", "Proximity Sensor", "Ambient Light Sensor", "Gyroscope", "Accelerometer", "Compass", "Auto Brightness"]
        };

        const laptopData = {
            "1. Physical Condition": ["Body / Casing", "LCD / Display", "LCD Hinge", "Keyboard", "Touchpad", "Trackpad Button", "Power Button", "USB Port", "HDMI Port", "Audio Jack", "LAN Port", "DC Jack / USB-C Port", "Screw / Missing Parts", "Water / Liquid Damage"],
            "2. Power System": ["Cannot Power ON", "No Power", "No Charging", "Charging Intermittent", "Battery Not Detected", "Battery Weak", "Battery Swollen", "Adapter Problem", "DC Jack Problem", "USB-C PD Problem", "Power IC Problem", "High Current", "Short Circuit", "Current Leakage"],
            "3. Motherboard": ["Motherboard Dead", "Short Circuit", "Main Power Rail Problem", "Charging Circuit Problem", "Power Management Problem", "MOSFET Problem", "IC Damage", "Capacitor Short", "Coil / Inductor Problem", "BIOS / EC Problem", "Corrosion", "Water Damage", "Burnt Component", "Previous Repair Damage"],
            "4. Display": ["LCD Cracked", "LCD Broken", "No Display", "Black Screen", "White Screen", "Flickering", "Horizontal / Vertical Lines", "Dim Display", "Backlight Problem", "LCD Cable Problem", "Display Connector Problem"],
            "5. Keyboard & Touchpad": ["Keyboard Not Working", "Certain Keys Not Working", "Keyboard Stuck", "Touchpad Not Working", "Touchpad Intermittent", "Keyboard Backlight", "Liquid Damage"],
            "6. Storage & Memory": ["HDD Problem", "SSD Problem", "NVMe Problem", "Storage Not Detected", "RAM Problem", "RAM Not Detected", "Slow Performance", "Data Corruption", "Boot Device Not Found"],
            "7. System & Software": ["Cannot Boot", "Bootloop", "Windows Error", "Blue Screen", "Freeze / Hang", "Auto Restart", "Auto Shutdown", "BIOS Error", "Driver Problem", "Operating System Problem", "Virus / Malware", "System Corruption"],
            "8. Cooling & Performance": ["Overheating", "Fan Not Working", "Fan Noisy", "Thermal Paste Dry", "Heatsink Problem", "CPU Temperature High", "GPU Temperature High", "Performance Slow", "Throttling"],
            "9. Connectivity": ["Wi-Fi Problem", "Bluetooth Problem", "LAN Problem", "USB Problem", "HDMI Problem", "Audio Problem", "Webcam Problem", "Microphone Problem"]
        };

        const diagnosticTestingItems = [
            "Visual Inspection", "Power Test", "Charging Test", "Battery Test",
            "Current Consumption Test", "Voltage Measurement", "Resistance / Diode Measurement",
            "Short Circuit Test", "Motherboard Inspection", "Microscope Inspection",
            "Thermal / Hot Component Check", "Software Diagnostic", "Functional Test"
        ];

        // Initialize dynamic areas
        document.addEventListener("DOMContentLoaded", () => {
            renderChecklist(phoneData, "phoneInspectionArea", "phone");
            renderChecklist(laptopData, "laptopInspectionArea", "laptop");
            renderDiagnosticTests();
            document.getElementById('dateReceived').valueAsDate = new Date();
        });

        function renderChecklist(data, containerId, prefix) {
            const container = document.getElementById(containerId);
            container.innerHTML = "";

            for (const [category, items] of Object.entries(data)) {
                const catEl = document.createElement("div");
                catEl.className = "bg-brand-black/50 border border-brand-border/60 rounded-lg p-4";
                
                let html = `<h4 class="text-sm font-bold text-brand-red mb-3 uppercase tracking-wider">${category}</h4>`;
                html += `<div class="grid grid-cols-2 md:grid-cols-3 gap-2">`;

                items.forEach((item, index) => {
                    const id = `${prefix}_${category.replaceAll(' ', '_')}_${index}`;
                    html += `
                        <div class="flex items-center space-x-2 check-card p-1.5 rounded border border-transparent">
                            <input type="checkbox" id="${id}" value="${item}" class="item-checkbox rounded border-brand-border text-brand-red focus:ring-brand-red bg-brand-black">
                            <label for="${id}" class="text-xs text-gray-300 cursor-pointer select-none truncate">${item}</label>
                        </div>
                    `;
                });

                html += `</div>`;
                catEl.innerHTML = html;
                container.appendChild(catEl);
            }
        }

        function renderDiagnosticTests() {
            const container = document.getElementById("diagTestingContainer");
            container.innerHTML = diagnosticTestingItems.map((test, index) => `
                <div class="flex items-center space-x-2">
                    <input type="checkbox" id="dt_${index}" value="${test}" class="dt-checkbox rounded border-brand-border text-brand-red focus:ring-brand-red bg-brand-black">
                    <label for="dt_${index}" class="text-gray-300 cursor-pointer select-none">${test}</label>
                </div>
            `).join('');
        }

        function toggleDeviceTab(type) {
            const phoneArea = document.getElementById("phoneInspectionArea");
            const laptopArea = document.getElementById("laptopInspectionArea");
            const phoneBtn = document.getElementById("tabPhoneBtn");
            const laptopBtn = document.getElementById("tabLaptopBtn");
            const selectType = document.getElementById("deviceType");

            selectType.value = type;

            if (type === "phone") {
                phoneArea.classList.remove("hidden");
                laptopArea.classList.add("hidden");
                phoneBtn.className = "py-2 px-6 border-b-2 border-brand-red text-brand-red font-bold flex items-center gap-2";
                laptopBtn.className = "py-2 px-6 border-b-2 border-transparent text-gray-400 hover:text-white font-bold flex items-center gap-2";
            } else {
                laptopArea.classList.remove("hidden");
                phoneArea.classList.add("hidden");
                laptopBtn.className = "py-2 px-6 border-b-2 border-brand-red text-brand-red font-bold flex items-center gap-2";
                phoneBtn.className = "py-2 px-6 border-b-2 border-transparent text-gray-400 hover:text-white font-bold flex items-center gap-2";
            }
        }

        function getSelectedChecklist() {
            const selected = [];
            const activeTab = document.getElementById("deviceType").value;
            const containerId = activeTab === "phone" ? "phoneInspectionArea" : "laptopInspectionArea";
            
            document.querySelectorAll(`#${containerId} .item-checkbox:checked`).forEach(cb => {
                selected.push(cb.value);
            });
            return selected;
        }

        function sendWhatsApp() {
            const phone = document.getElementById("custPhone").value.replace(/[^0-9]/g, '');
            if (!phone) {
                alert("Please enter customer phone number.");
                return;
            }

            const name = document.getElementById("custName").value || "Customer";
            const device = document.getElementById("deviceModel").value || "Device";
            const cost = document.getElementById("estCost").value || "0.00";
            const diagnosis = document.getElementById("techDiagnosis").value || "Pending evaluation";
            const checklist = getSelectedChecklist().join(", ");

            let text = `*SS DYNAMIC FIX - DIAGNOSTIC REPORT*\n`;
            text += `------------------------------------\n`;
            text += `*Customer:* ${name}\n`;
            text += `*Device:* ${device}\n`;
            text += `*Detected Issues:* ${checklist || 'None selected'}\n`;
            text += `*Diagnosis:* ${diagnosis}\n`;
            text += `*Estimated Cost:* RM ${cost}\n`;
            text += `------------------------------------\n`;
            text += `*Address:* No 2, Bangunan Terminal Bas, AG Sentral, Alor Gajah, Melaka\n`;
            text += `*Contact:* +6011-51453147\n`;

            const encoded = encodeURIComponent(text);
            window.open(`https://wa.me/${phone}?text=${encoded}`, '_blank');
        }

        function generatePDF() {
            // Populate PDF hidden template
            document.getElementById("pdfDate").innerText = new Date().toLocaleDateString();
            document.getElementById("pdfCustName").innerText = document.getElementById("custName").value || "-";
            document.getElementById("pdfCustPhone").innerText = document.getElementById("custPhone").value || "-";
            document.getElementById("pdfDateReceived").innerText = document.getElementById("dateReceived").value || "-";
            document.getElementById("pdfDeviceType").innerText = document.getElementById("deviceType").value.toUpperCase();
            document.getElementById("pdfDeviceModel").innerText = document.getElementById("deviceModel").value || "-";
            document.getElementById("pdfDeviceSN").innerText = document.getElementById("deviceSN").value || "-";
            
            document.getElementById("pdfCustComplaint").innerText = document.getElementById("custComplaint").value || "-";
            document.getElementById("pdfTechDiagnosis").innerText = document.getElementById("techDiagnosis").value || "-";
            document.getElementById("pdfRecRepair").innerText = document.getElementById("recRepair").value || "-";
            document.getElementById("pdfFinalStatus").innerText = document.getElementById("finalStatus").value;
            document.getElementById("pdfEstCost").innerText = "RM " + (document.getElementById("estCost").value || "0.00");
            document.getElementById("pdfTechName").innerText = document.getElementById("techName").value || "SS Dynamic Lab Tech";

            // Populate selected items
            const checklistContainer = document.getElementById("pdfSelectedChecklist");
            checklistContainer.innerHTML = "";
            const selectedItems = getSelectedChecklist();
            
            if(selectedItems.length === 0) {
                checklistContainer.innerHTML = "<p class='text-gray-400'>No issues checked during inspection.</p>";
            } else {
                selectedItems.forEach(item => {
                    const span = document.createElement("span");
                    span.className = "bg-red-50 text-red-700 px-2 py-1 rounded border border-red-200";
                    span.innerText = "✖ " + item;
                    checklistContainer.appendChild(span);
                });
            }

            const element = document.getElementById('pdfTemplate');
            element.classList.remove('hidden');

            const opt = {
                margin:       0.3,
                filename:     `Diagnostic_Report_${document.getElementById("custName").value || 'Customer'}.pdf`,
                image:        { type: 'jpeg', quality: 0.98 },
                html2canvas:  { scale: 2 },
                jsPDF:        { unit: 'in', format: 'letter', orientation: 'portrait' }
            };

            html2pdf().set(opt).from(element).save().then(() => {
                element.classList.add('hidden');
            });
        }
    </script>
</body>
