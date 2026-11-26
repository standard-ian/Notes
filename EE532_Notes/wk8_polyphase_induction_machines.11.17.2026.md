# Class 14
## 6.4 Capability Curve
Recall the Approximate Equivalent Circuit
```tikz
\usepackage{circuitikz}
\begin{document}
	\begin{circuitikz}[american, scale=2, font=\Large]
		\draw(0,0)
		to[sV, l=$V_1$]++(0,2)
		to[short, i=$i_1$]++(1,0)
		coordinate(A)
		to[inductor, l=$jX_m$]++(0,-2);
		
		\draw(A)
		to[inductor, l=$jX_1$]++(2,0)
		to[inductor, l=$jX_2$]++(2,0)
		to[generic, l=$\frac{r_2}{s}$]++(0,-2)
		--++(-5,0);
		
	\end{circuitikz}
\end{document}
```
$$T_{mT} \approx \frac{V^2}{2(L_1 + L_2) \omega_e^2}\tag{38}$$
$$T_{mT} \propto \frac{V_1^2}{\omega_e^2} \text{  or  } T_{mT} \propto\frac{V_1^2}{P_1^2\omega_{sm}^2}\tag{39}$$


![[Pasted image 20261117175257.png|729]]

Max torque can be maintained only up until the voltage limit of the motor.
At max voltage $V_1$ it is now fixed, if max $\omega_{sm}$, synchronous mechanical speed, continues to increase, the torque decrease exponentially, by $39$.


#### Rated Torque Relationships with Speed
Know:
$$P_R = T_R \omega_m = T_R\omega_{sm}(1-S_R)$$
$$T_R = \frac{P_R}{\omega_{sm}(1-S_R)}$$
When we reach rated power then at rated slip $S_R$, torque must decay by:
$$T_R \propto \frac{P_R}{\omega_{sm}}\tag{29}$$

For $T_{mT}$, voltage sets the limit. 
For $T_{R}$, power sets the limit. 
![[Pasted image 20261117181223.png|868]]
Generally, should not operate at $T_{mT}$

Under this exponential curve, the $T_{mT} \text{ vs. } S$ curve exists infinitely, with max height reaching only the $T_{mT}$ curve above.

## 6.5 Speed Control of Induction Machines
The speed can be changed with modulation of the following:
1. Electrical Frequency $\omega_e$
2. Poles 
3. Rotor Resistance $r_2$

Why does changing the voltage allow us to maintain torque for a given frequency?
$$V = \frac{Nd\phi}{dt}$$
$$\phi = \frac{1}{N}\int V(t) dt$$
If $V(t) = V_m\sin(\omega_et)$
$$\phi = \left(\frac{V_m}{N\omega_e}\right)\cos(\omega_et)$$
By increasing voltage proportional to frequency (**volt-hertz method**) you can maintain a constant torque as frequency changes.

## 6.6 Doubly Fed Induction Generator (DFIG)
Used in wind turbines
```tikz
\usepackage{circuitikz}
\begin{document}
	\begin{circuitikz}[american, scale=2, font=\Large]
		\draw(0,0)
		to[sV, l=$V_1$]++(0,2)
		to[generic, a=$r_1$, i>_=$i_1$]++(2,0)
		to[inductor, l=$jX_1$]++(2,0)
		coordinate(A)
		to[inductor, l=$jX_m$]++(0,-2);
		
		\draw(A)
		to[inductor, l=$jX_2$]++(2,0)
		to[generic, a=$\frac{r_2}{s}$]++(2,0)
		to[sV, l=$V_2$]++(0,-2)	
		--++(-8,0);
		
	\end{circuitikz}
\end{document}
```

#### Option 1: DC -DC Frequency Converter
Gearbox can be optional if using magnets
![[Pasted image 20261117190125.png|994]]
Converter must be sized at the full rated power of the grid - LARGE!
#### Option 2: DFIG
![[Pasted image 20261117191021.png|992]]
By only controlling the slip frequency, the converter only has to be rated at a fraction of the rated power of the grid
We only need to control the difference in power relative to the rated value
# Class 15
## 6.6 DFIG for Wind Turbines
Looking at the DFIG introduced last class, the key thing is there are windings on the rotor and they are connected with brushes to the three phases from the grid on the rotor. 
If we add $f_r$ the rotor frequency to the $sf_e$ from the grid, we get $fe$.
$$f_e = f_r + sf_e$$
$$\omega_e = \omega_r + s\omega_e$$
$$s = \frac{f_e - f_r}{f_e}$$

