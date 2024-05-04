# Primitives

### Overview
![](https://github.com/Sabo2k/cheatsheets/blob/master/images/opengl/primitive.png)

### GL_POINTS
```java
glPointSize(15.0f); // make points more visible
glBegin(GL_POINTS);
    glVertex3d(-0.9, 0.0, 0.0);
    glVertex3d(-0.2, 0.8, 0.0);
    glVertex3d(0.2, 0.8, 0.0);
    glVertex3d(0.9, 0.0, 0.0);
glEnd();
```

### GL_LINES
```java
glLineWidth(5.0f);
glBegin(GL_LINES);
    glColor4f(0.0f, 0.0f, 1.0f, 1.0f); // blue

    glVertex3d(-0.9, 0.0, 0.0); // start
    glVertex3d(-0.2, 0.8, 0.0); // end

    glVertex3d(0.2, 0.8, 0.0);  // start
    glVertex3d(0.9, 0.0, 0.0);  // end
glEnd();
```

### GL_LINE_STRIP
```java

```

### GL_LINE_LOOP
```java

```

### GL_TRIANGLES
```java

```

### GL_TRIANGLE_STRIP
```java

```

### GL_POLYGON
```java

```

# Advanced Renders
```java

```

### Moving Triangle
```java

```

### Waving Flag
```java

```

# Scene Graph

### Example

![](https://github.com/Sabo2k/cheatsheets/blob/master/images/opengl/sonnensystem.png)
