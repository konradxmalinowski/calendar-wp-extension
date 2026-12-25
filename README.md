# Calendar Timer

WordPress plugin that shows a countdown to the next event. When the event starts, the timer moves to the following one without reloading the page.

One page can hold several countdowns, each for a different event.

## Installation

You need WordPress 5.0 and PHP 7.4 or newer.

1. Copy this repository to `wp-content/plugins/calendar-timer`
2. Turn the plugin on in the WordPress admin
3. Add an event under **Wydarzenia** and set its date in the sidebar

## Usage

Put the shortcode in a page, post or widget:

```
[calendar_countdown]
[calendar_countdown offset="1"]
```

The first one shows the nearest event, `offset="1"` the one after it, and so on.

## How it behaves

- When no upcoming event is left, events from past years move to the same date in the current year
- The request for the next event needs a nonce and is limited to 10 per minute for each IP address
- Event dates are saved only for users who may edit the post
- Without upcoming events the page shows "Brak nadchodzących wydarzeń"

The styles are inline, so to change them in a theme use `.calendar-countdown` and `.countdown-timer` with `!important`.

All code is in [`Calendar.php`](Calendar.php).

## License

[GPL v2](LICENSE)
