<html lang="en">
<body>
	<div class="Head">
		<h2>How to remove HID Guardian</h2>
	</div>
	<div class="Body">

```diff
- IMPORTANT !!! Please read before installing HID Guardian !!!
```
<p>Purpose of HID Guardian is to hide original controllers from games, so that only virtual controllers are visible.</p>
<p>Install HID Guardian only if original controller prevents virtual controller to function properly in the game.</p>

* Install: Run Xbox 360 Controller Emulator as an Administrator ► Options tab ► Virtual Device tab ► HID Guardian Install button.
* Uninstall: Run Xbox 360 Controller Emulator as an Administrator ► Options tab ► Virtual Device tab ► HID Guardian Uninstall button.

<p style="color:#800000;">DO NOT attempt to remove HID Guardian by simply deleting it from Device Manager. This could result in loosing access to your Mouse and Keyboard and you will be forced to follow Manual Uninstall Instructions below.</p>
		<h3>How to remove HID Guardian if access to your Mouse and Keyboard is lost</h3>
		<ol>
			<li>
				When booted into Advanced Boot Menu<br />
				Choose "Choose an Option" | "Troubleshoot" | "Advanced Options" | "Command Prompt"<br />
				<p><img src="Images/HG_Step_1a.png" width="256" height="192" /></p>
				<p><img src="Images/HG_Step_1b.png" width="256" height="192" /></p>
				<p><img src="Images/HG_Step_1c.png" width="256" height="192" /></p>
			</li>
			<li>Wait for black console with command prompt to open. Type <b>regedit</b> and press [Enter] key.</li>
			<li>Wait for "Registry Editor" to open. Click on HKEY_LOCAL_MACHINE node.</li>
			<li>
				Choose from menu: File | Load Hive...<br />
				<br />
				<p><img src="Images/HG_Step_2a.png" width="512" height="384" /></p>
			</li>
			<li>
				Navigate to the following file location D:\Windows\System32\config<br />
				<span style="color: darkgray">NOTE: Original system drive letter could be different.</span><br />
				Select the "<b>SYSTEM</b>" file that has no file extension.<br />
				<span style="color: darkgray">NOTE: You can make backup by copying and pasting this file somewhere else. You can modify SYSTEM file on another computer by loading it into Registry Editor too.</span><br />
				<p><img src="Images/HG_Step_2b.png" width="512" height="384" /></p>
			</li>
			<li>
				Click [Open] button. When prompted enter <b>_TempSYSTEM</b> as a key name and click [OK] button.<br />
				<p><img src="Images/HG_Step_2c.png" width="512" height="384" /></p>
			</li>
			<li>Click on the key <b>_TempSYSTEM</b></li>
			<li>
				Press [CTLR]+[F] and search for the "HidGuardian"<br />
				<p><img src="Images/HG_Step_2d.png" width="512" height="384" /></p>
			</li>
			<li>When a search result finds it, look over the key to verify.</li>
			<li>Right click and choose to Delete; Remove the entire key, not just its attributes.</li>
			<li>Repeat search until no keys with "HidGuardian" key or attribute found.</li>
			<li>Click on the key _TempSYSTEM</li>
			<li>
				Choose from menu: File | Unload Hive...<br />
				<p><img src="Images/HG_Step_2e.png" width="512" height="384" /></p>
			</li>
			<li>Close "Registry Editor" and "Command Prompt" window.</li>
			<li>Reboot and see if Windows redetects Keyboard and Mouse.</li>
		</ol>
	</div>
</body>
</html>
