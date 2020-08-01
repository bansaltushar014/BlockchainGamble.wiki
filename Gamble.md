## About

This project is online Blockchain game where a room of 5 players gets created, before joining the room player needs to deposit entry amout to smart contract, after the game winner gets all the ether to his address. Socket.io is getting used to create the room for players and smart contracts are used to handle the transactions. 

## Technology 

* React 
* Nodejs
* Truffle Framework
* Ganache 
* Metamask
* Solidity 

## How to start 

start ganache at port 7545 <br>
git clone https://github.com/bansaltushar014/gamble.git <br>
cd gamble <br>
truffle compile <br>
truffle migrate <br>
npm install  <br>
cd frontend  <br>
npm install  <br>
cd ..  <br>
npm start


## Project Structure 

The project was started with the Truffle framework, inside the truffle framework there is two folders `backend` and `frontend`. <br>

Inside the `backend`, Nodejs file are kept where socket integration managing the rooms for the players <br>

Inside the `frontend`, React framework is kept where `helper.js` file manages the setup of web3 and `App.js` manages the rooms joining of players. 

## How to contribute

To start the contribution do the setup in the local machine and raise an issue for any enhancement feature :) 






