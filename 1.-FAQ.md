## What Is Color Management, And Why Do We Need It?

When you've taken a picture, say from a beautiful Sunset, you want the picture, when viewing on a screen, or printed in a photo, look similar to what you saw yourself.
That this is not easy, is probably clear from personal experience.

Here are some problems color scientists and engineers have to deal with to recreate a constant color appearance between real life, and color reproductions:

- When rendering color on a display, a high correlated color temperature white point is used, with a temperature of approximately 5000 or 6500 Kelvin. When the image is recorded, ambient light conditions vary, depending on location, weather conditions, and time of day. Indoors, electric lights have typically correlated color temperatures in range from 2700 to 3500 Kelvin. Without color management, the images taken indoors will have a strong yellow cast, if not corrected.

- Spectral sensitivities of input devices, such as digital cameras and scanners, vary not only with the type of sensors being used, but also between sensors of a type. Also the color output of a device, such as a display or a printer, varies not only between the brand and type of devices, but even between devices of the same brand and type.

- It is also true that we not all see colors the same way: that is obvious in case with color deficient observers (about 10% for males, and 1% for females), but it also true for many with 'normal' color vision. The way our eyes process color varies with age, and health. It is even possible for people to see colors differently between their left and right eyes! In classical colorimetry this variation is ignored, and everyone is assumed to have the same color sensitivity, quantified though the definition of a _standard observer_, referred to as the CIE 1931 Standard Observer. Although very uncommon nowadays, spectral color management can improve color fidelity between different observers, with varying color vision capabilities.

Color management is the collection of tools used by device manufacturers, software developers (operating system and applications), and users, to assure that the color reproductions, either on paper on a screen, resemble the color appearance of an original color experience.

## What Is Spectral Color Management?

A spectral representation of color is defined by a spectral distribution (a _spectrum_, or _spectra_ in plural form) using an array of values over a wavelength range, as opposed to using three numbers, such as RGB, XYZ, or Lab values, which is a colorimetric representation of color. 
It is measured with a _spectrometer_ instead of a _colorimeter_.

In spectral color management spectral distributions are used to describe color all the way from an image capture or scan, to a color print or image viewed on a display.

Spectral color management improves color fidelity (_color same-ness_), by
- avoiding error-prone chromatic adaptation transformations,
- adjust rendered colors to localized viewing conditions,
- and optimize colors to non-standard observers, which we pretty much are all.

