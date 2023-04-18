### Week 10, 11:
We are working on the 3D components and learning how to use Three.js in React via react-three-fiber library. Now that we have the core functionalities for Vicky's use case, we have also been doing some research on what other features we might be interested in building.

<img width="1284" alt="Strawberry" src="https://user-images.githubusercontent.com/66185997/232832589-bc7a5cdf-d5ef-46d3-a8c4-3157fa887019.png">


### Mar 9, 2023
* Added share component which led to QR code and passcode. 
* Added comment section (comment section only appears when there are pictures). 

### Mar 8, 2023
* Fixed mapping index issue
> Challenge: the caption and image are not correctly mapped. 
> Solution: Remove index, use uuid as key in the HTML tag.
* Added back to previous screen button
* Moved input to the center for better view on phone. 

### Mar 7, 2023
* Fixed infinite UseEffect issue: 
> Challenge: without useEffect, new data from RealTimeDB and Firease Storage will not be fully updated. However, with roomData inside [], it occurs infinite loop. 
> Solution: Wrap everything in onValue(roomRef, (snapshot) => { // content }

* Added delete photo and room function.
* Made the gallery an Art Board component
* Added Host room history. 
* Added art caption, and description.
* Added slideshow with LightGallery.

### Mar 4, 2023
* Styled dashboard.

### Mar 2, 2023
* Added Page not found (404).
* Added protected URLs so that unauthenticated users cannot access dashboard.
* Added QR Code to page (react-qr-code).
* Styled login page.

### Mar 1, 2023
* Added Page not found (404).
* Added protected URLs so that unauthenticated users cannot access dashboard.
* Added QR Code to page (react-qr-code).
* Merged new front-end interface for the landing page.

### Feb 24, 2023
* Added random code generator for passcode feature.
* Added "login with Google" function.

### Feb 23, 2023
* GitHub repo created. 
* Created React application with Firebase and Routes (react-router-dom) for navigation. 
* React hooks were applied. 

### Feb 28, 2023
* Added upload picture function (Firebase Storage).
* Added join room function (Firebase Storage + RealTime DB).
* Added GPS (react-geolocated).

### Feb 24, 2023
* Added random code generator for passcode feature.
* Added "login with Google" function.
* Handled slow Firebase API calls with Promise, caching, and loading screen. 

### Feb 23, 2023
* GitHub repo created. 
* Created React application with Firebase and Routes (react-router-dom) for navigation. 
* React hooks were applied. 
