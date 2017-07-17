# Time

The number of workers for the dataloader should be set so that the data loading is not blocking in the loop iterations.

opt.nThreads = 32 works well in my experimentation with GTEA (color images of size 224x224)