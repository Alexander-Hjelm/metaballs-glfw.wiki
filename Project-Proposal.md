# Metaballs-GLFW

## Objective

Using low-level graphics programming, we aim to program and render a dynamic fluid using the metaballs technique, where the fluid particles will collide with each other and the environment. The final result will look like the Nvidia FleX fluid demo. A reference video can be found here: https://www.youtube.com/watch?v=2gp7-ejkwBQ. While the FleX engine can simulate 500'000 particles in real time, we will restrict ourselves to making a realtime simulation with the order of 1000 particles.

## Tools

We will use **GLFW** and **GLSL** for creating the simulation. **GLFW** is a utility library for working with OpenGL, and we will use it as an interface between the high-level program logic and the low-level rendering. Mainly we will use GLFW to manage the OpenGL context and make GPU drawcalls. **GLSL** is the OpenGL shading language that gives developers control over the rendering pipeline. We will use GLSL to write our shader programs.

(also Bullet?)

## Initial feasibility study

So far, we have begun development as part of examining how feasible our project idea is. In order to render simple primitives, we have created a program that renders triangles with glfw's built-in library for pixel rasterization. It also sets up the View-Model-Projection matrix and renders a primitive cube in perspective 3D, using a triangle buffer.

Using this base program, we have built a voxel shader that renders a cube field from a defined isosurface (we began using a spherical surface model for simplicity). After we derived the mathematical definition of the potential field of multiple metaballs, we made a test implementation of the marching cubes algorithm to construct the fluid mesh. Using these components, we have successfully rendered multiple metaballs with interacting potential fields.

# Project

## What to do

1. Optimize the marching cubes implementation to support the order of 1000 metaballs in one realtime scene
2. Animate the particles (use random motion to begin with)
3. Implement a basic Phong illumination model
4. Integrate an existing physics library for collision (Bullet?), where the particles are treated as spheres.
5. Model the environment using cubes.
6. Sphere-sphere collision
7. Sphere-cube collision
8. Gravity

If there is time:

Adhesiveness of the particles (stickyness to the surfaces and/or other particles)

# References

## Hello Triangle
- [Hello Triangle](https://learnopengl.com/Getting-started/Hello-Triangle)
- ["Hello Triangle" OpenGL 4 Up and Running](http://antongerdelan.net/opengl/hellotriangle.html)

## Primitive Rendering
- [Tutorial 3 : Matrices](https://www.opengl-tutorial.org/beginners-tutorials/tutorial-3-matrices/)

## Marching Cubes
- [Marching Cubes Animation | Algorithms Visualized](https://www.youtube.com/watch?v=B_xk71YopsA)
- [OpenGL Geometry Shader Marching Cubes](http://www.icare3d.org/codes-and-projects/codes/opengl_geometry_shader_marching_cubes.html)

## Metaballs rendering
- [Metaballs (also known as: Blobs)](http://www.geisswerks.com/ryan/BLOBS/blobs.html)