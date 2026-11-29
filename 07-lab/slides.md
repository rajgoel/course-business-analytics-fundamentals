# Examples: Packing, Routing, Scheduling

===

## Exercise: Knapsack problem

> Given a set $I$ of items, where each item $i\in I$ has a given weight $w_i$ and value $v_i$,
> the knapsack problem is the problem of finding a selection of items to be selected such that 
> the given capacity $W$ of the knapsack is not exceed and the total value is maximised.

Model the knapsack problem as an integer program.

---

### Decision variables

<span class="fragment">

$$x_i =
\begin{cases}
1 & \text{if item } i \text{ is selected} \\\\
0 & \text{otherwise}
\end{cases}
$$

</span>

---

### Objective

<span class="fragment">

maximise $\displaystyle\sum_{i\in I} v_i x_i$

</span>

---

### Capacity constraints

$$\sum_{i \in I} w_i x_i \leq W$$<!-- .element: class="fragment" -->

---

### Binaries

$$x_i \in \lbrace 0,1 \rbrace \quad \textrm{ for all } i \in I$$

---

### Knapsack problem

maximise $\displaystyle\sum_{i\in I} v_i x_i$

subject to

$$\sum_{i \in I} w_i x_i \leq W$$
$$x_i \in \lbrace 0,1 \rbrace  \quad \textrm{ for all } i \in I$$

===

## Exercise: Bin packing problem

> Given a set $I$ of items, where each item $i \in I$ has a size $s_i$, the bin packing problem is the problem of assigning all items to as homogeneous bins 
> such that the total number of bins used is minimised and the total size of all items assigned to any bin does not exceed the bin's given capacity $C$.

Model the bin packing problem as an integer program assuming a large enough set $B$ of bins.

---

### Decision variables

<span class="fragment">

For each $i\in I$, $b\in B$:

$$
x_{i,b} =
\begin{cases}
1 & \text{if item } i \text{ is placed in bin } b \\\\
0 & \text{otherwise}
\end{cases}
$$

For each $b\in B$:
$$
y_b =
\begin{cases}
1 & \text{if bin } b \text{ is used} \\\\
0 & \text{otherwise}
\end{cases}
$$

</span>

---

### Objective

<span class="fragment">

minimise $\displaystyle\sum_{b\in B} y_b$

</span>

---

### Constraints

---

#### Assignments

Each item is assigned to exactly one bin:

$$\sum_{b \in B} x_{i,b} = 1 \quad \textrm{ for all } i \in I$$<!-- .element: class="fragment" -->

---

#### Size

The total size of all items assigned to any bin does not exceeded the bin's capacity:

$$\sum_{i \in I} s_i x_{i,b} \leq y_b C \quad \textrm{ for all } b \in B$$<!-- .element: class="fragment" -->

---

### Binaries

$$x_{i,b} \in \lbrace 0,1 \rbrace \quad \textrm{ for all } i \in I, b \in B$$
$$y_b \in \lbrace 0,1 \rbrace \quad \textrm{ for all } b \in B$$


---

### Bin packing problem

minimise $\displaystyle\sum_{b\in B} y_b$

subject to

$$\sum_{b \in B} x_{i,b} = 1 \quad \textrm{ for all } i \in I$$
$$\sum_{i \in I} s_i x_{i,b} \leq y_b C \quad \textrm{ for all } b \in B$$
$$x_{i,b} \in \lbrace 0,1 \rbrace  \quad \textrm{ for all } i \in I, b \in B$$
$$y_b \in \lbrace 0,1 \rbrace  \quad \textrm{ for all } b \in B$$

> [!NOTE]
> $y_b$ does not need an explicit upper bound. In an optimal solution $y_b$ will not be unnecessarily large.

===

## Example: Travelling Salesperson Problem

> Given a set $I$ of cities and a travel cost $c_{i,j}$ for each ordered pair of cities $(i,j)$,
> the travelling salesperson problem is the problem of finding a tour that visits each city exactly once, returns to the starting city, and has minimum total travel cost.

Model the travelling salesperson problem as an integer program.

---

### Decision variables

<span class="fragment">

$$
x_{i,j} =
\begin{cases}
1 & \text{if the tour goes from city } i \text{ to } j \\\\
0 & \text{otherwise}
\end{cases}
$$

</span>

---

### Objective

<span class="fragment">

minimise $\displaystyle\sum_{i\in I} \sum_{j \in I} c_{i,j} x_{i,j}$

</span>

---

### Constraints

Arrive and depart once at each city:

<span class="fragment">

$$\sum_{j\in I} x_{i,j} = 1 \quad \textrm{ for all } i \in I$$

$$\sum_{i\in I} x_{i,j} = 1 \quad \textrm{ for all } j \in I$$

</span>

---

### Binaries

$$x_{i,j} \in \lbrace 0,1 \rbrace  \quad \textrm{ for all } i \in I, j \in I$$

---

### Incomplete model

minimise $\displaystyle\sum_{i\in I} \sum_{j \in I}^n c_{i,j} x_{i,j}$

subject to

