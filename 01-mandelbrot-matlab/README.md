# Mandelbrot Set Visualizer (MATLAB)

This MATLAB project generates and plots the **Mandelbrot Set** by iterating over a grid of complex numbers and checking for divergence using a custom function.

> "This code creates a step function which then loops through all possible c values and uses the function `mandelbrot_check` to verify whether the c value diverges to infinity or not. Lastly we confirm it within the maximum iterations and plot it."  
> — ab4647

## Features

- Grid-based sweep of the real and imaginary axes  
- 500-iteration check for set membership  
- Plots all non-divergent points in blue on the complex plane  
- Fully annotated with personal comments and logic explanations

## Output Example

![Mandelbrot Plot](screenshot.png)  
Generated using `stepM = 0.01` and a 500-iteration cutoff

## How It Works

1. **Grid Construction**  
   Real values range from -2 to 1, imaginary values from -1 to 1, with a step size of 0.01.

2. **Mandelbrot Check Function**  
   For each complex number `c = Re + Im*i`, apply the recurrence `z = z^2 + c` up to 500 iterations.

3. **Plotting**  
   Points for which `|z|` remains below 2 are considered part of the Mandelbrot set and plotted using `plot()`.

## Key Learnings

- Strengthened understanding of complex numbers and iterative stability  
- Hands-on experience with MATLAB loops and plotting  
- Improved algorithmic thinking through divergence detection

## How to Run

1. Open `mandelbrot.m` in MATLAB.  
2. Click **Run**.  
3. Adjust `stepM` and `maxIterations` for higher detail or faster performance.

## Files Included

- `mandelbrot.m` – Main MATLAB script with full logic and comments  
- `screenshot.png` – Example output visualization  
- `README.md` – Project documentation

Made with focus, caffeine, and MATLAB R2024b.
