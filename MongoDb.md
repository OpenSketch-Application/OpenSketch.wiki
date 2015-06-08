Installing and Setting up Mongod database:

 1) Install MongoDb on your machine http://www.mongodb.org/downloads

 2) Add the bin folder to System path, ie. if u installed Mongodb in C:/Programs/MongoDb, the bin folder is in C:/Programs/MongoDb/bin

 Windows/Window's Git console: edit the .bash_profile and add /c:/Programs/MongoDb/bin to the PATH variable

 3) Inside the server folder in the OpenSketch folder, run "npm start"

 Note: if you are running on windows, just run "npm run startWin" in a new git console (windows cannot run background instances the same way unix/linux can and setting up a service requires more work then is worth it)

 4) To stop MongoDb, run "npm stop"

 Note: in Windows, you just need to close the git console that was running the MongoDb service