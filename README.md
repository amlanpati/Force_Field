# Physics for Creative Coders: Video 2 - Gravity & Gradients 🧲

Welcome to the second project in the "Foundations of Game Engines" series! In this project, we move beyond static currents to create dynamic, interactive force fields that react to the user in real-time.

We explore how to use the Pythagorean theorem to calculate distances and create "Singularities" that seek out and influence particles.

## 📁 Repository Structure

simple_gravity.html: The clean, white-dot version built during the core tutorial.

advanced_gravity.html: The polished version featuring 1,500 particles, HSL "Heat Map" coloring, and a click-to-repel toggle.

## 🧠 Key Concepts

- The Distance Formula: Using $a^2 + b^2 = c^2$ to allow the engine to "see" the distance between objects.

- Normalization: Calculating Unit Vectors ($dx / distance$) to separate direction from magnitude.

- Acceleration vs. Velocity: Moving from position-based updates to force-based momentum.

- Damping (Friction): Implementing a multiplier to bleed energy from the system for a "premium" feel.

## 🚀 The "Amlan Challenges" (Level Up!)

Experiment with the constants to see how the "feel" of the physics changes:

### Level: Beginner

- The Neon Heatmap: Modify the ctx.fillStyle in the simple version to change color based on the distance variable. (Hint: Use HSL).

- Infinite Slide: Set the damping (friction) to exactly 1.0. Observe how the particles never stop orbiting.

- Heavy Drag: Change the damping to 0.8. How does this change the "viscosity" of the field?

### Level: Intermediate

- Inverse Square Law: Modify the force calculation so gravity gets exponentially stronger as you get closer: force = 1000 / (distance * distance).

- The Dead Zone: Use an if statement to create a radius around the cursor where gravity stops working (e.g., if distance < 50).

- Mass Difference: Add a mass property to your particles. Make heavier particles move slower by dividing the force by the mass ($a = F/m$).

### Level: Advanced

- The Binary System: Can you create two "Gravity Wells" (the mouse and one static point) that both pull on the particles simultaneously?

- Repulsion Toggle: Implement the mousedown logic to flip the gravity constant from positive (pull) to negative (push).

- Speed Trails: Draw lines from the particle's previous position to its current position, with the line width scaled by the particle's velocity.

## 📺 Watch the Tutorial

[\[YouTube Video\]](https://youtu.be/0hRdsSZIXzg)

If this project helped you understand the math of attraction, feel free to ⭐ the repo!

## 🔬 Try out the Labs

[\[Website\]](https://amlanpati.co.in/labs/force-field/)

Experiment with force fields in real time using my interactive lab—adjust effect distance, force strength, friction, particle count and edge behavior.

## Connect with me:
[LinkedIn](https://www.linkedin.com/in/amlan-pati/) | [Instagram](https://www.instagram.com/theAmlanPati/) | [Twitter](https://x.com/TheAmlanPati)