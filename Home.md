Welcome to the metaballs-glfw wiki!

# Project plan:

## Rendering

1. Render a primitive shape
2. Mathematical definition of a single metaball's potential field.
3. Define the potential field isosurface in code
4. Define the additive potential field isosurface (multiple balls)
5. Implement the marching cubes algorithm as a geometry shader
6. Render a single metaball with marching cubes
7. Render multiple metaballs with interacting potential fields

## Physics

1. Collision compute shader or external physics library
2. Gravity
3. Sphere-sphere collision
4. Sphere-cube collision
5. Build environment using cubes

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