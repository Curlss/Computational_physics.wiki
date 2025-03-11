For Lab 03, the objective of this lab is to produce models of systems that are changing over time using the Euler method. If we can show how the system changes over time, we can figure out how it changes when we step forward in time by very small amounts of time.

We did a little research to understand the Euler method for integrating an ordinary differential equation and answered these questions:

1. Define what an ordinary differential equation is?
   -There are two types of differential equations: ordinary and just differential. An ordinary differential equation only has ordinary derivatives of one or more unknown functions with respect to a single independent variable. A differential equation is just an equation that has the derivatives of one or more unknown functions (or dependent variables) related to one or more independent variables.

2. Describe what a Taylor Expansion is and why it is useful?
   -Based on a function's derivatives at a certain point, a Taylor Expansion is a way to approximate it as an infinite sum of polynomial terms.  It lets you write complicated functions in a simpler polynomial form, which makes them easier to calculate and understand.  This method is very helpful for math calculations, physics, and engineering because it makes it easy to evaluate functions like e^x, sin, and cos.  Taylor expansions also help you study how a function behaves locally near a certain place and give you an idea of how accurate an estimate is.  One special case is the Maclaurin Series, which is a Taylor expansion with a=0 and 𝑓 = 0. 
3. Describe the general form of the Euler Method and why this is useful for approximating a solution to a differential equation? 
  -Euler's Method is a simple way to use numbers to get close to the answers to ordinary differential equations of the form \( \frac{dy}{dx} = f(x, y) \) where y(0) = y(0) at the start.  Small steps of size h are taken along the curve, and the formula y_{n+1} = y_n + h f(x_n, y_n) is used to guess the next number. Here, f(x_n, y_n) is the slope at the current point.  This method is widely used because it is simple to use and gives a good approximation of the answer when accurate methods are not possible.  It may not be very accurate, but it is useful in physics, engineering, and computational modeling, and it can be used as a base for more advanced numerical methods.



