# frontend/mobile

# totalAI
This is a react native project that puts together 5 ai capabilities in one app

## text to image
Utilises dalle-e openai api's to carry out operations

## chatgpt
essentially takes users in put and return chatgpt responses

## image to text
spits out text from an inputed image. this doesnt utilitise online API but rather works offline with react native's text recognition api
It allows both image upload and camera capture as inputs.

## translator
uses two different sets of apis. the openai apis and khaya api's which allows for translation from or to afrikan languages
accepts audio and video file inputs and also has inbuilt record button to record on the fly.

## transcriptor
open ai api puts video and audio files or recording into texts


successful calls are saved locally 
## react signals and usestates are both used strategically to avoid needless reuilts


# backend
### python, utilising openai's apis
### in this case i have both python and js apis. the python can be used to setup endpoints on a personal server to serve
### i decided to do all of that in the mobile app without hiting a seperate api for it. ie all done in js 

may look into redis or cloudflare dbs to keep history and reuse those as well
