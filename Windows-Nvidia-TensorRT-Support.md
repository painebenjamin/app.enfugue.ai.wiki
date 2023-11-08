In order to use Nvidia TensorRT on Windows, some additional steps must be taken. This is temporary (hopefully) as TensorRT support for Windows is very new.

You will be asked to add a number of directories to your PATH. On windows, the easiest way to reach it is:
1. Open the start menu and begin typing "Environment". You will see an option that says "Edit the system environment variables," click this.
2. In the bottom-right-hand corner of the System Properties window, click "Environment Variables."
3. Under your user, click the "Path" variable and then click "Edit".
4. Add a new entry pointing to the requested path.

<p align="center">
    <img src="https://github.com/painebenjamin/app.enfugue.ai/blob/main/docs/github-windows-env.png?raw=true" alt="Windows Configuration for Enabling TensorRT" />
</p>

Before downloading anything, you will need to make an account with Nvidia and [Join the Nvidia Developer Program](https://developer.nvidia.com/developer-program).

Once that is complete, download the following packages and install them anywhere to your system. 
1. [Install CUDA](https://developer.nvidia.com/cuda-11-7-1-download-archive?target_os=Windows&target_arch=x86_64&target_version=10&target_type=exe_local), add `/bin` to PATH
2. [Install CUDNN](https://developer.nvidia.com/rdp/cudnn-download), add `/lib` to PATH
3. [Install TensorRT](https://developer.nvidia.com/nvidia-tensorrt-8x-download), add `/lib` to PATH. If you are creating your own environment, you should also use `pip` to install `python/tensorrt-8.*-cp310-none-win_amd64.whl` from this directory.
4. If you are creating your own environment, now run `pip install enfugue[tensorrt]`
