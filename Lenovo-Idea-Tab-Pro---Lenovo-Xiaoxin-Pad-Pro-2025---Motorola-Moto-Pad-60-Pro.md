<html>
<head></head>
<body>
<h1>Lenovo Idea Tab Pro - TB373FU / Lenovo Xiaoxin Pad Pro 2025 - TB375FC / Motorola Moto Pad 60 Pro</h1>
<h2>Quick Summary</h2>
<ul>
<li><strong>Chipset</strong>: Mediatek Dimensity 8300 (4 nm)</li>
<li><strong>Display</strong>: 12.7" IPS LCD, 144Hz, HDR10</li>
<li><strong>Battery</strong>: 10,200 mAh, 45W charging</li>
<li><strong>Storage</strong>: 128GB (UFS 3.1) / 256GB (UFS 4.0), microSDXC slot</li>
</ul>
<h2>Steps to Install GSI</h2>
<ol>
<li>Ensure device bootloader is unlocked and AVB/verification is disabled using base vbmeta images.</li>
<li>Enter fastbootd mode:
   <pre><code>fastboot reboot fastboot</code></pre>
</li>
<li>Flash GSI:
   <pre><code>fastboot erase system
fastboot flash system &lt;your_gsi.img&gt;
fastboot erase userdata
fastboot reboot
</code></pre>
</li>
</ol>
<h2>Hardware Support</h2>
<table>
<tr><th>Component</th><th>Status</th><th>Comment</th></tr>
<tr><td>Camera</td><td>✅</td><td>Working on tested GSIs</td></tr>
<tr><td>Speaker / Mic</td><td>✅</td><td>Fully working (JBL tuned, 4 speakers)</td></tr>
<tr><td>Bluetooth</td><td>✅</td><td>Working</td></tr>
<tr><td>Fingerprint</td><td>❌</td><td>Not functional in GSIs tested</td></tr>
<tr><td>Wi-Fi</td><td>✅</td><td>Stable</td></tr>
<tr><td>USB OTG / DP</td><td>⚠️</td><td>Not tested</td></tr>
<tr><td>Auto Brightness</td><td>✅</td><td>Working</td></tr>
<tr><td>Face Unlock</td><td>✅</td><td>Working</td></tr>
</table>
<h2>Tested GSIs</h2>
<ul>
<li><strong>Evox-gapps-treble_arm64-ab-20250815.img</strong></li>
<li><strong>Infinity-X-3.1_GSI_treble_arm64-ab_GAPPS-Official-20250812.img</strong></li>
<li><strong>Lunaris-3.2_GSI_treble_arm64-ab_GAPPS-20250811.img</strong></li>
</ul>
<h2>Tested By</h2>
<ul>
<li><strong>User</strong>: <em>you</em> (Fedora / fastboot)</li>
<li><strong>Device</strong>: Lenovo Xiaoxin Pad Pro 2025 TB375FC (Chinese version of Lenovo Idea Tab Pro TB373FU / Motorola Moto Pad 60 Pro)</li>
<li><strong>Firmware Base</strong>: TB375FC_CN_OPEN_USER_U_ZUI_16.0.20.091_ST (Android 14)</li>
<li><strong>Date tested</strong>: Aug 2025</li>
</ul>
<h2>Additional Notes</h2>
<ul>
<li>Device must have bootloader unlocked and AVB/verification disabled.</li>
<li>First boot may take <strong>5–10 minutes</strong>.</li>
</ul>
</body>
</html>