```tikz
\usepackage{circuitikz}
\begin{document}
	\begin{circuitikz}[american, scale=2, font=\Large]
		\draw(0,0)
		to[sV, l=$V_1$]++(0,2)
		to[generic, a=$r_1$, i>_=$i_1$]++(2,0)
		to[inductor, l=$jX_1$]++(2,0)
		coordinate(A)
		to[inductor, l=$j\omega_eL_m$, i=$i_m$]++(0,-2);
		
		\draw(A)
		to[inductor, l=$jX_2$]++(2,0)
		to[generic, i_<=$i_2$, a=$\frac{r_2}{s}$]++(2,0)
		to[sV, l=$\frac{V_2}{s}$]++(0,-2)	
		--++(-8,0);
		
	\end{circuitikz}
\end{document}
```
The current is defined as positive in both directions
$$V_1 = Ri_1 + j\omega_eL_1i_1 + j\omega_eL_m(i_1 + i_2)\tag{1}$$
The magnetizing term is made up of the current from $i_1$ and $i_2$.
$$\frac{V_2}{s} = \frac{r_2}{s}i_2 + j\omega_e L_2i_2 + j\omega_eL_m(i_1 + i_2)$$
Multiply through by $s$
$$V_2 = r_2 i_2+js\omega_eL_2i_2 + js\omega_eL_m(i_1 + i_2) \tag{2}$$
If $V_2$ is zero, that is short circuited and is a regular induction machine. 
Both inductances have a frequency that is related to the rotor current - this is the slip frequency.

Let magnetizing flux linkage be:
$$\lambda_m = L_m(i_1 + i_2)\tag{3}$$
Stator flux linkage:
$$\lambda_1 = L_2i_1 + L_m(i_1 + i_2)\tag{4}$$
$$=L_1i_2 + \lambda_m\tag{5}$$
Rotor flux linkage:
$$\lambda_2 = L_2i_2 + L_m(i_1 + i_2)\tag{6}$$
$$\lambda_2 = L_2i_2 + \lambda_m\tag{7}$$
$3\to 1$
$$V_1 = r_1 i_1 + j\omega_e L_1i_1 + j\omega_2 \lambda_m\tag{8}$$
$5\to 8$
$$V_1 = r_1i_1 + j\omega_e \lambda_1 \tag{9}$$
$3\to 2$
$$V_2 = r_2 i_2 + js\omega_eL_2i_2 + js\omega_e\lambda_m\tag{10}$$
$7\to 10$
$$V_2 = r_2 i_2 + js\omega_e \lambda_2\tag{11}$$
We've now got the stator and rotor voltages written in terms of flux linkage.

### Power Flow
$$S_1 = 3V_1i_1^*\tag{12}$$
#### Stator
$8\to 12$
$$S_1 = 3\left[r_1 i_1 + j\omega_e L_1i_1 + j\omega_e\lambda_m\right]i_1^*$$
$$= 3r_1|i_1|^2 + j3\omega_eL_1|i_2|^2 + 3\omega_e \lambda_mi_1^*\tag{13}$$
#### Rotor
$10\to14$
$$S_2 = 3V_2i_2^*\tag{14}$$
$$S_2 = 3\left[r_2i_2 + js\omega_eL_2i_2 + js\omega_e\lambda_m\right]i_2^*$$
$$S_2 = 3r_2|i_2|^2+ j3s\omega_eL_2|i_2|^2 + 3s\omega_e j\lambda_mi_2^*\tag{15}$$

From $3$
$$i^* = \frac{\lambda_m^*}{L_m} - i_2^* \tag{16}$$
$$10 \to 13$$
$$S_1 = 3r_1|i_1|^2 + j3\omega_eL_1|i_1|^2 + j3\omega_e\frac{\lambda_m|^2}{L_m} - 3\omega_e[j\lambda_mi_2^*]\tag{17}$$
The first term is real, loss
The second 2 terms are imaginary. The 3rd term is creating the magnetizing field in the air gap.

We're still unclear if the final term is real or imaginary.
Note: assume the magnetizing flux $\lambda_m$ has a real and imaginary part.
$$\lambda_m = (a + jb)$$
So does the current
$$i_2^* = c + jd$$
Then, 
$$\lambda_mi_2^* = (a + jb) (c + jd) = (ac-bd) + j(ad + bc)$$
Therefore, 
$$Im\left\{\lambda_mi_2^*\right\} = ad + bc \tag{18}$$
But
$$-j\lambda_mi_2^* = -j(ac-bd) + (ad + bc)$$
Therefore
$$-Re\left\{j\lambda_mi_2^*\right\} = ad + bc\tag{19}$$
Comparing $18$ and $19$, 
$$-Re\left\{j\lambda_mi_2^*\right\} = Im\left\{\lambda_mi_2^*\right\}$$
We can look back at $17$ and say that the total stator real power from $17$ is:
$$P_1 = Re\left\{S_1\right\} = 3r_1|i_1|^2 + 3\omega_e\ Im\left\{\lambda_m i_2^*\right\}$$
Neglect the loss term and:
$$\boxed{P_1 \approx 3\omega_eIm\left\{\lambda_mi_2^*\right\} \tag{21}}$$
Now we can look to the rotor power. 
Comparing $15$ and $17$ the difference is $s$.

From $15$, the rotor side power is 
$$P_2 = Re\left\{S_2\right\}$$
$$P_2 = 3r_2|i_2|^2 + 3s\omega_eRe\left\{j\lambda_mi_2^*\right\}\tag{20}$$
Neglecting loss:
$$\boxed{P_2 \approx -3s\omega_eIm\left\{\lambda_mi_2^*\right\}}\tag{22}$$

Looking at these power terms for rotor ($22$) and stator ($23$), we can see the difference is the slip term.
$$P_2 = -sP_1\tag{23}$$
The direction of the rotor power flow depends on the slip. 
If the slip is 0, this is a synchronous machine.


