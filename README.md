# CFD Analysis of Incompressible Air Flow in a 2D Pipe with Internal Obstacles

**Course project — Fluid Mechanics 2**
Author: Amirali Seyednejad (Student ID 40226428)
Supervisor: Dr. Baghapour
Amirkabir University of Technology (Tehran Polytechnic)

> **Note:** This document was translated from the original Farsi report into English by AI.
> The technical figures were produced in ANSYS Fluent 2025 R2 (Student) and are shown here unchanged.

---

## Abstract

This project uses Computational Fluid Dynamics (CFD) to study the steady and unsteady flow of incompressible, Newtonian air through a two-dimensional pipe containing internal obstacles. Simulations were performed in ANSYS Fluent for three inlet velocities (0.05, 0.2 and 0.5 m/s), and the effects of inlet velocity, obstacle shape, and surface roughness of a spherical obstacle on the velocity field, pressure distribution, and flow separation were investigated. The results show that increasing the inlet velocity intensifies the pressure gradient and the overall pressure drop, while the internal obstacles increase flow disturbance, form recirculation (vortex) regions, and dissipate mechanical energy.

---

## Table of Contents

1. Introduction and Overview
2. Physical and Numerical Modelling
3. Numerical Solution Method and CFD Analysis
4. Results and Discussion
5. Conclusions and Recommendations
6. References and Appendices

---

## Chapter 1 — Introduction and Overview

### 1.1 Introduction

In recent decades, the considerable progress of computational science and the growth of computing power have led to the development and spread of numerical methods for analysing complex engineering problems. One of the most important of these is **Computational Fluid Dynamics (CFD)**, a powerful tool that makes it possible to study in detail the behaviour of fluid flow, pressure distribution, and other physical quantities within complex geometric domains.

In many fluid-mechanics problems, an exact analytical solution is not attainable because of the non-linearity of the governing equations, the complexity of the geometry, and the boundary conditions. Experimental testing, on the other hand, is often costly and time-consuming and is sometimes limited in practice. Under such conditions, CFD plays a very important role as a complement to — or a substitute for — experimental work in analysing and predicting flow behaviour.

Internal flows are one of the most important branches studied in fluid mechanics. They appear widely in applications such as fluid transmission lines, HVAC systems, heat exchangers, process equipment, and the oil, gas, and petrochemical industries. Internal obstacles, cross-section changes, and surface roughness in these systems can change the flow pattern, increase the pressure drop, create separation regions, and generate vortices. Studying these phenomena carefully is of particular engineering importance, because pressure loss and flow instabilities can increase energy consumption and reduce system efficiency. In this project, the flow of air through a two-dimensional pipe containing internal obstacles is analysed using numerical simulation in ANSYS Fluent, in order to study the effect of different parameters on the flow behaviour in detail.

### 1.2 Problem Statement

The flow studied is the incompressible, Newtonian flow of air inside a two-dimensional pipe containing internal obstacles. Because of the low inlet velocities, the Mach number is small and compressibility effects are negligible; the governing equations are therefore the two-dimensional continuity and Navier–Stokes equations for incompressible flow.

**Continuity equation:**

```
∇ · V = 0
```

**Momentum equations:**

```
ρ (∂V/∂t + V · ∇V) = −∇p + μ ∇²V
```

where **V** is the velocity vector, *p* the static pressure, *ρ* the density, and *μ* the dynamic viscosity of air. In the transient solution the time-dependent term is retained in the momentum equations.

---

## Chapter 2 — Physical and Numerical Modelling

### 2.1 Problem Geometry

The geometry studied is a two-dimensional pipe of constant cross-section. Air enters at the inlet, passes several internal obstacles, and leaves at the outlet. The obstacles placed in the flow path have different geometric shapes and are positioned at specific locations inside the pipe in order to study the effect of obstacle shape on the flow. A two-dimensional geometry was chosen to reduce computational cost and to focus on the qualitative and physical analysis of the flow around the obstacles. This assumption is entirely acceptable for flows in which variations in the depth direction are negligible, and it is widely used in CFD studies.

