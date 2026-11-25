# Class 17
## Why analyze power flow?
- Harmonic analysis
- Variation in load and generation (renewables)
- Balancing real/reactive power
- Contingency analysis (n-1, n-2)
	- In preparation for each day

Mathematical model called $Y$ Bus.
Includes only transmission lines and transformers

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}[american, scale=2, font=\Large]
\draw(0,0)
to[inductor]++(2,0)
node[label=above:XFMR]{}
to[R]++(2,0)
to[inductor]++(2,0)
node[label=above:Transmission Line]{}
to[R]++(2,0)
to[inductor]++(2,0)
node[label=above:XFMR]{}
to[R]++(2,0);
\end{circuitikz}
\end{document}
```

We can create a model where this complex combination is a single admittance

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}[american, scale=2, font=\Large]
\draw(0,0)--++(0,2)
node[label=above:Bus 1 (PQ)]{};
\draw(0,1)
to[generic, l=$\bar{Y}_{L1}$]++(3,0);
\draw(3,0)--(3,2)
node[label=above:Bus 2 (G)]{};

\draw(0,0.5)--++(0.5,0)
to[generic, l=$\bar{Y}_{L2}$]++(0,-2)--++(1,0)--++(-2,0)
node[label=left:Bus 3 (G)]{};
\end{circuitikz}
\end{document}
```

$$\hat{Y}_{BUS} = \begin{bmatrix}\bar{Y}_{L1} + \bar{Y}_{L2} & -\bar{Y}_{L1} & -\bar{Y}_{L2}\\0 & \bar{Y}_{L1} & 0\\0 & 0& \bar{Y}_{L2}\end{bmatrix}$$

Recall there are 3 Bus types:
1. PQ Bus
	1. Fixed P for given time period
	2. Knowns: $P_k$, $Q_k$
	3. Unknowns: $|V_k|\angle \delta_k^\circ$
2. PV or "Gen" Bus
	1. Fixed P for given time period. Hold power and provide voltage.
	2. Control systems for constant power and for constant voltage
	3. Knowns: $P_j$, $|V_j|$
	4. Unknowns: $Q_j\angle \delta_j^\circ$
3. Slack Bus
	1. Changes the P and Q of this generator so that the total generation matches the total load
	2. Knowns: $|V_i|\angle\delta_i^\circ$
	3. Unknowns: $P_i, Q_i$

$$\bar{I}_k = \left(\frac{\bar{S}_k}{\bar{V}_k}\right)^* = \left(\frac{P_k - jQ_k}{\bar{V}_k^*}\right)$$
#### For ANY PQ Bus (Method (\*)):
We can solve for the voltage at this bus at a particular iteration:
This is called the **Jacobi** iteration method

For PQ Bus:
Known: $P_k$, $Q_k$ 
Unknown: $V_{kj}$ $\delta_k$
$$\bar{V}_K(i + 1) = \frac{1}{\bar{Y}_{kk}}\left[\frac{P_k - jQ_k}{\bar{V}_k^*(i)} - \sum_{n=1, n\neq k}^N\bar{Y}_{kn}\bar{V}_n(i)\right]$$
$N =$ Number of buses in the system
$k=$ bus of interest: solving for $\bar{V}_k$
$n=$ an index for other buses
$i=$ iteration index

Notice, we are solving for the new Bus voltage $\bar{V}_k$

In a healthy power system, the per unit voltage at all busses are 1 $pu$. This is known as a **flat start**.

$$i=1\to \begin{matrix}n=1 \\ \\ \\ \\ n=k \\ \\ \\ \\n=N\end{matrix}\begin{bmatrix}1.0\angle 0^\circ \\ . \\.\\. \\1.0\angle 0^\circ \\ . \\ . \\ . \\ 1.0\angle 0^\circ\end{bmatrix}\longrightarrow i=2=1+1\to\begin{matrix}n=1 \\ \\ \\ \\ n=k \\ \\ \\ \\n=N\end{matrix}\begin{bmatrix}\bar{V}_1(2) \\ . \\.\\. \\\bar{V}_k(2) \\ . \\ . \\ . \\ \bar{V}_{N}\end{bmatrix} \longrightarrow \begin{matrix}n=1 \\ \\ \\ \\ n=k \\ \\ \\ \\n=N\end{matrix}\begin{bmatrix}\bar{V}_1(2) - \bar{V}_1(1) \\ . \\.\\. \\ \bar{V}_k(2) - \bar{V}_k(1) \\ . \\ . \\ . \\ \bar{V}_N(2) - \bar{V}_N(1)\end{bmatrix}$$


If $\Delta V(2) \leq \epsilon \forall \bar{V}_n(2)$ then stop, define the solution $\hat{V}(2)$

There is another method, the Gauss-Seidel Method:
$$\bar{V}_k(1 + 1) = \frac{1}{\bar{Y}_{kk}}\left[\frac{P_k - jQ_k}{\bar{V}_k^*(i)} - \sum_{n=1}^{k-1} \bar{Y}_{kn}\bar{V}_n(i+1) - \sum_{n=k+1}^N\bar{Y}_{kn}\bar{V}_n(i)\right]$$

1. Calculate the $\bar{Y}_{bus}$ model
2. Set slack bus to $V_{slack}\angle 0^\circ$
3. Set all other bus voltages to **Flat Start** $\hat{v} = [V_{set}\angle 0^\circ\forall N ]$
4. Write the $\bar{V}_k$ equations for all the other buses in the system
	1. PQ-type: $(*)$
	2. PV-type: TBD
