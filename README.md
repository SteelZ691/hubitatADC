# hubitatADC
Hubitat Alarm.com App and Driver

# Hubitat ADC App v1.1.3
Hubitat Elevation app and device handler for alarm.com

## What can I do with this app?
This app and device driver lets you control your alarm.com panel through three
switches (Disarm, Arm Stay, and Arm Away).  The app will poll the alarm.com
API periodically to fetch the latest state and update the switches accordingly;
Allowing for the app and the panel to function independently.

## Installation Guide
### Prerequisites
Hubitat Elevation hub (C-5, C-7, C-8, or C-8 Pro)
Active Alarm.com account with online access
Alarm.com account must have 2FA enabled (for the twoFactorAuthenticationId cookie)

### Step 1: Install the Device Driver
Log into your Hubitat hub's admin UI (http://[hub-ip]:8080)
Click Drivers Code → New Driver
Paste the entire contents of adc-driver.groovy
Click Save
### Step 2: Install the App Code
Click Apps Code → New App
Paste the entire contents of adc-manager-app.groovy
Click Save
### Step 3: Install the App Instance
Click Apps → New User App
Select Alarm.com Manager from the list
Click Done
### Step 4: Get the twoFactorAuthenticationId Cookie
The twoFactorAuthenticationId is a browser cookie set by Alarm.com after you successfully log in with 2FA. It is not the 6-digit code from your authenticator app.

#### For Chrome Users
Go to https://www.alarm.com and log in
Complete the 2FA challenge with your authenticator app
Press F12 (or right-click → Inspect)
Click the Application tab
In the left sidebar, expand Cookies → click https://www.alarm.com
Find the row named twoFactorAuthenticationId
Copy the Value column
#### For Firefox Users
Go to https://www.alarm.com and log in
Complete the 2FA challenge with your authenticator app
Press F12 (or right-click → Inspect Element)
Click the Storage tab
In the left sidebar, expand Cookies → click https://www.alarm.com
Find the row named twoFactorAuthenticationId
Copy the Value column
#### For Safari Users
Go to https://www.alarm.com and log in
Complete the 2FA challenge with your authenticator app
Press Option + Command + I (or Develop → Show Web Inspector)
Click the Storage tab
In the left sidebar, expand Cookies → click https://www.alarm.com
Find the row named twoFactorAuthenticationId
Copy the Value column

### Step 5: Configure the App
Go to Apps → Alarm.com Manager
Fill in the following:
Alarm.com Username (Email): your Alarm.com login email
Alarm.com Password: your Alarm.com password
twoFactorAuthenticationId: paste the cookie value from Step 3
Prefix to use for Switch names: optional prefix (default: ADC )
How often should the panel be polled for updates?: default 30 Minutes
Enable debugging: recommended for initial setup
Click Save/Update
### Step 6: Verify
Wait 60 seconds for the first poll cycle
Click Logs — look for ADC-App entries showing successful authentication and panel status
Click Devices — you should see three new devices:
ADC Disarm
ADC Arm Stay
ADC Arm Away

# Troubleshooting
## Issue
ADC ERROR: Username or password not accepted
## Solution
- Verify your Alarm.com credentials in the app settings twoFactorAuthenticationId is null	Log into Alarm.com in your browser after enabling 2FA, then re-copy the cookie value
- Child devices don't appear	Verify the Alarm.com Panel Switch driver is installed under Drivers Code
- Switch toggling doesn't change panel state	Check Logs for ADC ERROR entries componentOn() errors	Ensure you're using app version 1.1.3 or later

## Version History
### v1.1.0 Changes
- Added password encryption option
- Fixed poll bug that did not properly unschedule previously set polling preference
- Code cleanup and more comments

### v1.1.2 Changes
- Added additional polling options
- Fixed polling default value bug

### v1.1.3 Changes
- Bare variable references → settings.twoFactorAuthenticationId and settings.password (was causing auth to fail silently)
- log.info() GString interpolation → string concatenation (Hubitat's LogWrapper rejects GString + String args)
- device.on()/device.off() → device.sendEvent([name: "switch", value: ...]) (proper Hubitat switch state updates)
- Added componentOn()/componentOff() methods — Hubitat calls these on the parent app when child switches are toggled; they were missing entirely
