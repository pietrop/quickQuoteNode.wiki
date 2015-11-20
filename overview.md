# overview

In order to avoid repeating documentation, more details on implementation and workings of individual packages and components can be found in [this InteractiveVideoComponents repo](https://github.com/pietrop/InteractiveVideoComponents) and its [wiki](https://github.com/pietrop/InteractiveVideoComponents/wiki).     

This is an overview of the system

![quickQuoteNode Overview](img/quickQuoteNode.png)

And what follow is an overview of the state of development of the main components


## User autentication 
Using [passportjs](http://passportjs.org),  [twitter strategy](https://github.com/jaredhanson/passport-twitter)


- [ ] figure out how it works
- [ ] implement it 

## Video Upload
Leaning torwards using the user's dropbox account, rather then storing on amazon S3.

[passport dropbox strategy](https://github.com/jaredhanson/passport-dropbox)

- [ ] decide which one
- [ ] implement it 


## Speech to Text API

using [spoken data](https://spokendata.com/dashboard/)

- [ ] make sdk for node([using ruby one](https://gist.github.com/pietrop/65b4c75ff349f4c3aea1))

## Srt to hypertranscript json

- [x] srt->json module
- [ ] srt->json module needs automated testing
 
## save hypertranscript to db

- [ ] setting up mongo db
- [ ] setting up node module to interact with db

---

## Render Hypertranscript

- [x] client facing hypertranscript json to html
- [ ] needs to be packed into a module/component


## Select quote

- [x] select 
- [ ] needs to be packed into a module/component


## edit selection

- [x] edit selection

## validation of selection

- [x] Validate selection for duration (twitter video specs 30 sec or 2 min)
- [x] Validate for number of characters (twitter status specs 140)
- [ ] refactor
 
---


## Export to twitter

- [ ] refactor


### trim video
cut / trim video + transcode to twitter video specification

- [x] module to trim video to twitter video specs  

### twitter Video API post video + text

- [x] module to export video to twitter - Dan 
- [ ] integrate with user twitter autentication (to tweet on behalf of user, passportjs)
- [ ] return url of tweet(?) after posting video and show to user