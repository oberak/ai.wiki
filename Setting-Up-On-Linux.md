## TensorFlow setting up on Linux
Ubuntu 16.04

- Check versions
```shell
# ubuntu version
lsb_release -a
  > Release:        16.04
```

### Install Miniconda3 
(Package, dependency and environment management)

```shell
df -h # check disk space
  > Filesystem      Size  Used Avail Use% Mounted on
  > /dev/simfs      5.0G  833M  4.2G  17% /

sudo wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install bzip2
bash ./Miniconda3-latest-Linux-x86_64.sh
  > by running conda init? [yes|no]
  > [no] >>> yes
rm Miniconda3-latest-Linux-x86_64.sh
source ~/.bashrc

conda config --set auto_activate_base false
conda clean --all # clean caches
```

### Install Tensorflow

```shell
conda create --name ml-env python=3.7
conda activate ml-env
pip install --upgrade pip
pip install --upgrade tensorflow # gpu-support, latest stable version(2.x.x)
# pip install --upgrade tensorflow-cpu # cpu-only, latest stable version(2.x.x)
conda clean --all
```

- Test
```shell
python -c "import tensorflow as tf;print(tf.__version__)"
  > 2.3.0
```

### Install Matplotlib

```shell 
python -m pip install -U matplotlib
```

- Test
```shell
python -c "import matplotlib; print(matplotlib.__version__)"
  > 3.3.2
```

### Install OpenCV
```shell
sudo apt update
sudo apt install libgl1-mesa-glx 
python -m pip install opencv-python
```

- Test
```shell
python -c "import cv2; print(cv2.__version__)"
  > 4.4.0
```

### Install Juypter Notebook

```shell
conda install jupyter notebook
conda clean --all

# check disk space
df -h
  > Filesystem      Size  Used Avail Use% Mounted on
  > /dev/simfs      5.0G  3.5G  1.6G  69% /

# setup the password
jupyter notebook --generate-config
jupyter notebook password
  > Enter password: password1!

# Run
jupyter notebook --ip=0.0.0.0
```

-- Test
```
http://{your_ip}/tree
```
  
  + input code
```python
import cv2
import matplotlib.pyplot as plt
import tensorflow as tf

print('tensorflow version:{}, opencv version:{}'.format(tf.__version__, cv2.__version__))

plt.style.use('dark_background')

image = cv2.imread("images/lunar.jpg", cv2.IMREAD_UNCHANGED)
plt.figure(figsize=(12, 10))
plt.imshow(image, cmap='gray')
```