### 2.2 Physical Assumptions

To simplify the problem and make a numerical solution possible, the following physical assumptions were made:

- The flow is treated as two-dimensional.
- The fluid (air) is assumed to be Newtonian and incompressible.
- The physical properties of the fluid are constant and independent of temperature.
- The effect of gravity in the momentum equations is considered negligible.
- Heat transfer and thermal effects are not included; the flow is assumed isothermal.

Given the low inlet velocities and the operating conditions, these assumptions are physically valid.

### 2.3 Fluid Properties

The working fluid is air, with physical properties taken at standard ambient conditions. The density and dynamic viscosity are assumed constant throughout the computational domain. Because the maximum inlet velocity is 0.5 m/s, the Mach number is far below 0.3 and compressibility effects are negligible, which fully justifies the use of an incompressible solver.

### 2.4 Flow Regime and Dimensionless Numbers

The Reynolds number was computed from the inlet velocity and the characteristic length of the pipe. The results show that the inlet flow lies in the laminar-to-transitional range. Nevertheless, the internal obstacles produce strong velocity gradients, flow separation, and vortex formation downstream of the obstacles. These phenomena make the flow behaviour complex and unsteady even at relatively low Reynolds numbers, which requires accurate numerical analysis.

### 2.5 Boundary and Initial Conditions

- **Inlet:** uniform velocity of 0.05, 0.2, and 0.5 m/s.
- **Outlet:** reference (gauge) pressure.
- **Pipe walls and obstacles:** no-slip condition.

In the transient simulation, the converged steady-state field was used as the initial condition to improve solution stability.

### 2.6 Choice of Numerical Model and Solver

ANSYS Fluent was used to solve the governing equations. A **pressure-based solver** was selected for the incompressible flow, and pressure–velocity coupling was handled with the **SIMPLE** algorithm. Given the nature of the flow, the low velocities, and the incompressibility assumption, this solver is entirely appropriate and is widely used in similar studies.

### 2.7 Chapter Summary

This chapter described the physical and numerical modelling of the problem, including the geometry, physical assumptions, fluid properties, flow-regime analysis, boundary conditions, and solver selection. It provides the basis for the numerical analysis and the discussion of the CFD results in the following chapters.

---

## Chapter 3 — Numerical Solution Method and CFD Analysis

### 3.1 Introduction

This chapter describes, in a comprehensive way, the numerical solution of the air flow through the pipe: numerical modelling, mesh generation and evaluation, discretisation of the governing equations, solver settings, convergence checks, and the steady and transient analyses. The aim is to provide an accurate and reliable framework for the numerical solution and to ensure the validity and stability of the results. In CFD studies, choosing the solution method and numerical parameters correctly plays a very important role in the quality of the results, so all steps are described systematically and in line with common standards for numerical flow analysis.

### 3.2 Governing Equations

The flow is Newtonian and incompressible. Because of the low inlet velocities, compressibility is negligible and the density is constant. The governing equations are therefore the continuity equation and the Navier–Stokes equations for incompressible flow (see Section 1.2). In the steady analysis the time-dependent term is removed; in the transient analysis all terms are retained.

### 3.3 Discretisation of the Differential Equations

The governing equations are discretised with the **Finite Volume Method (FVM)**. The computational domain is divided into control volumes, and the differential equations are written in integral form over each control volume. The convective terms are discretised with a **Second-Order Upwind** scheme to increase spatial accuracy, and the diffusion terms are computed to second-order accuracy. For the transient analysis a **Second-Order Implicit** time scheme is used to reduce the temporal numerical error.

### 3.4 Mesh Generation and Quality Analysis