5. Update all bus voltages using $(*)$ and (TBD)
	1. Note: slack bus voltage is still $V_{slack}\angle 0^\circ$
6. Compare $\hat{V}(i+1)$ against $\hat{V}(i)$ 
	1. $\Delta\hat{V}(i + 1) = \hat{V}(i + 1) - \hat{V}(i) \leq \epsilon$
``
$$\bar{V}_k(1 + 1) = \frac{1}{\bar{Y}_{kk}}\left[\frac{P_k - jQ_k}{\bar{V}_k^*(i)} - \sum_{n=1}^{k-1} \bar{Y}_{kn}\bar{V}_n(i+1) - \sum_{n=k+1}^N\bar{Y}_{kn}\bar{V}_n(i)\right]$$

#### For ANY PV Bus (Method (TBD)):
For PV Bus
Known: $P_k$, $V_k$
Unknown: $Q_k$, $\delta_k$
$$\bar{V}_k(i+1) = \frac{1} {\bar{Y}_{kk}}\left[\frac{P_k - jQ_k(i+1)}{\bar{V}_{k}(i)^*} - \sum...\right]$$
$$\bar{S}_k = P_k + jQ_k = \bar{V}\bar{I}_k^* =\bar{V}_k\left[\sum_{n=1}^N \bar{V}_{n}\bar{Y}_{kn}\right]^*$$
$$\hat{Y}_{BUS}\hat{V} = \hat{I}$$
$$\bar{I}_k = \bar{V}_1\bar{Y}_{k2} + \bar{V}_2\bar{Y}_{k2} + ...+ \bar{V}_N\bar{Y}_{kn}$$
$$Q_k = Im\left\{\bar{V}_k\left[\sum_{n=1}^N\bar{V}_n\bar{Y}_{kn}\right]^*\right\}$$
$$Q_k(i + 1) = Im\left\{\bar{V}_k(i)\left[\sum_{n=1}^N\bar{V}_n(i)\bar{Y}_{kn}\right]^*\right\}$$
Place this into $Q_k(i + 1)$
This will result in $\bar{V}_k'(i + 1)$
We'll need to revert the magnitude back to $\bar{V}_k(i+1)$
$$\bar{V}_k(i+1) = \frac{\bar{V}_k'(i+1)}{|\bar{V}_k'|} = |V_k|\angle \delta_k(i+1)$$
Or for a slightly quicker convergence, applying the Gauss-Seidel Method:
$$Q_k(i+1)= Im\left\{\bar{V}_k(i)\left[\sum_{n=1}^{k-1}V_n(i+1) \bar{Y}_{kn} + \sum_{n=k}^N\bar{V}_n(i)\bar{Y}_{kn}\right]^*\right\}$$
Method TBD (For PV Bus)
1. Solve for $Q_k(i+1)$  using the above
2. Use $Q_k(i+1)$ in $\bar{V}_k(i+1)$  to find $\bar{V_k}$.
3. Note: $V$ in the PV Bus **is** known

#### Overall method is iterative for all busses

$$\begin{matrix}i\\...\\...\\...\\...\\...\\...\\k\\...\\N\end{matrix}\begin{bmatrix}PQ\\PV\\PV\\PQ\\SLACK\\PQ\\...\\...\\...\\PV\end{bmatrix}\begin{bmatrix}\bar{V}_1(i)\\...\\...\\...\\...\\...\\...\\\bar{V}_k(i)\\...\\\bar{V}_N(i)\end{bmatrix}\longrightarrow\begin{bmatrix}\bar{V}_1(i+1)\\...\\...\\...\\...\\...\\...\\\bar{V}_k(i+1)\\...\\\bar{V}_N(i+1)\end{bmatrix}$$
$$i\longrightarrow \text{to } \Delta\hat{V} < \epsilon$$
Iterate through $i$ until convergence 
$$\Delta\hat{V} = \hat{V}(i+1) - \hat{V}(i)$$ 
Iterate  until $\Delta \hat{V} < \epsilon$ or $\Delta \hat{S} = \hat{S}(i+1) - \hat{S}(i)$
$$\Delta P_j\Delta Q < \epsilon$$
# Class 18
## Faults
Ideally, cleared in 8 cycle for distribution, 3 cycles for transmission which at 60Hz is about 48ms

![[Pasted image 20261125115032.png|906]]
All of these can have versions w/ or w/o impedance
Relay will detect current or ground/between lines open breakers
### Single Line to Ground
If current exceeds a particular amount for a particular time, breaker opens. 
If there is just a small amount of current, the fault could stick around.
### Line to Line

###  Double Line to Ground
### 3 $\phi$ (Symmetric)
Current to ground (if also connected) will be 0 if symmetric.
### Lightning Strike
![[Pasted image 20261125115049.png|869]]
Lines are overloaded. 
Ionizing oxygen in the air, creating plasma
Opens a pathway between phase and N

Phase-N voltage cannot cause ionization, but in a strike starts the ionization, it **is enough** voltage to **keep** the arc active after the strike passes.

Relay will sense the strike fault condition, open, then re-close the feeder breaker

Re-attempt test and repeat reclosure if fault not cleared.
If after number of attempts, lock out
