Welcome to the pyret-d3 wiki!

Here are some interesting test cases:

1) **Parabola** which is continuous but is discontinuous in the view.
This also has floating points as the edges.

    J.xy-plot(lam(x): (-1 * (x * x)) + 2 end, -3.1, 3.1, -1, 1)

_Current issues_: ends of the graph disappear

2) **Regtangular hyperbola** has one undefined point and the graph approach + and - infinity.
This also has rational numbers as the edges.

    J.xy-plot(1 / _, -10 / 3, 10 / 3, -10 / 3, 10 / 3)

3) **Step function** is discontinuous.

    J.xy-plot(lam(x): num-floor(x) * 100 end, 0, 3, 0, 300)

4) **Like step function** is continuous, though it looks like a step function.

    f = lam(x):
      ask:
        | x < 10000 then: 10000
        | (10000 <= x) and (x <= 10100) then: x
        | x > 10100 then: 10100
      end
    end
    J.xy-plot(f, -20000, 60000, 9500, 10200)

5) **Bignum**

    x-value = 10000000000000000000000000000000000000
    J.xy-plot(_ + 0, x-value, x-value + 1, x-value, x-value + 1)   

_Current issues_: axis disappears

6) **Dense**

    J.xy-plot(lam(x): num-sin(1 / x) end, -1, 1, -1, 1)

_Current issues_: xy-plot takes long time to plot this. It also can't plot the middle part of the graph.

7) **Exponential**

    J.xy-plot(lam(x): num-expt(2, x) end, -10, 10, -10, 10)

8) **Invalid exponential**

    J.xy-plot(lam(x): num-expt(-2, x) end, -10, 10, -10, 10)

9) **Sqrt** contains complex numbers

    J.xy-plot(lam(x): num-sqrt(x) end, -10, 10, -10, 10)