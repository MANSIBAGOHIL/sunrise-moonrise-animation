# sunrise-moonrise-animation
A responsive landscape animation that transitions between sunrise and moonrise purely on HTML and CSS:) You can play around and have fun!

## Technologies

- `HTML5`
- `CSS3`
- CSS keyframe animations
- CSS transforms and transitions
- Responsive design

## Features

- Animates a complete day-to-night cycle every 20 seconds
- Moves the sun and moon across the sky at different stages of the cycle
- Changes the colors of the sky, mountains, ground, house, trees, clouds, and windows
- Displays sunrise and moonrise labels at the appropriate times
- Shows twinkling stars and glowing fireflies during nighttime
- Includes an animated cat with blinking eyes and a moving segmented tail
- Uses only HTML and CSS with no JavaScript or external libraries
- Adapts the house, trees, and cat for smaller screens
- Pauses animations when reduced motion is enabled in the user's system settings

## Animation Details

The project uses a shared CSS variable to synchronize the scene:

```css
:root {
  --cycle: 20s;
}
```

Individual `@keyframes` animations control:

- Sky and landscape color transitions
- Sun and moon movement
- Daytime and nighttime visibility
- Star twinkling
- Firefly movement and glow
- Cat blinking and tail movement
- Window illumination

## Project Structure

```text
.
├── sunrise-moonrise-animation.html
└── README.md
```

All HTML and CSS are included in one file, so no additional assets or dependencies are required.

## Running the Project

1. Download or clone the repository.
2. Open `sunrise-moonrise-animation.html` in a modern web browser.

You can also run it in Visual Studio Code using the Live Server extension:

1. Open the project folder in Visual Studio Code.
2. Right-click `sunrise-moonrise-animation.html`.
3. Select **Open with Live Server**.

## Customization

### Change the animation speed

Update the cycle duration:

```css
:root {
  --cycle: 20s;
}
```

A smaller value makes the cycle faster, while a larger value makes it slower.

### Change the cat's eye size

Update the shared eye dimensions:

```css
.cat-eye {
  width: 6px;
  height: 8px;
}
```

To customize each eye separately, change `.cat-eye.left` and `.cat-eye.right`.

### Change element placement

Most objects use absolute positioning. Their placement can be adjusted using properties such as `left`, `right`, `top`, and `bottom` in the corresponding CSS class.

## What I Learned

- How to coordinate multiple animations through one shared timing variable
- How to create landscape objects and character shapes using CSS
- How to control day and night visibility without JavaScript
- How stacking order with `z-index` affects overlapping elements
- How to create responsive animated scenes with media queries
- How to support users who prefer reduced motion

## Possible Improvements

- Add optional controls to pause or change the animation speed
- Add more daytime details such as butterflies or birds
- Add weather variations such as rain, snow, or clouds
- Add subtle movement to the trees and clouds

## Preview

https://github.com/user-attachments/assets/ffdf5f26-4388-49e3-af9e-d2244fab1c84

## Contributor

Mansiba Gohil
