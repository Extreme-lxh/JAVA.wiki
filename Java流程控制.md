# 用户交互Scanner
**Scanner对象**
![图片](https://user-images.githubusercontent.com/30222121/162000098-54944c8c-e4f0-4ef8-8fd3-ac9cdea374d3.png)
![图片](https://user-images.githubusercontent.com/30222121/162003760-63d929f4-47ef-4277-8ee4-d2460b4897b4.png)
`package scanner;

import java.util.Scanner;

public class demo01 {
    public static void main(String[] args) {
        //创建一个扫描器对象，用于接收键盘数据
        Scanner scanner = new Scanner(System.in);

        System.out.println("使用next方式接收：");

        //判断用户有没有输入字符串
        if (scanner.hasNext()){
            //使用next方式接收
            String str = scanner.next();
            System.out.println("输入的内容为："+str);
        }
        //凡是属于IO流的类如果不关闭会一直占用资源，要养成好习惯用完就关掉
        scanner.close();
    }
}
`
`package scanner;

import java.util.Scanner;

public class demo05 {
    public static void main(String[] args) {
        //我们可以输入多个数字，并求其总和与平均数，每输入一个数字用回车确认，通过输入非数字来结束输入并输出执行结果
        Scanner scanner = new Scanner(System.in);
        //和
        double sum = 0;
        //计算输入了多少个数字
        int m = 0;

        //通过循环判断是否还有输入，并在里面对每一次进行求和和统计
        while (scanner.hasNextDouble()){
            double x = scanner.nextDouble();
            m++;
            sum = sum+x;
            System.out.println("你输入了第"+m+"个数字，当前结果sum="+sum);
        }
        System.out.println(m+"个数的和为"+sum);
        System.out.println(m+"个数的平均值是："+(sum/m));
        scanner.close();
    }
}
`
# 顺序结构
![图片](https://user-images.githubusercontent.com/30222121/162010990-3edea3a3-bbe0-4fa7-8650-d9bd78d3a4e0.png)
`package struct;

public class ShunXuDemo {
    public static void main(String[] args) {
        System.out.println("hello1");
        System.out.println("hello2");
        System.out.println("hello3");
        System.out.println("hello4");
    }
}
`
# 选择结构 **重要**
![图片](https://user-images.githubusercontent.com/30222121/162010861-3d0631c8-de3f-466d-b1e1-e246e37259f8.png)
* if单选择结构
![图片](https://user-images.githubusercontent.com/30222121/162011929-5c41f239-da24-462a-9c66-68479e1e8357.png)
`package struct;

import java.util.Scanner;

public class IfDemo01 {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.println("请输入内容：");
        String s = scanner.nextLine();

        //equals：判断字符串是否相等
        if(s.equals("Hello")){
            System.out.println(s);
        }
        System.out.println("End");
        scanner.close();
    }
}
`
* if双选择结构
![图片](https://user-images.githubusercontent.com/30222121/162237533-3c64562f-73bd-4272-94fd-3c93b7d9b3f1.png)

`package struct;

import java.util.Scanner;

public class IfDemo02 {
    public static void main(String[] args) {
       //考试分数大于60就是及格，小于60就是不及格
        Scanner scanner = new Scanner(System.in);
        System.out.println("请输入成绩：");
        int score = scanner.nextInt();
        if(score>60){
            System.out.println("及格");
        }else if (score<60){
            System.out.println("不及格");
        }
        scanner.close();
    }
}
`
* if多选择结构
![图片](https://user-images.githubusercontent.com/30222121/162237321-694c8162-2ef6-46a8-8244-5524115bbc6c.png)

`package struct;

import java.util.Scanner;

public class IfDemo03 {
    public static void main(String[] args) {
        //考试分数大于60就是及格，小于60就是不及格
        Scanner scanner = new Scanner(System.in);
        System.out.println("请输入成绩：");
        int score = scanner.nextInt();
        if(score==100){
            System.out.println("恭喜满分");
        }else if (score<100 && score>=90){
            System.out.println("A级");
        }else if(score<90 && score>=80){
            System.out.println("B级");
        }else if (score<80 && score>=70){
            System.out.println("C级");
        }else if (score<70 && score>=60){
            System.out.println("D级");
        }else if (score<60 && score>=0){
            System.out.println("成绩不合格");
        }else{
            System.out.println("成绩不合法");
        }
        scanner.close();
    }
}
`
* 嵌套的if结构
![图片](https://user-images.githubusercontent.com/30222121/162237321-694c8162-2ef6-46a8-8244-5524115bbc6c.png)

* Switch多选择结构
![图片](https://user-images.githubusercontent.com/30222121/162237768-ab6b8c39-eb1c-4078-b6e8-69b80a697e2c.png)
`package struct;

public class SwitchDemo01 {
    public static void main(String[] args) {
        //case穿透    //switch 匹配一个具体的值
        char grade = 'f';
        switch (grade){
            case 'A':
                System.out.println("优秀");
                break;
            case 'B':
                System.out.println("良好");
                break;
            case 'C':
                System.out.println("及格");
                break;
            case 'D':
                System.out.println("再接再厉");
                break;
            case 'E':
                System.out.println("挂科");
                break;
            default:
                System.out.println("未知等级");
        }
    }
}
`
`package struct;

public class SwitchDemo02 {
     public static void main(String[] args) {
         String name = "晓辉";
         //JDK7的新特性，表达结果可以是字符串！！！
         //反编译  java--class（字节码文件）---反编译（IDEA）
         switch (name){
             case "晓辉":
                 System.out.println("真棒");
                 break;
             default:
                 System.out.println("弄啥嘞");
         }
     }
 }
 `
# 循环结构
![图片](https://user-images.githubusercontent.com/30222121/162470018-6190fa70-c466-43d1-8d71-1b00d0ba249f.png)
* while循环
`package struct;

public class WhileDemo01 {
    public static void main(String[] args) {
        //输出1~100
        int i =0;
        while (i<100){
            i++;
            System.out.println(i);
        }
    }
}
`
* do...while循环
![图片](https://user-images.githubusercontent.com/30222121/162472551-48cc680b-cdaf-4c33-a0a7-aceb9aa7c3f1.png)
* for循环
![图片](https://user-images.githubusercontent.com/30222121/162474845-5da6fd5f-d9d9-47b0-92c8-714e2d1acfbb.png)
* 增强for循环
![图片](https://user-images.githubusercontent.com/30222121/162561960-a323fc68-1198-49de-9e84-ae31d53d3e61.png)

# break&continue
![图片](https://user-images.githubusercontent.com/30222121/162562499-551830d7-350a-4359-9205-d65267bf9594.png)

# 练习