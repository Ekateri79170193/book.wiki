Welcome to the book wiki!

import java.util.Scanner; // импортируем класс Scanner
 
public class Test { // объявляется класс Test
 
   public static void main(String[] args) {// 
      Scanner sc = new Scanner(System.in);
      System.out.println("Введите число:");
      int a = sc.nextInt();
      sc.close();
      System.out.println("Введено число:" + a);
 
   }
}
