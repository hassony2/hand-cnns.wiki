# Time

## Worker number for data loading

The number of workers for the dataloader should be set so that the data loading is not blocking in the loop iterations.

opt.nThreads = 32 to 128 work well in my experimentations with GTEA (color images of size 224x224)

## Image loading

cv2.VideoCapture vs cv2.imread() reader vs PIL Image.open()

All experiments done on image of size 320*240 for Image.open() and cv2.imread()

for cv2.VideoCapture on full resolution videos (>1000 pixels) 

##  cv2.imread() reader vs PIL Image.open()

First instance of Image.open() is much slower then cv2.read (3 vs 30ms)

but on following iterations Image.open() is faster (at least 5 times) !

Therefore, in the long run, Image.open() is preferable

cv2.imread() is much slower (4-6 times) then Image.open()

But cv2.imread returns numpy arrays, whereas Image.open() returns PIL images, which then take time to convert to numpy array

The conversion for one image of size 320*240 takes 3-4 ms with np.assaray from a PIL image 


## cv2.VideoCapture vs cv2.imread()

Setting frame takes a long time ! 100 - 200 ms, but then reading each frame is pretty efficient 4-5 ms

Morality : favour Image.open

# Empirical observations

Using PIL to load and transform seems more efficient (factor between 1 and 2) then opencv