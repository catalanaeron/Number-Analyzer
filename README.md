# Number-Analyzer
```

import java.util.Scanner;
public class Problem1 {
	public static void main(String[]args) {
		Scanner input = new Scanner(System.in);
		int Again = 0;
		do {
		System.out.println("=== Number Analyzer ===");
		System.out.print("How many numbers do you want to enter? ");
		int a = input.nextInt();
		int sumeven = 0;
		int sumodd = 0;
		for (int ctr=0;ctr<a;ctr++) {
			System.out.print("Enter number " + (ctr+1) + ": ");
			int b = input.nextInt();
			while (b % 2 == 0) {
				sumeven += b;
				break;
			}
			while (b % 2 == 1){
				sumodd += b;
				break;
				
			}
		}
		System.out.println("\nSum of even numbers: " + sumeven);
		System.out.println("Sum of odd numbers: " + sumodd);
		while (true) {
		System.out.print("\nDo you want to analyze again? (Y/N): ");
		char c = input.next().charAt(0);
		
		if (c == 'Y' ) {
			Again = 1;
			break;
		} else if (c == 'N') {
			Again = 0;
			System.out.println("\n- Ending Program..");
			break;
		}else {
			System.out.println("\n -Invalid option. Try again!");
			continue;
		}
		}
		} while (Again == 1);
		input.close();
		
	}
}

```
