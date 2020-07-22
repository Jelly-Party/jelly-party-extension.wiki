# HTML5 Video API
It is straightforward to control video playback for HTML5 videos, using the following API calls:
- `video.play()`: Plays the video (and conveniently returns a promise once playback starts)
- `video.pause()`: Pauses the video (does not return a promise)
- `video.currentTime = number`: Jumps to the given time in milliseconds.

# Listening to playback events
Listening to playback events is similarly straightforward:
```js
video.addEventListener("play", () => console.log("Video has been played")
video.addEventListener("pause", () => console.log("Video has been paused")
video.addEventListener("seeking", () => console.log("Video seeking started")
```

# The problem
Calling `video.play()` will trigger the `EventListener` for `"play"`. If this `EventListener` is what is used to forward playback events to peers, one will get stuck in an infinite loop of playback events.

# One solution: Promise queue + resolving deferred promises in event listeners
After much contemplating and various approaches (dynamically adding and removing `EventListeners`, a counter for the number of events to skip etc.) I came up with a solution that I am happy with (for the moment).

Suppose the client receives the following playback commands:
1. `pause`
2. `seek`
3. `play`

Really, we want to ensure that these playback commands are played back in the exact order in which they have been received. If we dynamically add and remove event listeners or use an event counter (e.g. `noEventsToSkip`), we can quickly get entangled in difficult to debug race conditions.

What we want is to guarantee that `seek` only starts executing after `pause` has succeeded. However, since `pause` doesn't return a promise, we must somehow create one ourselves. My first approach was to simply `await` a short timeout. This is buggy! Way better is to create a deferred promise, that gets resolved in the `seek` event listener!

## The logic: Example for seek
```ts
const video = document.querySelector("video");
let skipNextEvent = false;
let deferredPromise;
const seek = async (time: number) => {
    skipNextEvent = true;
    deferredPromise = new DeferredPromise();
    video.currentTime = time;
    return deferredPromise;
};

video.addEventListener("seek", () => {
    if (skipNextEvent) {
        skipNextEvent = false;
        deferredPromise.resolve(); // seek is done!
        return;
    }
    notifyPeersAboutSeek();
})
```
Given this, we have *promisified* `seek`. We can do the same for `pause`. However, what happens if `seek` and `pause` execute at roughly the same time? `seek` might set `skipNextEvent` to `true`. Then `pause` might set `skipNextEvent` to `true` as well & then the `EventListeners` might execute. We then erroneously forward one of the two events to our peers. Not nice!

So the whole point of *promisifying* our functions is to enable us to add them to a Promise Queue! Essentially, this means that we wait for one promise to resolve, before we allow the next one to execute!

Ultimately, this all has to be wrapped in another layer of promises, because of the two-way-communication between the embedded `iFrame` and the root-`document`!