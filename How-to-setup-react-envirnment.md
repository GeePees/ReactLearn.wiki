You need to install NodeJS whatever the latest version.

Open up the cmd and go to the right directory and use the following command

npx create-react-app cra-test (this command will install )

npm start (within the installed directory to open up the browser)

npm run eject (To remove unnecessary references)

https://jscomplete.com/learn/1rd-reactful (Link to the most up to date dependencies)

Step1 - Initialisation | npm init -y (to install default)
Step2 - Install webserver | npm i express
Step3 - Install DOM | npm i react react-dom
Step4 - Install WebPack | npm i webpack webpack-cli
Step5 - Install Babel | npm i babel-loader @babel/core @babel/node @babel/preset-env @babel/preset-react
Step6 - Install Jest | npm i -D jest babel-jest react-test-renderer
and other development dependencies

Bug fix - changed script values  "dev:server": "nodemon --exec babel-node src/server/server.js --ignore dist/" to "dev:server": "nodemon --exec npx babel-node src/server/server.js --ignore dist/"