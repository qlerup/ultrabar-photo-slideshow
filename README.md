# Photo Slideshow for UltraBar

Place Photo Slideshow on a CB01 Core home screen in UltraBar Studio 0.52.84 or later. Open the placed widget's settings, choose Photos, select local JPEG, PNG or WebP files, then deploy. Add more photos or remove individual pictures from the list at any time and deploy again.

Each card has its own album of up to 31 pictures. Core displays one picture edge to edge, cropping around the center to fill the card. The next picture appears after six seconds. One picture stays on screen. An empty album is black. Both large and small cards are supported on LineOS 1.0.9.

Studio resizes copies of the photos for the display and sends them to Core locally. The source photos stay on your computer. The widget is a declarative package in widget.json and requires no build step.
