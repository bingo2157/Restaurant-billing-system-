# Restaurant-billing-system-
Restaurant Billing System (Java Mini Project) 🔹 Features  Add and manage menu items  Take and modify customer orders  Automatically calculate total amount, taxes, and discounts  Generate and display detailed customer bills  Simple and user-friendly console or GUI interface (Java Swing/AWT)   🔹 Technologies Used  Language: Java  GUI (optional)
import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;

public class BillingSystem {
    private List<MenuItem> menu;
    private Scanner scanner;
    private double totalBill;

    public BillingSystem() {
        // Initialize the menu, scanner, and bill total
        menu = new ArrayList<>();
        scanner = new Scanner(System.in);
        totalBill = 0.0;
        initializeMenu();
    }

    // ----------------------------------------------------
    // --- Setup and Display ---
    // ----------------------------------------------------

    private void initializeMenu() {
        // Populate the menu with example items
        menu.add(new MenuItem("Masala Dosa", 80.00));
        menu.add(new MenuItem("Vada Pav", 30.00));
        menu.add(new MenuItem("Paneer Tikka", 250.00));
        menu.add(new MenuItem("Veg Biryani", 180.00));
        menu.add(new MenuItem("Cold Coffee", 75.00));
        menu.add(new MenuItem("Mineral Water", 20.00));
    }

    private void displayMenu() {
        System.out.println("\n==================================");
        System.out.println("          RESTAURANT MENU         ");
        System.out.println("==================================");
        for (int i = 0; i < menu.size(); i++) {
            // Display item number (i+1) and the item details
            System.out.printf("%2d. %-20s\n", (i + 1), menu.get(i).toString());
        }
        System.out.println(" 0. Finish Order and Generate Bill");
        System.out.println("==================================");
    }

    // ----------------------------------------------------
    // --- Order Processing ---
    // ----------------------------------------------------

    public void takeOrder() {
        int choice;
        List<String> orderedItems = new ArrayList<>();

        System.out.println("Welcome to the Billing System!");

        do {
            displayMenu();
            System.out.print("Enter item number to order (0 to finish): ");
            
            // Check for valid integer input
            if (scanner.hasNextInt()) {
                choice = scanner.nextInt();
                scanner.nextLine(); // Consume newline

                if (choice > 0 && choice <= menu.size()) {
                    // Item selected
                    MenuItem selectedItem = menu.get(choice - 1);
                    System.out.print("Enter quantity for " + selectedItem.getName() + ": ");
                    
                    if (scanner.hasNextInt()) {
                        int quantity = scanner.nextInt();
                        scanner.nextLine(); // Consume newline

                        if (quantity > 0) {
                            double itemTotal = selectedItem.getPrice() * quantity;
                            totalBill += itemTotal;
                            orderedItems.add(String.format("%-20s x %2d | Rs. %.2f", 
                                selectedItem.getName(), quantity, itemTotal));
                            System.out.println(selectedItem.getName() + " added to order.");
                        } else {
                            System.out.println("Quantity must be greater than zero.");
                        }
                    } else {
                        System.out.println("Invalid quantity input. Please try again.");
                        scanner.nextLine(); // Consume invalid input
                    }
                } else if (choice != 0) {
                    System.out.println("Invalid item number. Please choose from the menu.");
                }
            } else {
                System.out.println("Invalid input. Please enter a number.");
                scanner.nextLine(); // Consume invalid input
                choice = -1; // Keep the loop running
            }
        } while (choice != 0);

        // Generate bill only if items were ordered
        if (!orderedItems.isEmpty()) {
            generateBill(orderedItems);
        } else {
            System.out.println("No items ordered. Thank you for visiting!");
        }
    }

    // ----------------------------------------------------
    // --- Bill Generation ---
    // ----------------------------------------------------

    private void generateBill(List<String> items) {
        final double GST_RATE = 0.05; // 5% GST

        // Calculate taxes
        double subtotal = totalBill;
        double gstAmount = subtotal * GST_RATE;
        double finalTotal = subtotal + gstAmount;

        // Print Invoice
        System.out.println("\n\n==================================");
        System.out.println("            INVOICE               ");
        System.out.println("==================================");
        
        // Print ordered items
        for (String item : items) {
            System.out.println(item);
        }
        
        System.out.println("----------------------------------");
        System.out.printf("Sub Total:           Rs. %7.2f\n", subtotal);
        System.out.printf("GST (%.0f%%):          Rs. %7.2f\n", (GST_RATE * 100), gstAmount);
        System.out.println("----------------------------------");
        System.out.printf("**TOTAL AMOUNT DUE:  Rs. %7.2f**\n", finalTotal);
        System.out.println("==================================");
        System.out.println("   Thank You! Visit Again.        ");
        System.out.println("==================================");
    }

    // ----------------------------------------------------
    // --- Main Method ---
    // ----------------------------------------------------
    public static void main(String[] args) {
        BillingSystem restaurantBill = new BillingSystem();
        restaurantBill.takeOrder();
    }
}
