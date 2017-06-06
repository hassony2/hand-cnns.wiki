# NYU dataset

In this dataset there are 36 points of interest, that's a lot !

It is helpfull to have the links between the relevant joints to be able to draw the skeleton

When all the joints are active (self.keep_joints == None), a sensible choice of joints could be : 

```python
self.links·=·[(0,·1),·(1,·2),·(2,·3),·(3,·4),·(4,·5),
    (6,·7),·(7,·8),·(8,·9),·(9,·10),·(10,·11),
    (12,·13),·(13,·14),·(14,·15),·(15,·16),·(16,·17),
    (18,·19),·(19,·20),·(20,·21),·(21,·22),·(22,·23),
    (24,·25),·(25,·26),·(26,·27),·(27,·28),·(28,·29),
    (35,·5),·(35,·11),·(35,·17),·(35,·23),·(35,·29)]
```

For a subset of joints that focus on the articulations, use 

```python
self.keep_joints·=·[0,·2,·4,··#·little
   6,·8,·10,··#·ring
   12,·14,·16,··#·middle
   18,·20,·22,··#·index
   24,·25,·27,··#·thumb
   30,·31,··#·wrist
   32]··#·palm
```

Use `nyu-joints = True` to use the joints from the original article [Real-Time Continuous Pose Recovery of Human Hands Using Convolutional Networks](https://github.com/hassony2/inria/wiki/nyu-dataset), this will also use the links from [Hands deep in deep learning](https://github.com/hassony2/inria/wiki/1502.06807) for visualization