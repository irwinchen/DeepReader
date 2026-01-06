Use CSS2DRenderer

`import { CSS2DRenderer, CSS2DObject } from 'three/addons/renderers/CSS2DRenderer.js';`

`// Create the CSS2D renderer`
`const labelRenderer = new CSS2DRenderer();`
`labelRenderer.setSize(window.innerWidth, window.innerHeight);`
`labelRenderer.domElement.style.position = 'absolute';`
`labelRenderer.domElement.style.top = '0px';`
`labelRenderer.domElement.style.pointerEvents = 'none';`
`document.body.appendChild(labelRenderer.domElement);`

`// Create a label`
`const labelDiv = document.createElement('div');`
`labelDiv.className = 'label';`
`labelDiv.textContent = 'Earth';`
`const label = new CSS2DObject(labelDiv);`
`label.position.set(0, 1, 0); // Position relative to parent`
`earthMesh.add(label);`

`// In your animation loop`
`function animate() {`
    `renderer.render(scene, camera);`
    `labelRenderer.render(scene, camera);  // Render labels too`
`}`
