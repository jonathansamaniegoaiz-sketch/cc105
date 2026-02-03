import java.util.Scanner;

public class MealPlanner {

    public static void main(String[] args) {

        Scanner input = new Scanner(System.in);

        String[] meals = new String[20];
        int[] calories = new int[20];
        int count = 0;

        int choice;
        char again;

        do {
            System.out.println("\n==============================");
            System.out.println("     MEAL PLANNER SYSTEM     ");
            System.out.println("==============================");

            int totalCalories = 0;

            if (count == 0) {
                System.out.println("No meals yet.");
            } else {
                for (int i = 0; i < count; i++) {
                    System.out.println((i + 1) + ". " + meals[i] + " - " + calories[i] + " cal");
                    totalCalories += calories[i];
                }
                System.out.println("------------------------------");
                System.out.println("TOTAL CALORIES: " + totalCalories);
            }

            System.out.println("\n1. Add Meal");
            System.out.println("2. Edit Meal");
            System.out.println("3. Delete Meal");
            System.out.println("4. Exit");
            System.out.print("Choose: ");
            choice = input.nextInt();
            input.nextLine();

            switch (choice) {

                case 1:
                    System.out.print("Meal name: ");
                    meals[count] = input.nextLine();

                    System.out.print("Calories: ");
                    calories[count] = input.nextInt();
                    input.nextLine();

                    count++;
                    System.out.println("Meal added!");
                    break;

                case 2:
                    System.out.print("Meal number to edit: ");
                    int edit = input.nextInt() - 1;
                    input.nextLine();

                    if (edit >= 0 && edit < count) {
                        System.out.print("New meal name: ");
                        meals[edit] = input.nextLine();

                        System.out.print("New calories: ");
                        calories[edit] = input.nextInt();
                        input.nextLine();

                        System.out.println("Meal updated!");
                    } else {
                        System.out.println("Invalid number!");
                    }
                    break;

                case 3:
                    System.out.print("Meal number to delete: ");
                    int del = input.nextInt() - 1;

                    if (del >= 0 && del < count) {
                        for (int i = del; i < count - 1; i++) {
                            meals[i] = meals[i + 1];
                            calories[i] = calories[i + 1];
                        }
                        count--;
                        System.out.println("Meal deleted!");
                    } else {
                        System.out.println("Invalid number!");
                    }
                    break;

                case 4:
                    System.out.println("Program exited.");
                    input.close();   
                    return;

                default:
                    System.out.println("Invalid choice!");
            }

            System.out.print("\nBack to menu? (Y/N): ");
            again = input.next().charAt(0);

        } while (again == 'Y' || again == 'y');

        input.close(); 
    }
}
