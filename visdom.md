# visualizing training

Launch `python -m visdom.server` in same place where training occurs

This automatically creates a server on the 8097th port (by default on visdom, can be changed with `-port` option

**If training is local**

head to [http://localhost:8097](http://localhost.com:8097)

**If training is remote**

Create forward ssh tunnel, for instance using

`ssh sequoia -L 4242:gpu101:8097` on local machine

And then, on local machine, go to [http://localhost:4242](http://localhost:4242)