After creating the two-dimensional geometry, the computational domain was discretised with an **unstructured mesh**. To increase accuracy, the regions next to the pipe walls and around the internal obstacles were meshed more finely than the rest of the domain. The total number of elements exceeds **8,000**, and the mesh quality was checked with metrics such as **Skewness** and **Orthogonal Quality**. All elements fall within the acceptable range, and the generated mesh is numerically stable and suitable for CFD.

### 3.5 Mesh Independence Study

To confirm that the numerical results are independent of element size, a mesh-independence study was carried out using three grids of different density: coarse, medium, and fine. Parameters such as the overall pressure drop and the average outlet velocity were extracted and compared for each grid. As the mesh was refined, the change in the results decreased, and the difference between the medium and fine meshes was negligible. The **medium mesh** was therefore selected as the final grid, retaining adequate accuracy while controlling computational cost.

### 3.6 Solver Settings and Convergence Criteria

The equations were solved with the pressure-based solver in ANSYS Fluent, with pressure–velocity coupling by the SIMPLE algorithm. In addition to monitoring the residuals, solution stability was assessed by tracking physical quantities such as the overall pressure drop and the outlet mass flow rate. The stabilisation of these parameters over the iterations indicates that proper convergence was achieved.

### 3.7 Steady-State Analysis

In the first stage, a steady simulation was performed for each inlet velocity. The results show that the internal obstacles significantly change the velocity field and create flow-separation regions downstream of the obstacles. As the inlet velocity increases, the velocity gradients and the overall pressure drop grow, and stronger vortices form around the obstacles. The steady results serve both as an initial analysis of the flow behaviour and as the initial condition for the transient analysis.

### 3.8 Transient Analysis

After the steady solution, a transient simulation was run for 10 minutes (of flow time). The time variation of the velocity and pressure fields was studied. The results show significant temporal oscillations of velocity and pressure behind the obstacles, caused by the formation and shedding of vortices. As the inlet velocity increases, the amplitude of these oscillations grows and the flow becomes more unsteady.

### 3.9 Flow Model Selection and Turbulence Consideration

Based on the computed Reynolds numbers, the inlet flow lies in the laminar-to-transitional range, but the internal obstacles introduce local disturbances in the flow field. To study the effect of obstacle geometry accurately, a **laminar** flow model was used. This makes it possible to observe the separation and vortex effects directly, without the influence of turbulence models.

### 3.10 Time-Step Selection and Numerical Stability

In the transient analysis the time step was chosen so that the Courant number remained within the allowable range. An appropriate time step captures the temporal changes of the flow field accurately and prevents numerical instability. The selected time step provided a good balance between solution accuracy and computational cost.

### 3.11 Limitations and Numerical Assumptions

The numerical model has some limitations, including the assumption of two-dimensional flow (neglecting three-dimensional effects) and the use of a laminar model, which may not capture all turbulence features at higher velocities. Given the educational objectives of the project and the range of parameters studied, these assumptions are acceptable and the simulation results are sufficiently valid.

### 3.12 Chapter Summary

This chapter described the complete numerical solution method: governing equations, discretisation, mesh generation, mesh-independence study, solver settings, and the steady and transient analyses. Choosing the numerical parameters correctly plays an important role in obtaining stable, reliable CFD results, and this chapter provides the basis for the physical discussion of the flow behaviour in the next chapter.

---

## Chapter 4 — Results and Discussion

### 4.1 Introduction

This chapter analyses and discusses the results of the numerical simulation, focusing on the velocity field, pressure distribution, and physical behaviour of the flow around the internal obstacles. The effects of inlet velocity, obstacle shape, and surface roughness of the sphere are compared, and the observed behaviour in the contours is related to fundamental fluid-mechanics concepts.

### 4.2 Velocity Field at Different Inlet Velocities

The velocity contours were examined for inlet velocities of 0.05, 0.2, and 0.5 m/s. As the inlet velocity increases, the velocity gradients become steeper, the separation regions downstream of the obstacles grow, and the vortices intensify.

