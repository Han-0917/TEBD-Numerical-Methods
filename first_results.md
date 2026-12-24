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
T = J * 500
dt = 0.05
N = int(T/dt)

![alt text](image-5.png)

N_rand = 3
J = 1
Jz_list = [0, 0.01, 0.2]
W = 5
L = 6
max_weight = 1e-6 # as in paper
T = J * 200
dt = 0.05
N = int(T/dt)

with initial state random, not Neel --> try to get away the peak at low times (doesn't work here though)

![alt text](image-6.png)

initial state random, not Neel.

N_rand = 10
J = 1
Jz_list = [0, 0.2]
W = 5
L = 6
max_weight = 1e-6 # as in paper
T = J * 200
dt = 0.05
N = int(T/dt)

![alt text](image-7.png)

initial state random, not Neel.

N_rand = 5
J = 1
Jz_list = [0, 0.01,  0.2]
W = 5
L = 6
max_weight = 1e-6 # as in paper
T = J * 1000
dt = 0.05
N = int(T/dt)

![alt text](image-8.png)

L, eta, n_real = 10, 5., 100             chain length, field strength eta/J_perp, number of field realisations

Jz_list = [0, 0.01, 0.2]
field_type = 'random'                   'random' (h_i in [-eta, eta]) or 'aubry' (eta cos(2 pi alpha i + phi))

dt, T = 0.05, 1000                       constant time step, final time (T = 1000 reaches the range of the paper)

max_weight = 1e-6  

initial is a Neel state

### Entanglement entropy for different eta in random field
![alt text](image-1.png)

![alt text](image-9.png)

L, n_real = 10, 20
eta_list = [0., 0.1, 2., 8.]
Jz_pair = [0, 0.1]
field_type = 'random'
dt, T = 0.05, 100
max_weight = 1e-6

That's too little field realizations to be compared to the other graph. Also, time would need to be larger.

### Staggered magnetization after certain time, averaged, in function of disorder strength for different J_z

![alt text](image-10.png)

L, n_real = 10, 30
Jz_list = np.linspace(0, 5, 5)
eta_list = np.linspace(0, 8, 5)
window = (20, 40)                        m_s is averaged over this time interval (units 1/J_perp) and over the fields
field_type = 'random'                    or 'aubry'
dt = 0.05
max_weight = 1e-6

![alt text](image-13.png)

L, n_real = 10, 40
Jz_list = np.array([0.0, 1.0, 5.0, 8.0])
eta_list = np.linspace(0, 9, 15)
window = (20, 40)                        m_s is averaged over this time interval (units 1/J_perp) and over the fields
field_type = 'random'                    or 'aubry'
dt = 0.05
max_weight = 1e-6

![alt text](image-14.png)

L, n_real = 10, 50
Jz_list = np.array([0.0, 1.0, 5.0, 8.0])
eta_list = np.linspace(0, 9, 25)
window = (20, 40)                        m_s is averaged over this time interval (units 1/J_perp) and over the fields
field_type = 'random'                    or 'aubry'
dt = 0.05
max_weight = 1e-6



### Phase diagram for eta/J_perp and J_z/J_perp

![alt text](image-11.png)

L, n_real = 10, 30
n_eta, n_Jz = 5, 5                      # grid size
eta_max, Jz_max = 8., 5.
window = (20, 40)
field_type = 'random'
dt = 0.05
max_weight = 1e-6

![alt text](image-12.png)

L, n_real = 10, 30
n_eta, n_Jz = 10, 15                      # grid size
eta_max, Jz_max = 8., 5.
window = (20, 40)
field_type = 'random'
dt = 0.05
max_weight = 1e-6




## Audry Andre field
### Entanglement entropy for different Jz in Audry Andre field

### Entanglement entropy for different eta in random field