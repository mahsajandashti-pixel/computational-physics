# Projectile Motion
# Projectile Motion Simulation

## 1. Overview

This project investigates projectile motion under uniform
gravity, considering two physical models:

- Projectile motion without air resistance
- Projectile motion with linear air resistance

The simulations are implemented in Python using Euler's
method to numerically integrate the equations of motion.

## 2. Objectives

- Model projectile motion using Newtonian mechanics.
- Implement Euler's numerical integration method.
- Compare numerical and analytical solutions.
- Investigate the effect of linear air resistance.
- Evaluate numerical accuracy in the ideal model.
- Visualize and interpret projectile trajectories.

## 3. Physical Models

### 3.1 Without Air Resistance

The acceleration components are:

$$
a_x = 0
$$

$$
a_y = -g
$$

The analytical flight time and horizontal range are:

$$
T = \frac{2v_0\sin\theta}{g}
$$

$$
R = \frac{v_0^2\sin(2\theta)}{g}
$$

### 3.2 With Linear Air Resistance

The drag force is proportional to velocity and acts
in the opposite direction:

$$
\mathbf{F}_d = -b\mathbf{v}
$$

Defining the mass-normalized drag coefficient as
$k=b/m$, the acceleration components become:

$$
a_x = -kv_x
$$

$$
a_y = -g-kv_y
$$

## 4. Numerical Method

The equations of motion are integrated using
the explicit Euler method:

$$
\mathbf{r}_{n+1}
= \mathbf{r}_n+\mathbf{v}_n\Delta t
$$

$$
\mathbf{v}_{n+1}
= \mathbf{v}_n+\mathbf{a}_n\Delta t
$$

Linear interpolation is used to estimate the
horizontal landing position.

## 5. Simulation Parameters

| Parameter | Value |
|---|---:|
| Initial velocity | 20 m/s |
| Launch angle | 45 degrees |
| Gravitational acceleration | 9.81 m/s² |
| Time step | 0.01 s |
| Mass-normalized drag coefficient | 0.15 s⁻¹ |

## 6. Results

| Model | Flight Time (s) | Range (m) |
|---|---:|---:|
| Analytical, no drag | 2.883208 | 40.774720 |
| Euler, no drag | 2.890000 | 40.916035 |
| Euler, linear drag | 2.709978 | 31.510932 |

The relative range error for the numerical
no-drag model is approximately 0.347%.

The linear drag simulation predicts a reduction
in horizontal range of approximately 22.72%
relative to the analytical no-drag model.

## 7. Physical Interpretation

Air resistance opposes the projectile's motion,
reducing its horizontal velocity and affecting
its vertical motion.

Under the selected simulation parameters,
the projectile experiences a shorter flight
time and a reduced horizontal range.

## 8. Project Files

- [Projectile Motion Without Air Resistance](no_air_resistance.ipynb)
- [Projectile Motion With Linear Air Resistance](linear_air_resistance.ipynb)

## 9. Tools and Libraries

- Python
- NumPy
- Matplotlib
- Pandas
- Jupyter Notebook

## 10. Running the Simulations

Install the required Python libraries:

```bash
pip install numpy matplotlib pandas notebook
```

Open the notebooks using Jupyter Notebook
and execute the cells.

## 11. Limitations and Future Improvements

- Euler's method introduces numerical discretization error.
- The linear drag model is a simplified representation
  of aerodynamic resistance.
- The current simulations assume constant gravity
  and equal launch and landing heights.
- A systematic time-step convergence study is planned.
- Analytical validation of the linear drag model
  is planned.
- Higher-order numerical methods, including RK4,
  will be investigated.

## 12. Conclusion

This project demonstrates the application of
mathematical modeling and scientific programming
to a fundamental problem in classical mechanics.

It serves as a foundation for further studies
in computational physics and numerical methods.
