# quebec-pixel-weather

Pixel-art pictures of Québec City, seen from Lévis, for a weather widget.

![Six examples: snow, summer, sunset, night, rain and dawn](preview.png)

The weather shown in the examples is made up.

## What is in `v1/`

| Files | What they are |
| --- | --- |
| `s/`, `m/`, `l/`, `w/` | Pictures for the small, medium, large and extra-wide sizes |
| `sky-<light>.png` | The sky |
| `city-<light>-<season>.png` | The city and the river, with a transparent sky |
| `cloud<0-2>-<light>.png` | Three clouds |
| `ferry-<light>.png` | The Lévis ferry |

- **Light:** `day`, `golden`, `dawn`, `dusk`, `twilight`, `night`, `cloudy`, `rain`, `snow`, `fog`, `nightwet`, `nightsnow`
- **Season:** `snow`, `bare`, `green`, `fall`

The widget loads these files by address, so renaming or deleting them breaks it. Making the repo private does too.

## Credits

Drawn with code by [Claude](https://claude.ai). Ideas came from [meteo-pixel-widget](https://github.com/AxelCorral/meteo-pixel-widget) and [meteo-montreal](https://github.com/huckydth-stack/meteo-montreal); none of their art or code is used here.
