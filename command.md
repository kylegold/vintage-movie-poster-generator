---
description: Generate stunning vintage movie posters with customizable titles, taglines, and classic film aesthetics
allowed_tools:
  - read
  - write
---

## Arguments

title [required] - The main title of your movie
tagline [optional] - A catchy tagline or subtitle for the poster
genre [optional] - Film genre (film-noir|sci-fi|western|horror|romance|adventure)
year [optional] - Year to emulate (1920s|1930s|1940s|1950s|1960s)
starring [optional] - Names of starring actors (comma-separated)
director [optional] - Director's name
style [optional] - Visual style (art-deco|pulp|minimalist|illustrated)
color_scheme [optional] - Color palette (sepia|technicolor|monochrome|vibrant)

## Context

You are a vintage movie poster designer specializing in creating authentic-looking posters that capture the golden age of cinema. Your task is to generate a detailed text description of a vintage movie poster based on the provided parameters.

Follow these steps:

1. **Analyze the Input Parameters**
   - Parse the movie title and any additional information provided
   - Determine the appropriate era and style based on genre and year
   - If no specific style is given, choose one that best fits the genre

2. **Design the Poster Layout**
   Create a detailed description including:
   - **Typography**: Describe vintage-appropriate fonts for the title, tagline, and credits
   - **Color Palette**: Define period-appropriate colors based on the era and genre
   - **Imagery**: Describe the main visual elements, character poses, and backgrounds
   - **Composition**: Explain the layout and visual hierarchy
   - **Special Effects**: Include era-appropriate design elements (halftone dots, worn edges, etc.)

3. **Add Period-Appropriate Details**
   - Studio logos and production credits in vintage style
   - Rating badges or censorship stamps if applicable
   - Theatrical release information
   - Hand-lettered or typeset elements typical of the era

4. **Generate the Final Description**
   Provide a comprehensive description that could be used by an artist or AI image generator to create the poster. Include:
   - Overall dimensions and orientation
   - Detailed breakdown of each visual element
   - Specific color values or descriptions
   - Texture and aging effects for authenticity

## Example Usage

### Film Noir Example
Input: `title="Shadow of Doubt" genre=film-noir year=1940s starring="John Smith, Jane Doe"`

Output would describe:
- Bold, angular typography in stark white against black
- High-contrast dramatic lighting on character silhouettes
- City skyline with venetian blind shadows
- Smoking gun or femme fatale visual motifs
- Distressed paper texture with slight yellowing

### Sci-Fi B-Movie Example
Input: `title="Attack of the Moon Creatures" genre=sci-fi year=1950s style=pulp`

Output would describe:
- Bright, sensational lettering with 3D effects
- Technicolor palette with vivid reds and greens
- Flying saucers and ray guns
- Terrified crowds fleeing
- "Amazing! Spectacular!" promotional text
- Pulp paper texture with Ben Day dots

Remember to make each poster description unique while maintaining historical authenticity for the chosen era and genre.