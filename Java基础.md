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

**面试**
> public class demo2 {```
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

# 类型转换   **面试**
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

* 常见问题  **面试**
`public class demo04 {
    public static void main(String[] args) {
        //操作比较大的数的时候，注意溢出问题
        //JDK7新特性，数字之间可以用下划线分割
        int money = 10_0000_0000;
        int years = 20;
        int total = money*years;//-1474836480,计算的时候溢出了
        long total2 = money*years;//默认是int,转换之前已经存在问题

        long total3 = money*((long)years);//先把一个数转换为long
        System.out.println(total3);
        
        
    }
}`
# 变量
![图片](https://user-images.githubusercontent.com/30222121/161710953-8714e2a1-0303-4301-9f47-a32861d71335.png)
`public class demo05 {
    public static void main(String[] args) {
        int a;
        int b=3;//程序可读性
        String name = "雒晓辉";
        char x = 'x';
        double pi = 3.14;
    }
}
`
# 变量作用域
* 类变量
* 实例变量
* 局部变量
`public class demo06 {

    //类变量 static
    static double salary = 2500;

    //属性：变量

    static {
    }
    /*
     实例变量：从属于对象；如果不自行初始化，这个类型的默认值 0 0.0；u0000
     布尔值：默认是false
     除了基本类型，其余的默认值都是null；
     */

    String name;
    int age;
    //main方法
    public static void main(String[] args) {
        //局部变量；必须生命和初始化值
        int i = 10;
        System.out.println(i);

        //变量类型  变量名字  =  new demo06
        demo06 demo06 = new demo06();
        System.out.println(demo06.age);
        System.out.println(demo06.name);

        //类变量 static
        System.out.println(salary);
    }

    //其他方法
    public void add(){
    }
}
`
# 常量
![图片](https://user-images.githubusercontent.com/30222121/161714810-f5d65ea6-8d22-4fad-b295-905beb3359ee.png)
`public class demo07 {
    //修饰符，不存在先后顺序
    static  final double PI = 3.14;

    public static void main(String[] args) {
        System.out.println(PI);
    }
}
`
# 变量的命名规范
![图片](https://user-images.githubusercontent.com/30222121/161718166-ccdcff42-aefe-427c-a37a-610a6a9469b1.png)

# 运算符
![图片](https://user-images.githubusercontent.com/30222121/161718450-835de5f9-54a9-4c47-8616-913ac6a6d47b.png)
优先级（）
![图片](https://user-images.githubusercontent.com/30222121/161780931-adcf865c-12a0-4afb-8687-d3cbf8ce43ab.png)

* 算术运算符
`package operator;

public class demo01 {
    public static void main(String[] args) {
        //二元运算符
        //ctrl+D：复制当前行到下一行
        int a = 10;
        int b = 20;
        int c = 25;
        int d = 25;
        System.out.println(a+b);
        System.out.println(a-b);
        System.out.println(a*b);
        System.out.println(a/(double)b);
    }
}
`
`package operator;

public class demo02 {
    public static void main(String[] args) {
        long a = 12312512111L;
        int b = 123;
        short c = 10;
        byte d = 8;

        System.out.println(a+b+c+d);//Long
        System.out.println(b+c+d);//Int
        System.out.println(c+d);//Int
    }
}`

* 关系运算符
`package operator;

import java.sql.SQLOutput;

public class demo03 {
    public static void main(String[] args) {
        //关系运算符返回的结果：正确，错误；布尔值
        int a = 10;
        int b = 20;
        int c = 21;
        //取余 模运算
        System.out.println(c%a);// c/a  21/10=2...1
        System.out.println(a>b);
        System.out.println(a<b);
        System.out.println(a==b);
        System.out.println(a!=b);
    }
}
`

**面试**
`package operator;

public class demo04 {
    public static void main(String[] args) {
        //++  --  自增，自减   一元运算符
        int a = 3;
        int b = a++;//执行完这行代码后，先给b赋值，在a自增
        //a++ a=a+1;
        System.out.println(a);
        //++a a=a+1
        int c = ++a;//执行完这行代码前，先a自增，再给c赋值

        System.out.println(a);
        System.out.println(b);
        System.out.println(c);

        //幂运算 2^3 2*2*2=8   很多运算，我们会使用一些工具类来操作
        double pow = Math.pow(2,3);
        System.out.println(pow);
    }
`
* 逻辑运算符
`package operator;

public class demo05 {
    public static void main(String[] args) {
        // 与（and） 或（or） 非（取反）
        boolean a = true;
        boolean b = false;

        System.out.println("a && b:"+(a&&b));//逻辑与运算：两个变量都为真，结果才为true
        System.out.println("a || b:"+(a||b));//逻辑或运算：两个变量有一个为真，则结果才为true
        System.out.println("!(a && b):"+(!(a&&b)));//如果是真，则变为假，如果是假则变为真

        //短路运算     执行完前半部分，只要已经出结果，后半部分就不会再去执行
        int c = 5;
        boolean d = (c++<4)&&(c<4);
        System.out.println(d);
        System.out.println(c);
    }
}
`
* 位运算符
`package operator;

public class demo06 {
    public static void main(String[] args) {
        /*
        A = 0011 1100
        B = 0000 1101
        ----------------------------
        A&B=0000 1100(两个都为1，结果为1，其余全为0（按位比较）)与
        A|B=0011 1101（两个都为0，结果为0，其余全为1（按位比较））或
        A^B=0011 0001(两个位置相同则为0，不同则为1（按位比较）)非
        ~B =1111 0010（取反操作）
         */
        /*
        面试 2*8 = 16 怎么运算最快  2*2*2*2
        采用位运算，效率高！！！
        左移<<   相当于*2
        >>右移   相当于/2
        0000 0000 0
        0000 0001 1
        0000 0010 2
        0000 0011 3
        0000 0100 4
        0000 1000 8
        0001 0000 16
        （通过以上观察发现，1左移1位就是*2,1右移1位就是/2）
         */
    }
}
`
* 条件运算符
`package operator;
//三元运算符
public class demo08 {
    public static void main(String[] args) {
        //x ? y : Z
        //如果x==true,则结果为y,否则结果为z

        int score = 80;
        String type = score < 60 ? "不及格" : "及格";//必须掌握
        //if
        System.out.println(type);
    }
}`
* 扩展赋值运算符
`package operator;

import javax.sound.midi.Soundbank;

public class demo07 {
    public static void main(String[] args) {
        int a = 10;
        int b = 20;
        a+=b;//a = a+b
        a-=b;//a = a-b
        System.out.println(a);

        /*
        字符串连接符： + 
        +前只要出现String类型，则+后全部变成字符串连字符进行连接输出;
        若+后才出现“”，则+前依然是算术运算，“”后的+为字符串连接符。
         */
        System.out.println(""+a+b);
        //上下二者区别
        System.out.println(a+b+"");
        System.out.println(a+b+""+a+b);
    }
}
`
# 包机制
![图片](https://user-images.githubusercontent.com/30222121/161784303-eb7afd38-2f17-4a66-85b2-063e14850554.png)
# JavaDoc
* 加在类里就是类的注释，加在方法里就是方法的注释
![图片](https://user-images.githubusercontent.com/30222121/161786732-0b9d99c7-7725-447c-a9da-b3baa33b5f23.png)
`package operator;

/**
 * @author luoxiaohui
 * @version 1.0
 * @since 1.8
 */
public class Doc {
    String name;

    /**
     *
     * @param name
     * @return
     * @throws Exception
     */
    public String test(String name) throws Exception{
        return name;
    }
}`

