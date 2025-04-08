For Lab 5, we were to create visualized data with an analytic solution for a model in motion using the Euler Method and Euler-Cromer Method. The model in motion was a simple harmonic oscillator, we were to plot the data of mass oscillating on a spring.

In Part 1, We will represent the position of a mass oscillating on a spring as a function of time through data visualization. Using a specific equation for the motion of a mass oscillating on a spring which is 

$$ x(t) = A cos(\omega t - \phi) $$

We first transferred and imported the data of the time, position, velocity, and acceleration of the spring. To make it easier, create a name for each array to use easily and then find the average for the position by subtracting the mean of the position from the position. After that, we plotted the time vs the position average

```Python
# save the time and position data
time = data["Time(s)"]
position = data["Position(m)"]
velocity = data["Velocity(m/s)"]
# subtract the mean of the position from the position
pos = position - np.mean(position)
``` 
This was the graph result
![image](https://github.com/user-attachments/assets/79908caa-29bf-49e6-81a6-491f04725415)

 Now that we have a graph, we want to create an Analytic solution to do that; we need to estimate based on the graph, values for the period and amplitude, and with the period figure out the angular frequency, omega, which is
  
$$ \omega = 2\pi/T $$

This is the code to create an analytic solution, which is a way of solving a problem or equation exactly using formulas without relying on approximations or numerical methods. We placed the solution on top of the original graph and to show that they match.
```Python
def pos_calculate(A, omega, phi, t):
  '''
  description: calculates the position of the SHO

  parameters: A- amplitude, omega- angular frequency, phi- phase constant, t- time

  return: position
  '''
  position = A*np.cos(omega*t - phi)
  phi = np.pi/2
  return position
```
![image](https://github.com/user-attachments/assets/0d8b428b-5eff-483c-873b-9f583a293d10)

We then recorded the initial position and velocity of the simple harmonic oscillator setting the mass to .15 and k/m which is omega**2  