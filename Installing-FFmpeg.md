# Note: As of authoring tool release [v0.7.0 (2019-03-25)](https://github.com/adaptlearning/adapt_authoring/blob/910073836a0278488e8e384fa5a88cfbe1a6debe/CHANGELOG.md#070---2019-03-25), manual FFmpeg installation is no longer necessary. Please only follow the below instructions for earlier versions.

## <a name="win"></a>Installing FFmpeg in Windows

### For one user (yourself)

1. [Download a shared or static build](https://web.archive.org/web/20200918193047/https://ffmpeg.zeranoe.com/builds/).

    Shared builds are smaller on the disk and have higher performance. Static builds have fewer files.

2. Unpack it into the folder of your choice.
3. Edit your `PATH` environment variable to include FFmpeg. One way of doing it is the following:
    1. Open Windows PowerShell.
    1. Type the following line in PowerShell, after modifying it to have the correct path to the folder containing `ffmpeg.exe`.

        ```PowerShell
        $ffmpeg = 'F:\FFmpeg\bin'
        ```

    1. Copy and paste the following lines into PowerShell.

        ```PowerShell
        $path = [Environment]::GetEnvironmentVariable('Path', 'User').TrimEnd([Char]';')
        [Environment]::SetEnvironmentVariable("Path", "$path;$ffmpeg", 'User')
        ```

    **Warning:**
    - Sources on the Internet may suggest using `setx.exe` to modify your `PATH` environment variable. Unfortunately, this approach is unreliable, because `setx.exe` is blind as to what it edits.

### For several user (per-mahcine)

1. [Download a shared or static build](https://web.archive.org/web/20200918193047/https://ffmpeg.zeranoe.com/builds/).

    Shared builds are smaller on the disk and have higher performance. Static builds have fewer files.

2. Unpack it into `C:\Program Files\ffmpeg`.
3. Edit your `PATH` environment variable to include FFmpeg. One way of doing it is the following:
    1. Open Windows PowerShell with **administrative privileges**.
    1. Copy and paste the following lines into PowerShell.

        ```PowerShell
        $ffmpeg = 'C:\Program Files\ffmpeg\bin'
        $path = [Environment]::GetEnvironmentVariable('Path', 'Machine').TrimEnd([Char]';')
        [Environment]::SetEnvironmentVariable("Path", "$path;$ffmpeg", 'Machine')
        ```

    **Warning:**
    - Sources on the Internet may suggest using `setx.exe /M` to modify your `PATH` environment variable. Unfortunately, this approach is extremely dangerous, because `setx.exe /M` is blind as to what it edits.

## <a name="mac"></a>Installing FFmpeg in OS X  

Here are a couple of links to instructions:  
<a href="http://www.idiotinside.com/2016/05/01/ffmpeg-mac-os-x/" target="_blank">http://www.idiotinside.com/2016/05/01/ffmpeg-mac-os-x/</a>  
<a href="http://macappstore.org/ffmpeg/" target="_blank">http://macappstore.org/ffmpeg/</a>

## <a name="ubu"></a>Installing FFmpeg in Ubuntu

    sudo add-apt-repository ppa:mc3man/trusty-media  
    sudo apt-get update  
    sudo apt-get install ffmpeg  
    sudo apt-get install frei0r-plugins  

Helpful links for Ubuntu users:
- http://wiki.razuna.com/display/ecp/FFmpeg+Installation+for+Ubuntu#FFmpegInstallationforUbuntu-Installlibfdk-aac  
- http://www.webupd8.org/2014/11/ffmpeg-returns-to-official-ubuntu.html  
- http://linuxg.net/how-to-install-ffmpeg-2-6-1-on-ubuntu-15-04-ubuntu-14-10-ubuntu-14-04-and-derivative-systems/  
- http://ffmpeg.org/download.html  
- http://askubuntu.com/questions/432542/is-ffmpeg-missing-from-the-official-repositories-in-14-04  