---
title: "Installing Ultimate Multisite"
sidebar_position: 12
---

# Installing Ultimate Multisite

:::note
This tutorial assumes you already have WordPress Multisite installed and configured. To learn how, check out [this tutorial](https://www.wpbeginner.com/glossary/multisite/) by WP Beginner.
:::

## Installing the Plugin

Ultimate Multisite is available for free on [WordPress.org](https://wordpress.org/plugins/ultimate-multisite/).

:::tip
Want to try it first? From the plugin page on WordPress.org, you can open a live WordPress Playground preview of Ultimate Multisite before installing it. The preview site is temporary, so it isn't suited to testing live payments, email or custom domains.
:::

From your **Network Admin Dashboard**, go to **Plugins → Add New Plugin**.

![Network Admin Add New Plugin page](/img/installation/add-new-plugin.png)

Search for **"Ultimate Multisite"** (with quotes for an exact match) and it will appear as the first result. Click **Install Now**.

![Search results showing Ultimate Multisite](/img/installation/search-ultimate-multisite.png)

Once installed, click **Network Activate** to activate the plugin across your entire network.

![Plugin installed with Network Activate button](/img/installation/plugin-installed.png)

After activation, you'll be automatically redirected to the Setup Wizard.

![Plugin activated and redirected to wizard](/img/installation/plugin-activated.png)

## Setup Wizard

The Setup Wizard will guide you through configuring Ultimate Multisite in about 10 minutes.

### Welcome

Click **Get Started** to begin.

![Setup Wizard welcome screen](/img/installation/wizard-welcome.png)

### Pre-install Checks

This step checks your system information and WordPress installation to make sure it meets Ultimate Multisite's requirements. If everything looks good, click **Go to the Next Step**.

![Pre-install checks showing system requirements](/img/installation/wizard-pre-install-checks.png)

:::note Network Activate button (v2.6.1+)
If Ultimate Multisite was installed but **not yet network-activated** — for example, if you clicked **Activate** (single-site) instead of **Network Activate** from the network plugins screen — the Pre-install Checks step will detect this and display a **Network Activate** button.

Clicking **Network Activate** activates the plugin across your entire multisite network automatically. Once activated, the wizard continues normally to the installation step. You do not need to leave the wizard to fix the activation state.
:::

### Installation

The installer will create the necessary database tables and install the `sunrise.php` file that Ultimate Multisite needs to function. Click **Install** to proceed.

![Installation step showing database tables and sunrise.php](/img/installation/wizard-installation.png)

### Recommended Plugins

The wizard offers to install recommended plugins. If one cannot be installed, the wizard (2.22.0+) names it in a notice and shows a **Continue anyway** button, so you can finish setup without it and install the plugin manually later.

### Your Company

Fill in your company information and set your default currency. This information will be used throughout your WaaS platform. Click **Continue** when done.

![Your Company configuration step](/img/installation/wizard-your-company.png)

### Default Content

This step lets you install predefined templates, products, and other starter content. This is a great way to get familiar with Ultimate Multisite's features. Click **Install** to add the default content, or skip this step if you prefer to start from scratch.

![Default content installation step](/img/installation/wizard-default-content.png)

### Recommended Plugins

Optionally install recommended companion plugins. Click **Install** and each selected plugin is installed and activated in one step. You can also skip to continue.

![Recommended plugins step](/img/installation/wizard-recommended-plugins.png)

### Ready!

That's it! Your Ultimate Multisite installation is complete. You can now start building your Website as a Service platform from the **Network Admin Dashboard**.

![Setup complete - Ready screen](/img/installation/wizard-ready.png)

![Network Admin Dashboard with Ultimate Multisite active](/img/installation/network-dashboard.png)

Go ahead and have some fun!
