# Django Adapted

A user stylesheet in three colour schemes, each in three variants.

| Scheme | Auto | Dark | Light |
|---|---|---|---|
| Django Adapted: true black or white, with amber and red | `django-adapted/auto.css` | `django-adapted/dark.css` | `django-adapted/light.css` |
| Showtime: true black or white, with hot pink, gold and cyan | `showtime/auto.css` | `showtime/dark.css` | `showtime/light.css` |
| Original: the colours of the original themes | `django/wotan.css` | `django/django.css` | `django/broomhilda.css` |

Auto follows the system setting: dark or light.

All the rules are in `django/django.css`. Every other file imports it and sets
colour variables; `palette/` holds the greys the Django Adapted and Showtime files share.

The published addresses are listed on this repository's GitHub Pages site.

## Credit

The design is the work of **jimpalompa**. This is an adaptation of the Django,
Broomhilda and Wotan themes, written for another site. The type scale, spacing
and component looks are the original's, and so are the colours of the Original
scheme; the selectors were rewritten to fit different markup. The Django
Adapted and Showtime colours are new.

- Original themes: https://jimpalompa.github.io/ptp/
- Original source: https://github.com/jimpalompa/ptp

## Fonts

- [Inter](https://rsms.me/inter/) by Rasmus Andersson, SIL Open Font License 1.1
- [Material Icons](https://github.com/google/material-design-icons) by Google, Apache License 2.0

## Logo

The logo is set by one line at the top of `django/django.css`, for every scheme:

```css
--logo--image: url('https://example.invalid/logo.gif');
```

Replace the address with the address of the logo image.
