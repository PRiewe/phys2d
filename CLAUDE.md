# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Phys2D is a 2D physics library for Java based on Erin Catto's work. It handles collision detection, rigid body dynamics, joints, springs, and friction.

## Build System

This project uses Maven for builds (migrated from Ant/NetBeans). Source files are in `src/` (non-standard Maven layout, configured in pom.xml).

Target Java version: 1.8

### Maven Commands

```bash
# Compile the project
mvn compile

# Clean build artifacts
mvn clean

# Build JAR (includes compile and test)
mvn package

# Clean and rebuild
mvn clean package

# Install to local Maven repository
mvn install

# Generate Javadoc (note: has warnings due to pre-existing doc issues)
mvn javadoc:javadoc
```

Build output:
- Main JAR: `target/phys2d-1.0.0.jar`
- Source JAR: `target/phys2d-1.0.0-sources.jar`
- Javadoc: `target/site/apidocs/`

### Legacy Ant Build (Deprecated)

The original Ant build files are still present but deprecated:
```bash
# Build JAR distribution (if using Ant)
ant jar
```
Legacy output: `dist/phys2d.jar`

## Architecture

### Core Physics Package (`net.phys2d.raw`)

**World** - The main physics simulation container:
- Manages bodies, joints, and force sources
- Handles simulation stepping and time integration
- Supports gravity, damping, and resting body detection
- Uses broad-phase collision strategies (BruteCollisionStrategy, QuadSpaceStrategy)
- Maintains arbiters for collision resolution

**Body** - Represents dynamic physical objects:
- Position, rotation, velocity, and angular velocity
- Mass, moment of inertia, and friction
- Can be disabled or set to static-like behavior
- Supports force application and impulse resolution
- Contains interpolators for smooth rendering

**StaticBody** - Immovable bodies (infinite mass)

**Arbiter** - Manages collision contacts between two bodies:
- Resolves penetration and applies impulses
- Handles friction calculation
- Caches contact information across frames for stability

### Shapes Package (`net.phys2d.raw.shapes`)

Geometric primitives that define body collision boundaries:
- **Shape** - Base interface for all shapes
- **AbstractShape** - Common shape implementation
- **Box** - Oriented rectangles
- **Circle** - Circular shapes
- **Polygon** - Arbitrary convex polygons
- **ConvexPolygon** - Guaranteed convex polygon
- **Line** - Line segments (can be infinite or finite)
- **DynamicShape** - Shapes that can change over time

### Collision Detection (`net.phys2d.raw.collide`)

**Collider** - Interface for shape-specific collision detection

Type-specific colliders:
- BoxBoxCollider, CircleCircleCollider
- BoxCircleCollider, PolygonPolygonCollider
- LineBoxCollider, LineCircleCollider, etc.

**ColliderFactory** - Returns appropriate collider for shape pairs

**BroadCollisionStrategy** - Optimization layer to reduce narrow-phase checks:
- BruteCollisionStrategy - O(n²) check all pairs
- QuadSpaceStrategy - Spatial partitioning for better performance

### Joints Package (`net.phys2d.raw`)

Constraints that connect bodies:
- **Joint** - Base interface
- **BasicJoint** - Distance-maintaining connection
- **FixedJoint** - Rigid attachment
- **SlideJoint** - Linear sliding constraint
- **SpringJoint** - Elastic spring connection
- **AngleJoint** - Angular constraint
- **FixedAngleJoint** - Locks rotation
- **SpringyAngleJoint** - Elastic angular constraint
- **DistanceJoint** - Maintains specific distance
- **ElasticJoint** - Combined elastic behavior

### Math Package (`net.phys2d.math`)

- **Vector2f** - Mutable 2D vector
- **ROVector2f** - Read-only vector interface
- **Matrix2f** - 2x2 rotation matrix
- **MathUtil** - Math helper functions

### Utilities (`net.phys2d.util`)

- **Triangulator** - Decomposes polygons into triangles

## Key Concepts

**Simulation Step**: `World.step(float dt)` advances physics by time delta
- Applies forces (gravity, custom force sources)
- Integrates velocities
- Detects collisions (broad phase → narrow phase)
- Resolves contacts through arbiters (iterative solver)
- Updates body positions

**Collision Resolution**: Uses iterative impulse-based solver
- Default 10 iterations per step
- Handles penetration depth and normal/tangential impulses
- Friction is applied during contact resolution

**Resting Bodies**: Optional optimization to skip updates for non-moving bodies
- Controlled via `World.enableRestingBodyDetection()`
- Uses position, rotation, and velocity tolerances

**Force Sources**: Custom forces applied to bodies each step
- Example: `WindSource` for directional wind force

## Code Patterns

- All physics classes use `strictfp` for floating-point consistency
- Bodies have both current and last frame state for interpolation
- Collision detection is separated from resolution (Collider vs Arbiter)
- Extensive use of object pooling patterns (BodyList, JointList)
- Factory pattern for collision detection (ColliderFactory)
