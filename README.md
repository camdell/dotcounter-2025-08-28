# Dot Counter

This program will count red, yellow, and green dots inside of inputted images.
Supporting all image file formats that OpenCV2.

## Example Usage

We can count the dots inside of an image like:

![](images/dots.jpg)

```sh
python dotcounter.py images/dots.jpg
# No. of red      circles detected = 10
# No. of green    circles detected = 39
# No. of yellow   circles detected = 31
```

```sh
python dotcounter.py images/dots.jpg --show
# No. of red      circles detected = 10
# No. of green    circles detected = 39
# No. of yellow   circles detected = 31
# a figure of all marked colored dots will appear
```
