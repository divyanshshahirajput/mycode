<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FundTrace - Public Governance & Citizen Audit Portal</title>
    
    <!-- Chart.js Library for Visual Analytics -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    
    <!-- Inline Styling (CSS) -->
    <style>
        :root {
            --primary-color: #1a365d;
            --secondary-color: #2b6cb0;
            --bg-color: #f7fafc;
            --card-bg: #ffffff;
            --text-color: #2d3748;
            --accent-danger: #e53e3e;
            --accent-success: #38a169;
        }

        * {
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            line-height: 1.6;
        }

        /* Header Styling */
        header {
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            color: white;
            text-align: center;
            padding: 2rem 1rem;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }

        header h1 {
            font-size: 2.2rem;
            margin-bottom: 0.5rem;
        }

        header p {
            font-size: 1.1rem;
            opacity: 0.9;
        }

        .container {
            max-width: 1200px;
            margin: 20px auto;
            padding: 0 20px;
        }

        /* Section Layouts */
        .dashboard-grid {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 20px;
            margin-bottom: 30px;
        }

        @media (max-width: 768px) {
            .dashboard-grid {
                grid-template-columns: 1fr;
            }
        }

        .card-panel {
            background: var(--card-bg);
            border-radius: 10px;
            padding: 20px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
        }

        h2 {
            font-size: 1.3rem;
            color: var(--primary-color);
            margin-bottom: 15px;
            border-bottom: 2px solid #edf2f7;
            padding-bottom: 8px;
        }

        /* Chart Canvas Size */
        .chart-box {
            position: relative;
            height: 260px;
            width: 100%;
        }

        /* Filters Bar */
        .controls-bar {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            margin-bottom: 20px;
            background: var(--card-bg);
            padding: 15px;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
        }

        .controls-bar input, .controls-bar select {
            flex: 1;
            min-width: 180px;
            padding: 10px;
            border: 1px solid #cbd5e0;
            border-radius: 6px;
            font-size: 0.95rem;
            outline: none;
        }

        /* Project Cards Display */
        .project-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
            gap: 20px;
        }

        .project-card {
            background: var(--card-bg);
            border: 1px solid #e2e8f0;
            border-radius: 8px;
            padding: 18px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: transform 0.2s, box-shadow 0.2s;
        }

        .project-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }

        .project-card h3 {
            font-size: 1.1rem;
            color: var(--primary-color);
            margin-bottom: 8px;
        }

        .tag {
            display: inline-block;
            background: #ebf8ff;
            color: #2b6cb0;
            font-size: 0.8rem;
            font-weight: bold;
            padding: 3px 8px;
            border-radius: 4px;
            margin-bottom: 10px;
        }

        .details p {
            font-size: 0.9rem;
            margin: 4px 0;
            color: #4a5568;
        }

        .amount-allocated {
            font-size: 1.1rem;
            font-weight: bold;
            color: var(--accent-success);
            margin: 8px 0;
        }

        /* Citizen Audit / Feedback Section */
        .audit-section {
            margin-top: 15px;
            padding-top: 12px;
            border-top: 1px solid #edf2f7;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .dislike-btn {
            background-color: var(--accent-danger);
            color: white;
            border: none;
            padding: 8px 14px;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
            font-size: 0.85rem;
            display: flex;
            align-items: center;
            gap: 5px;
            transition: background 0.2s;
        }

        .dislike-btn:hover {
            background-color: #c53030;
        }

        /* Simple Admin Form */
        .form-group {
            margin-bottom: 12px;
        }

        .form-group label {
            display: block;
            font-size: 0.85rem;
            font-weight: bold;
            margin-bottom: 4px;
        }

        .form-group input, .form-group select {
            width: 100%;
            padding: 8px;
            border: 1px solid #cbd5e0;
            border-radius: 4px;
        }

        .submit-btn {
            width: 100%;
            background: var(--primary-color);
            color: white;
            border: none;
            padding: 10px;
            border-radius: 5px;
            font-weight: bold;
            cursor: pointer;
        }
        
        .submit-btn:hover {
            background: var(--secondary-color);
        }
    </style>
