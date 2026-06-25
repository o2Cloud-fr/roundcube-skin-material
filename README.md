# o2cloud_login_material — Material 🔵

A **Material/Google-inspired** login skin for RoundCube Webmail. Flat design, floating labels, Roboto typography, and an automatic light/dark switch that follows the visitor's system preference — only the login page changes, the rest of your webmail keeps the standard **Elastic** look and feel.

![Démo](https://img.shields.io/badge/Démo-en%20ligne-1a73e8?style=for-the-badge) ← [Voir la démo](https://o2cloud.fr/demos/demo-material.html)

## ✨ Features

- **Material Design aesthetic** : flat, no gradients, generous rounded corners, elevation shadow
- **Automatic light/dark mode** : follows `prefers-color-scheme`, no toggle needed
- **Floating labels** : classic Material "outlined" field behavior (label moves above the border on focus/fill)
- **Roboto + Material Symbols** typography/iconography, loaded from Google Fonts
- **Show/hide password** toggle
- **Chrome autofill fix** : no more yellow background on autofilled fields
- **Fully responsive**
- **Zero impact on the rest of the webmail** : only the login page is touched
- **No build step** : plain CSS + vanilla JS, just drop the folder in and go

## 🚀 Installation

### Prerequisites

- RoundCube Webmail ≥ 1.6 (skin inheritance via `meta.json` `extends` requires this)
- The **Elastic** skin must remain installed (this skin extends it, it does not replace it)
- Outbound HTTPS access from the server (Google Fonts CDN)

### Quick install

```bash
# 1. Extract the skin into RoundCube's skins/ directory
unzip o2cloud_login_material.zip -d /var/www/roundcube/skins/

# 2. Fix ownership/permissions
chown -R www-data:www-data /var/www/roundcube/skins/o2cloud_login_material

# 3. Activate it in config.inc.php
echo "\$config['skin'] = 'o2cloud_login_material';" >> /var/www/roundcube/config/config.inc.php

# 4. Clear RoundCube's compiled-template cache
rm -rf /var/www/roundcube/temp/*
```

Hard-refresh your browser (Ctrl+Shift+R) and you're done.

---

## ⚙️ Customization

All visual settings are CSS variables at the top of `styles/login.css` :

```css
:root {
    --mdl-primary: #1a73e8;
    --mdl-bg: #ffffff;
    --mdl-card-bg: #ffffff;
    --mdl-radius-card: 28px;
}

@media (prefers-color-scheme: dark) {
    :root {
        --mdl-bg: #202124;
        --mdl-card-bg: #2d2e30;
        --mdl-primary: #8ab4f8;
    }
}
```

Dark mode is **automatic** — it follows the visitor's OS/browser setting, there is nothing to configure.

Welcome text and field labels are set in `scripts/login.js`, function `init()`.

---

## 📁 File structure

| Path | Description |
|---|---|
| `meta.json` | Skin declaration — `"extends": "elastic"` |
| `templates/login.html` | Login page template (overrides Elastic's, adds our CSS/JS) |
| `styles/login.css` | All visual styling, scoped to `body.task-login` |
| `scripts/login.js` | Builds the floating-label fields — never touches auth logic |

No other file is provided or modified: every other page of RoundCube keeps rendering through the standard Elastic skin.

---

## 🔍 Troubleshooting

**Page doesn't change after install**
```bash
grep "skin" config/config.inc.php   # must show $config['skin'] = 'o2cloud_login_material';
rm -rf temp/*                       # clear compiled-template cache
```
Then hard-refresh (Ctrl+Shift+R).

**CSS/JS return 404**
Don't prefix asset paths with the skin folder name — RoundCube already resolves root-relative paths against the active skin folder.

**The password field shows no floating label / no eye icon**
The field is selected by `name="_pass"` (not by a hardcoded `id`), since RoundCube's actual field ID can be `rcmloginpass` or `rcmloginpwd` depending on version/config. If a future RoundCube release renames the `name` attribute itself, update the selector in `scripts/login.js`.

**Label text appears above the field, breaking the floating-label look**
Make sure `td.title` cells are not forced back to `display: block` by another rule with higher priority — they must stay hidden (RoundCube hides them natively); our own floating `<label>` (built by `login.js`) is the one actually shown.

**Dark mode doesn't seem to apply**
It follows the *browser's* color scheme, not RoundCube's own dark-mode setting. Check your OS/browser dark mode setting, not RoundCube's preferences.

---

## 🛠️ Technical details

- **Skin inheritance** : declared via `"extends": "elastic"` in `meta.json`. Only `templates/login.html` is overridden — everything else is inherited from Elastic, including future core updates.
- **Floating labels** : implemented with the classic CSS technique (`input:not(:placeholder-shown) + label`), no JS framework involved.
- **Field selection** : by `name` attribute rather than `id`, for robustness across RoundCube versions/configs.
- **No authentication logic is touched** : the script only wraps RoundCube's own `<input>` elements with decorative markup; the real fields stay in the form and submit exactly as before.
- **No build step** : plain CSS + vanilla JS. Roboto and Material Symbols are loaded from Google Fonts' public CDN.

---

## ⚠️ Security notes

- This skin contains no credentials and no server-side code — pure front-end (CSS/JS) layered on top of RoundCube's own login form.
- It depends on the Google Fonts CDN. For air-gapped or high-security environments, self-host the fonts and update the `<link>` tags in `templates/login.html`.
- Always review third-party skins before deploying to production.

---

## 📄 Changelog

| Version | Date | Changes |
|---|---|---|
| v1.0.0 | June 2026 | Initial release — Material flat design, automatic light/dark mode, floating labels, Chrome autofill fix, fixed vertical centering, fixed logo alignment |

---

## 🤝 Contributing

1. Fork the project
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -m 'Add my feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License. See the `LICENSE` file for details.

## 👤 Author

**o2Cloud**
- GitHub: [@o2Cloud-fr](https://github.com/o2Cloud-fr)
- Email: github@o2cloud.fr

---

[![RoundCube](https://img.shields.io/badge/RoundCube-%E2%89%A5%201.6-1a82e2?style=for-the-badge)](https://roundcube.net)
[![Elastic skin required](https://img.shields.io/badge/Requires-Elastic%20skin-1a73e8?style=for-the-badge)](https://github.com/roundcube/roundcubemail)
[![Material Design](https://img.shields.io/badge/Style-Material%20Design-4285F4?style=for-the-badge&logo=materialdesign&logoColor=white)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

---

⭐ **If this skin helps you, feel free to give it a star!**

> **Note**: This skin only replaces the RoundCube login page. It does not modify authentication logic, account data, or any other part of the webmail.
