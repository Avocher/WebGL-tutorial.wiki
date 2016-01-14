# Welcome to the WebGL-tutorial wiki!
This tutorial was made as an exercise to learn WebGL and javascript, it is split up into eight parts starting with the very basics of setting up the environment and continues advancing up until very basic shaders are introduced.

## Tutorial 0 - Setting up the environment
Since you will be hosting a lot of files such as scripts, shaders, models and geometry, it will easy your work flow by using a web server. This tutorial uses `Node.js` i recommend that you use it also.

To keep the source neat and tidy I've used `Require.js` to make the source modular and reader friendly. It will also help you with serving content to the client!

There is no default library that handles matrix operations in javascript so we will have to use our own, this tutorial uses `glMatrix` which can be found here: http://glmatrix.net/. I recommend taking a look at the documentation and what features it offers **before** you start using it.

Now clone this repository, run npm install inside it to download the required node.js libraries and run npm start afterwards. If everything goes well [http://localhost:9966/](http://localhost:9966/) should now be serving all the tutorials to you. 

## Tutorial 1 - Creating your first triangle
Let's start of by doing the standard "Hello world!" of computer graphics; a triangle. You can find a working example at [http://localhost:9966/tutorial1](http://localhost:9966/tutorial1) and the code inside `scripts/tutorial1.js` file.

Lets have a look at the first couple of lines:

	"use strict";

	define(
	  ["tools/gl-matrix",
	  "tools/myUtils",
	  "text!shaders/fragment1.shader",
	  "text!shaders/vertex1.shader"
	  ],

	  function (glMatrix, myUtils, fragmentShader, vertexShader) {

We start of by declaring strict javascript semantics, this will help you from creating stupid mistakes (thrust me it is worth using it!). Next we define what libraries we will be using with Require.js magic. And finally an anonymous function that will be run after the libraries have been loaded.

	      var canvas = document.createElement('canvas');
	      canvas.width = window.innerWidth;
	      canvas.height = window.innerHeight;
	      document.body.appendChild(canvas);

	      var gl = canvas.getContext('webgl');

In this part of the code we declare a canvas where we wan't to draw our fancy triangle. We also say that it should be as big as the window and that we will be using webgl to draw on it.


	      gl.clearColor(0, 0, 0.4, 1);
	      gl.clear(gl.COLOR_BUFFER_BIT);

We then set the color to a nice dark blue with the [clearColor](http://webgl.wikia.com/wiki/ClearColor) function and clear the buffer with [clear](http://webgl.wikia.com/wiki/Clear).

	      var shaders = createShaders(gl, vertexShader, fragmentShader);

3D graphics is most of the time drawn using a graphics card, so we will have to supply programs to the graphics card so it knows how we want to draw the data we will supply to it. We will later on go through the shader programs.

	      var program = gl.createProgram();

	      gl.attachShader(program, shaders.vertexShader);
	      gl.attachShader(program, shaders.fragmentShader);
	      gl.linkProgram(program);
              gl.useProgram(program);

Here we create a program using createProgram which will be the "package" we give to the graphics card. We then attach the shader programs we created and link it.

	      var vertices = new Float32Array(
	          [
	              -1.0, -1.0, 0.0,
	              1.0, -1.0, 0.0,
	              0.0, 1.0, 0.0,
	          ]
	      )

	      var buffer = gl.createBuffer();
	      gl.bindBuffer(gl.ARRAY_BUFFER, buffer);
	      gl.bufferData(gl.ARRAY_BUFFER, vertices, gl.STATIC_DRAW);

Next up we create the coordinates in the x,y,z plane of the triangle we want to draw. Each row represents a vertex, a point in space. The triangle will then be stored in a buffer of type `ARRAY_BUFFER` and will contain static data.

	precision highp float;

	uniform vec4 color;

	void main() {
	    gl_FragColor = color;
	}

We supplied to small programs to the graphics card. This programs are called shaders and they are written in a language GLSL which closely resembles the language C. The first shader we will take a look at is the fragment shader. This shader will handle the color of the meshes (groups of triangles) we will supply the graphics card. We start by giving it the float precision which in this case is high. Then we give it a uniform (static) vector of size 4 with the color values. We then set gl_FragColor inside exection to color values.

	attribute vec3 position;

	void main() {
	    gl_Position = vec4(position, 1.0);
	} 

The next shader we will have a look at is the vertex shader. This shader handles the vertices that we put in the buffer. This program uses an attribute instead of a uniform since we will be using different vertices during execution. We will also have to extend or vector with a 4th variable which tells us that this coordinate is a position (if the 4th position contained a zero it would be a heading).

	      program.color = gl.getUniformLocation(program, 'color');
	      gl.uniform4fv(program.color, [1, 0, 0, 1.0]);

	      program.position = gl.getAttribLocation(program, 'position');
	      gl.enableVertexAttribArray(program.position);
	      gl.vertexAttribPointer(program.position, 3, gl.FLOAT, false, 0, 0);

	      gl.drawArrays(gl.TRIANGLES, 0, vertices.length/3);

Back in the tutorial1.js file we now connect the variables in the programs with the respective variables inside our javascript.