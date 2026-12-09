# Import / Export Customizer Settings #
**Contributors:** [brainstormforce](https://profiles.wordpress.org/brainstormforce)  
**Donate link:** https://www.brainstormforce.com/payment/  
**Requires at least:** 4.4  
**Tags:** astra addons export, import, settings, customizer settings, theme settings, theme options  
**Stable tag:** 1.1.1  
**Requires PHP:** 5.4  
**Tested up to:** 7.2  
**License:** GPLv2 or later  
**License URI:** http://www.gnu.org/licenses/gpl-2.0.html  

## Description ##

Astra theme customizer offers several settings for header/footer layout, sidebar and blog designs, colors, backgrounds, typography and much more. You need to tweak the number of settings to make your site look flawless. These settings can be moved to other Astra sites easily with Import / Export Customizer Settings plugin. It will save repetitive work to arrange all customizer settings for each new Astra site or while moving the site from local to live.

It is an easy-to-use plugin for the Astra theme that lets you import-export customizer settings.

<strong>Note:</strong>

This Import/Export plugin is created only for the <a href="https://wpastra.com/?utm_source=wp-repo&utm_campaign=home-page-banner-for-astra-theme&utm_medium=description">Astra theme</a>. You should have the Astra theme installed and activated on your website.

[Try it out on a free dummy site](https://bsf.io/astra-import-export-demo)

## Installation ##

1. Make sure you have the Astra theme installed and activated.
2. Upload the plugin files to the `/wp-content/plugins/` directory, or install the plugin through the WordPress plugins screen directly.
3. Activate the plugin through the 'Plugins' screen in WordPress
4. Once activated, you’ll find Import Export settings in the Astra Options page.

## Frequently Asked Questions ##

### Can I use this plugin with other themes? ###

No! This plugin will only work with the Astra theme.

### How to use this plugin? ###

1. Install and activate the Import / Export Customizer Settings plugin from the Plugins page.(Make sure you have Astra theme installed and activated.)
2. Go to Astra Dashboard > Settings, where you’ll find Import Settings (to upload and apply a settings file) and Export Settings (to download your current Astra Customizer settings).

### Will this plugin work for premium Astra version i.e. Astra Pro? ###
Yes! Astra Pro settings that are available with customizer can be imported/exported with this plugin.

## Changelog ##

### 1.1.1 ###
- Improvement: Compatibility with WordPress 7.2.
- Improvement: A confirmation message is now shown after a successful import.
- Fix: Importing a damaged or invalid file removed the existing customizer settings. The file is now checked first and an error is shown instead.
- Security: An import file can now only update the Astra settings that the plugin exports.

### 1.1.0 ###
- New: Capability to import-export header, footer layouts separately.

### 1.0.7 ###
- Improvement: Compatibility with Astra 4.0.0.

### 1.0.6 ###
- Fix: PHP notice while importing the settings - Undefined index astra-addons

### 1.0.5 ###
- Improvement: Added Astra Global Color Palette and Typography Preset options compatibility.

### 1.0.4 ###
- Fix: Security hardening.

### 1.0.3 ###
- Improvement: Compatibility with latest WordPress PHP_CodeSniffer rules.
- Fix: Setting page and after import link White Label compatible.
- Fix: Theme name on Options page is now White Label compatible.

### 1.0.2 ###
- Fix: Security Update.

### 1.0.1 ###
- Fix: PHP Notice in the Import functionality.

### 1.0.0 ###
- Initial release
