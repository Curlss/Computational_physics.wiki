In Lab 02, the goal was to introduce you to basic plotting and visualization functions. In this lab, matplotlib was essential, and so was numpy, although numpy is much more common than matplotlib, but in order to plot anything onto a graph, you need it in your module. This lab was broken up into learning about how a modulo(%) function works, reading data off a file, as well as being able to plot it 
and creating visualization plots. For the visualization plots, we were to create kinds of plots such as a polar plot, displaying an image, creating a line of best fit with data, histogram of data, a multipanel plot, and a 3D plot.  

In the first section of the lab, we learned what modulo(%) does for you in a function, which returns the remainder of the division problem. We created a function to indicate when a number is even and when it's odd, as well as made sure it would justify that if you type letters, it will tell you to enter a number. Code example 

'''

def oddeven(n):
  if type(n) != int: #!= means not equal too
      print('not a number, enter an number')
  elif n % 2 == 0: # == means equal too
      print("its even")
  else:
      print("that's odd...")

oddeven(5)
oddeven(4)
oddeven('h')
'''

In the next section, you were given data and needed to be able to plot it. In the data, we needed to set the data into 2 columns 