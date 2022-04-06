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
# 循环结构
# break&continue
# 练习