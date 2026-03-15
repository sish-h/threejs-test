# threejs-test
A test project for Three.js, where I'm messing around with the library to learn its ins and outs.

## What it does
This project is a simple scene with a rotating cube, using Three.js to handle the 3D rendering. It's not meant to be a production-ready application, but rather a playground for experimenting with different features and techniques.

## Installation and Running
To get started, clone this repo and run the following commands:
```bash
npm install
npm start
```
This will install the necessary dependencies and start a development server. Open your browser and navigate to `http://localhost:3000` to see the scene in action.

## Example
The scene is defined in `index.js`, where you'll find the basic setup for a Three.js scene:
```javascript
import * as THREE from 'three';

const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
const renderer = new THREE.WebGLRenderer({
  canvas: document.getElementById('canvas'),
  antialias: true
});
```
This sets up a basic scene, camera, and renderer, which are then used to render a rotating cube. Feel free to modify the code to experiment with different ideas and techniques.