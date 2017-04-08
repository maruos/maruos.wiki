Here are some tips from our users for making the most of your Maru OS experience.

### Access your desktop with SSH

1. Determine your phone's IP address. Settings > About Phone > Status > IP address. On my local network, my phone's IP address is `10.0.0.10`.
1. In an ssh client on the same network (could be your phone) `ssh maru@10.0.0.10` and enter `maru` as the password.
1. If prompted to trust the certificate provided, enter `y`

*Note that you can simply connect to `localhost` if you are connecting to your desktop from the Android side of the device you are running Maru on--an SSH app like JuiceSSH works quite well.*

More info: [#22](https://github.com/maruos/maruos/issues/22)

Thanks @curiousercreative for the original tip!

### Access your desktop with VNC

1. Install a VNC server: `sudo apt-get install x11vnc`
1. Run the server and protect it with a password that you supply: `x11vnc -forever -display :0 -usepw`
1. In a VNC client (could be your phone) connect to the phone's IP address with the password supplied.

Thanks @curiousercreative for the original tip!