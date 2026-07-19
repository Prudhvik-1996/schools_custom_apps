# Schools Custom Android TWA Apps (macOS)

This directory contains the Bubblewrap Android TWA project source directories for each branded school app.

---

## Directory Structure

```
schools_custom_apps/
├── akshara/      # Akshara Group Of Schools TWA project
└── oaktree/      # Oaktree The Fusion School TWA project
```

---

## Rebuilding & Packaging an App on macOS

To build and sign an app bundle (`.aab`) for Google Play Store on macOS:

### 1. Akshara TWA
```bash
cd ~/Documents/Projects/schools_custom_apps/akshara
bubblewrap build --skipPwaValidation
# Keystore password: epsilon
# Key password:      epsilon
```
Output bundle: `~/Documents/Projects/schools_custom_apps/akshara/app-release-bundle.aab`

### 2. Oaktree TWA
```bash
cd ~/Documents/Projects/schools_custom_apps/oaktree
bubblewrap build --skipPwaValidation
# Keystore password: epsilon
# Key password:      epsilon
```
Output bundle: `~/Documents/Projects/schools_custom_apps/oaktree/app-release-bundle.aab`

---

## TWA Configuration Files

The source configuration of each TWA is defined in `twa-manifest.json` inside each project folder.
Canonical backup copies of `twa-manifest.json` and signing key credentials are mirrored in `schoolsgo-web/app_configs/<school>/`.

For complete build and deployment documentation, see:
* [Akshara Deployment Guide](file:///Users/prudhvikchirunomula/Documents/Projects/schoolsgo-web/app_configs/akshara/akshara_build_deployment_guide.md)
* [Oaktree Deployment Guide](file:///Users/prudhvikchirunomula/Documents/Projects/schoolsgo-web/app_configs/oaktree/oaktree_build_deployment_guide.md)
