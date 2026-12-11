# Profile maintenance

This repository displays an animated terminal introduction on the GitHub profile. Keep the root README minimal and use this document as a maintenance checklist.

## Updating the terminal

1. Update the animation using the existing dark emerald style and the displayed handle `ifxnash`.
2. Export an animated GIF named `terminal.gif` at the repository root.
3. Keep the relative image link in `README.md` and update its alternative text if the professional details change.
4. Preview the README on a feature branch before merging. Confirm the animation loops and the text is readable on desktop and mobile.

## Checking an exported GIF

With Python and Pillow installed, run from the repository root:

```sh
python -c "from PIL import Image; im = Image.open('terminal.gif'); print(im.format, im.size, im.n_frames); assert im.format == 'GIF' and im.n_frames > 1"
```

This checks the format and that the GIF contains multiple frames; visual preview is still required to verify timing and legibility.

## Publishing checklist

- Keep the repository public and named exactly `ifxnash26`, matching the GitHub account.
- Confirm `README.md` and `terminal.gif` are present on the default branch.
- Verify the rendered profile after merging.
- Never include client names, internal network details, credentials or proprietary configurations in public assets.
