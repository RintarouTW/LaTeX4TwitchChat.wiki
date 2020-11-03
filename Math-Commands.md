## LaTeX

```
$\LaTeX$ : Inline Mode
$$\LaTeX$$ : Display Mode
```

## Graph (Graphviz)

```
!dot digraph {1->2,3->6}
!dot graph {1--2,3--6}
```
support graphviz dot language.

```
!ddot digraph {1->2,3->6}
```
draw the graph for dark mode.

```
!graph {1--2,3--6}
```
convenient way for !ddot graph.

```
!digraph {1->2,3->6}
```

```
!graph -i {1--2, 3--6}
!digraph -i {1->2, 3->6}
```
inverse the rankdir

convenient way for !ddot digraph.

## Matrix

```
!matrix [a,b,c; d,e,f]
```
convenient way to present a matrix.

```
!gauss [1,2,3; 4,5,6]
```
gauss-elimination on matrix.

## Math Calculator

```
!mc m=[1,2,3;4,5,6]
```
assign m as matrix

```
!mc m*[2,1,2]
```
matrix multiplication

```
!mc 3(1+5)/2
```
arithmetic operations

## Plot

```
!plot x + cos(x) - sin(x)
```
plot the input function: f(x)
