## Random field
### Entanglement entropy for different Jz in random field
![alt text](image.png)

This DOES NOT look like logarithmic growth for large times. Hypothesis: not enough averaging --> go to averaging 100
Other hypothesis: time step too big

![alt text](image-2.png)

This is a test with smaller time step: N_rand = 50, J = 1, Jz_list = [0, 0.2], W = 5, L = 10, max_weight = 1e-6 # as in paper, T = J * 200, dt = 0.02, N = int(T/dt)

![](image-3.png)

dt = 0.05, Nrand = 5, but I don't plot everything

![alt text](image-4.png)

N_rand = 20
J = 1
Jz_list = [0, 0.01, 0.2]
W = 5
L = 10
max_weight = 1e-6 # as in paper
# extract chi_max at each time step, plot log chi_max as a function of time --> saturates
T = J * 500
dt = 0.05
N = int(T/dt)

### Entanglement entropy for different eta in random field
![alt text](image-1.png)

## Audry Andre field
### Entanglement entropy for different Jz in Audry Andre field

### Entanglement entropy for different eta in random field