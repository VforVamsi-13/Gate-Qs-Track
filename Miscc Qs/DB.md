

---
# [GO Classes CS 2026 | All India Mock Test 1 | Question: 55](https://gateoverflow.in/504710/go-classes-cs-2026-all-india-mock-test-1-question-55)

Suppose we have a relation $\mathrm{T}(\mathrm{P}, \mathrm{C}, \mathrm{I})$ representing the following tree. That is, nodes are represented by distinct integers, and the meaning of a tuple ( $\mathrm{p}, \mathrm{c}, \mathrm{i}$ ) in $\mathrm{T}$ is that node $\mathrm{c}$ is the $\mathrm{i}$th child of node $\mathrm{p}$ , from the left. Attribute $\mathrm{C}$ is the primary key in $\mathrm{T}$. For every node, except the root, we have a tuple in $\mathrm{T}$.  
 

![](https://cdn.mathpix.com/snip/images/o51QuZgquQJ2R1na1r3jRf9KQ4SaXwdt-0dIgvJmSTM.original.fullsize.png)

  
The following relational algebra query is made on the database.  
$$  
\begin{aligned}  
& R 1(C 1, C 2):=\pi_{C 1, C 2}\left(\sigma_{I 2>I 1}\left(\rho_{T 1(P, C 1, I 1)}(T) \bowtie \rho_{T 2(P, C 2, I 2)}(T)\right)\right) \\\\  
& R 2(C 1, C 3):=\pi_{C 1, C 3}\left(\sigma_{I 2>I 1 \text { AND I3>I2 }} \left(\rho_{T 1(P, C 1, I 1)}(T) \bowtie \rho_{T 2(P, C 2, I 2)}(T) \bowtie \rho_{T 3(P, C 3, I 3)}(T)\right)\right) \\\\  
& A N S W E R:=R 1-R 2  
\end{aligned}  
$$  
The number of rows in ANSWER is?

---

