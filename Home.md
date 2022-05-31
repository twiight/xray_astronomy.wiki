**Course assignment**

If any questions, please contact me.(Wechat(recommended) or my mailbox(baotong@smail.nju.edu.cn))

**Note1: You are highly recommended to connect to our campus network(vpn.nju.edu.cn) in advance when you install SAS.**

**Note2: 根据反馈，2.6中下载ccf时用ftp下载经常导致文件出错，推荐使用rsync。**

**Note3: 根据反馈，Ubuntu下常出现报错形如"error while loading shared libraries: libpng12.so.0",
遇此情形请安装libpng12,可以进行如下操作：**

```shell
wget -q -0 /tmp/libpng12.deb http://mirrors.kernel.org/ubuntu/pool/main/libp/libpng/libpng12-0_1.2.54-1ubuntu1_amd64.deb && sudo dpkg -i /tmp/libpng12.deb && rm /tmp/libpng12.deb
```
**Note4: 根据反馈，有必要强调的一点是，正常安装以后，在终端运行heainit是没有任何提示的，一般来说这意味着安装成功。在运行heainit后输入xspec来检验是否可以正常运行
。**

**Note5: 根据反馈，如果在`sudo bash ./configure-install`的时候，如果遇到形如`Error: Please add python to your PATH`的报错，请参考[这个链接](https://blog.csdn.net/tanmx219/article/details/86750322) （感谢高泽宇同学提供的问题与解决方法）**

**Note6: 根据反馈，macOS系统中经常出现类似于"Library not loaded"的问题，请按照以下步骤来Disable SIP。(感谢李鑫同学的反馈)**
1. Turn off your Mac (Apple > Shut Down).
2. Hold down Command-R and press the Power button. ...
3. Wait for OS X to boot into the OS X Utilities window.
4. Choose Utilities > Terminal.
5. Enter csrutil disable.
6. Enter reboot.


**Note7: 根据反馈，Mac M1系统在安装heasoft时会出现如“Configure failed in the AST package”这样的报错，请用文本编辑器（如Vim, Vs Code, textmate等）打开configure文件，在开头写入下列配置（具体路径取决于gcc安装路径）：**
```shell
export CC=/usr/local/bin/gcc-11
export CXX=/usr/local/bin/g++-11
export FC=/usr/local/bin/gfortran-11
export PERL=/usr/local/bin/perl
```
# System requirement
Linux(Debian, Ubuntu···) or mac OS X.

# Software installation
## 1. Heasoft
Visit [heasoft](https://heasarc.gsfc.nasa.gov) to explore by yourself;
or read the following tutorial.
### 1.1 Download
Please visit [here](https://heasarc.gsfc.nasa.gov/docs/software/lheasoft/download.html).

Download the source code(recommended) of your system in STEP 1. Do not choose the Pre-Compiled Binary type.

Choose "All" in STEP 2 and click "submit".

Be patient when downloading the compressed file.

After this, please open the link in STEP 3 ([mac OS](https://heasarc.gsfc.nasa.gov/docs/software/lheasoft/macos.html) or [Ubuntu](https://heasarc.gsfc.nasa.gov/docs/software/lheasoft/ubuntu.html)) and install the Prerequisite packages (or read the tutorials in 1.3).
This STEP depends on your computer's environment.

### 1.2 Unpack to the installation directory
```shell
cd /usr/local  ##or any other directory you prefer
sudo tar zxvf /path/to/the/downloaded/file/heasoft-6.30src.tar.gz ##modify your directory and file name
```
### 1.3 Install Prerequisite packages 

(1) Install homebrew (mirror version) (required only for Mac users)
```shell
/bin/zsh -c "$(curl -fsSL https://gitee.com/cunkai/HomebrewCN/raw/master/Homebrew.sh)"
```
 Note for the M1/ARM architecture
First 
```shell
sudo softwareupdate --install-rosetta
```
Then install homebrew
```shell
arch -x86_64 /bin/zsh -c "$(curl -fsSL https://gitee.com/cunkai/HomebrewCN/raw/master/Homebrew.sh)"
```
 (2) Install gcc and perl (assuming your Python has already been installed by anaconda)

## For Mac users
```shell
brew install gcc
brew install perl
```
Note for M1 users:
```shell
arch -x86_64 /usr/local/bin/brew install gcc
arch -x86_64 /usr/local/bin/brew install perl
```
## For ubuntu users
```shell
sudo apt-get -y install libreadline-dev
sudo apt-get -y install libncurses5-dev
sudo apt-get -y install ncurses-dev
sudo apt-get -y install curl
sudo apt-get -y install libcurl4
sudo apt-get -y install libcurl4-gnutls-dev
sudo apt-get -y install xorg-dev
sudo apt-get -y install make
sudo apt-get -y install gcc g++ gfortran
sudo apt-get -y install perl-modules
sudo apt-get -y install python3-dev [or python-dev]
sudo apt-get -y install numpy [only needed for the HEASP Python interface]
```
(3)
Add the following commands in your profile (.zshrc or .bashrc or .cshrc)

For users of C Shell variants (csh, tcsh):
```shell
setenv CC /usr/local/bin/gcc-11
setenv CXX /usr/local/bin/g++-11
setenv FC /usr/local/bin/gfortran-11
setenv PERL /usr/local/bin/perl 
```
   For users of Bourne Shell (sh, ash, ksh,zsh and bash):
```shell
export CC=/usr/local/bin/gcc-11
export CXX=/usr/local/bin/g++-11
export FC=/usr/local/bin/gfortran-11
export PERL=/usr/local/bin/perl
```
### 1.4 Install 
```shell
cd heasoft-6.30/BUILD_DIR
sudo ./configure
sudo make
sudo make install
```
This may take a long time, calm down and have a ~~coke~~ coffee.

### 1.5 Set environment

 For users of C Shell variants (csh, tcsh):
```shell
    setenv HEADAS /path/to/your/installed/heasoft-6.30/(PLATFORM)
    source $HEADAS/headas-init.csh
```
   For users of Bourne Shell (sh, ash, ksh, and bash):
```shell
    export HEADAS=/path/to/your/installed/heasoft-6.30/(PLATFORM)
    alias heainit=". $HEADAS/headas-init.sh"
```
where (PLATFORM) is a placeholder for the platform-specific string denoting your machine's architecture. You can always find your PLATFORM after the unpack step. There would be a sub-directory named as your PLATFORM.

For example, in my situation, there is a sub-directory called "x86_64-apple-darwin16.4.0" under the "heasoft-6.30".

Add the code above in your .cshrc or .zshrc or .bashrc file. Normally they should lie in your home directory.

This step is very unfriendly to the rookie. Let me know if any questions. I would update the blog according to your feedback.

### 1.6 Check
run `heainit` in your prompt. The shell must be set in advance.


## 2.SAS
Visit [SAS](https://www.cosmos.esa.int/web/xmm-newton) to explore by yourself;
or read the following tutorial.
### 2.1 Download
Download the .tgz files from [here](https://www.cosmos.esa.int/web/xmm-newton/sas-download).
### 2.2 Unpack to the installation directory
```shell
sudo mkdir /Users/baotong/SAS
cd /Users/baotong/SAS
sudo tar zxf /path/to/the/downloaded/file/sas_18.0.0-Darwin-16.7.0-64.tgz
```
### 2.3 Run the installation file 
```shell
sudo ./install.sh
```

## **Note in 2020/04/08**
### For ubuntu users:
The new version of SAS need to define SAS_DIR by yourself. You should add the following parameters in your .bashrc (.zshrc, .cshrc) file

 For users of C Shell variants (csh, tcsh):
```shell
   setenv SAS_DIR /Users/baotong/SAS/xmmsas_20190531_1155 ## the path need modification. 
```
 For users of Bourne Shell (sh, ash, ksh, and bash):
```shell
   export SAS_DIR=/Users/baotong/SAS/xmmsas_20190531_1155 ## the path need modification.
```

### For mac OS users:
You need to define SAS_PERL by yourself and then re-run configure-install:

 For users of C Shell variants (csh, tcsh):
```shell
   setenv SAS_PERL /usr/bin/perl  ## the path need modification. 
```
 For users of Bourne Shell (sh, ash, ksh, and bash):
```shell
   export SAS_PERL=/usr/bin/perl ## the path need modification.
```
You can get your path by `which perl`. For me, the output is `/usr/bin/perl`

Then re-run the configure-install
```shell
cd ./xmmsas_20210317_1624
sudo -E ./configure-install

```

### 2.4 Set environment
 For users of C Shell variants (csh, tcsh):
```shell
   alias sasinit "source  /Users/baotong/SAS/xmmsas_20190531_1155/setsas.csh" ## the path need modification. 
```
 For users of Bourne Shell (sh, ash, ksh, and bash):
```shell
   alias sasinit="source /Users/baotong/SAS/xmmsas_20190531_1155/setsas.sh" ## the path need modification.
```

## 
### 2.5 Check
run "sasinit", note that "heainit" must be run in advance.

### 2.6 Download CCF(CURRENT CALIBRATION FILES)

**Note: You must log in the campus network(vpn.nju.edu.cn) before connected to the ftp, otherwise the connection would be failed.**

Before handling the real data, you need to download the CCF file to your computer.

Visit [CCF](https://www.cosmos.esa.int/web/xmm-newton/current-calibration-files) for details.

Or you can refer to the following steps:
```shell
cd /Users/baotong/SAS
mkdir ccf
rsync -v -a --delete --delete-after --force --include='*.CCF' --exclude='*/' sasdev-xmm.esac.esa.int::XMM_VALID_CCF ./ccf/
做这一步就可以了，下面的步骤是通过ftp登录远程服务器下载全部的ccf文件。可以忽略
```

> ```shell
> ftp sasdev-xmm.esac.esa.int
> ```
> Then log in as anonymous, i.e., input `anonymous` in the prompt after you access the ftp.

> Enter your e-mail address as your password like `your_user_name@valid_mail_address`

> When you see `Login successful`, the CCF files are ready to be downloaded.
> ```shell
> cd /pub/ccf
> cd ./valid_constituents
> prompt off
> mget *.CCF
> ```
 这一步开始要做！

After all the downloading is over, please set the environment parameter like:
```shell
setenv SAS_CCFPATH /Users/baotong/SAS/ccf
```
in your .cshrc file. (always in your home directory)
or 
```shell
export SAS_CCFPATH=/usr/local/SAS/ccf
```
in your .bashrc or .zshrc file.