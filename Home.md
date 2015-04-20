Welcome to the pyret-d3 wiki!

Here are some interesting test cases:

1) **Parabola** which is continuous but is discontinuous in the view.
This also has floating points as the boundaries.

    xy-plot(lam(x): (-1 * (x * x)) + 2 end, I.red).plot(-3.1, 3.1, -1.1, 1.1)

2) **Regtangular hyperbola** has one undefined point and the graph approach + and - infinity.
This also has rational numbers as the boundaries.

    xy-plot(1 / _, I.red).plot(-10 / 3, 10 / 3, -10 / 3, 10 / 3)

3) **Step function** is discontinuous.

    xy-plot(lam(x): num-floor(x) * 100 end, I.red).plot(0, 3, 0, 300)

4) **Like step function** is continuous, though it looks like a step function.

    f = lam(x):
      ask:
        | x < 10000 then: 10000
        | (10000 <= x) and (x <= 10100) then: x
        | x > 10100 then: 10100
      end
    end
    xy-plot(f, I.red).plot(-20000, 60000, 9500, 10200)

5) **Bignum**

    x-value = 10000000000000000000000000000000000000
    xy-plot(_ + 0, I.red).plot(x-value, x-value + 1, x-value, x-value + 1)   

6) **Dense**

    xy-plot(lam(x): num-sin(1 / x) end, I.red).plot(-1, 1, -1, 1)

_Current issues_: xy-plot takes long time to plot this. It also can't plot the middle part of the graph.

7) **Exponential**

    xy-plot(lam(x): num-expt(2, x) end, I.red).plot(-10, 10, -10, 10)

8) **Invalid exponential**

    xy-plot(lam(x): num-expt(-2, x) end, I.red).plot(-10, 10, -10, 10)

9) **Sqrt** contains complex numbers

    xy-plot(lam(x): num-sqrt(x) end, I.red).plot(-10, 10, -10, 10)