### Week 14:
After much struggle, Nhi has had a working setting menu for the slideshow which gives the host the ability to manipulate slide add-ons. This `settingModal` will feed all states into `/slideshow` route and adjust the slide content accordingly.
![Screenshot 2023-05-15 at 9 23 57 PM](https://github.com/AugustanaCSC490Spring23/EasyArtShow/assets/66185997/66ba75f9-9e33-4fbd-9fe2-b17b79311fa1)

Going forward, Nhi will continue to improve the front-end, clean up any redundant and make everything consistent.

### Week 12, 13:
These two weeks we worked on improving functionality with some added features. 

Nhi finally has a working slideshow with some customs. There was certain difficulties when using immature library (ie. react-responsive-carousel library) as the documentation is not very thorough and customization is limited. But we found ways to go around that issues :) The next step is **providing the host the ability to modify the slideshow**: toggle autoplay, infinite looping; time duration of each slide; whether to include art title, description, contributor,... But for now, a slide with full information looks like this:

<img width="1440" alt="Screenshot 2023-05-10 at 2 18 05 PM" src="https://github.com/AugustanaCSC490Spring23/EasyArtShow/assets/66185997/5c7f2a12-2f22-4e0b-976f-d55d308eb7c7">


### Apr 21,2023
* Updated create room
* Finished Moving image storage to firebase to allow auto update on
### Apr 20,2023
* added public and private features to the rooms

### Apr 18, 2023
* Created room firestore

### Apr 11, 2023
* Updated uploadPicRoom


### Apr 6, 2023
* cleaned up code

### Apr 3, 2023
* styled art board

### Mar 19, 2023
* Did About and Contact Us page 


### Week 10, 11:
Sprinting towards Sprint 2, we target to bring back a functional Slideshow which used to work but did not display images in full-screen. For the old version of Slideshow, we use **LightGallery** library but it provides little customizations so we have been looking for alternatives. For Sprint 2 demo, we're using **react-responsive-carousel** as it gives us more control over our "slides", i.d autoplay, infinitely looping, callbak handles... Still, the slides are only "100% full viewport" instead of "100% screen size", which is a problem we still need to address.

Mahlet and Nhi build functions that allow the host to have customizations when creating a room as well as editing right. Chris migrated our services from Firebase Storage to Firebase FireStore to facilitate the realtime update function of our rooms.

Quin is working on the 3D components and learning how to use Three.js in React via react-three-fiber library as we intend to build a virtual 3D gallery. 

<img width="1284" alt="Strawberry" src="https://user-images.githubusercontent.com/66185997/232832589-bc7a5cdf-d5ef-46d3-a8c4-3157fa887019.png">

Now that we have the core functionalities for Vicky's use case, we have been doing some research on what other features we might be interested in building. We also improve the front-end and clean up our codebase a little along the way.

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



