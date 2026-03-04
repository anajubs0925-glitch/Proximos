import java.util.Scanner;

public class Proximos {
    public static void main(String[] args){

        Scanner sc = new
Scanner(System.in);

        int n,i = 1;
         
        System.out.print("Digite o número: ");
        n = sc.nextInt();

        while (i <= 100){
            System.out.println(n + (i*5));

            i++;
        }

    }
    
}