$$\sum_{j\in I} x_{i,j} = 1 \quad \textrm{ for all } i \in I$$
$$\sum_{i\in I} x_{i,j} = 1 \quad \textrm{ for all } j \in I$$
$$x_{i,j} \in \lbrace 0,1 \rbrace  \quad \textrm{ for all } i \in I, j \in I$$

> [!CAUTION]
> This model allows so-called **subtours**, i.e., multiple disconnected cycles.

---

### Subtour elimination

Subtours can be eliminated by adding auxiliary decision variables $u_i$ representing the position of city $i$ in the tour and respective constraints:

<span class="fragment">

$$u_j \geq u_i + 1 - M (1 - x_{i,j}) \quad \textrm{ for all } i \in I , j \in I \setminus \lbrace  i^* \rbrace $$
$$u_i \in \lbrace 1,2, \ldots, |I| \rbrace  \quad \textrm{ for all } i \in I$$

where $i^*$ is a dedicated starting city and $M$ is sufficiently large.

</span>

---

<!-- .slide: style="font-size:80%;"  -->

### Travelling Salesperson Problem

minimise $\displaystyle\sum_{i\in I} \sum_{j \in I}^n c_{i,j} x_{i,j}$

subject to

$$\sum_{j\in I} x_{i,j} = 1 \quad \textrm{ for all } i \in I$$
$$\sum_{i\in I} x_{i,j} = 1 \quad \textrm{ for all } j \in I$$
$$u_j \geq u_i + 1 - M (1 - x_{i,j}) \quad \textrm{ for all } i \in I , j \in I \setminus \lbrace  i^* \rbrace $$

$$x_{i,j} \in \lbrace 0,1\rbrace  \quad \textrm{ for all } i \in I, j \in I$$
$$u_i \in \lbrace 1,2, \ldots, |I| \rbrace  \quad \textrm{ for all } i \in I$$

where $i^*$ is a dedicated starting city and $M$ is sufficiently large.

> [!NOTE]
> In an optimal solution, we have $u_{i^*}=1$.

===

## Example: Minimum Tardiness Scheduling Problem

> Given a set $J$ of jobs, where each job $j \in J$ has a processing time $p_j$ and a due date $d_j$,
> the minimum total tardiness scheduling problem is the problem of finding a sequence in which to process all jobs on a single machine 
> so that the sum of the tardiness values $t_j = \max(0, c_j - d_j)$ is minimised, where $c_j$ is the completion time of job $j$.

Model the minimum total tardiness scheduling problem as an integer program.

---

### Decision variables

<span class="fragment">

$$
x_{i,j} =
\begin{cases}
1 & \text{if job } i \text{ precedes job } j \\\\
0 & \text{otherwise}
\end{cases}
$$

$c_j$ and $t_j$ are auxiliary variables representing the completion time and tardiness of job $j$.

</span>

---

### Objective 

<span class="fragment">

minimise $\displaystyle \sum_{j\in J} t_j$

</span>

---

### Constraints

---

#### Sequence

Every job has one predecessor and one successor:

<span class="fragment">

$$\sum_{j\in J} x_{i,j} = 1 \quad \textrm{ for all } i \in J$$

$$\sum_{i\in J} x_{i,j} = 1 \quad \textrm{ for all } j \in J$$

> [!NOTE]
> We assume that $j$ includes a dummy job $j^*$ indicating start and end.

</span>

---

#### Completion time

<span class="fragment">

$$c_j \geq c_i + p_j - M (1 - x_{i,j}) \quad \textrm{ for all } i \in J, j \in J\setminus \lbrace  j^* \rbrace$$

where $M$ is a large constant (e.g., sum of all processing times).

> [!NOTE]
> The completion time of the dummy job $j^*$ is unconstrained.

</span>

---


#### Tardiness

<span class="fragment">

$$t_j \geq c_j - d_j \quad \textrm{ for all } j \in J$$

$$t_j \geq 0 \quad \textrm{ for all } j \in J$$

> [!IMPORTANT]
> $t_j = \max(0, c_j - d_j)$ is not linear and must not be used.

</span>

---

### Binaries

$$x_{i,j} \in \lbrace 0,1 \rbrace  \quad \textrm{ for all } i \in J, j \in J$$

---

<!-- .slide: style="font-size:80%;"  -->

### Minimum Tardiness Scheduling Problem

minimise $\displaystyle\sum_{j\in J} t_j$

subject to

$$\sum_{j\in J} x_{i,j} = 1 \quad \textrm{ for all } i \in J$$
$$\sum_{i\in J} x_{i,j} = 1 \quad \textrm{ for all } j \in J$$

$$c_j \geq c_i + p_j - M (1 - x_{i,j}) \quad \textrm{ for all } i \in J, j \in J\setminus \lbrace  j^* \rbrace$$
$$t_j \geq c_j - d_j \quad \textrm{ for all } j \in J$$
$$t_j \geq 0 \quad \textrm{ for all } j \in J$$

$$x_{i,j} \in \lbrace 0,1 \rbrace  \quad \textrm{ for all } i \in J, j \in J$$

where $M$ is a large constant (e.g., sum of all processing times).

> [!NOTE]
> $c_j$ and $t_j$ do not need explicit upper bounds.
