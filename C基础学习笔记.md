# 1第一个c语言的hello world

`#include <stdio.h> 
int main()
{
    //引入stdio类库/**/
    int a;
    a=10;
    printf(“%d\n”,a);
    printf(“hello world \n”);
    return 0;
}`



### 1.1include头文件包含
如果include包括的头文件在系统目录下，那么就用#include <>,
如果包含的文件在当前目录下，那么就用 #include “”
### 1.2main函数
这个就是C语言程序的入口，所有的C程序都是从main开始执行，一个C的源程序必须有一个main函数，也只能有一个main函数
### 1.3注释
//注释一行
/* */代表块注释，可以注释多行代码

### 1.4{}括号和代码块
代表一个代码单元
### 1.5声明
int a 含义：C语言规定，所有的变量和函数必须先声明，然后才能使用.此处声明一个整形变量a ,默认占4个字节。
### 1.6C语言自定义名字的要求
可以使用大小写字母，下划线，数字，但第一个字母必须是字母或者下划线
字母区分大小写
变量名最好用英文，而且要有所含义，通过变量的名称就能猜测变量的意思。

### 1.7return语句
在C语言当中任何函数遇到return代表这个函数停止，当main函数遇到return，代表整个程序退出
return代表函数的返回值，如果返回类型是void，可以直接写return,而不需要返回任何值
### 1.8window cmd
#include <stdio.h> 
#include <stdlib.h>
int main(){
    system(“calc”);//打开计算器
    system(“notepad a.txt”); //用记事本打开a.txt
    return 0;
}
代码说明：
system调用其他程序执行（如：记事本，计算器，其他自己写的都可以）,使用system必须引入系统类库stdlib

cmd命令行：
（1）打开记事本 > notepad
（2）关闭记事本 > taskkill /f /im notepad.exe