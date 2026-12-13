slitaz-cn
=========
## 1. Compile from source
A:how to use *.receipt file?  
Q:
tested in Slitaz 5.1rc  
to put the name.receipt file in `/home/slitaz/wok/name/receipt` then `# cook name`  
For Example  
```bash
# spk add cookutils`
# cook setup
# cook test
# mkdir -p /home/slitaz/wok/yong
# wget https://github.com/fireflyoo/slitaz-cn/raw/refs/heads/master/yong/receipt -O /home/slitaz/wok/yong/receipt
# cook yong
```
## 2. Install the Package
then tazpkg package will generated in `/home/slitaz/package`  
you can   
`# spk add /home/slitaz/package/yong-*.tazpkg`
to install it in slitaz OS  
## 3. Set the Environment Variable to enable yong IME
A:how to enable it 
if you use cocon desktop,it will enable automately,
if not:
add following to `~/.xinitrc` in front of WM Manager  
```
export LC_CTYPE="en_US.UTF-8"
export XMODIFIERS="@im=yong"
export GTK_IM_MODULE="yong"
export QT_IM_MODULE="yong"
```
maybe you need set Locales  
```
# trame locale set en_US.UTF-8
```
