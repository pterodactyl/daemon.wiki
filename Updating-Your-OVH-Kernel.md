# Updating Your OVH Kernel

First lets make sure we have everything else up to date.
```
apt-get update
```

Install the new kernels using `apt-get`. In this case we are installing the latest version of the `3.x` kernel, but feel free to browse using `apt-cache search linux-image` to find all possible image versions you can install. You can also use `linux-image-generic-lts-trusty` for the `14.04` default kernel, or `linux-image-generic-lts-xenial` for the `16.04` default kernel.
```
apt-get install linux-image-3.19.0-68-generic linux-image-server
```

Then move the OVH kernel down in ranking for auto selection.
```
mv /etc/grub.d/06_OVHkernel /etc/grub.d/25_OVHkernel
```

Update Grub loader.
```
update-grub
```

Restart!
```
shutdown -r now
```