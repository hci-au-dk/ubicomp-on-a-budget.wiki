## Hack day one

**Friday the 14th of December 2018, 12.00 - 15.00 in the iRoom**

**Participants: Licinio Roque, Joao Marcelo, Nathalie Alexandra Bressa, Troels Rasmussen, David Ledo, Cristian Remy, Sarah-Kristin Thiel, Jens Emil Grønbæk, Henrik Korsgaard**

_Feel free to add if you feel something is missing_

### Agenda
1. Short iteration of the purpose
2. Brief presentation of the community principles
3. Discussion on the format and outcome
4. Demo of the office sign
5. Ideation round
6. Hack: Sensor input (Camera Vision, Audio, Gyroscope)
7. Demos

### Ideation and activities
(see whiteboard image below)
1. Motion detection using the camera in the Samsung tablets.
2. Activity visualisation based on interactions with/on the tablet/distributed apps.
3. A message that follow you around the hallway -- building blocks for realising that.
4. Building dystopian stuff as a resilience tactic.
5. Support manipulation of distributed objects / visualisations.
6. Exhibit hall mode for the distributed displays.
7. Harry Potter photos on the door sign tablets (Moodstrates).
8. DeamonStrates (?).
9. Integrating the office sign with different calendar APIs.
10. Polling feature for your door-sign: "What cake should I bake next?"
11. Intruding portraits (based on the Harry Potter photos).
12. Shouting GIFs when gyroscope is activated (to prevent theft).

We voted on each idea (see whiteboard below) and crystallised the selected ideas into focus areas and tasks. The participants worked on:

1. GIF play on touch [Jens Emil Grønbæk]
2. Motion Detection [Troels Rasmussen & Henrik Korsgaard]
3. Audio output based on gyroscope [David Ledo, Nathalie Alexandra Bressa, Sarah-Kristin Thiel]
4. Record fun videos (for the Harry Potter feature) [Licinio Roque & Jens Emil Grønbæk]
5. Detect audio with microphone [Joao Marcelo]

### Status
Following is a brief summary of the status of the individual components developed from the list above:

#### GIF play on touch
We want our profile pictures on the office signs to come alive like the portraits in Harry Potter.
We also want them to be interactive and attract the attention of passersby.
The minimal prototype idea was to have them play a looping GIF and then play a different one on touch.
The next steps are to integrate other sensor-based / implicit ways of triggering different GIFs. This includes the below ideas that will eventually be integrated as different trigger events, eliciting different responses.
[Demo webstrate (where it is integrated into an office sign)](https://proxemics.cs.au.dk/popular-jellyfish-52/)

#### Motion detection
We want to detect movement in front of the tablet/office-sign. Ideally, we want to identify when a) people pass by, b) direction of movement, and c) if people stop and look at the tablet.

We use [OpenCV.js](https://docs.opencv.org/3.4/d0/d84/tutorial_js_usage.html) to capture and analyse the HTML5 video. For a) and b) we need to capture video, subtract background and analyse (the bottom 10%) of the image for whitespace. For c) it might be necessary to do [face recognition](https://docs.opencv.org/3.4/df/d6c/tutorial_js_face_detection_camera.html). 

Status:
1. HTML5 video capture [√]
2. OpenCV.js stream capture [√]
3. Background subtraction [√]
4. Reduce image to bottom 10% []
5. Analyse for horizontal movement []
6. Emit window events on movement (left, right, stopped) []
7. Recognise facing front []
8. Performance test on Samsung tablet []
9. Improve load of OpenCV.js []

[Demo webstrate](https://proxemics.cs.au.dk/office-sign-cv-module/)

#### Gyroscope data integration
Issue: We need to check if the tablets can be updated to capture data.
[Demo webstrate](https://proxemics.cs.au.dk/david-playground/)

#### Detect audio input
[Trigger based on noise threshold event](https://proxemics.cs.au.dk/joaobelo/)


### Pictures
![Whiteboard image](https://github.com/hci-au-dk/ubicomp-on-a-budget/blob/master/hack-sessions/pictures/DSC_0135.JPG)
![Group photo](https://github.com/hci-au-dk/ubicomp-on-a-budget/blob/master/hack-sessions/pictures/MVIMG_20181214_125708.jpg)
