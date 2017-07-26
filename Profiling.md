# Time

## Worker number for data loading

The number of workers for the dataloader should be set so that the data loading is not blocking in the loop iterations.

opt.nThreads = 32 to 128 work well in my experimentations with GTEA (color images of size 224x224)

## Image loading

cv2.VideoCapture vs cv2.imread() reader vs PIL Image.open()

##  cv2.imread() reader vs PIL Image.open()

First instance of Image.open() is much slower then cv2.read (3 vs 30ms)

but on following iterations Image.open() is faster (at least 5 times) !

Therefore, in the long run, Image.open() is preferable

cv2.imread() is much slower (4-6 times) then Image.open()

## cv2.VideoCapture vs cv2.imread()

Setting frame takes a long time ! 100 - 200 ms, but then reading each frame is pretty efficient 4-5 ms

Morality : favour Image.open