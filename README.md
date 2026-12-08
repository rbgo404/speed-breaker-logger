# Speed breaker logger

A single-page web app for phones that records a car's motion on every axis (acceleration with and without gravity, gyroscope rotation rate, orientation) plus GPS, with a big striped button to tag speed breakers. After each drive it commits the data to a GitHub repository.

**Open it on your phone:** https://rbgo404.github.io/speed-breaker-logger/ in Chrome on Android or Safari on iPhone. Tap **Start recording** and allow Motion and Location. The screen stays on while recording.

## Use it as an app

On iPhone, open the link in Safari and tap **Share › Add to Home Screen**; on Android, use **Install app** in Chrome's menu. It then opens full screen from its own icon and starts even without a connection. On iPhone the home-screen app keeps its own saved drives and access key, separate from Safari, so paste the key once more inside the app.

## Tagging a speed breaker

Press the yellow button as the front wheels go over the breaker. Space, Page Down, the arrow keys or a Bluetooth presenter clicker work too, and **Undo** removes the last tag. If you are driving, let a passenger tag or use a clicker.

After each tag the logger looks 5 s back and 2.5 s ahead for the strongest vertical jolt and moves the point back along the GPS track to where the bump happened, so your reaction time doesn't shift the location.

## Upload to GitHub

The logger uploads to `rbgo404/road-data` (branch `main`, folder `data`) by default, so each person only pastes an **access key** in **Push to GitHub** and taps **Save and test**. The key is a fine-grained personal access token with **Contents: Read and write** on that repository. It stays in the phone's browser and is sent only to GitHub.

Saving the key also uploads any drives already recorded on that phone. After that, each drive is committed when you tap **Stop**; drives recorded offline wait and upload when the connection returns. The repository, branch and folder can be changed under **Repository and upload settings**.

What lands in the data repository is described in its README.

## Notes

- Everything is in `index.html`: no build step, no dependencies.
- Motion sensors and GPS need HTTPS, which GitHub Pages provides.
- Drives are also kept in the phone's browser until you delete them, and can be exported as CSV or JSON.
