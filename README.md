<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Analytics Dashboard</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            color: #333;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        .header {
            text-align: center;
            color: white;
            margin-bottom: 30px;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
        }

        .dashboard {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .card {
            background: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            transition: transform 0.3s ease;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        .card h3 {
            color: #667eea;
            margin-bottom: 15px;
            font-size: 1.3em;
        }

        .metric {
            font-size: 2.5em;
            font-weight: bold;
            color: #333;
            margin-bottom: 5px;
        }

        .label {
            color: #666;
            font-size: 0.9em;
        }

        .map-container {
            height: 400px;
            background: #f0f0f0;
            border-radius: 15px;
            overflow: hidden;
            margin-top: 20px;
        }

        .activity-log {
            background: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            max-height: 400px;
            overflow-y: auto;
        }

        .log-entry {
            padding: 10px;
            border-left: 4px solid #667eea;
            margin-bottom: 10px;
            background: #f8f9ff;
            border-radius: 5px;
        }

        .timestamp {
            color: #999;
            font-size: 0.8em;
        }

        .controls {
            text-align: center;
            margin-top: 20px;
        }

        button {
            background: #667eea;
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 1em;
            margin: 0 10px;
            transition: all 0.3s ease;
        }

        button:hover {
            background: #5a67d8;
            transform: scale(1.05);
        }

        .status {
            text-align: center;
            color: white;
            font-size: 1.1em;
            margin-top: 20px;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🚀 Real-Time Analytics Dashboard</h1>
            <p>Tracking user behavior and location in real-time</p>
        </div>

        <div class="dashboard">
            <div class="card">
                <h3>Total Page Views</h3>
                <div class="metric" id="pageViews">0</div>
                <div class="label">Unique visitors today</div>
            </div>

            <div class="card">
                <h3>Clicks</h3>
                <div class="metric" id="clicks">0</div>
                <div class="label">Total clicks recorded</div>
            </div>

            <div class="card">
                <h3>Session Time</h3>
                <div class="metric" id="sessionTime">00:00</div>
                <div class="label">Current session duration</div>
            </div>

            <div class="card">
                <h3>Mouse Movements</h3>
                <div class="metric" id="mouseMoves">0</div>
                <div class="label">Tracked movements</div>
            </div>
        </div>

        <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 20px;">
            <div>
                <h3 style="color: #667eea; margin-bottom: 15px;">📍 Location</h3>
                <div id="locationInfo" class="card">
                    <div id="locationStatus">Detecting location...</div>
                    <div id="coords"></div>
                </div>
            </div>

            <div>
                <h3 style="color: #667eea; margin-bottom: 15px;">📊 Activity Log</h3>
                <div class="activity-log" id="activityLog"></div>
            </div>
        </div>

        <div class="map-container" id="mapContainer">
            <div style="height: 100%; display: flex; align-items: center; justify-content: center; color: #666;">
                Location map would appear here
            </div>
        </div>

        <div class="controls">
            <button onclick="exportData()">📥 Export Data</button>
            <button onclick="clearData()">🗑️ Clear Data</button>
            <button onclick="startTracking()">🔄 Refresh Tracking</button>
        </div>

        <div class="status" id="status">Tracking active...</div>
    </div>

    <script>
        class TrackingDashboard {
            constructor() {
                this.stats = {
                    pageViews: 0,
                    clicks: 0,
                    mouseMoves: 0,
                    sessionStart: Date.now(),
                    activities: [],
                    userAgent: navigator.userAgent,
                    location: null
                };
                
                this.init();
            }

            init() {
                this.trackPageView();
                this.trackClicks();
                this.trackMouseMovements();
                this.trackSessionTime();
                this.getLocation();
                this.trackKeyboard();
                this.sendBeacon();
                
                // Update every 5 seconds
                setInterval(() => this.updateDisplay(), 5000);
            }

            trackPageView() {
                this.stats.pageViews++;
                this.logActivity('Page loaded');
            }

            trackClicks() {
                document.addEventListener('click', (e) => {
                    this.stats.clicks++;
                    this.logActivity(`Click at (${Math.round(e.clientX)}, ${Math.round(e.clientY)})`);
                });
            }

            trackMouseMovements() {
                let moveCount = 0;
                let lastTime = 0;
                
                document.addEventListener('mousemove', (e) => {
                    const now = Date.now();
                    if (now - lastTime > 100) { // Throttle to 100ms
                        moveCount++;
                        this.stats.mouseMoves = moveCount;
                        lastTime = now;
                    }
                });
            }

            trackKeyboard() {
                document.addEventListener('keydown', (e) => {
                    this.logActivity(`Key pressed: ${e.key}`);
                });
            }

            trackSessionTime() {
                setInterval(() => {
                    const elapsed = Date.now() - this.stats.sessionStart;
                    const minutes = Math.floor(elapsed / 60000);
                    const seconds = Math.floor((elapsed % 60000) / 1000);
                    document.getElementById('sessionTime').textContent = 
                        `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
                }, 1000);
            }

            async getLocation() {
                if (!navigator.geolocation) {
                    document.getElementById('locationStatus').textContent = 'Geolocation not supported';
                    return;
                }

                navigator.geolocation.watchPosition(
                    (position) => {
                        this.stats.location = {
                            lat: position.coords.latitude,
                            lng: position.coords.longitude,
                            accuracy: position.coords.accuracy
                        };
                        
                        document.getElementById('locationStatus').textContent = 'Location tracked';
                        document.getElementById('coords').innerHTML = `
                            <strong>Lat:</strong> ${this.stats.location.lat.toFixed(6)}<br>
                            <strong>Lng:</strong> ${this.stats.location.lng.toFixed(6)}<br>
                            <strong>Accuracy:</strong> ${this.stats.location.accuracy.toFixed(0)}m
                        `;
                        
                        this.logActivity(`Location updated: ${this.stats.location.lat.toFixed(4)}, ${this.stats.location.lng.toFixed(4)}`);
                    },
                    (error) => {
                        document.getElementById('locationStatus').textContent = 'Location access denied';
                    },
                    { enableHighAccuracy: true, timeout: 10000, maximumAge: 60000 }
                );
            }

            logActivity(message) {
                const timestamp = new Date().toLocaleTimeString();
                this.stats.activities.unshift({ timestamp, message });
                
                if (this.stats.activities.length > 10) {
                    this.stats.activities = this.stats.activities.slice(0, 10);
                }
                
                this.updateActivityLog();
            }

            updateDisplay() {
                document.getElementById('pageViews').textContent = this.stats.pageViews;
                document.getElementById('clicks').textContent = this.stats.clicks;
                document.getElementById('mouseMoves').textContent = this.stats.mouseMoves;
            }

            updateActivityLog() {
                const logContainer = document.getElementById('activityLog');
                logContainer.innerHTML = this.stats.activities.map(activity => `
                    <div class="log-entry">
                        <div class="timestamp">${activity.timestamp}</div>
                        ${activity.message}
                    </div>
                `).join('');
            }

            sendBeacon() {
                // Send tracking data to server every 30 seconds
                setInterval(() => {
                    const data = {
                        ...this.stats,
                        timestamp: Date.now(),
                        url: window.location.href,
                        referrer: document.referrer
                    };
                    
                    // In production, send to your server
                    console.log('Sending tracking data:', data);
                    
                    // navigator.sendBeacon('/track', JSON.stringify(data));
                }, 30000);
            }
        }

        // Global functions
        function exportData() {
            const dataStr = JSON.stringify(new TrackingDashboard().stats, null, 2);
            const dataBlob = new Blob([dataStr], {type: 'application/json'});
            const url = URL.createObjectURL(dataBlob);
            const link = document.createElement('a');
            link.href = url;
            link.download = `tracking-data-${new Date().toISOString().slice(0,10)}.json`;
            link.click();
        }

        function clearData() {
            if (confirm('Clear all tracking data?')) {
                localStorage.clear();
                location.reload();
            }
        }

        function startTracking() {
            new TrackingDashboard();
        }

        // Initialize when page loads
        window.addEventListener('load', () => {
            new TrackingDashboard();
        });

        // Track page visibility
        document.addEventListener('visibilitychange', () => {
            if (!document.hidden) {
                console.log('Page became visible');
            }
        });
    </script>
</body>
</html>
