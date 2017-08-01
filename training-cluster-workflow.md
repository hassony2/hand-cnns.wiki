# Reserve gpu

tmux

`ssh sequoia`

`gimtitan`

note which gpu is reserved: gpu_nb

`source activate pytorch-env`

`cd /sequoia/data1/yhasson/code/hand-cnns`

## setup visualization server

`C-b + %` create vertical pane

`ssh sequoia`

`ssh gpu{gpu__nb}`

`source activate pytorch-env`

`cd /sequoia/data1/yhasson/code/hand-cnns`

`python -m visdom.server -port 2536`

## setup ssh forwarding 

`C-b + "` new horizontal pane

 `ssh sequoia -L 4242:gpu101:2536`

then go to [http://localhost:4242](http://localhost:4242)

# Launch script

go back to first window

`python c3d_train.py --exp_id gazep-pretrained-subj-1 --leave_out 1 --batch_size 8 --criterion CE --display_freq 100 --threads 3 --epochs 50`