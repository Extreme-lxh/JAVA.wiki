# 注释
* 平时我们编写代码，在代码量比较少的时候，我们还可以看懂自己写的，但是当项目结构一旦复杂起来，我们就需要用到注释了。
* 注释并不会被执行，是给我们写代码的人看的
* **书写注释是一个非常好的习惯**
* **平时写代码一定要注意规范**

* Java中的注释有三种：
> 单行注释
> 多行注释
> 文档注释
# 标识符
* 关键字

![图片](https://user-images.githubusercontent.com/30222121/161666636-e4ee04a3-49d9-42d4-ba6b-4a517bd75614.png)
* **Java所有的组成部分都需要名字。类名、变量名以及方法名都被称为标识符**
**标识符注意点**
* 所有标识符都应该以字母（A-Z或者a-z）,美元符（$）、或者下划线（—）开始
* 首字母之后可以是字母（A-Z或者a-z）,美元符（$）、下划线（—）或数字的任意字符组合
* **不能使用关键字作为变量名或方法名**
* 标识符是大小写敏感的
* 合法标识符举例：age、_value_
* 非法标识符举例：123abc
* **可以使用中文命名，但是一般不建议这样去使用，也不建议使用拼音**
# 数据类型讲解
* **强类型语言**
> 要求变量的使用要严格符合规定，所有变量都必须先定义后才能使用
* **弱类型语言**
> 要求变量的使用符合规定，所有变量都必须先定义后才能使用
* **Java的数据类型分为两大类**
> 基本类型（primitive type）
![图片](https://user-images.githubusercontent.com/30222121/161669480-939adad0-17a7-40cd-984a-c17b1b2f2ef4.png)
> 引用类型（reference type）
> 
![图片](https://user-images.githubusercontent.com/30222121/161668509-3b2e8b8d-9dd7-413b-8b8a-acdfe7ff7658.png)

# 什么是字节
![图片](https://user-images.githubusercontent.com/30222121/161705012-b1595e21-be46-4828-8f1f-d5506dd62d67.png)

```> public class demo2 {```
>     ```public static void main(String[] args) {```
>         ```//整数拓展：  进制 二进制0b 十进制 八进制0 十六进制0x```
>         ```int i1 = 0b10;//二进制0b```
>         ```int i2 = 10;```
>         ```int i3 = 010;//八进制0```
>         ```int i4 = 0x10;//十六进制0x  0~9 A~F 16```

>         ```System.out.println(i1);```
>         ```System.out.println(i2);```
>         ```System.out.println(i3);```
>         ```System.out.println(i4);```
>         ```System.out.println("=========================");```
>         ```//==============================================```
>         ```//浮点数拓展？ 银行业务怎么表示？ 钱```
>         ```//BigDecimal  数学工具类   （银行业务使用）```
>         ```//==============================================```
>         ```//float    有限    离散  舍入误差  大约 接近但不等于```
>         ```//double```
>         ```//最好完全避免使用浮点数进行比较```
>         ```//最好完全避免使用浮点数进行比较```
>         ```//最好完全避免使用浮点数进行比较```
>         ```float f = 0.1f;//0.1```
>         ```double d = 1.0/10;//0.1```

>         ```System.out.println(f==d);//false```

>         ```System.out.println(f);```
>         ```System.out.println(d);```

>         ```float d1 = 232323202121f;```
>         ```float d2 = d1 + 1;```
>         ```System.out.println(d1==d2);//true```

>         ```//=============================================```
>         ```//字符拓展？```
>         ```//=============================================```
>         ```System.out.println("=============================================");```
>         ```char c1 = 'a';```
>         ```char c2 = '中';```
>         ```System.out.println(c1);```
>         ```System.out.println((int)c1);//强制转换```
>         ```System.out.println(c2);```
>         ```System.out.println((int)c2);//强制转换```

>         ```//所有的字符本质还是数字```
>         ```//编码 Unicode 表：97=a   2字节  0-65536     Excel 2^16 = 65536```
>         ```//U0000```
>         ```char c3 = '\u0061';```
>         ```System.out.println(c3);//a```

>         ```//转义字符```
>         ```// \t  制表符```
>         ```// \n  换行```
>         ```// ......```
>         ```System.out.println("Hello\nWorld");```
>         ```System.out.println("Hello\tWorld");```
>         ```System.out.println("===================================");```
> ```//        char[] original;```
>         ```String sa = new String("Hello World");```
>         ```String sb = new String("Hello World");```
>         ```System.out.println(sa==sb);//false```

>         ```String sc = "Hello World";```
>         ```String sd = "Hello World";```
>         ```System.out.println(sc==sd);//true```
>         ```//对象 从内存分析```

>         ```//布尔值扩展```
>         ```boolean flag = true;```
>         ```if (flag==true){}//新手```
>         ```if (flag){}//老手```
>         ```//Less is More! 代码要精简易读```


>     ```}```
> ```}```

# 类型转换
* 由于Java是强类型语言，所以要进行有些运算的时候，需要用到类型转换
> > 低--------------------------------------->高
> > byte,short,  char->int->long->float->double   (小数优先级高于整数)
* 运算中，不同类型的数据先转化为同一类型，然后再进行计算。

* 强制类型转换
* 自动类型转换
> `public class demo03 {
>     public static void main(String[] args) {
>         int i = 128;
>         byte b = (byte)i;//内存溢出
>         double c = i;

>         //强制转换  （类型）变量名  高->低
>         //自动转换   低->高
>         System.out.println(i);
>         System.out.println(b);
>         System.out.println(c);

>         /*
>         注意点：
>         1. 不能对布尔值进行转换（布尔值是按位的）
>         2. 不能把对象类型转换为不相干的类型
>         3. 在把高容量转换到低容量的时候，强制转换
>         4. 转换的时候可能存在内存溢出，或者精度问题！
>          */
>         System.out.println("================================================");
>         System.out.println((int)23.7);
>         System.out.println((int)-45.89f);//精度问题

>         System.out.println("================================================");
>         char d ='a';
>         int e = d+1;
>         System.out.println(e);
>         System.out.println((char)e);


>     }
> }
`