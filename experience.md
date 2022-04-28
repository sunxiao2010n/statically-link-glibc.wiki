
1.实验背景：

​	我们向客户的某服务器提供动态库，动态库采用c++11语言标准编写，可在现有主流的系统环境下运行。

​	客户在链接动态库时，为考虑与原有模块的兼容性，只能使用gcc-4.1.2。这会带来一个问题，gcc-4.1.2不支持c++11以上语言标准，与gcc-4.1.2配套的glibc也是20年前发版的，我们既不能在目标机上使用高版本的语言标准来编译，又不能将目标机的glibc进行升级，

​	如果客户什么也不做，直接拿so去链接，会报出类似

​	`*ld*:对符号'clock_gettime@@GLIBC_2.31'的未定义引用`

​	或是运行时的错误。

    下图表示的这个实验要解决的问题

![image](https://user-images.githubusercontent.com/6128919/165699298-2b8a912b-06bb-4d80-b106-4894f0556b4c.png)


2.解决思路的思考

​	1）针对以上问题，最便捷的处理方式是，升级目标机的glibc，这样做的理论依据是，glibc会向下兼容。

​	2）另一种处理方法是：将动态库与glibc-2.31一起打包，链接时，优先去链接高版本的libc。

​	方法1）可以不改变编译指令，但是存在更新的风险。 方法2）可以不改变系统环境，只修改编译指令。可是两种方法都给客户带来了不便。

​	并且linux的libc.so又依赖于libm，librt，libdl ，libpthread等动态库，因此，一旦gcc链接到了高版本的glibc，链接器就会继续查找高版本的符号，因此与libc一起打包的，还有以上这些动态库。



3.继续探索解决思路

​	是否可以让主程序链接glibc-2.5，功能模块去链接glibc-2.31？

![image](https://user-images.githubusercontent.com/6128919/165699600-6640bdc5-f833-401a-8b37-e1df3312927e.png)

3.1 先看一个实验，我们在一个程序中，同时出现两个相同的符号

```
int func() { return 1; }
int func() { return 2; }
void main() {
	func();
}
```

很明显，编译不通过

```main.c:8:5: error: redefinition of ‘func’```



如果是在多个目标文件中都出现了func()函数呢？参考一下这个程序
https://github.com/sunxiao2010n/statically-link-glibc/blob/master/link-the-same-symbols/makefile



程序中的两个func()函数都能正常被调用，链接器的--no-whole-archive指令，可以让指定的public部分的符号合成为可见符号，而将private部分变为不可见符号，这样虽然整个程序有两个func()，可是func.c中的func是private属性，在它被合成到libshared.so以后，不再参与之后的链接。而且它能和其他模块的同名函数并存。

```
	gcc -Wl,--whole-archive test.a -Wl,--no-whole-archive func.a -Wl,--version-script=./test.map -o libshared.so
```

这就让两套libc并存成为可能。


3.2 同时链接两套libc.so
    这种方法的难点是修改高版本glibc的version-script脚本，把2.5以下版本的符号全部修改成private属性，这样做修改量大，对源码的侵入性强，且高版本库的SONAME不能再是libc.so.6了


3.3 静态链接libc.a
    linux的libc.a对于静态链接非常不友好，早期就没有对静态链接做支持，2.2以下版本的源程序，社区自己也找不到了。
    静态链接中存在的一些问题，比如，libc.a会再去动态链接libnss，libnss又属于libc，好不容易去掉的动态库，它又回来了。给编译器-static-libnss参数？
    然而还有多处，如iconv、getaddrinfo、stdio.h中的函数，也都会触发类似的机制，让libc.so实际上还是会被链接。

​    https://stackoverflow.com/questions/57476533/why-is-statically-linking-glibc-discouraged

3.4 我们走进了死胡同，现在应当回归用gcc-4.1.2（c++98）来编译功能模块了


3.5 换一个开源的libc？
	
		我们选取两种库的，来在实际应用中分析他们的优缺点
		1.musl
		musl库对libc有较好的兼容性，编译选项简单，容易上手使用，对c程序的降级能做好良好的兼容，因为维护较慢，如对gcc-6.0以后的-fstack-protector机制支持并不完善。只好用低版本gcc来连接musl。可是你可能不喜欢类似gcc-4.8.2的哪些bug
	
		2.uclibc-ng
		它是uclibc的next generation，这个项目的初衷是给嵌入式编程使用的，它兼容x86-64的平台。uclibc-ng的编译选项比较复杂，能裁剪很多功能，能够导入目标平台的kernel头文件，这些都是为了更好的适配目标运行环境。
		我们最终用这个库跑起来了c++11标准的程序
		
		http://t.zoukankan.com/merlindu-p-6370825.html

 
4. 继续尝试，换成开源libc
   
   4.1  执行一条最简单的编译指令，发生什么?
   
   ```
   gcc -shared func.c -o libshared.so
   ```
   ![image](https://user-images.githubusercontent.com/6128919/165700633-3249acfe-8662-4d76-89d9-4b488640669c.png)

   编译器会翻译出一串非常复杂的指令，我们将从手动组织这一串指令开始，替换系统默认的libc


​   以下编译选项分别代表的含义请参照：

```
    Scrt1.o
    crti.o
    crtbeginS.o
    -lgcc_s
    -lgcc
    crtendS.o
    crtn.o
```
​    https://blog.csdn.net/farmwang/article/details/73195951


4.2  接下来的就是链接libc，链接的目标是：

​   1）生成的功能模块不依赖于其他动态库，statically linked。

   2）链接好的功能模块不暴露所依赖的其他库的符号。

   我们用开局的生成libshared.so的这条命令，

```
    gcc -ggdb3 -v -shared -nostdlib -static-libgcc -fPIC -Wl,--whole-archive test.a -Wl,--no-whole-archive func.a ${HIGH_LIB_DIR}/libc.a -Wl,--version-script=./test.map -o libshared.so
```

其中
```
    -nostdlib：不使用默认库
    --whole-archive：主调文件
    --no-whole-archive：依赖文件
    --version-script：指定符号在链接时的可见性
```

将run、libshared.so拷贝到老机中运行，得到预期结果。
https://github.com/sunxiao2010n/statically-link-glibc/blob/master/link-c-programme/makefile
实例在ubuntu-20.04/gcc-9环境下编译c程序，并在centos5/gcc-4.1.2/glibc-2.5下运行通过



4.3  最后我们再编一个c++11标准的程序。

```
    gcc -mabi=sysv -nostdlib -v -ggdb3 -shared -static-libgcc -static-libstdc++ -fPIC -Wl,--whole-archive test.a -Wl,--no-whole-archive ${LINK_LIBS_BEGIN} func.a ${LINK_STDCPP} ${LINK_LIBS_END} -Wl,--version-script=./test.map -o libshared.so
```

其中
```
    -mabi=sysv：使用sysv版本的abi，这是为了适配足够老的目标机，倘若生成gnu的abi，程序是不能加载的。
    -static-libstdc++：指定静态链接stdc++库，libstdc++依赖于libgcc、libc，libstdc++属于编译器的一部分，一般可以通过yum/apt源来安装。
```

链接uclibc过程中会报出\__preinit_array_end未定义的问题，这是由于这个符号是由gcc的编译脚本提供，并且静态链接时，gcc不会提供它的实现。所以报错。
在 __uClibc_main.c 中加入下面的代码，跳过c++静态对象的析构

```
    #undef __UCLIBC_CTOR_DTOR__
```

  再次编译安装uclibc，重新编译我们的程序，就得到了无依赖so文件的功能模块
  https://github.com/sunxiao2010n/statically-link-glibc/blob/master/makefile
  示例在ubuntu-20.04/gcc-9环境下编译c++11程序，并在centos5/gcc-4.1.2/glibc-2.5下运行通过

  到这里，我们分别实现了高版本c程序，c++程序的abi和libc降级

  目前书写cmake文件时，需要显式的写出详尽的编译选项，且很易写错，这会让工程变得复杂。
  接下来，我会去探索一些工具，能起到降级libc的效果的。