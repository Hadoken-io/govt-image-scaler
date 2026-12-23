# Photo and Signature Fixer

## Introduction

Most online government exam applications ask candidates to upload a photo and signature that follow set rules. Photo and Signature Fixer is a small web app that prepares these files in the browser.

## Problem statement

Each exam can specify its own dimensions, file format and size range. An image straight from a phone camera often doesn't match them, so the upload is rejected. Fixing it by hand usually means using an image editor or several websites, and some of those require uploading personal images to a server.

## How it solves the problem

- Resizes and crops the image to the required dimensions.
- Adjusts the file size to fit the minimum and maximum limits.
- Shows the final file before download.
- Keeps the image on the user's device.

## How it works

1. The user selects photo or signature.
2. The user enters the limits from the official notice.
3. The user uploads an image, then zooms and positions the crop.
4. The app redraws the image at the required dimensions and compresses it to JPG.
5. The user checks the preview and downloads the file.

## Technology used

HTML, CSS, JavaScript and the Canvas API.

## Limitations

Enlarged images may look blurry, only JPG output is supported, and a portal may still reject a file for reasons such as background colour or face position.
