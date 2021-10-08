### Background
We can first start with the Bohr model which looks at electrons as fixed orbits moving at a constant radius around the nucleus. But we know that electrons do not move in fixed orbits but rather random paths. We cannot know the individual location and movements of certain electrons but we can see where they spend a percentage of their time. An orbital is a probability of the presence of an electron at a given place and time. The use of atomic orbitals allows us to interpret molecular properties and charge distributions in terms of atomic properties and charges

Orbital representations can be classified as STO and GTO. Both of these representations are functions of
the radius.

Slater type orbitals (STO)

<a href="https://www.codecogs.com/eqnedit.php?latex=(\frac{\zeta^{3}}{\pi})^{0.5}e^{-\zeta{r}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?(\frac{\zeta^{3}}{\pi})^{0.5}e^{-\zeta{r}}" title="(\frac{\zeta^{3}}{\pi})^{0.5}e^{-\zeta{r}}" /></a>

In lecture we saw the contribution of alpha (α), its a typo that should have been zeta, ζ which is a constant related to the width of the orbital or we can also think of the effective charge of the nucleus for STOs.

Gaussian type orbitals (GTO)

<a href="https://www.codecogs.com/eqnedit.php?latex=(\frac{2\alpha&space;}{\pi})^{0.75}e^{-\alpha{r^{2}}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?(\frac{2\alpha&space;}{\pi})^{0.75}e^{-\alpha{r^{2}}}" title="(\frac{2\alpha }{\pi})^{0.75}e^{-\alpha{r^{2}}}" /></a>

The GTOs is a function that is only the radial part of the orbit changes.

You will investigate how the Gaussian functions are computed, combined, and how the number of Gaussians affects the accuracy of the combined model.

### Today's Practice
Let's go to the website: http://shodor.org/succeed-1.0/programs/compchem98/labs/sto/

For Section 1:
For this, the Gaussian function is accurately describing the molecule. The defining characteristic of Gaussian type orbital is its radial part:

<a href="https://www.codecogs.com/eqnedit.php?latex=e^{-\alpha{r^{2}}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?e^{-\alpha{r^{2}}}" title="e^{-\alpha{r^{2}}}" /></a>

r is the length of the electron position vector r and α is a real parameter. The parameter α may be taken from tables of atomic orbital basis sets, which are often contained in quantum chemical computer programs, or can be downloaded from the web. Here for Hydrogen, the α = 0.4166

### Interpreting the plot of radius verses Gaussian
The x-axis is the radius distance. r=0 is the nucleus. The Gaussian function becomes flat at the top and at larger values of r=3, the values fall off. Remember the y-axis is the function of the radius.


### For Part 2

Instead of 'Gaussian Order Form' link go to: https://www.basissetexchange.org/

You will need to click on the hydrogen atom on the periodic table. Then you will select `STO-3G` from the list. Then in the Download Basis Set, you can select Gaussian or NWChem format. Then click on 'Get Basis Set'.

This is a basis set for hydrogen. The left list is alpha values, and the right list is coefficients which will be used to sum up the three gaussians.

### Questions to think about and what is due?

To be updated