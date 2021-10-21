# Creating your own theme
1. Navigate to the toolkit folder and go to \modules\themeing\themes
2. Copy the default folder and rename it appropriately
3. Open your theme folder
4. Edit theme.json
- change the name property to your theme name
- change the author to you
- change the version to keep track (not technically required)

## Examples:
To change/add logos, you will need to save the files in the \modules\themeing\your_theme\

### Changing colors and fonts
**Under Development**

add to index.scss
```scss
:root {
  --blue-team: rgba(0, 183, 224, 1);
  --red-team: rgba(255, 82, 51, 1);
  --accent: rgba(241, 148, 60, 1);
  --text: rgba(242, 234, 213, 1);
  --background-color: rgb(5, 28, 44, 1);
  --primary-font-family: "Bebas Neue",Courier,monospace;
  --secondary-font-family: Arial;
  --logo-path: url(/pages/op-themeing/active/logo.png);
}
```

### Changing the ingame overlay
To change the team tag background
add to index.scss
```scss
.rcv-teams-ingame-gfx #tag-container {
  background-image: url(/pages/op-themeing/active/tag_background.png);
}
```

To change the score display background
add to index.scss
```scss
.rcv-teams-ingame-gfx #score-container {
  background-image: url(/pages/op-themeing/active/score_background.png);
}
```

### Changing caster lower thirds
add to index.scss
```scss
.rcv-casters {
  background-image: url(/pages/op-themeing/active/lowerthird_background.png);
}
```

### Changing logo in Champselect
Replace [...]\league-prod-toolkit-develop\modules\champselect-ui\src\assets\Logo_Itemania_2019.png

## Modifying GFX Themeing

### Themeing of components
Usually, all GFX elements are in the form of a web resource, that can be rendered by any web browser (especially the OBS/vMix integrated ones). Usually, they are consisting of HTML, JavaScript and CSS files.
All of those files are provided by the GFX provider per default. They may just represent a graphical visualisation that the maintainer of the GFX provider likes and that could be more or less fitting in a lot of scenarios.

### Global themeing overwrite
Usually you would want to set up one single theme that will then be used all across various GFX elements. This is where the global themeing overwrite comes into play. It allows you to specify one single CSS file, in which you can
overwrite all the styling information from the CSS file that is provided by the component, and adapt the looks to the specific needs.

### For GFX providers
To make this thing work, it's always important that you wrap your whole GFX component in a class (e.g. using an HTML div element) that is specific to your plugin and GFX (we recommend to use the plugin name). For plugins that describe multiple
GFX elements, also describe what it is.

Example: The plugin "league-gfx" offers the views "Post Game Gold Graph" and "Post Game Gold Comparison".

The "Post Game Gold Graph" would be wrapped with the class "league-gfx-post-gold-graph".
The "Post Game Gold Comparison" would be wrapped with the class "league-gfx-gold-comparison".

This allows to specifically only change one component in the global CSS.

### For theme creators
If you want to create a theme, there are a few tricks and tipps:
- use CSS variables to define and apply things like colours, margins, borders, etc. https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties
- use the wrapper class if you only want to style a specific component, but set all things globally that you want to have set globally (e.g. fonts, colours).