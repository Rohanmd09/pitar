# PitAR

A browser-based prototype that translates hand gestures into simulated trading instructions using a webcam and MediaPipe hand tracking.

## Features

- Tracks hand landmarks and draws them over the camera feed.
- Uses gesture rules to estimate BUY/SELL direction, quantity and option type.
- Displays signals and records simulated orders in an on-screen log.
- Processes camera frames locally on the user’s device.

## Built with

HTML, CSS, JavaScript, MediaPipe Tasks Vision and WebAssembly.

## Try it

Serve the repository with a local web server, open the HTML page and click the demo’s start button. Allow camera access when prompted. An internet connection is required to load the model and dependencies.