| Case | Steady | Transient |
|------|--------|-----------|
| v = 0.05 m/s | `figures/01-v0.05-smooth-steady.jpg` | `figures/02-v0.05-smooth-transient.jpg` |
| v = 0.2 m/s  | `figures/03-v0.2-smooth-steady.jpg`  | `figures/04-v0.2-smooth-transient.jpg` |
| v = 0.5 m/s  | `figures/05-v0.5-smooth-steady.jpg`  | `figures/06-v0.5-smooth-transient.jpg` |

![Velocity and pressure contours, v = 0.05 m/s, steady](figures/01-v0.05-smooth-steady.jpg)

### 4.3 Pressure Distribution

#### 4.3.1 Pressure Changes Around the Obstacles

The pressure contours show that static pressure rises in front of the obstacles, forming high-pressure regions. This rise is caused by the reduction in flow velocity and the conversion of kinetic energy into pressure energy. Downstream of the obstacles, low-pressure regions appear, associated with vortex formation and flow separation. The pressure difference between the upstream and downstream sides of the obstacles is one of the main causes of the overall pressure drop along the pipe.

#### 4.3.2 Effect of Inlet Velocity on Pressure Drop

As the inlet velocity increases, the overall pressure drop along the pipe increases, because of the higher kinetic energy of the flow and the intensified effect of the internal obstacles. The comparison shows that the pressure drop increases **non-linearly** with inlet velocity, and the role of the obstacles in causing energy losses becomes more pronounced at higher velocities.

### 4.4 Comparison of Flow Around Different Obstacles

One of the main aims of this project was to compare the flow around obstacles of different geometric shapes. The results show that the obstacle shape directly affects the separation pattern, the size of the vortex regions, and the pressure distribution. Obstacles with **sharp edges** produce stronger separation and stronger vortices, whereas obstacles with **smoother, curved surfaces** produce milder separation and impose a smaller pressure drop. This highlights the importance of choosing the right obstacle shape in the design of industrial equipment.

### 4.5 Effect of Sphere Surface Roughness

The effect of surface roughness on a spherical obstacle was studied at inlet velocities of 0.05, 0.2, and 0.5 m/s.

| Case (rough sphere) | Steady | Transient |
|---------------------|--------|-----------|
| v = 0.05 m/s | `figures/07-v0.05-rough-steady.jpg` | — |
| v = 0.2 m/s  | `figures/08-v0.2-rough-steady.jpg`  | `figures/09-v0.2-rough-transient.jpg` |
| v = 0.5 m/s  | `figures/10-v0.5-rough-steady.jpg`  | `figures/11-v0.5-rough-transient.jpg` |

#### 4.5.1 Comparison of Smooth and Rough Sphere

A surface roughness of 1 mm was applied. The results show that roughness changes the flow pattern around the sphere: the separation region shifts compared with the smooth sphere, and the vortex structure changes. These changes alter the pressure distribution and, in some cases, increase or decrease the local pressure drop.

#### 4.5.2 Physical Analysis of the Roughness Effect

Surface roughness increases mixing in the boundary layer and enhances momentum transfer between flow layers. This can delay flow separation or change the strength of the vortices. The results show that surface roughness is an important parameter for controlling flow behaviour and energy losses, and it should be considered in aerodynamic and industrial design.

### 4.6 Transient Results

In the transient analysis, the time variation of the velocity and pressure fields was examined. Significant temporal oscillations occur downstream of the obstacles, caused by the periodic formation and shedding of vortices. The amplitude of these oscillations increases with inlet velocity, indicating a move toward more unstable flow behaviour. This highlights the importance of transient analysis for studying flows with obstacles in detail.

### 4.7 Chapter Summary

The inlet velocity, obstacle shape, and surface roughness have a considerable effect on the velocity field, pressure distribution, and overall pressure drop. The results agree well with the physical principles of fluid mechanics and demonstrate the capability of CFD for analysing complex internal flows.

---

## Chapter 5 — Conclusions and Recommendations

### 5.1 Overall Conclusion

