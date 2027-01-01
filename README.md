# Audatamosh

Browser databending tool. Image bytes are read as audio samples (U-law, A-law or 8-bit), run through effects (amplify, DC offset, echo, reverb, filter, wahwah, distortion, phaser, reverse, invert, noise) on the whole image or a selected range of the waveform, then written back as pixels. You can also play the image as sound, and turn the photo black and white or raise its contrast before it becomes sound.

The interface is styled on early 2000s desktop audio editors. Switch between a single large picture and a before and after view with the buttons at the top right, or press B.

Everything runs client-side in a single `index.html`. Open it locally or serve it with GitHub Pages.

Set in ABC Areal by Dinamo (https://abcdinamo.com/typefaces/areal). The font files are not in this repo; the page loads them from their own host and falls back to Arial.
