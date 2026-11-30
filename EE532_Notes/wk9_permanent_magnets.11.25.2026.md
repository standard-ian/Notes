# Class 16
## Doubly Fed Induction Generator (DFIG)
Allows savings on converter since it's only handling the difference between the rotor and the grid. Not the full rated power.

If the grid frequency is 60Hz and the rotor is at 55Hz, the slip frequency is 5Hz.

$$P_{gen} = T\omega_m$$
The converter will be able to account for some range of slip frequency $sf_e$. 
$f_e$ is fixed, and $f_r$ varies from the resource, like wind.
$$sF_e = f_e - f_r$$
## 7.0 Permanent Magnets
Consider a magnetic circuit as shown.
![[Pasted image 20261130113747.png]]
Reluctance:
$$\mathcal{R}_m = \frac{l_m}{\mu_0\mu_r A}\tag{0}$$
We must have a flux that is flowing
$$\phi_w = \frac{Ni}{\mathcal{R}_m}$$
$$B_mA_m = \frac{Ni \mu_0\mu_rA_m}{l_m}$$
$$\frac{B_m}{\mu_0\mu_r} = \frac{N_i}{l_m}$$
There is a magnetic field intensity, $H_m$, which is a function of current
$$H_m(i) =\frac{Ni}{l_m} $$

This is just some material, there is a field intensity that is a function of how much current is added.

If we imagine the reluctance section $\mu_r$ is swapped for a permanent magnet, represented by a $\uparrow$.
![[Pasted image 20261130113800.png|964]]

Most EM textbooks define magnetic flux density in a magnet as:
$$B_m(H_m) = \mu_0\bar{H}_m + \mu_0 \bar{M} \tag{1}$$
$\bar{H}_m$ is the field from a current source. So there is this, as well as the field **from the magnet itself**.

$\bar{M}$ is the **magnetizing vector**.

$$\bar{M} = M_x\hat{x} + M_y \hat{y} + M_z \hat{z}$$
Most texts on electric machines describe the field in a magnet by
$$B_m(H_m) = \mu_0\mu_r H_m +  B_{mr}\tag{2}$$
Where $B_{mr}$ is called the **residual magnetic flux density** or **remnant magnetic flux density**
$$B_{mr} = \mu_0 M_r \tag{3}$$
Where $\mu_r=$ relative permeability.

Note between the two definitions, the $B_{mr}$ term is the same, but the Machines version has the $\mu_r$ in the first term. 
How can they both be right? Since:
$$\mu_0 \bar{H_m} \neq \mu_0\mu_r H_m$$
$$$$
$2$ can be plotted:
![[Pasted image 20261130115739.png|639]]

Usually, a field is applied that **opposes** the permanent magnet, because we're concerned with de-magnetizing.
So the convention is to think of $H_m$ is opposite $B_{mr}$

When $B_m = 0$ , the only field is from the permanent magnet.
$$H_m = -\frac{B_{mr}}{\mu_0\mu_r}$$

Since $H_{m}$ is a function of current, if there is no current, there is no field from the winding, but there is still field from the permanent magnet.
 If the current is 0, $B_m$ is just purely the permanent magnet flux density $B_{mr}$.

$H_C$ represents when the field of the magnet is cancelled out, where the plot crosses $B_m = 0$. The field inside the magnet becomes 0.

We'll get back to.....
$$\mu_0 \bar{H_m} \neq \mu_0\mu_r H_m$$
## 7.1 $M-H_m$ and $B_m - H_m$ Curves
Shown in the previous section is the $B_m - H_m$ curve.

If enough field could be put into the magnet, the field of its magnetic material could be reversed.

This can be thought of through the $M-H_m$ curve
![[Pasted image 20261130121331.png|429]]
How can the magnetic field be flipped from:
$$\bar{M} = M_R (\uparrow) \longrightarrow \bar{M} = -M_r(\downarrow)$$

As $M$ is a function of $H_m$, we need to change $1$:
$$B_m(H_m) = \mu_0H_m + \mu_0 M(H_m)\tag{5}$$

1.  at $H_m = 0$
$$B_m(0) = \mu_0 M(0) = \mu_0 M_r = B_{mr}$$
2. at $-H_{ci} < H_m < H_{ci}$
	As $M$ constant for $H_m < |H_{ci}|$
	$$M(H_m) = M_r\tag{6}$$
	$6\to 5$
	$$B_m(H_m) = \mu_0H_m + \mu_0M_r$$
	$$B_m(H_m) = \mu_0H_m + B_{mr}\tag{7}$$
	This is just the straight diagonal line on the bottom plot above.
	
3. at $B_m(H_m) = 0$
	Looking back at $5$ if $B_m$ is 0, 
	$$0 = \mu_0H_m + B_{mr}$$
	$$H_m = \frac{-B_{mr}}{\mu_0}=-H_{i} = \text{coercive field or "coercivity"}$$
So if we do flip the magnet, the curve on the bottom is the mirror image of the curve on top.

$H_{ci}$ is called the **intrinsic coercivity** or the field intensity needed to flip the magnet.

Note: if $|H_{ci}| > |M_r|$ this is called a **Type 2** magnet.


As field is applied, the magnitude of the permanent magnet can decay over time ($M_r$ is not held constant), it then has a gradient.

Since $M$ is now a function of $H_m$
$$M(H_m) = \mathcal{X}H_m + M_r\tag{8}$$
$\mathcal{X}$ is the **susceptibility** or **the degree of the magnetization to the field intensity**
We can substitute $8\to 1$
In $1$ it wasn't explicitly written, but $M$ was a function of $H_m$
$$B_m = \mu_0H_m + \mu_0(\mathcal{X} H_m + M_r)$$
$$B_m = \mu_0 (1 + \mathcal{X})H_m + \mu_0 M_r\tag{9}$$
We can define $\mu_r = 1 + \mathcal{X}$, and 
$$B_m =  \mu_0\mu_r H_m + \mu_0M_r$$
So we can see that $1$ is the same as $2$ just because in $1$ it is not explicitly stated that $\bar{M}$ is a function of $H_m$.

The relative permeability is explicitly written, but we are assuming a linearity.

Plotting equation $2$ again:
![[Pasted image 20261130124415.png|480]]

But see that low grade magnets start tapering off in a non-linear manner. This leads to a **recoil line for low grade magnets** where it is partially de-magnetized.

## Permanent Magnet History
Up until the 80s there was something called "Alnico" 
Ferrite is also used in cheaper electronics
Sumerium Cobalt is pretty good, but very expensive
Neodymium Iron Boron magnets really revolutionized - lots of current before demagnetization. 
![[Pasted image 20261130125422.png|912]]
This plot describes properties of different types of permanent magnets.

