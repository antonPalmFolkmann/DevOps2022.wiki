# Minitwit frontend
## Introduction
The frontend of the program is written in React.js. It utilizes the endpoints provided by the golang backend API at the production IP-address. This means that the frontend can be run separately on any machine with node.js installed, and is completely decoupled from the backend. 
  
## Launching the frontend locally
1. Make sure you have node.js installed on your machine. If you do not, it is available from [here](https://nodejs.org/en/download/).
  
  
2. Download this repository (https://github.com/antonPalmFolkmann/DevOps2022) and navigate to the frontend folder from your terminal:
```bash
cd DevOps2022/src/frontend
```
  
  
3. Run the following command in the terminal:
```bash
npm install
```
  
  
4. You should now be able to run the frontend by running the following command:
```bash
npm start
```
If you are running the backend on the same machine (not recommended), you will probably receive a prompt asking you if you want to use port 3001 instead of 3000. Type 'y' in the terminal to accept. 
  
  
5. Open your browser and navigate to localhost:3000, or the port stated in the previous step.