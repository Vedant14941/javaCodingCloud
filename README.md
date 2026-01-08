public class methodtest1 {

    public static void main(String[] args) {
        methodtest1 mt = new methodtest1();
        System.out.println(mt.addnum(5,5));
        
    }

    public int addnum(int num1,int num2){
        int sum = num1+num2;
        return sum;
    }

}
