三目运算法拆箱BUG
    JVM在解释三目运算符的时候，会对两个逻辑语句进行数据类型校验，按照前者的数据类型为准。
    实验中，数据类型是基本数据类型，所以，如果逻辑走到了后者，那么就会进行自动的拆箱。这个隐式的操作就是造成这个BUG的原因。
    
    报错代码
`    public static void main(String[] args) {`
        `Integer x = null;`
        `System.out.println(1 != 1 ? 0 : x);`
    `}`
    
    修复过后
`    public static void main(String[] args) {`
        `Integer x = null;`
        `System.out.println(1 != 1 ? Integer.valueOf(0) : x);`
    `}`