</head>
<body>

    <!-- Header -->
    <header>
        <h1>🏛️ FundTrace Portal</h1>
        <p>Central to Grassroot Level Fund Transparency & Public Audit</p>
    </header>

    <div class="container">
        
        <!-- Top Analytics & Entry Section -->
        <div class="dashboard-grid">
            <!-- Left: Add New Entry Form (Mock Admin Input) -->
            <div class="card-panel">
                <h2>➕ Add Fund Entry (Admin)</h2>
                <form id="addProjectForm">
                    <div class="form-group">
                        <label>Institute / Project Name</label>
                        <input type="text" id="instName" placeholder="e.g. ITM College Lab Extension" required>
                    </div>
                    <div class="form-group">
                        <label>Sector</label>
                        <select id="instSector" required>
                            <option value="Education">Education</option>
                            <option value="Health">Health</option>
                            <option value="Defence">Defence</option>
                            <option value="Infrastructure">Infrastructure</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>State</label>
                        <input type="text" id="instState" placeholder="e.g. Uttar Pradesh" required>
                    </div>
                    <div class="form-group">
                        <label>District</label>
                        <input type="text" id="instDistrict" placeholder="e.g. Gorakhpur" required>
                    </div>
                    <div class="form-group">
                        <label>Allocated Amount (in ₹)</label>
                        <input type="text" id="instAmount" placeholder="e.g. ₹1.5 Crore" required>
                    </div>
                    <button type="submit" class="submit-btn">Publish Allocation</button>
                </form>
            </div>

            <!-- Right: Visual Fund Share Chart -->
            <div class="card-panel">
                <h2>📊 Central Sector Share Allocation</h2>
                <div class="chart-box">
                    <canvas id="sectorChart"></canvas>
                </div>
            </div>
        </div>

        <!-- Controls / Search & Filters -->
        <div class="controls-bar">
            <input type="text" id="searchInput" placeholder="🔍 Search Institute, District or State...">
            <select id="stateFilter">
                <option value="All">All States</option>
            </select>
            <select id="sectorFilter">
                <option value="All">All Sectors</option>
                <option value="Education">Education</option>
                <option value="Health">Health</option>
                <option value="Defence">Defence</option>
                <option value="Infrastructure">Infrastructure</option>
            </select>
        </div>

        <!-- Projects Cards Container -->
        <div id="projectContainer" class="project-grid">
            <!-- Dynamic Content Injected via JavaScript -->
        </div>

    </div>

    <!-- Inline JavaScript -->
    <script>
        // 1. Initial Mock Dataset
        let projects = [
            {
                id: 1,
                name: "Primary Health Center Equipment",
                sector: "Health",
                state: "Uttar Pradesh",
                district: "Gorakhpur",
                amount: "₹45.00 Lakhs",
                status: "In-Progress",
                dislikes: 18
            },
            {
                id: 2,
                name: "Smart Science Labs & Computer Setup",
                sector: "Education",
                state: "Uttar Pradesh",
                district: "Gorakhpur",
                amount: "₹1.20 Crore",
                status: "Completed",
                dislikes: 5
            },
            {
                id: 3,
                name: "National Highway Extension Wing",
                sector: "Infrastructure",
                state: "Maharashtra",
                district: "Nagpur",
                amount: "₹15.50 Crore",
                status: "In-Progress",
                dislikes: 42
            },
            {
                id: 4,
                name: "District Medical ICU Facility",
                sector: "Health",
                state: "Bihar",
                district: "Patna",
                amount: "₹3.80 Crore",
                status: "In-Progress",
                dislikes: 67
            }
        ];

        let chartInstance = null;

        // 2. Function to Render Project Cards
        function renderProjects(data) {
            const container = document.getElementById('projectContainer');
            container.innerHTML = '';

            if (data.length === 0) {
                container.innerHTML = `<div style="grid-column: 1/-1; text-align: center; padding: 40px; color: #718096;">
                    <h3>No matching allocations found.</h3>
                </div>`;
                return;
            }

            data.forEach(item => {
                const card = document.createElement('div');
                card.className = 'project-card';
                card.innerHTML = `
                    <div>
                        <span class="tag">${item.sector}</span>
                        <h3>${item.name}</h3>
                        <div class="details">
                            <p><strong>Location:</strong> ${item.district}, ${item.state}</p>
                            <p><strong>Status:</strong> <span style="color: ${item.status === 'Completed' ? '#38a169' : '#d69e2e'}">${item.status}</span></p>
                        </div>
                        <div class="amount-allocated">${item.amount}</div>
                    </div>
                    <div class="audit-section">
                        <span style="font-size: 0.85rem; color: #718096;">
                            Public Flag: <strong id="dislike-${item.id}" style="color: #e53e3e;">${item.dislikes}</strong>
                        </span>
                        <button class="dislike-btn" onclick="registerDislike(${item.id})">
                            👎 Report / Dislike
                        </button>
                    </div>
                `;
                container.appendChild(card);
            });
        }

        // 3. Citizen Feedback Handler (Dislike Action)
        function registerDislike(id) {
            const item = projects.find(p => p.id === id);
            if (item) {
                item.dislikes += 1;
                document.getElementById(`dislike-${id}`).innerText = item.dislikes;
            }
        }

        // 4. Populate Dynamic State Dropdown Options
        function populateStateDropdown() {
            const stateFilter = document.getElementById('stateFilter');
            const states = ['All', ...new Set(projects.map(p => p.state))];
            
            stateFilter.innerHTML = states.map(st => `<option value="${st}">${st === 'All' ? 'All States' : st}</option>`).join('');
        }

        // 5. Global Filter & Search Functionality
        function applyFilters() {
            const searchVal = document.getElementById('searchInput').value.toLowerCase();
            const selectedState = document.getElementById('stateFilter').value;
            const selectedSector = document.getElementById('sectorFilter').value;

            const filteredData = projects.filter(item => {
                const matchesSearch = item.name.toLowerCase().includes(searchVal) ||
                                      item.district.toLowerCase().includes(searchVal) ||
                                      item.state.toLowerCase().includes(searchVal);
                
                const matchesState = (selectedState === 'All' || item.state === selectedState);
                const matchesSector = (selectedSector === 'All' || item.sector === selectedSector);

                return matchesSearch && matchesState && matchesSector;
            });

            renderProjects(filteredData);
        }

        // 6. Chart.js Sector Wise Chart Handler
        function updateChart() {
            const sectorCounts = {};
            projects.forEach(p => {
                sectorCounts[p.sector] = (sectorCounts[p.sector] || 0) + 1;
            });

            const ctx = document.getElementById('sectorChart').getContext('2d');

            if (chartInstance) {
                chartInstance.destroy();
            }

            chartInstance = new Chart(ctx, {
                type: 'doughnut',
                data: {
                    labels: Object.keys(sectorCounts),
                    datasets: [{
                        data: Object.values(sectorCounts),
                        backgroundColor: ['#319795', '#3182ce', '#dd6b20', '#805ad5', '#e53e3e']
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { position: 'right' }
                    }
                }
            });
        }

        // 7. Form Submission Handler (Add New Allocation)
        document.getElementById('addProjectForm').addEventListener('submit', function(e) {
            e.preventDefault();

            const newProject = {
                id: Date.now(),
                name: document.getElementById('instName').value,
                sector: document.getElementById('instSector').value,
                state: document.getElementById('instState').value,
                district: document.getElementById('instDistrict').value,
                amount: document.getElementById('instAmount').value,
                status: "Allocated",
                dislikes: 0
            };

            projects.unshift(newProject); // Insert at beginning
            
            // Reset Form and Refresh UI Components
            this.reset();
            populateStateDropdown();
            applyFilters();
            updateChart();
        });

        // 8. Event Listeners for Live Filtering
        document.getElementById('searchInput').addEventListener('input', applyFilters);
        document.getElementById('stateFilter').addEventListener('change', applyFilters);
        document.getElementById('sectorFilter').addEventListener('change', applyFilters);

        // Initial Load
        window.onload = () => {
            populateStateDropdown();
            renderProjects(projects);
            updateChart();
        };
    </script>
</body>
</html>
