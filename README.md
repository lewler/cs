# Django Adapted

A user stylesheet in two color schemes, each in three variants.

| Scheme | Auto | Dark | Light |
|---|---|---|---|
| Django Adapted: true black or soft white, with amber and red | `django-adapted/auto.css` | `django-adapted/dark.css` | `django-adapted/light.css` |
| Showtime: true black or soft white, with hot pink, orange and cyan | `showtime/auto.css` | `showtime/dark.css` | `showtime/light.css` |

Auto follows the system setting: dark or light.

All the rules are in `django/django.css`. Every other file imports it and sets
color variables; `palette/` holds the greys the two schemes share.

`django/` also keeps the original themes' colors for reference: `django.css`
by itself is the dark one, `broomhilda.css` the light one and `wotan.css` follows
the system setting.

The published addresses are listed on this repository's GitHub Pages site.

## Speciality variants

Schemes made for an occasion. They add decoration on top of the colors (a
display font, animation, ornaments), so they can be over the top and are not
meant for everyday use.

| Scheme | Auto | Dark | Light |
|---|---|---|---|
| Christmas: evergreen black or snow white, with red, gold and falling snow | `christmas/auto.css` | `christmas/dark.css` | `christmas/light.css` |

The decorations are in `christmas/festive.css`, which the dark and light files
import.

## Credit

The design is the work of **jimpalompa**. This is an adaptation of the Django,
Broomhilda and Wotan themes, written for another site. The type scale, spacing
and component looks are the original's; the selectors were rewritten to fit
different markup, and the colors of the two schemes are new.

- Original themes: https://jimpalompa.github.io/ptp/
- Original source: https://github.com/jimpalompa/ptp

## Fonts

- [Inter](https://rsms.me/inter/) by Rasmus Andersson, SIL Open Font License 1.1
- [Material Icons](https://github.com/google/material-design-icons) by Google, Apache License 2.0
- [Mountains of Christmas](https://fonts.google.com/specimen/Mountains+of+Christmas) by Tart Workshop, Apache License 2.0 (Christmas scheme only)

## Logo

The logo is set at the top of `django/django.css`, for every scheme:

```css
--logo--image: url('https://example.invalid/logo.gif');
--logo--size: 96px;
--logo--ratio: 200 / 219;
```

Replace the address with the address of the logo image, and the ratio with the
image's width / height in pixels. The size is the height it is shown at.
