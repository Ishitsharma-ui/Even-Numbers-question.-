# Even-Numbers-question.-
even number questions

import java.util.Scanner;
public class EvenNumbers {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        

        System.out.println("Enter a number:");
        int n = sc.nextInt();

        System.out.println("Even numbers till " + n + "are:");

        for(int i = 1; i <= n; i++) {
            if(i % 2 == 0) {
                System.out.println(i);
        }
        }
        sc.close();
    }
}



# Done only for my own practice 
