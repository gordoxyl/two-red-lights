# Two red lights

A simple first person sniper game for the browser, made for Android phones. Enemies are human soldiers with a red light on each shoulder.

The whole game is one file, `index.html`. There is nothing to install or build.

## Controls

| Action | Phone | Computer |
|---|---|---|
| Move | Left thumb | W A S D |
| Look | Drag right thumb | Drag the mouse |
| Fire | Fire | F |
| Scope | Hold Aim | Hold E |
| Jump | Jump | Space |
| Slide | Slide | C |
| Reload | Reload | R |

Pressing Aim during a reload cancels it.

Walking straight forward is 1.5 times the base speed. Straight sideways and backwards are the base speed, and diagonals are in between. Slides follow the same rule and are quicker than walking in every direction. Enemies follow it too.

## Run it on your computer

Open `index.html` in a browser. You need to be online, because the page loads [Three.js](https://threejs.org) 0.150.1 from cdnjs and one font from Google Fonts.

## Enemy skins

There are four: Soldier, Red Blade, Blue Mask and Blonde Scout. They only change the look. Size, hit areas, movement and the two red shoulder lights are the same for all of them. To add one or change the mix, edit the `SKINS` list in `index.html`.

## Change the game

The settings are at the top of the script in `index.html`: number of enemies, magazine size, reload time, scope zoom and speed, walking speed, jump strength, slide speed and damage.
