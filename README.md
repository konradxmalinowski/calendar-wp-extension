<h1 align="center">Calendar Timer — WordPress Countdown Plugin</h1>
<p align="center">
  <img src="https://img.shields.io/badge/WordPress-5.0+-21759B?logo=wordpress&logoColor=white" alt="WordPress 5.0+">
  <img src="https://img.shields.io/badge/PHP-7.4+-777BB4?logo=php&logoColor=white" alt="PHP 7.4+">
  <img src="https://img.shields.io/badge/version-1.5-orange" alt="Version 1.5">
  <img src="https://img.shields.io/badge/license-GPL_v2.0-blue" alt="License GPL v2.0">
</p>
<p align="center">
  A lightweight WordPress plugin that displays AJAX-powered countdown timers to upcoming events, with multi-shortcode support and automatic year rollover.
</p>

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Requirements](#requirements)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Customization](#customization)
- [Security](#security)
- [Troubleshooting](#troubleshooting)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [Changelog](#changelog)
- [License](#license)

---

## Overview

Calendar Timer adds a custom `Wydarzenia` (Events) post type to WordPress and exposes a `[calendar_countdown]` shortcode that renders a live countdown to the nearest upcoming event. When an event expires the timer automatically advances to the next one; when all events in a year have passed they roll over to the following year.

---

## Features

- **Smart countdown** — always targets the next upcoming event and switches automatically when one ends
- **Multiple shortcodes** — place any number of `[calendar_countdown]` instances on the same page with independent offset support
- **Automatic year rollover** — past events advance to the same date next year with no manual intervention
- **AJAX updates** — real-time refresh without full page reloads
- **Responsive UI** — mobile-friendly layout with smooth CSS animations
- **Security hardened** — nonce verification, rate limiting, input sanitization, and XSS/SQL injection protection out of the box

---

## Requirements

| Requirement | Minimum version |
|---|---|
| WordPress | 5.0 |
| PHP | 7.4 |
| Browser | Any modern browser with JavaScript enabled |

---

## Getting Started

### 1. Install the plugin

Upload the `calendar-timer` folder to `/wp-content/plugins/`, then activate it via **Plugins → Installed Plugins** in the WordPress admin.

```bash
# Alternative: wp-cli
wp plugin install calendar-timer --activate
```

### 2. Create an event

1. In the WordPress admin sidebar open **Wydarzenia → Add New**.
2. Set a title and pick a date/time in the sidebar datetime picker.
3. Publish the post.

### 3. Add the shortcode

Paste the shortcode into any page, post, or widget:

```
[calendar_countdown]
```

The countdown to your nearest upcoming event will render immediately.

---

## Usage

### Basic countdown

```
[calendar_countdown]
```

Displays a countdown to the first upcoming event.

### Multiple countdowns with offset

Use the `offset` attribute to target a specific event by position (zero-indexed):

```
[calendar_countdown offset="0"]  <!-- nearest event  -->
[calendar_countdown offset="1"]  <!-- second event   -->
[calendar_countdown offset="2"]  <!-- third event    -->
```

Shortcodes without an explicit `offset` all target the same nearest event.

### JavaScript hook

Listen for the custom event fired each time the timer loads new data:

```javascript
document.addEventListener('calendar_event_loaded', function (e) {
  console.log('Event loaded:', e.detail);
});
```

---

## Customization

The plugin outputs standard CSS classes you can override in your theme stylesheet:

```css
/* Wrapper */
.calendar-countdown { }

/* Event title */
.calendar-countdown h3 { }

/* Timer digits */
.countdown-timer { }
```

---

## Security

| Control | Implementation |
|---|---|
| CSRF protection | WordPress nonce on every AJAX request |
| Capability checks | `current_user_can()` before any write operation |
| Input handling | `sanitize_*` / `esc_*` functions throughout |
| Rate limiting | Max 10 AJAX requests per minute per IP |
| SQL safety | All queries use the WordPress `$wpdb` prepared-statement API |

---

## Troubleshooting

**"Brak nadchodzących wydarzeń" is displayed**  
No events with a future date exist. Create or update an event in **Wydarzenia → Add New**.

**Countdown stops updating**  
Open the browser console and check for JavaScript errors. Confirm the page has no plugin conflicts blocking AJAX.

**Event doesn't appear after publishing**  
Verify the datetime picker in the event sidebar has a value saved. Draft events are excluded from queries.

**Enable debug logging**

```php
// wp-config.php
define( 'WP_DEBUG',     true );
define( 'WP_DEBUG_LOG', true );
```

Logs are written to `wp-content/debug.log`.

---

## Project Structure

```
calendar-timer/
├── Calendar.php    # Plugin bootstrap, post type registration, shortcode, AJAX handlers
└── .gitignore
```

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m "Add my feature"`
4. Push the branch: `git push origin feature/my-feature`
5. Open a Pull Request

**Local setup:** clone the repo into `/wp-content/plugins/` of a local WordPress install (e.g. [wp-env](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-env/) or LocalWP), activate the plugin, and test against PHP 7.4+.

---

## Changelog

### 1.5
- Added multi-shortcode support with `offset` attribute
- Added nonce verification and per-IP rate limiting
- Improved countdown UI and mobile responsiveness
- Automatic event switching when a countdown reaches zero

### 1.0
- Initial release with basic countdown functionality

---

## License

Released under the **GNU General Public License v2.0**. Because WordPress core is GPL v2.0, all plugins distributed through the WordPress ecosystem must be GPL-compatible. You are free to use, modify, and redistribute this plugin under the same terms.

See [`LICENSE`](LICENSE) or [gnu.org/licenses/gpl-2.0.html](https://www.gnu.org/licenses/gpl-2.0.html) for the full text.

---

**Author:** [Konrad Malinowski](https://github.com/konradxmalinowski)
