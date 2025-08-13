# Vintage Movie Poster Generator

Create stunning vintage movie posters with customizable titles, taglines, and authentic period styling. This command generates detailed descriptions of classic movie posters that capture the golden age of cinema.

## Features

- 🎬 Multiple genre support (film noir, sci-fi, western, horror, romance, adventure)
- 🎨 Era-specific styling (1920s through 1960s)
- 🖼️ Various artistic styles (art deco, pulp, minimalist, illustrated)
- 🎭 Customizable cast and crew credits
- 🌈 Period-appropriate color schemes

## Usage

### Basic Example
```
/vintage-movie-poster-generator title="The Midnight Express"
```

### Full Example with All Options
```
/vintage-movie-poster-generator \
  title="Shadows in the Rain" \
  tagline="When darkness falls, love lights the way" \
  genre=film-noir \
  year=1940s \
  starring="Katherine Blake, Robert Sterling, Vincent Price" \
  director="Alfred Hitchway" \
  style=art-deco \
  color_scheme=monochrome
```

## Parameters

| Parameter | Required | Options | Description |
|-----------|----------|---------|-------------|
| title | Yes | Any text | The main movie title |
| tagline | No | Any text | Catchy subtitle or tagline |
| genre | No | film-noir, sci-fi, western, horror, romance, adventure | Film genre for styling |
| year | No | 1920s, 1930s, 1940s, 1950s, 1960s | Era to emulate |
| starring | No | Comma-separated names | Lead actors |
| director | No | Any text | Director's name |
| style | No | art-deco, pulp, minimalist, illustrated | Visual style |
| color_scheme | No | sepia, technicolor, monochrome, vibrant | Color palette |

## Example Outputs

### Film Noir (1940s)
```
title="City of Shadows" genre=film-noir year=1940s
```
Creates a high-contrast black and white poster with:
- Bold angular typography
- Dramatic shadows and venetian blind effects
- Silhouettes of mysterious figures
- Art deco architectural elements

### Sci-Fi B-Movie (1950s)
```
title="Invasion from Beyond" genre=sci-fi year=1950s style=pulp
```
Generates a vibrant pulp-style poster featuring:
- Sensational 3D lettering
- Bright technicolor palette
- Flying saucers and ray guns
- Terrified crowds and alien creatures
- "See it in SPECTACULAR COLOR!" text

### Western (1960s)
```
title="Gunslinger's Revenge" genre=western year=1960s
```
Produces a classic western poster with:
- Wood-type inspired lettering
- Dusty desert color palette
- Dramatic horseback silhouettes
- Wanted poster elements
- Weathered paper texture

## Tips for Best Results

1. **Match genre to era**: Film noir works best with 1940s, sci-fi with 1950s
2. **Use period-appropriate names**: Consider names popular in your chosen era
3. **Keep taglines punchy**: Short, dramatic taglines work best
4. **Combine compatible styles**: Art deco + film noir, pulp + sci-fi

## Installation

This command requires the [Commands.com](https://commands.com) platform. Simply import it to your workspace and start creating vintage movie posters!

## License

MIT License - feel free to use and modify as needed.

---

Created with ❤️ for movie poster enthusiasts and vintage design lovers.