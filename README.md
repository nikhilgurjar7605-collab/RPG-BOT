# Hidden Frames — Photo Gallery

A lightweight, mobile-friendly photo gallery. Visitors enter a numeric access code (1, 2, 3, ...) to reveal its matching photo.

## Add your photos

1. Upload images into the `photos/` folder as `1.jpg`, `2.jpg`, `3.jpg`, etc.
2. Edit `photos.json` if you want different filenames, labels, or access numbers.
3. Commit the changes. Vercel will redeploy automatically when connected to this repository.

## Deploy on Vercel

Import this repository into Vercel. It is a static site; no build command is required and the output directory is the repository root.

## Privacy note

This starter version uses a public static JSON file. Numeric codes are a convenience gate, **not secure authentication**: anyone who knows or discovers an image URL may access it. Do not upload sensitive/private photos until server-side access control and private storage are added.
