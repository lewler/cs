# Django for Site

A user stylesheet in three variants.

| Variant | File | |
|---|---|---|
| Wotan | `django/wotan.css` | follows the system setting: dark or light |
| Django | `django/django.css` | dark |
| Broomhilda | `django/broomhilda.css` | light |

The published addresses are listed on this repository's GitHub Pages site.

## Credit

The design is the work of **jimpalompa**. This is an adaptation of the Django,
Broomhilda and Wotan themes, written for another site. The colours, type scale,
spacing and component looks are the original's; only the selectors were
rewritten to fit different markup.

- Original themes: https://jimpalompa.github.io/ptp/
- Original source: https://github.com/jimpalompa/ptp

## Fonts

- [Inter](https://rsms.me/inter/) by Rasmus Andersson, SIL Open Font License 1.1
- [Material Icons](https://github.com/google/material-design-icons) by Google, Apache License 2.0

## Logo

The logo is set by one line at the top of `django/django.css`:

```css
--logo--image: url('https://example.invalid/logo.gif');
```

Replace the address with the address of the logo image.