This project used CFD (ANSYS Fluent) to analyse the incompressible flow of air through a two-dimensional pipe with internal obstacles, studying the effect of inlet velocity, obstacle shape, and surface roughness on the velocity field, pressure distribution, and overall flow behaviour. The internal obstacles have a considerable effect: the flow impinging on them creates high-pressure regions upstream and low-pressure regions downstream, together with separation regions and vortices. These phenomena are the main cause of the increased pressure drop and energy losses along the pipe.

### 5.2 Summary of Key Results

- Increasing the inlet velocity from 0.05 to 0.5 m/s noticeably increases the velocity gradients and the overall pressure drop.
- Higher inlet velocity intensifies vortex formation and increases flow instability downstream of the obstacles.
- Obstacle geometry plays an important role: sharp-edged obstacles cause stronger separation and a larger pressure drop.
- Applying surface roughness to the sphere changes the boundary-layer structure, shifts the separation point, and changes the surrounding pressure distribution.
- The transient analysis showed significant temporal oscillations in the presence of obstacles; a steady analysis alone is not sufficient to fully understand the flow.

These results confirm the good agreement between the numerical simulation and the fundamental concepts of fluid mechanics, and the validity of CFD for analysing complex internal flows.

### 5.3 Evaluation of the CFD Method in This Project

CFD made it possible to study the flow field in detail without costly, time-consuming experiments. With a correct numerical model, a suitable mesh, and accurate convergence criteria, the flow behaviour could be predicted with acceptable accuracy. However, the accuracy of CFD depends strongly on the modelling assumptions, the mesh quality, and the solver settings, so awareness of the model's limitations and correct interpretation of the results are very important.

### 5.4 Recommendations for Future Work

- Perform a three-dimensional simulation to study 3D effects and increase accuracy.
- Use appropriate turbulence models to study the flow at higher velocities.
- Study the effect of changing the obstacle positions on the pressure drop and vortex structure.
- Include heat transfer to study thermal applications of the flow.
- Compare the numerical results with experimental data where a suitable laboratory is available.

### 5.5 Final Summary

Overall, this project showed that CFD is a powerful tool for analysing and predicting flow behaviour in complex engineering problems. The results can serve as a basis for optimising the design of industrial equipment and for developing more advanced studies in fluid mechanics.

---

## Chapter 6 — References and Appendices

### 6.1 References

**Books**

1. Versteeg, H. K., & Malalasekera, W. *An Introduction to Computational Fluid Dynamics: The Finite Volume Method.* Pearson Education, 2nd Edition, 2007.
2. Anderson, J. D. *Computational Fluid Dynamics: The Basics with Applications.* McGraw-Hill, 1995.
3. White, F. M. *Fluid Mechanics.* McGraw-Hill Education, 8th Edition, 2016.
4. Fox, R. W., McDonald, A. T., & Pritchard, P. J. *Introduction to Fluid Mechanics.* Wiley, 8th Edition, 2011.

**Software Documentation**

5. ANSYS Inc. *ANSYS Fluent Theory Guide.* Release 2025 R1 (Student version).

### 6.2 Appendix A — Numerical Solver Settings (ANSYS Fluent)

- Solver Type: Pressure-Based
- Time Formulation: Steady / Transient
- Pressure–Velocity Coupling: SIMPLE
- Spatial Discretisation — Momentum: Second-Order Upwind; Pressure: Second Order
- Convergence Criteria: Residuals ≤ 10⁻⁶

### 6.3 Appendix B — Mesh Specifications

- Mesh type: Unstructured
- Total number of elements: more than 8,000
- Local mesh refinement around obstacles and walls
- Mesh quality: Skewness within the allowable range; Orthogonal Quality within the acceptable range

---

## Repository Contents

```
cfd-pipe-flow-obstacles/
├── README.md          ← this file (English translation)
└── figures/           ← velocity & pressure contours (ANSYS Fluent 2025 R2 Student)
```

*Translated from the original Farsi course report by AI.*
