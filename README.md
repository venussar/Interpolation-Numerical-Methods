# Interpolation Numerical Methods Portfolio

This repository contains a collection of Python/Jupyter Notebook exercises focused on **polynomial interpolation** and its advanced applications in scientific data analysis. The projects emphasize the construction and comparison of various interpolation polynomials.

---

## 📜 Contents

1.  [Linear Interpolation Exploration](#1-linear-interpolation-exploration)
2.  [Newton's Divided Difference](#2-newtons-divided-difference)
3.  [Hermite Polynomial Interpolation](#3-hermite-polynomial-interpolation)
4.  [Application: Galaxy Rotation Curves (NGC 7331)](#4-application-galaxy-rotation-curves-ngc-7331)

---

### 1. Linear Interpolation Exploration (Activity 6.1)

Implementation and exploration of the fundamental **Linear Interpolation** algorithm.

* **Behavioral Study:** Explore the behavior of the linear interpolation algorithm by varying the number of data points used.
* **Function Construction:** Construct the linear interpolation for the function $f(x) = x^3$ in the interval $x \in [-9, 9]$.
* **Code Implemented:** `def interpolacion_L(xp, yp, x_interp)`

### 2. Newton's Divided Difference (Activity 6.4)

Implementation of the **Divided Difference method** to construct interpolation polynomials.

* **$P_2(x)$ Construction:** Construct the polynomial $P_2(x)$ for $f(x) = x^3$, using the points $x_i = [0, 1, 2]$.
* **$P_4(x)$ Construction:** Construct the polynomial $P_4(x)$ for $f(x) = x^3$, using the points $x_i = [0, 0.5, 1, 1.5, 2]$.
* **Equivalence Demonstration (Optional):** Show that this method is equivalent to the direct calculation of the Lagrange interpolator.
* **Code Implemented:** `def D(i, k, Xn, Yn)` (Recursive Divided Difference function)

### 3. Hermite Polynomial Interpolation (Activity 6.5)

Calculation and comparison of the **Hermite Polynomial**, which requires both function values and derivative values.

* **Routine Calculation:** Develop a routine (potentially based on the divided difference code) that computes the **Hermite polynomial** given a dataset ($x$, $y=f(x)$, and $y'=f'(x)$).
* **Data Generation:** Generate $N$ points of the function $\sin^2(x)$ between 0 and $2\pi$.
* **Approximation Comparison:** Show which polynomial provides the best approximation to the real function: **Hermite** (which uses derivative information) or **Lagrange** (which only uses function values).

### 4. Application: Galaxy Rotation Curves (NGC 7331) (NEW)

Application of interpolation techniques to a problem in Astrophysics: determining the mass distribution (dark matter halo) of a spiral galaxy.

* **Scientific Context:** Analysis of the **flat rotation curves** of spiral galaxies, which provide evidence for dark matter, based on the discrete velocity data measured by telescopes.
* **Dataset:** Use the discrete dataset of the circular velocity $V_c(r)$ for the galaxy **NGC 7331**.
* **Interpolation Tasks:**
    * Perform **Linear Interpolation** on the dataset.
    * Perform **Lagrange Interpolation** on the dataset.
    * Compare the results to estimate the total mass budget of the galaxy.

---

## ⚙️ Technologies Used

* **Python**
* **Jupyter Notebook** / **Google Colab**
* **NumPy** (For handling arrays and scientific functions)
* **Matplotlib** (For visualizing interpolators and the rotation curve data)

---

## 📈 Skills Demonstrated

* Implementation of **fundamental numerical interpolation algorithms** (Linear, Divided Difference).
* Construction and comparison of **high-order polynomials** (Lagrange and Hermite).
* Application of numerical methods to **real-world physical data** (Galaxy Rotation).
* Analysis of **approximation accuracy** and error.

## 🧑‍💻 Author

Developed by **[Carolina Andrea Rodas Castañeda]** as part of the **Computational Methods** coursework.

---
