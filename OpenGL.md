# Primitives

### Overview
![](https://github.com/Sabo2k/cheatsheets/blob/master/images/opengl/primitive.png)

### GL_POINTS
```c++
glPointSize(15.0f); // make points more visible
glBegin(GL_POINTS);
    glVertex3d(-0.9, 0.0, 0.0);
    glVertex3d(-0.2, 0.8, 0.0);
    glVertex3d(0.2, 0.8, 0.0);
    glVertex3d(0.9, 0.0, 0.0);
glEnd();
```

<img src="https://github.com/Sabo2k/cheatsheets/blob/master/images/opengl/gl_points.png" width="350"/>

### GL_LINES
```c++
glLineWidth(5.0f);
glBegin(GL_LINES);
    glColor4f(0.0f, 0.0f, 1.0f, 1.0f); // blue

    glVertex3d(-0.9, 0.0, 0.0); // start
    glVertex3d(-0.2, 0.8, 0.0); // end

    glVertex3d(0.2, 0.8, 0.0);  // start
    glVertex3d(0.9, 0.0, 0.0);  // end
glEnd();
```
<img src="https://github.com/Sabo2k/cheatsheets/blob/master/images/opengl/gl_lines.png" width="350"/>

### GL_LINE_STRIP
```c++
glLineWidth(5.0f);
glBegin (GL_LINE_STRIP);
    glColor4f(0.0f, 0.0f, 1.0f, 1.0f); // blue
    glVertex3d(-0.9, 0.0, 0.0);
    glColor4f(0.0f, 1.0f, 0.0f, 1.0f); // green
    glVertex3d(-0.2, 0.8, 0.0);
    glVertex3d(0.2, 0.8, 0.0);
    glColor4f(1.0f, 0.0f, 0.0f, 1.0f); // red
    glVertex3d(0.9, 0.0, 0.0);
glEnd();
```

<img src="https://github.com/Sabo2k/cheatsheets/blob/master/images/opengl/gl_linestrip.png" width="350"/>

### GL_LINE_LOOP
```c++
glLineWidth(5.0f);
glBegin(GL_LINE_LOOP);
    glColor4f(0.0f, 0.0f, 1.0f, 1.0f); // blue
    glVertex3d(-0.9, 0.0, 0.0);
    glColor4f(0.0f, 1.0f, 0.0f, 1.0f); // green
    glVertex3d(-0.2, 0.8, 0.0);
    glVertex3d(0.2, 0.8, 0.0);
    glColor4f(1.0f, 0.0f, 0.0f, 1.0f); // red
    glVertex3d(0.9, 0.0, 0.0);
glEnd();
```
<img src="https://github.com/Sabo2k/cheatsheets/blob/master/images/opengl/gl_lineloop.png" width="350"/>

### GL_TRIANGLES
```c++
glBegin(GL_TRIANGLES);
    glColor4f(0.0f, 0.0f, 1.0f, 1.0f); // blue
    glVertex3d(-0.9, 0.0, 0.0); // A
    glVertex3d(-0.2, 0.8, 0.0); // B
    glVertex3d(0.2, 0.8, 0.0);  // C
    glColor4f(1.0f, 0.0f, 0.0f, 1.0f); // red
    glVertex3d(0.9, 0.0, 0.0);  // A 
    glVertex3d(0.2,-0.8, 0.0);  // B
    glVertex3d(-0.2,-0.8, 0.0); // C
glEnd();
```
<img src="https://github.com/Sabo2k/cheatsheets/blob/master/images/opengl/gl_triangles.png" width="350"/>

### GL_TRIANGLE_STRIP
```c++
glBegin(GL_TRIANGLE_STRIP);
    glColor4f(0.0f, 0.0f, 1.0f, 1.0f); // blue
    glVertex3d(-0.9, 0.0, 0.0);
    glColor4f(0.0f, 1.0f, 0.0f, 1.0f); // green
    glVertex3d(-0.2, 0.8, 0.0);
    glVertex3d(0.2, 0.8, 0.0);
    glColor4f(1.0f, 0.0f, 0.0f, 1.0f); // red
    glVertex3d(0.9, 0.0, 0.0);
    glVertex3d(0.2, -0.8, 0.0);
    glVertex3d(-0.2, -0.8, 0.0);
glEnd();
```

<img src="https://github.com/Sabo2k/cheatsheets/blob/master/images/opengl/gl_trianglestrip.png" width="350"/>

### GL_POLYGON
```c++
glBegin(GL_POLYGON);
    glVertex2d(-0.5, -0.5);
    glVertex2d(0.5, -0.5);
    glVertex2d(0.8, 0.0);
    glVertex2d(0.5, 0.5);
    glVertex2d(-0.5, 0.5);
glEnd();
```

<img src="https://github.com/Sabo2k/cheatsheets/blob/master/images/opengl/gl_polygon.png" width="350"/>

# Advanced Renders

### Change Background Color
The following code changes the background color to blue:
```c++
glClearColor(0.0f, 0.0f, 0.9f, 1.0f);
glClear(GL_COLOR_BUFFER_BIT);
```

### Moving Triangle
```c++
double time = System.nanoTime() / 1e9;

glClear(GL_COLOR_BUFFER_BIT);
// Green Triangle gets darker and brighter
glColor3d(0.0f, 0.7f + 0.3f * Math.sin(time), 0.0f);
glBegin(GL_TRIANGLES);
    glVertex3d(-0.5f, -0.5f + 0.3f * Math.sin(time), 0.0f);
    glVertex3d(0.5f, 0.0f + 0.3f * Math.sin(time * 1.3f), 0.0f);
    glVertex3d(0.3f * Math.sin(time * 2.0f), 0.5f, 0.0);
glEnd();
```

### Waving Flag
```c++
double time = System.nanoTime() / 1e9;

double period = 15.0;
double amplitude = 0.03;
double step = 0.01;
float red = 0.0f;
float green = 0.5f;
float blue = 0.0f;

double bottomLeft, bottomRight, topLeft, topRight;
glClear(GL_COLOR_BUFFER_BIT);
glBegin(GL_QUADS);
    for(double y = -0.5; y < 0.5; y += step)
    {
        for(double x = -0.5; x < 0.5; x += step)
        {
            bottomLeft = Math.sin((time * 10 + x * y * period)) * amplitude;
            bottomRight = Math.sin((time * 10 + (x + step)* y * period)) * amplitude;
            topRight = Math.sin((time * 10 + (x + step) * (y + step) * period)) * amplitude;
            topLeft = Math.sin((time * 10 + x * (y + step) * period)) * amplitude;
            glColor3d(red + bottomLeft, green + bottomLeft, blue + bottomLeft);
            glVertex2d(x + bottomLeft, y + bottomLeft);
            glColor3d(red + bottomRight, green + bottomRight, blue + bottomRight);
            glVertex2d(x + step + bottomRight, y + bottomRight);
            glColor3d(red + topRight, green + topRight, blue + topRight);
            glVertex2d(x + step + topRight, y + step + topRight);
            glColor3d(red + topLeft, green + topLeft, blue + topLeft);
            glVertex2d(x + topLeft, y + step + topLeft);
        }
    }
glEnd();
```

<img src="https://github.com/Sabo2k/cheatsheets/blob/master/images/opengl/flag.gif" width="350"/>


# Scene Graph

### Example

![](https://github.com/Sabo2k/cheatsheets/blob/master/images/opengl/sonnensystem.png)
