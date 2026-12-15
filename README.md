# Requirements
python>=3.12

pygame>=2.0

numpy>=1.17

pillow>=9.0

optional - lets the portrait find your eyes automatically so it can blink: mediapipe

### LIVING ASCII  -  a photo made of thousands of tiny characters that

### fly in, assemble into the picture, and react to your mouse cursor.

Install :  pip install -r requirements (pygame, numpy, pillow)

Run     :  python living_ascii.py                 (uses ./1.png)

           python living_ascii.py path/to/me.png  (any image you like)
           
           python living_ascii.py me.png --pick-eyes   (click the eyes yourself, saved for next time)

The portrait blinks by itself every few seconds. It finds the eyes by itself: saved clicks (me.eyes.json) -> MediaPipe face landmarks
(pip install mediapipe, optional) -> otherwise no blinking.

Controls :

    move mouse ........ characters get pushed away + swirl around the cursor
    left click ........ shock-wave burst
    hold right click .. pull characters toward the cursor (black-hole)
    mouse wheel ....... bigger / smaller influence radius
    R ................. replay the intro animation
    S ................. save a screenshot
    H ................. show / hide help text
    ESC / Q ........... quit
