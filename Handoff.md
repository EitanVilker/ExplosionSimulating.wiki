### Stuff thats done
 - The function PreProcessing create an Array<Array<int>> for Curves and an Array<Array<real>> for time values. For each curve, it stores a list of indices.  It relies on:
   - ReadDirectory, which looks for all the .txt files in the NURBS folder
   - ReadFromFile, which looks for comma separated values in each .txt file.  
   - Each position has to have a time value, or we can't evaluate our equations for any specific position. I just assigned the next position in the curve to have the next time step. This leads into what went wrong section.
   - I started filling out the associated work in Advance().

 - I also added: 
   - A distance function that takes grid indices. 
   - getStartTimeFromIndex that takes a grid index and finds the FIRST time value associated with that index. Each grid cell has several points on the curve (because position doesn't change that quickly) so there are several time values for each grid position. 
   - findInVector function that finds the first index associated with a value

### Stuff that went wrong
   - Since each position is arbitrarily assigned a start time, right now finding the density front and pressure front means just taking the next time step. However, the equations in the paper want us to sum up velocities. But velocities of what? Velocity is dependent on where you are in the grid... so what are we summing up? We could just stick with getting the next time step. 

### Whats left
 - Once we figure out density and pressure fronts, we have to:
   - Copy over Advection, Projection and Vorticity Confinement
   - Come up with a new curl approximation (I'm happy to do this)
   - Figure out output for rendering
   - Combustion
   - Amplifying Pressure/ temperature
   - finishing advance
   - changing toolkit driver
